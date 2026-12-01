# ARCHITECTURE.md — Solana MEV Arbitrage Bot · v2.0

> **Versión 2.0** (diciembre 2026). Actualiza la arquitectura de la v1 a la realidad del código y a las decisiones firmes de la v2 (ver AGENT.md): **SQLite** (no Elasticsearch/AWS), **sin wallet conectada** (firma server-side con clave del bot), **paper mode obligatorio**, **kill-switch transversal**.
> Los módulos v1 descritos en "Componentes" ya están implementados en `src/` y se conservan; la v2 añade las capas de datos, API de escritura y UI de operación.

## 🏛️ Visión General

Arquitectura monoproceso on-premise/VPS: un único proceso Node.js/TypeScript orquesta monitor → estrategia → ejecución → persistencia, expone una API REST + WebSocket que consume el dashboard React. El programa Anchor (Rust) garantiza atomicidad on-chain. Sin dependencias cloud obligatorias.

Principios:
1. **Un solo writer**: SQLite accedido únicamente desde el proceso del bot (better-sqlite3 síncrono). La API lee; la escritura pasa por el orquestador/repositorio.
2. **Toda ejecución pasa por `StrategyOrchestrator`**: ni la API ni la UI construyen transacciones por su cuenta.
3. **Paper por defecto**: el flag de modo (`paper|live`) se evalúa en el último punto antes de firmar/enviar.
4. **Kill-switch como cortocircuito global**: un estado compartido que aborta reintentos y nuevas señales en < 2 s.

## 📡 Diagrama de Alto Nivel (v2)

```mermaid
flowchart TB
    subgraph "UI Layer (React + Chart.js)"
        UI[Dashboard<br/>KPIs + Historial]
        MAN[Panel Señales / Trading Manual]
        KS[Botón Kill-Switch]
    end

    subgraph "API Layer (Express + WS)"
        REST[REST: status, prices, trades,<br/>stats, pnl, config]
        WRT[Escritura (X-BOT-TOKEN):<br/>/trade/manual, /signals/:id/approve,<br/>/mode, /kill]
        WSFEED[WebSocket feed<br/>señales/trades en vivo]
    end

    subgraph "Off-Chain Engine (Node.js/TS)"
        MON[monitor/<br/>PriceFetcher, PriceCache, MempoolWatcher]
        STR[strategy/<br/>ArbitrageCalculator, ProfitEstimator,<br/>StrategyOrchestrator]
        EXE[execution/<br/>BundleBuilder, JitoExecutor, RetryHandler]
        NET[network/rpcManager failover]
        DB[(db/ SQLite<br/>trades, opportunities,<br/>price_snapshots, settings)]
        UTIL[utils/ logger pino,<br/>alertManager, secrets]
    end

    subgraph "External"
        JUP[Jupiter Quote API]
        RPCS[RPC Helius/Triton/QuickNode]
        JITO[Jito Relay]
    end

    subgraph "On-Chain (Anchor)"
        PROG[arbitrage_executor<br/>validación rentabilidad atómica]
    end

    UI --> REST
    MAN --> WRT
    KS --> WRT
    REST --> DB
    WRT --> STR
    STR --> MON
    STR --> EXE
    EXE --> JITO
    EXE --> NET --> RPCS
    MON --> JUP
    MON --> NET
    STR --> DB
    EXE --> DB
    PROG -.->|deploy devnet| JITO
    UTIL -. todo el sistema .- STR
```

## 🧩 Componentes (estado v1 → trabajo v2)

