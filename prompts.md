# prompts.md — Prompts por tarea del tasklist v2.0

> Uso: copia el bloque de la tarea que vayas a asignar a un agente. Cada prompt es autocontenido e incluye la **Regla de verificación de estado**: la tarea puede estar total o parcialmente hecha (herencia v1, ramas previas, o ejecuciones anteriores de agentes); el agente debe inspeccionar el código real antes de tocar nada y elegir entre **crear / mejorar / verificar-y-cerrar**.
> Contexto obligatorio para todos: `AGENT.md` (reglas), `spec.md` (requisitos), `ARCHITECTURE.md` (diseño), `tasklist.md` (fases y dependencias). Commits: `v2(F<n>): <id> <resumen>`. Evidencia obligatoria para marcar `[x]`.

## Plantilla genérica (incluida en cada prompt)

```
ANTES DE ESCRIBIR CÓDIGO:
1. Ejecuta `git log --oneline -15` y `git status` para situarte.
2. Lee los archivos que menciona la tarea tal como están HOY (no asumas el estado del tasklist).
3. Clasifica el estado de la tarea: (a) NO iniciada → implementa; (b) PARCIAL → mejora lo existente respetando su arquitectura, no reescribas desde cero; (c) COMPLETA pero sin evidencia → ejecuta el criterio de aceptación, corrige lo que falle y documenta la evidencia; (d) COMPLETA con evidencia → no toques nada, solo verifica y reporta.
4. Si detectas discrepancias entre este prompt y el código real, repórtalas ANTES de cambiar nada.
LÍMITES: máximo 2-3 archivos modificados (excluyendo tests); no instales dependencias pesadas sin justificarlo; nunca commitees claves ni .env; toda decisión de ejecución pasa por StrategyOrchestrator.
CIERRE: actualiza la fila de la tarea en tasklist.md con [x] y pega la evidencia (salida de test, curl, log). Commit con el formato indicado.
```

---

## Fase F0 — Seguridad y limpieza (bloqueante)

### Prompt T0.1 — .gitignore
```
TAREA T0.1 (Fase F0): Crear/actualizar `.gitignore` del repo jupiter-bot y desversionar artefactos ya trackeados.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `.gitignore`.
Requisitos concretos: ignorar node_modules/, dist/, build/, .env*, data/*.db*, logs/, *.keypair.json, coverage/, .DS_Store. Además ejecutar `git rm -r --cached` sobre lo ya versionado que ahora queda ignorado (NO borrar del disco), excepto docs y scripts necesarios.

Criterio de aceptación: con node_modules y un .env de prueba presentes, `git status` muestra working tree limpio. Verifica si ya existe un .gitignore parcial (posible herencia v1) y complétalo en lugar de crear uno nuevo encima.
Evidencia: salida de `git status` + lista de archivos desversionados. Commit: `v2(F0): T0.1 gitignore`.
```

### Prompt T0.2 — Eliminar phantom-keypair.json
```
TAREA T0.2 (Fase F0): Eliminar `scripts/phantom-keypair.json` del árbol de trabajo y documentar la rotación de clave.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `scripts/` (borrado del archivo), `docs/SECURITY.md` (crear/ampliar).
Contexto: esa clave privada quedó commiteada; se considera comprometida y sus fondos perdidos. Primero comprueba si el archivo sigue existiendo en la rama actual (puede que T0.x previa ya lo eliminara o que solo exista en main). Si existe: `git rm`, y añadir nota en SECURITY.md explicando (a) qué pasó, (b) que hay que mover cualquier SOL remanente de esa cuenta, (c) cómo generar una clave nueva (`solana-keygen new -o bot-keypair.json` fuera del repo) y cargarla vía BOT_PRIVATE_KEY. Añade también instrucción de purgar historial si algún día se publica el repo (filter-repo).
Criterio de aceptación: `ls scripts/` sin phantom-keypair.json; SECURITY.md contiene la sección "Rotación de clave comprometida".
Evidencia: `git log --stat -1` mostrando la eliminación + extracto de SECURITY.md. Commit: `v2(F0): T0.2 eliminar clave commiteada`.
```

