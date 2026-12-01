# spec.md — Solana MEV Arbitrage Bot · v2.0

> **Versión 2.0** (diciembre 2026). Reemplaza al spec de la v1. La v1 construyó los módulos de monitor/estrategia/ejecución/red (módulos 0–4 del código en `src/`). La v2 los integra, añade persistencia real, métricas honestas y trading manual + automático sobre la cuenta del bot.
> Reglas de trabajo de los agentes: ver `AGENT.md`. Decisiones allí fijadas (SQLite, sin wallet conectada, paper obligatorio, kill-switch) son parte de este spec.

## Visión General

**Producto:** Sistema integrado de arbitraje en Solana que detecta oportunidades vía Jupiter, las ejecuta (automática o manualmente) de forma atómica con Jito Bundles, registra todo en una base de datos local, y se opera desde un dashboard web con estadísticas actuales e históricas.

**Objetivo:** Convertir el motor v1 (funcional pero no cableado: `src/index.ts` es un stub) en un MVP operable end-to-end, primero en devnet, luego en mainnet en modo paper, y solo después en live con fondos pequeños.

**Valor Agregado:**
- Historial persistente y métricas reales (P&L, hit-rate, win-rate, latencias).
- Trading manual asistido (el usuario aprueba/rechaza señales desde el dashboard) sin necesidad de extensión de wallet.
- Guía didáctica integrada (diccionario de términos + explicaciones) para un operador con conocimientos iniciales bajos.

---

## Alcance del Producto v2

### Incluye
- Monitoreo continuo de precios y detección de arbitraje (2–3 hops vía Jupiter) — *existe en v1, se integra*.
- **Cableado del orquestador**: `src/index.ts` real que arranca monitor → estrategia → ejecución → API → persistencia.
- **Persistencia SQLite**: trades, oportunidades, simulaciones, precios agregados, configuración.
- **API REST ampliada + WebSocket**: lectura de stats/historial + escritura (aprobar/rechazar/forzar trade, cambiar modo, kill-switch).
- **Paper trading**: simulación pre-trade (contra precio real) y post-trade (registro como si hubiera ocurrido), con balance virtual.
- **Trading manual**: panel de señales pendientes con aprobación a un clic; órdenes simples compra/venta por monto; alertas de precio objetivo.
- **Dashboard v2**: KPIs históricos desde SQLite (no memoria del navegador), gráficos de P&L acumulativo, win-rate, distribución de latencias, tabla de trades filtrable.
- **Kill-switch global** y guardrails (pérdida diaria máxima, exposición máxima).
- **Seguridad**: rotación de la clave commiteada, secretos en `.env`, `.gitignore`.

### No Incluye (fuera de alcance v2)
- Arbitraje cross-chain / CEX.
- Custodia multiusuario ni wallets conectadas del usuario (decisión firme: server-side solo).
- ML/predicción de precios.
- Deploy gestionado en cloud (se corre local/VPS del dueño).

---

## Requerimientos Funcionales

### RF-01: Integración del Motor (Fase F1)
- `npm start` levanta: PriceFetcher + StrategyOrchestrator + API + DB en un solo proceso.
- Cada ciclo de oportunidad produce un registro persistente (`opportunities`) tenga o no ejecución.
- Resolver el TODO de `mempoolWatcher.ts` (filtrado por programas DEX relevantes) o desactivar el watcher con flag hasta tenerlo.
- **Métrica:** 0 caídas del loop en 1h continua contra devnet; logs estructurados en cada etapa.

### RF-02: Persistencia SQLite (Fase F2)
- Motor: `better-sqlite3` (síncrono, embebido). Archivo `data/bot.db`, migraciones versionadas en `src/db/migrations/`.
- Tablas mínimas:
  - `trades` (id, ts, mode[paper|live], route_json, input_mint, output_mint, amount_in, amount_out, fees, tip, pnl, status[success|failed|simulated|rejected], tx_signature, latency_ms)
  - `opportunities` (id, ts, spread_pct, est_profit, executed, reason_not_executed)
  - `price_snapshots` (agregados 1-min por par)
  - `settings` (key-value: umbral, slippage, modo, límites)