| Módulo | Ruta | Estado v1 | Trabajo v2 |
| --- | --- | --- | --- |
| PriceFetcher / PriceCache | `src/monitor/` | ✅ Funcional | Agregar writer de `price_snapshots` (agregado 1 min) |
| MempoolWatcher | `src/monitor/` | ⚠️ TODO sin resolver | Filtrar por programas DEX o desactivar tras flag |
| ArbitrageCalculator / ProfitEstimator | `src/strategy/` | ✅ Funcional | Integrar preview para trade manual |
| StrategyOrchestrator | `src/strategy/` | ✅ Parcial | Punto único de despacho: modo paper/live, guardrails, kill-switch, cola de señales manuales |
| BundleBuilder / JitoExecutor / RetryHandler | `src/execution/` | ✅ Funcional | Respetar kill-switch entre reintentos; registrar cada intento en `trades` |
| rpcManager | `src/network/` | ✅ Funcional | Sin cambios |
| logger / alertManager / secrets | `src/utils/` | ✅ Funcional | secrets: eliminar fallback a `scripts/phantom-keypair.json` |
| **db/** | `src/db/` | ❌ Inexistente | **Nuevo**: better-sqlite3, migraciones, repositorios tipados |
| **API** | `src/api/` | ⚠️ Solo 3 GET | **Ampliar**: endpoints de stats/historial + escritura autenticada + WS |
| **index.ts** | `src/` | ❌ Stub 3 líneas | **Nuevo main**: bootstrap ordenado (config→DB→red→monitor→orquestador→API→WS) |
| Dashboard | `dashboard/` | ⚠️ Datos en memoria del navegador | Consumir SQLite vía API; añadir panel de señales, botón kill, filtros de historial |
| Programa Anchor | `programs/` | ✅ Devnet | Reusar; tests de integración F5 |

## 🔄 Flujo de Ejecución v2 (automático y manual)

```mermaid
sequenceDiagram
    participant M as Monitor
    participant O as Orchestrator
    participant D as SQLite
    participant U as Usuario (Dashboard)
    participant J as Jito/RPC

    M->>O: señal (spread > umbral)
    O->>D: INSERT opportunity
    O->>J: simulateTransaction
    alt modo = paper
        O->>D: INSERT trade status=simulated (slippage conservador)
        O-->>U: WS: señal + fill simulado
    else modo = live Y auto ON
        O->>J: send bundle
    else modo = live Y auto OFF (manual)
        O-->>U: WS: señal pendiente (expira en 15s)
        U->>O: POST /signals/:id/approve (X-BOT-TOKEN)
        O->>J: send bundle
    end
    J-->>O: confirmación / fallo
    O->>D: UPDATE trade (pnl, latency, tx)
    O-->>U: WS: resultado
```

Reglas del flujo:
- Kill-switch activo ⇒ cualquier rama termina en `rejected/aborted` registrado.
- Trade manual usa el MISMO pipeline que el automático (solo cambia quién dispara).
- Toda decisión (incluso "no ejecutar") queda persistida con `reason_not_executed`.

## 🗄️ Modelo de Datos (SQLite)

```sql
CREATE TABLE trades (
  id INTEGER PRIMARY KEY, ts INTEGER NOT NULL, mode TEXT CHECK(mode IN ('paper','live')),
  manual INTEGER DEFAULT 0, status TEXT CHECK(status IN ('success','failed','simulated','rejected','aborted')),
  input_mint TEXT, output_mint TEXT, amount_in REAL, amount_out REAL,
  fees REAL, tip REAL, pnl REAL, tx_signature TEXT, latency_ms INTEGER, route_json TEXT
);
CREATE TABLE opportunities (
  id INTEGER PRIMARY KEY, ts INTEGER NOT NULL, spread_pct REAL, est_profit REAL,
  executed INTEGER, reason_not_executed TEXT
);
CREATE TABLE price_snapshots (ts INTEGER, pair TEXT, price REAL, PRIMARY KEY(ts,pair));
CREATE TABLE settings (key TEXT PRIMARY KEY, value TEXT);       -- mode, thresholds, limits, virtual_balance
CREATE TABLE signals (                                          -- cola manual
  id INTEGER PRIMARY KEY, opportunity_id INTEGER, created_ts INTEGER, expires_ts INTEGER,
  state TEXT CHECK(state IN ('pending','approved','rejected','expired'))
);
CREATE INDEX idx_trades_ts ON trades(ts); CREATE INDEX idx_trades_mode ON trades(mode,status);
```

Migraciones: `src/db/migrations/00N_name.sql`, aplicadas idempotentemente al arrancar; versión en `PRAGMA user_version`.

## 🛡️ Seguridad y Gestión de Claves (v2)

- **Única fuente de secretos**: `.env` (no versionado) cargado por `src/utils/secrets.ts`. Vars: `BOT_PRIVATE_KEY` (base58), `API_TOKEN`, `RPC_*`, `JITO_*`, `TELEGRAM_BOT_TOKEN`.
- **F0 bloqueante**: `scripts/phantom-keypair.json` eliminado del repo y del árbol; clave rotada on-chain (los fondos viejos se consideran comprometidos).
- API escucha en `127.0.0.1` por defecto; escrituras exigen `X-BOT-TOKEN`; rate-limit simple en endpoints de trading.
- Logs: redacción automática de claves (máscara en pino); prohibido loggear seed/key completa.
- Live gating: `settings.mode='live'` solo aceptado si paper_trades ≥ N y kill-switch armado; cambio de modo se registra y alerta.

## 📊 Observabilidad

- Pino JSON → `logs/bot-YYYYMMDD.log` + alertas Telegram/Slack (exito, fallo, oportunidad perdida, kill activado).
- Métricas servidas por API desde SQLite: P&L diario/acumulado, win-rate, hit-rate, latencia p50/p95, fees/tips pagados, uptime del loop.
- Health endpoint `GET /api/health`: edad del último tick de precios, estado RPCs, modo actual, kill-state.

## 🖥️ Despliegue (simplificado vs v1)

| Entorno | Cómo | Red |
| --- | --- | --- |
| Dev local | `npm run dev` (ts-node) + `npm run dev` en dashboard | devnet, paper |
| VPS estable | `node dist/index.js` + systemd unit + nginx opcional | mainnet-beta, paper → live |
| ~~AWS/Elasticsearch~~ | **Descartado en v2** (decisión: SQLite/local) | — |

## 🧪 Testing

- Unit offline con fixtures: strategy (cálculos), db (repositorios sobre `:memory:`), api (supertest).
- Integración devnet (marcados `@net`, excluidos del default): rpcManager, jitoExecutor contra relay devnet.
- `npm test` debe pasar sin red; evidencia requerida para cerrar tareas (AGENT.md).

## 📝 Notas Finales

- Este documento se actualiza in-place cuando cambie un contrato entre módulos; los diagramas deben reflejar siempre el código real, no el aspiracional.
- Cambios propuestos por agentes que contradigan AGENT.md/spec.md requieren aprobación explícita del dueño del proyecto.