### Prompt T0.3 — secrets.ts solo desde env
```
TAREA T0.3 (Fase F0): Revisar/mejorar `src/utils/secrets.ts` para que la clave del bot se cargue SOLO desde la variable de entorno `BOT_PRIVATE_KEY` (base58), sin ningún fallback a archivos.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/utils/secrets.ts`, `tests/secrets.test.ts`.
El módulo existe desde v1: lee su implementación actual. Si aún tiene fallback a ruta de archivo (p.ej. phantom-keypair.json), elimínalo. Comportamiento exigido: sin env definida → throw con mensaje claro ("BOT_PRIVATE_KEY no definida; ver .env.example"); env malformada → throw indicando base58 inválido; env válida → Keypair funcional. Soportar tanto JSON-array-base58 como string base58 plano si v1 ya lo hacía (no romper callers: busca usos con grep antes de cambiar la firma).
Criterio de aceptación: `npm test tests/secrets.test.ts` verde cubriendo los 3 casos, sin acceso a red.
Evidencia: salida del test. Commit: `v2(F0): T0.3 secrets desde env`.
```

### Prompt T0.4 — .env.example y validación al boot
```
TAREA T0.4 (Fase F0): Completar `.env.example` y añadir validación de configuración al arranque.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `.env.example`, `src/config.ts`.
Inventario exigido en .env.example (con comentario por línea y valores de ejemplo seguros, nunca reales): BOT_PRIVATE_KEY, API_TOKEN, RPC_URL, RPC_FALLBACK_URLS, JITO_BLOCK_ENGINE_URL, MEMPOOL_ENABLED, TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID, SLACK_WEBHOOK_URL, MODE (paper|live, default paper), MAX_DAILY_LOSS, MAX_TRADE_SIZE_SOL, MAX_TIP_LAMPORTS. En config.ts: función `validateConfig()` que recoge TODAS las vars faltantes/inválidas y falla de golpe listándolas (no una por una). Integrarla como primer paso de todo entrypoint. Comprueba primero qué vars maneja ya config.ts v1 y completa sin duplicar.
Criterio de aceptación: boot sin .env → error con la lista completa de vars faltantes y exit code != 0; boot con .env.example copiado (sin clave) → solo exige BOT_PRIVATE_KEY.
Evidencia: captura de ambas ejecuciones. Commit: `v2(F0): T0.4 env example y validacion boot`.
```

### Prompt T0.5 — Build y tests ejecutables
```
TAREA T0.5 (Fase F0): Dejar el proyecto instalable y con suite de tests ejecutable offline.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `package.json`, los tests que fallen en `tests/`.
Pasos: `npm install`; `npm run build`; `npm test`. Los tests v1 existen pero nunca se ejecutaron: clasifícalos. Los que fallen por lógica incorrecta se corrigen (prioridad: profitEstimator, arbitrageCalculator, bundleBuilder, retryHandler). Los que fallen por depender de red externa (RPC devnet, Jupiter quote API) se marcan con tag `@net` y quedan excluidos del script default (`npm test` = solo offline; `npm run test:net` = los demás). Ajusta jest/vitest config si falta. No añadas dependencias nuevas salvo que sean imprescindibles para que corra la suite, y justifícalas en el commit.
Criterio de aceptación: `npm run build && npm test` exit code 0 en máquina sin acceso configurado a devnet.
Evidencia: salida final de la suite (X passed). Commit: `v2(F0): T0.5 build y tests verdes`.
```

### Prompt T0.6 — Limpieza de raíz y README
```
TAREA T0.6 (Fase F0): Limpiar la raíz del repo y escribir un README verídico.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `README.md`, borrado de archivos basura de raíz.
Primero inventaría la raíz (`ls -la`) y clasifica: memoria de sesiones anteriores (memory.md, memory-4.5.md) → mover a `docs/history/`; duplicados/basura → borrar; documentación viva (AGENT.md, spec.md, ARCHITECTURE.md, tasklist.md, MANUAL_EXPLOTACION.md, prompts.md) → dejar. README mínimo (≥40 líneas, solo verdades verificables): qué es el proyecto (bot de arbitraje Solana vía Jupiter, estado v2 en desarrollo), advertencia de riesgo, requisitos, instalación, configuración (.env.example), arrancar bot, arrancar dashboard, punteros a docs (AGENT/spec/ARCHITECTURE/tasklist/API/RUNBOOK/glosario), estructura de carpetas.
Criterio de aceptación: raíz ordenada sin archivos huérfanos; cada comando del README funciona tal cual está escrito.
Evidencia: `ls` de raíz antes/después + README renderizado o pegado. Commit: `v2(F0): T0.6 limpieza y README`.
```

---

## Fase F1 — Motor integrado end-to-end

### Prompt T1.1 — Bootstrap real en index.ts
```
TAREA T1.1 (Fase F1): Convertir `src/index.ts` de stub en el arranque real del sistema.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/index.ts`. Prerequisito: F0 completa (verifica que T0.4 validateConfig existe; si no, alto y repórtalo).
Secuencia de bootstrap exigida: validateConfig() → initDatabase() si ya existe (F2 puede no estar aún: haz el call opcional/condicional) → iniciar RPC failover (NetworkMonitor) → PriceFetcher + PriceCache → ArbitrageCalculator + ProfitEstimator → StrategyOrchestrator → servidor API (bind localhost por defecto) → loop de monitorización. Graceful shutdown en SIGINT/SIGTERM: detener polling, cerrar WS/servidor, flush de logs, exit 0. Todo el wiring usa las clases existentes de src/monitor, src/strategy, src/execution — NO reimplementes lógica de negocio aquí.
Criterio de aceptación: `npm start` sube todos los componentes (log de arranque con cada subsistema OK), sobrevive 1 h en devnet sin caídas del loop (admite desconexiones RPC con reconexión).
Evidencia: log de arranque + prueba corta (min 10 min) con `npm start` y PID estable. Commit: `v2(F1): T1.1 bootstrap end-to-end`.
```