- Prohibido: confiar el historial a estado del frontend (la v1 lo guardaba solo en memoria del navegador).

### RF-03: Métricas y Estadísticas (Fase F2)
- Endpoints: `GET /api/stats/daily`, `/api/stats/winrate`, `/api/pnl?from=&to=`, `/api/trades?page=`.
- Cálculos: P&L diario/semanal, hit-rate (ejecuciones exitosas / señales), win-rate (trades con pnl>0), latencia p50/p95, fees totales pagados.
- Dashboard consume estos endpoints; los números persisten entre reinicios.

### RF-04: Paper Mode (Fase F2/F3)
- Default del sistema: `mode=paper`. En paper: se ejecutan simulaciones RPC reales, se calcula fill esperado y se registra el trade como `simulated` aplicando slippage conservador.
- Balance virtual inicial configurable (default 100 USDC); nunca firma/envía a relay en paper.
- Un trade solo puede pasar a `live` si: (a) el usuario cambia modo explícitamente, (b) hay ≥ N trades paper rentables registrados (N default = 50), (c) kill-switch armado.

### RF-05: Trading Manual (Fase F3)
- Panel "Señales": oportunidades detectadas arriba del umbral aparecen en cola con ETA de expiración; el usuario aprueba/rechaza (POST `/api/signals/:id/approve|reject`). Si nadie responde en T segundos, expira (auto-execute OFF por default).
- Operación directa: POST `/api/trade/manual` {mint_in, mint_out, amount} → quote Jupiter → preview de impacto/slippage → confirmación humana → ejecución atómica server-side.
- Órdenes simples: límite por precio objetivo y alerta de precio (registradas en SQLite, evaluadas por el monitor; la límite se ejecuta al tocar precio, sujeto a slippage máximo).
- Todo trade manual queda marcado `manual=true` en `trades` para separar su estadística.

### RF-06: Kill-Switch y Guardrails (transversal, mínimo F1)
- `POST /api/kill` → detiene ejecución inmediata, cancela bundles pendientes de reintentos, pone modo a `paper`, notifica alerta. Botón rojo siempre visible en dashboard.
- Guardrails configurables: pérdida diaria máxima (auto-stop), tip máximo, tamaño máximo por trade, exposición total máxima.

### RF-07: API Existente (v1) — mantener compatibilidad
- `GET /api/status`, `/api/prices`, `/api/config` siguen existiendo; añadir auth simple por header `X-BOT-TOKEN` a TODOS los endpoints de escritura.

### RF-08: Documentación Didáctica (Fase F4)
- El glosario/diccionario existente (`MANUAL_EXPLOTACION.md` + sección del dashboard) se amplía con: qué significa cada métrica nueva (hit-rate, p95, fill simulado), cómo leer el P&L, cuándo NO pasar a live.
- Cada endpoint nuevo documentado en `docs/API.md` con ejemplo curl.

---

## Requerimientos No Funcionales

| Área           | Especificación                                                         |
| -------------- | ---------------------------------------------------------------------- |
| Rendimiento    | Detección < 200 ms; decisión→bundle < 800 ms; API stats < 100 ms (índices en SQLite). |
| Seguridad      | Clave solo en `.env`/variable de entorno; token de API en header; sin secretos en git ni logs. |
| Confiabilidad  | Reinicio limpio: al arrancar, recupera settings y balance virtual de SQLite; jamás queda un trade "in-flight" sin registrar. |
| Testeabilidad  | `npm test` pasa offline (fixtures); cobertura > 80% en db/, strategy/, execution/. |
| Portabilidad   | Corre con `node dist/index.js` en cualquier VPS Linux sin Docker (Docker opcional). |

---

## Casos de Uso (v2)

### CU-01: Ciclo automático completo (devnet)
1. Monitor detecta spread > umbral → guarda `opportunity` → orquestador simula → si rentable y modo live+guardrails OK → bundle Jito → resultado a `trades` → dashboard actualiza vía WS.

### CU-02: Aprobación manual
1. Señal aparece en panel; usuario revisa preview (precio impactado, fees, pnl estimado) → aprueba → ejecución idéntica a CU-01 pero marcada `manual`. Rechazo o expiración quedan registrados (alimentan el hit-rate de señales aceptadas).

### CU-03: Paper → Live
1. Usuario acumula ≥50 trades paper con win-rate > umbral definido → habilita live con capital pequeño → kill-switch visible → primera operación live SIEMPRE supervisada manualmente.

### CU-04: Emergencia
1. Pérdida diaria toca límite → auto-stop a paper + alerta Telegram → usuario investiga en tabla de trades → rearma manualmente.

---

## Umbrales de Seguridad (defaults v2)

| Parámetro             | Valor por Defecto | Descripción                                          |
| --------------------- | ----------------- | ---------------------------------------------------- |
| Modo inicial          | `paper`           | Nunca arrancar en live.                               |
| Slippage Máximo       | 0.5%              | Por defecto, configurable por trade manual.           |
| Beneficio Mínimo      | 0.1 USDC          | Umbral de señal.                                       |
| Gas Máximo (Jito Tip) | 0.005 SOL         | Límite de priorización.                                |
| Pérdida Diaria Máx.   | 5 USDC            | Auto-kill-switch.                                      |
| Tamaño Máx. por Trade | 50 USDC           | Exposición por operación.                              |
| Expiración de Señal   | 15 s              | Si no se aprueba, se descarta.                         |
| Reintentos Bundle     | 5                 | Backoff con computeUnitPrice creciente.                |
| Timeout Simulación    | 1 s               | Excedido ⇒ cancelar.                                   |

---

## Criterios de Aceptación v2

1. `npm start` sube el sistema completo (motor + API + DB + dashboard) sin intervención manual extra.
2. Tras 24 h en devnet/paper: historial consultable tras reinicio, métricas coherentes con la tabla `trades`.
3. Kill-switch probado: detiene ejecución en < 2 s y queda registrado en log + alerta.
4. Ningún secreto en el repositorio (verificación con scan en CI/local); `scripts/phantom-keypair.json` eliminado del árbol de trabajo y rotado on-chain.
5. Trade manual end-to-end en devnet: señal → aprobación → transacción confirmada → fila en `trades` → visible en dashboard.
6. Suite de tests verde offline; build sin errores.
7. Documentación de API y glosario actualizados.

## Roadmap v2 (detallado en tasklist.md)

| Fase | Hito | Entregable clave |
| :--- | :--- | :--- |
| F0 | Seguridad y limpieza | Clave rotada, .env, .gitignore, repo ordenado, tests ejecutables |
| F1 | Motor integrado | `index.ts` real, ciclo end-to-end devnet, kill-switch |
| F2 | Persistencia y métricas | SQLite + migraciones + endpoints stats + dashboard histórico |
| F3 | Trading manual + paper/live | Panel de señales, trade manual, órdenes límite, gating a live |
| F4 | Docs y educación | API docs, glosario extendido, guía de operación |
| F5 | Hardening pre-live | Replay de paper, backtesting simple, carga, revisión final |

## Riesgos y Mitigación (v2)

| Riesgo | Impacto | Mitigación |
| :----- | :------ | :--------- |
| Clave comprometida (commiteada en v1) | Crítico | Rotar ANTES de cualquier prueba con fondos; F0 bloqueante. |
| Overfitting de métricas en paper | Alto | Slippage conservador en simulación + ventana mínima de paper antes de live. |
| Competitividad MEV en mainnet | Alto | Expectativa honesta: medir hit-rate real; si < umbral, no escalar capital. |
| API sin auth expone ejecución | Crítico | X-BOT-TOKEN obligatorio en escritorios; bind a localhost por defecto. |
| SQLite lock con writer concurrente | Medio | `better-sqlite3` síncrono single-writer; colas de escritura en proceso. |

**Nota final:** este spec es vivo; toda desviación se documenta en CHANGELOG.md. Priorizar siempre la seguridad de los fondos sobre la velocidad.