### Prompt T1.2 — Cablear pipeline señal→orquestador
```
TAREA T1.2 (Fase F1): Conectar el ciclo completo PriceFetcher → ArbitrageCalculator → StrategyOrchestrator con logging estructurado por etapa.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/index.ts`, `src/strategy/strategyOrchestrator.ts`.
Verifica primero qué conecta ya index.ts tras T1.1. El ciclo: cada actualización de cache dispara evaluación de rutas (2 y 3 saltos, pares configurados), el orquestador aplica umbrales (minProfitBps, confidence) y registra la decisión (ejecutar/no-ejecutar y por qué). Log por etapa con latencias ms: fetch, quote/cálculo, decisión. Sin esta tarea no debe enviarse NINGUNA transacción real (modo paper implícito: si ExecutionEngine no está cableado desde F2, la decisión de ejecutar se loggea como `would_execute`).
Criterio de aceptación: en ≥10 min contra devnet, el log muestra señales detectadas con sus latencias por etapa, aunque sea con spreads ficticios de prueba.
Evidencia: fragmento de log real. Commit: `v2(F1): T1.2 pipeline senales`.
```

### Prompt T1.3 — Kill-switch
```
TAREA T1.3 (Fase F1): Implementar kill-switch global: estado compartido, endpoint autenticado y abort real de reintentos.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/api/*` (endpoint), `src/execution/retryHandler.ts`, módulo compartido de estado (puede ir en `src/utils/killSwitch.ts` si necesitas un tercer archivo — justifícalo).
Diseño: singleton `KillSwitch { armed: boolean; reason?: string }` consultado por: StrategyOrchestrator (no genera nuevas decisiones), RetryHandler (aborta entre intentos en curso, incluso en medio de backoff), execution engine (no firma). Endpoint `POST /api/kill` (auth X-BOT-TOKEN) arma; `DELETE /api/kill` desarma (solo manual); `GET /api/kill` consulta. Al armar: log + alerta vía alertManager.
Criterio de aceptación: con reintentos en curso (simulados en test), `curl -X POST localhost:PORT/api/kill -H "X-BOT-TOKEN: ..."` detiene la actividad en <2 s.
Evidencia: test automatizado del abort + curl demo. Commit: `v2(F1): T1.3 killswitch`.
```

### Prompt T1.4 — Resolver TODO mempoolWatcher
```
TAREA T1.4 (Fase F1): Resolver el TODO de filtrado por programas DEX en `src/monitor/mempoolWatcher.ts` o desactivarlo explícitamente.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/monitor/mempoolWatcher.ts`, `src/config.ts` (flag).
Lee el TODO actual. Opción preferida: implementar filtro por address de programa conocido (Raydium AMM/CPMM, Orca Whirlpool, Meteora DLMM — usa las constantes de direcciones públicas reales, nunca hardcodees keys privadas). Opción alternativa válida si el websocket de shredstream/mempool resulta inestable: flag `MEMPOOL_ENABLED=false` por defecto con el código del filtro igualmente completado y documentado como experimental. Decide según lo que veas en el código y repórtalo.
Criterio de aceptación: filtro probado con fixtures (transacciones sample -> pasan/quedan excluidas correctamente) O watcher desactivado por defecto con log explícito "mempool disabled".
Evidencia: test con fixtures o log de arranque. Commit: `v2(F1): T1.4 mempool filtro`.
```

### Prompt T1.5 — WebSocket feed básico
```
TAREA T1.5 (Fase F1): Añadir feed WebSocket para emitir señales y resultados de ejecución al dashboard.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/api/ws.ts` (crear), punto de montaje en `src/index.ts` o el server de API existente.
Eventos mínimos: `signal` (par, rutas, spread_bps, confidence, ts), `decision` (action taken|skipped, reason), `execution` (status, txid, latency_ms) — en esta fase `execution` puede ser `would_execute`. Servidor ws sobre el mismo puerto HTTP (path /ws) usando `ws`. Sin auth en lectura (información pública del bot local), sin acciones por WS todavía. Emisor desacoplado: un pequeño event bus interno para no acoplar módulos a la conexión.
Criterio de aceptación: cliente de prueba (script Node o websocat) conectado a /ws recibe eventos mientras el bot corre en devnet.
Evidencia: captura de eventos recibidos. Commit: `v2(F1): T1.5 ws feed`.
```

---

## Fase F2 — Persistencia, métricas y paper

### Prompt T2.1 — Esqueleto db/ con migraciones
```
TAREA T2.1 (Fase F2): Crear la capa de persistencia SQLite (better-sqlite3) con runner de migraciones idempotente.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/db/index.ts`, `src/db/migrate.ts` (+ devDependency better-sqlite3).
Esquema de diseño en ARCHITECTURE.md §Modelo de datos — léelo primero. Runner: migraciones SQL numeradas en `src/db/migrations/NNN_*.sql`, aplicadas dentro de transacción, controladas con `PRAGMA user_version`. DB en `data/bot.db` (crea dir si falta), WAL mode, foreign_keys ON. Exporta singleton `getDb()`. Manejo de DB corrupta inicial: log claro y abort (nunca sobrescribir silenciosamente).
Criterio de aceptación: correr migrate dos veces seguidas sobre DB nueva y sobre DB existente = sin errores ni duplicados; `PRAGMA user_version` avanza correctamente.
Evidencia: salida de los dos runs. Commit: `v2(F2): T2.1 sqlite migraciones`.
```

### Prompt T2.2 — Tablas del esquema inicial
```
TAREA T2.2 (Fase F2): Implementar la migración 001_init.sql con las tablas trades, opportunities, settings, signals, price_snapshots.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/db/migrations/001_init.sql`.
Fuente de verdad: ARCHITECTURE.md §Modelo de datos — replica columnas, tipos y relaciones tal cual están documentados; si encuentras ambigüedades, resuélvelas conservadoramente y anótalas en el PR/commit. Incluye índices: opportunities(ts), trades(status,ts), signals(state,created_at), price_snapshots(pair,ts). Settings como key/value con valores tipados por columna aparte o JSON (elige y documenta). CHECKs útiles (mode IN ('paper','live'), state IN pending/approved/rejected/expired).
Criterio de aceptación: schema resultante coincide campo-a-campo con la doc (adjunta tabla comparativa en la evidencia); `sqlite3 data/bot.db ".schema"` limpio.
Evidencia: `.schema` + diff contra ARCHITECTURE.md. Commit: `v2(F2): T2.2 esquema inicial`.
```

### Prompt T2.3 — Repositorios tipados
```
TAREA T2.3 (Fase F2): Crear TradeRepo, OpportunityRepo, SettingsRepo (y SignalRepo si el volumen de F3 lo requiere) con tests sobre SQLite en memoria.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/db/repos/*.ts`, `tests/db.test.ts`.
API mínima por repo: insert, getById, list({from,to,limit,offset,filtros}), update donde aplique, y consultas agregadas necesarias para métricas (pnl_daily, winrate). Tipado estricto (interfaces de fila + DTO), prepared statements de better-sqlite3, sin SQL string-concatenation. Tests con `new Database(':memory:')` + migraciones reales.
Criterio de aceptación: cobertura >80% del módulo db medida por jest/vitest coverage; suite verde offline.
Evidencia: reporte de cobertura. Commit: `v2(F2): T2.3 repositorios`.
```

### Prompt T2.4 — Persistir decisiones del orquestador
```
TAREA T2.4 (Fase F2): Cablear StrategyOrchestrator a los repositorios: TODA señal y decisión (incluida no-ejecutar) se persiste.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/strategy/strategyOrchestrator.ts`.
Reglas: oportunidad detectada → INSERT opportunities; decisión skip → UPDATE con reason; decisión execute → INSERT signal/trade según corresponda. Escrituras síncronas (better-sqlite3 es sync) pero aisladas en try/catch: un fallo de DB nunca debe tumbar el loop de trading (log + alerta). Respeta el patrón un-writer de ARCHITECTURE.md (solo el orquestador escribe opportunities/trades; API solo lee, salvo F3).
Criterio de aceptación: tras ≥10 min en devnet, filas en opportunities coherentes 1:1 con el log de señales; probar matando la DB (chmod) → el bot sigue vivo y alerta.
Evidencia: query `SELECT COUNT(*), reason FROM opportunities GROUP BY reason` + log correlacionado. Commit: `v2(F2): T2.4 persistir decisiones`.
```

### Prompt T2.5 — Paper engine
```
TAREA T2.5 (Fase F2): Implementar el modo paper: balance virtual, fills simulados con slippage conservador, registro status='simulated'. Paper es el DEFAULT del sistema.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/strategy/paperEngine.ts`, ajuste mínimo en `src/strategy/strategyOrchestrator.ts` para enrutar ejecución por él.
Comportamiento: cuando mode=paper, la decisión "execute" NO construye ni envía transacciones: simula el fill usando el precio impactado del quote de Jupiter + slippage adicional conservador configurable (default: castigar 50% del edge estimado), descuenta fees y tip, actualiza balance virtual en settings, INSERT trade con status='simulated' y campos de pnl. Guardar timestamp y snapshot de precios para auditoría. Barrera dura: en paper es IMPOSIBLE alcanzar el código de envío real (el path live queda tras check explícito de mode). Reinicio del proceso conserva balance e historial (todo en SQLite).
Criterio de aceptación: restart → balance idéntico; trade simulado reproducible desde snapshot; grep demuestra que JitoExecutor/TransactionSender no son alcanzables en paper.
Evidencia: dos arranques consecutivos mostrando balance persistente. Commit: `v2(F2): T2.5 paper engine`.
```

### Prompt T2.6 — Endpoints de lectura de estadísticas
```
TAREA T2.6 (Fase F2): Añadir endpoints REST de lectura sobre SQLite: /api/trades, /api/stats/daily, /api/stats/winrate, /api/pnl, /api/health.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/api/stats.ts`, registro en el server de API existente.
Todos usan los repos de T2.3 (nunca SQL suelto en handlers). Paginación en /api/trades (limit/offset/from/to/filtros status&pair). /api/pnl soporta ?window=daily|weekly|all y desglose simulated vs real. /api/health responde uptime, mode, kill_switch.armed, db_ok, rpc_ok, last_signal_ts. Solo lectura; auth no requerida para GET (bot local) pero respeta bind localhost.
Criterio de aceptación: respuestas <100 ms con datos reales; contract test (supertest) por endpoint.
Evidencia: salidas curl reales + tiempos. Commit: `v2(F2): T2.6 endpoints stats`.
```

### Prompt T2.7 — Dashboard sobre API persistente
```
TAREA T2.7 (Fase F2): Migrar el dashboard React para que consuma la API persistente como única fuente de verdad (eliminar el estado en memoria del navegador como fuente histórica).

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `dashboard/src/*` (concentra cambios en los componentes de datos; máx. 3 archivos — si necesitas más, divide la evidencia por archivo y decláralo).
Cambios: fetch a /api/trades, /api/pnl, /api/stats/* en lugar de arrays locales; KPIs (P&L acumulado, win-rate, nº trades, balance) desde /api/stats; tabla de trades paginada y filtrable (pair, status, fecha); mantener gráficos existentes alimentándolos con datos de API; refresco automático ligero (polling 5-10 s o WS si ya lo consume). El glosario/manual del dashboard no se toca.
Criterio de aceptación: F5 (refrescar navegador) NO pierde historial; los números del dashboard cuadran exactamente con `sqlite3 data/bot.db "SELECT ..."`.
Evidencia: captura dashboard + query sqlite equivalente. Commit: `v2(F2): T2.7 dashboard persistente`.
```

---

## Fase F3 — Trading manual y gating a live

### Prompt T3.1 — Cola de señales
```
TAREA T3.1 (Fase F3): Implementar la cola de señales con estados pending/approved/rejected/expired y expiración automática de 15 s.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/strategy/signalQueue.ts`, hooks mínimos en orquestador (crear señal al decidir execute en modo manual-gate) y emisión WS.
Reglas: cada señal entra pending con preview (par, rutas, pnl_est, expira_en); ticker interno marca expired a los 15 s (configurable SIGNAL_TTL_MS) y persiste el cambio; approve/reject solo sobre pending (race-safe: doble aprobación = segunda devuelve error); toda transición queda en la tabla signals. Emite eventos ws `signal:new`, `signal:update`.
Criterio de aceptación: test: señal no aprobada expira y queda registrada; test: aprobar tras expirar falla limpiamente.
Evidencia: salida de tests. Commit: `v2(F3): T3.1 cola señales`.
```

### Prompt T3.2 — Panel de Señales en dashboard
```
TAREA T3.2 (Fase F3): Crear el panel "Señales" en el dashboard con preview y botones aprobar/rechazar.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `dashboard/src/SignalsPanel.tsx` + su montaje en la app existente (1 archivo extra máximo).
Contenido por señal: par, ruta(s), precio impactado, fees estimados, pnl_est (bps y SOL), countdown de expiración visible (barra que decrece de 15 s). Botones Aprobar/Rechazar que llaman a los endpoints correspondientes incluyendo el token (input de API_TOKEN guardado en localStorage del usuario, nunca en código). Estados visuales: pending/aprobadada/rechazada/expirada. Usa el WS feed si ya está disponible; fallback polling 1 s.
Criterio de aceptación: aprobar una señal end-to-end en devnet deja la fila correspondiente en la tabla trades/signals (según gating) y se refleja en el panel sin recarga.
Evidencia: captura del panel + query sqlite del resultado. Commit: `v2(F3): T3.2 panel senales`.
```

### Prompt T3.3 — POST /api/trade/manual (flujo 2 pasos)
```
TAREA T3.3 (Fase F3): Implementar trading manual vía API con flujo obligatorio de 2 pasos (preview → confirmación).

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/api/trade.ts`.
Paso 1: `POST /api/trade/manual {pair, side, amount}` → obtiene quote de Jupiter, calcula precio impactado/fees/pnl_est, crea un preview_id (TTL corto, ~60 s) y lo devuelve SIN firmar nada. Paso 2: `POST /api/trade/confirm {preview_id, token}` → revalida el quote (si el precio se movió más de X%, rechaza con 409 y nuevo preview), enruta la ejecución por StrategyOrchestrator (que decide según mode: paper→paperEngine, live→ejecución real). Auth X-BOT-TOKEN obligatoria en ambos pasos. Prohibido exponer un endpoint que ejecute en un solo paso.
Criterio de aceptación: prueba end-to-end documentada; sin confirmación jamás hay firma (auditable en log).
Evidencia: dos curls (preview+confirm) + log correlacionado. Commit: `v2(F3): T3.3 trade manual 2 pasos`.
```

### Prompt T3.4 — Guardrails automáticos
```
TAREA T3.4 (Fase F3): Implementar guardrails: pérdida diaria máxima, tamaño máximo por trade, tip máximo; al violarlos → auto-stop a paper + alerta.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/strategy/guardrails.ts`, enganche en orquestador (check pre-decisión) — si necesitas un tercer archivo para el hook, justifícalo.
Límites leídos de settings/env (MAX_DAILY_LOSS, MAX_TRADE_SIZE_SOL, MAX_TIP_LAMPORTS; defaults sensatos documentados en spec.md §Seguridad). Evaluación ANTES de aprobar cualquier ejecución: pnl_acumulado_hoy (UTC) ≤ límite, size ≤ máximo, tip ≤ máximo. Violación: forzar mode=paper (persistido), armar motivo en kill-switch/logs, alerta vía alertManager. Nunca "avisar y seguir".
Criterio de aceptación: test determinista: sembrar pnl diario por debajo del límite → siguiente intento de operación cambia mode solo y emite alerta mock capturada.
Evidencia: test verde. Commit: `v2(F3): T3.4 guardrails`.
```

### Prompt T3.5 — Gating del modo live
```
TAREA T3.5 (Fase F3): Implementar PUT /api/mode con gating: rechazar 'live' si no se cumplen prerequisitos; registrar y alertar cada cambio de modo.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/api/mode.ts`.
Prerequisitos para aceptar live (todos, evaluados server-side): kill-switch desarmado, count(trades WHERE status='simulated') ≥ PAPER_MIN_TRADES (default 50, spec.md), guardrails configurados, API_TOKEN fuerte definido. Rechazo → HTTP 409 con JSON detallando CADA motivo fallido. Aceptación → persistir settings.mode, log audit trail (tabla settings o dedicated row), alerta outbound ("⚠️ CAMBIO A LIVE"). Cambiar a paper siempre permitido. Auth obligatoria.
Criterio de aceptación: intento prematuro devuelve 409 con motivos legibles; tras cumplir prerequisitos (sembrados en test) → 200 y modo persistido.
Evidencia: dos curls (409 y 200). Commit: `v2(F3): T3.5 gating live`.
```

### Prompt T3.6 — Órdenes límite simples
```
TAREA T3.6 (Fase F3): Implementar órdenes límite simples: precio objetivo + cantidad; el monitor las evalúa y, al tocar precio, ejecutan vía orquestador con slippage máximo.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/strategy/limitOrders.ts`, tabla/uso de signals o settings según ARCHITECTURE.md (si falta columna, añade migración 002 — cuenta como archivo).
API: POST /api/orders/limit (crear), GET (listar), DELETE (cancelar). Evaluación en el ciclo del monitor (no setTimeout por orden): si best_bid/ask cruza el target → generar ejecución con slippage_max especificado, marcada manual=1 en trades. Orden vencible (expiración opcional). Paper/live según mode imperante en ese momento. Casos borde a cubrir: precio cruza durante downtime (al arrancar, evaluar pendientes), cancelación concurrente con disparo.
Criterio de aceptación: en devnet (o fixture de precios): orden límite toca precio → trade registrado con manual=1; test de cancelación carrera.
Evidencia: test/demo. Commit: `v2(F3): T3.6 ordenes limite`.
```

---

## Fase F4 — Documentación y educación

### Prompt T4.1 — docs/API.md
```
TAREA T4.1 (Fase F4): Documentar TODOS los endpoints reales del bot en docs/API.md.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `docs/API.md`.
Genera el inventario desde el CÓDIGO (routers registrados en src/api/), no desde la doc teórica: método, path, auth requerida, query/body con tipos, respuesta de ejemplo REAL (levanta el bot local y ejecuta cada curl), códigos de error posibles. Secciones: health/status, señales y trades, stats/pnl, modo y kill-switch, órdenes límite. Incluir quickstart con curl + export API_TOKEN. Si algún endpoint del spec aún no existe, márcalo como "no implementado" (no lo inventes).
Criterio de aceptación: copiar/pegar cada curl funciona contra bot local; cero endpoints del router sin documentar.
Evidencia: checklist endpoint-por-endpoint con resultado de su curl. Commit: `v2(F4): T4.1 api docs`.
```

### Prompt T4.2 — Ampliar glosario y métricas didácticas
```
TAREA T4.2 (Fase F4): Ampliar el material educativo existente con las métricas nuevas de la v2.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `MANUAL_EXPLOTACION.md`, sección/archivo de glosario del dashboard (`dashboard/src/*glosario*` o equivalente — localízalo con grep antes de tocar).
Definiciones exigidas, cada una con definición clara + ejemplo numérico + "cómo leerla en tu dashboard": hit-rate, win-rate (diferencia entre ambos), p50/p95 de latencia, fill simulado vs real, slippage aplicado en paper, P&L realizado vs flotante, edge bruto vs neto de fees/tip, drawdown diario, cuándo NO pasar a live (criterios de T3.5 explicados pedagógicamente). Mantén el tono didáctico del manual existente (el lector sabe poco de trading).
Criterio de aceptación: cada término nuevo aparece en glosario Y en el manual con ejemplo numérico.
Evidencia: diff de secciones añadidas. Commit: `v2(F4): T4.2 glosario metricas v2`.
```

### Prompt T4.3 — docs/RUNBOOK.md guía de operación segura
```
TAREA T4.3 (Fase F4): Escribir docs/RUNBOOK.md: guía de operación diaria y segura del bot.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `docs/RUNBOOK.md`.
Contenido: checklist progresiva paper→devnet→mainnet-paper→live (qué observar en cada transición y cuánto tiempo), cómo usar el kill-switch (cuándo armárlo tú, señales que indican hacerlo), interpretación de alertas (Telegram/Slack) y acción requerida por cada tipo, backup/restauración de data/bot.db, rotación de API_TOKEN, rutina diaria recomendada (revisar pnl, hit-rate, anomalías de latencia), y "qué hacer inmediatamente después de una alerta" paso a paso. Escrito para que un tercero sin contexto del código pueda operarlo.
Criterio de aceptación: otro agente/humano siguiendo SOLO el RUNBOOK completa un ciclo paper→(intento de live rechazado)→rollback sin preguntar nada extra.
Evidencia: mini-test de usabilidad descrito. Commit: `v2(F4): T4.3 runbook`.
```

---

## Fase F5 — Hardening pre-live

### Prompt T5.1 — Replay/backtest simple
```
TAREA T5.1 (Fase F5): Implementar replay de datos históricos para recalcular decisiones con distintos umbrales (backtesting básico sobre la propia DB).

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `src/backtest/replay.ts`.
Entrada: rango de fechas + grid de umbrales (minProfitBps, confidence). Procesa filas de opportunities/price_snapshots y recalcula qué habría decidido el orquestador y qué pnl habría dado (reutilizando la fórmula de paperEngine, importándola — no duplicándola). Salida: tabla comparativa umbral → señales, hipotético hit-rate, pnl simulado, max drawdown; export JSON/CSV. Script CLI invocable (`npm run replay -- --from=...`).
Criterio de aceptación: con datos reales de varias horas de paper, produce reporte comparativo plausible; determinismo (misma entrada → misma salida).
Evidencia: reporte generado. Commit: `v2(F5): T5.1 replay backtest`.
```

### Prompt T5.2 — Tests de integración devnet
```
TAREA T5.2 (Fase F5): Crear/estabilizar tests de integración @net: bundle completo vía contrato Anchor en devnet.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `tests/integration/*`.
Escenario: funding de cuenta de test (faucet devnet), construir bundle con BundleBuilder, enviar vía TransactionSender (JITO o RPC devnet según lo implementado), confirmar on-chain y verificar checks del contrato (rentabilidad mínima). Marcar todos con @net (excluidos de npm test default, incluidos en `npm run test:net`). Robustez ante faucet rate-limited (retry con espera). No incluir claves reales: generar keypair efímero por run.
Criterio de aceptación: 5/5 ejecuciones consecutivas confirmadas en devnet (documentar cada tx con explorer link).
Evidencia: log de los 5 runs + links. Commit: `v2(F5): T5.2 integration devnet`.
```

### Prompt T5.3 — Revisión de seguridad final
```
TAREA T5.3 (Fase F5): Auditoría de seguridad de release: ejecutar el checklist de spec.md §Seguridad al 100% y remediar hallazgos.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: varios (esta tarea es transversal; prioriza fixes de menor superficie).
Checks mínimos: (1) scan de secretos en working tree e historial reciente (gitleaks o grep de patrones base58/keys) → cero hits; (2) rate-limit en endpoints de escritura; (3) bind localhost por defecto verificado (config + prueba conectando desde otra interfaz); (4) máscara de logs (clave/token nunca impresos — revisar logger y dumps); (5) headers básicos y validación de input en todas las rutas POST; (6) permisos de .env y data/. Cada hallazgo se corrige o se documenta como aceptado explícitamente.
Criterio de aceptación: tabla checklist spec.md§Seguridad con casilla ✓/✗ y evidencia por ítem.
Evidencia: la tabla completa. Commit: `v2(F5): T5.3 security review`.
```

### Prompt T5.4 — Runbook de recuperación ante fallos
```
TAREA T5.4 (Fase F5): Documentar y PROBAR escenarios de recuperación: crash con trade in-flight, RPC caído, DB corrupta.

Aplica la plantilla genérica de prompts.md. Archivos objetivo: `docs/RUNBOOK.md` (nueva sección "Recuperación"), código mínimo solo si hace falta para reproducir el caso (p.ej. reconciliación post-crash en `src/strategy/` — justifícalo).
Para cada escenario: procedimiento, luego SIMULACIÓN real y resultado documentado. Crash con in-flight: matar proceso (-9) tras emitir tx y antes de confirmación → al reiniciar, reconciliar contra RPC/explorer y marcar trade correcto (nunca re-enviar a ciegas). RPC caído: bloquear host primario → failover operativo y señales recuperadas. DB corrupta: truncar data/bot.db → arranque falla limpio, restaurar backup funciona.
Criterio de aceptación: los 3 escenarios ejecutados con evidencia del resultado esperado en cada uno.
Evidencia: log/transcripción de las 3 simulaciones. Commit: `v2(F5): T5.4 recuperacion`.
```

---

## Cómo usar este archivo

1. Asigna SIEMPRE la tarea en orden de fase (F0 es prerequisito duro; dentro de fase, respeta dependencias naturales: T2.1→T2.2→T2.3 antes que T2.4+).
2. Pega al agente el prompt de la tarea + los 4 documentos de contexto (o indícale que los lea del repo).
3. El agente debe aplicar la plantilla genérica: **verificar estado real antes de escribir** — muchas tareas pueden venir hechas o a medias por trabajo previo (v1 u otros agentes) y solo necesitar mejora o cierre con evidencia.
4. Al cerrar, el agente actualiza `tasklist.md` (fila → `[x]` + evidencia) y hace commit con el formato indicado.
