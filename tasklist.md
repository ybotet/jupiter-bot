# tasklist.md — Plan de Implementación v2.0

> **Versión 2.0** (diciembre 2026). Sustituye el plan de módulos de la v1 (Módulos 0–4 completados; su evidencia queda en el historial git y en `memory.md`). Reglas de ejecución: `AGENT.md`. Requisitos: `spec.md`. Diseño: `ARCHITECTURE.md`.
> Formato: `[ ]` pendiente · `[~]` en curso · `[x]` hecha (con evidencia obligatoria). Una tarea = máximo 2–3 archivos. Commits: `v2(F<n>): <id> <resumen>`.

## Estado de partida (herencia v1)

| Módulo v1 | Estado | Acción v2 |
| --- | --- | --- |
| 0 Entorno, 1 Monitor, 2 Estrategia, 3 Anchor, 4 Ejecución | ✅ implementado | Integrar/corregir (no reescribir) |
| index.ts (main) | ❌ stub | F1 |
| Persistencia | ❌ inexistente | F2 |
| API escritura + auth | ❌ inexistente | F2/F3 |
| Dashboard histórico | ⚠️ memoria volátil | F2 |
| Trading manual | ❌ inexistente | F3 |
| Seguridad (clave commiteada) | 🔴 crítica | **F0 bloqueante** |

---

## Fase F0 — Seguridad y limpieza (bloqueante, ~1 día)

| ID | Tarea | Archivos | Criterio de aceptación |
| --- | --- | --- | --- |
| T0.1 | Crear `.gitignore` (node_modules, dist, .env, data/, logs, *.keypair.json) y quitar del índice los archivos ya versionados que ignore | `.gitignore` | `git status` limpio con node_modules/.env presentes |
| T0.2 | Eliminar `scripts/phantom-keypair.json` del árbol y documentar rotación (los fondos de esa clave se consideran perdidos) | `scripts/`, `docs/SECURITY.md` | Archivo fuera del working tree; nota de rotación escrita |
| T0.3 | `secrets.ts`: cargar clave SOLO desde env (`BOT_PRIVATE_KEY` base58); error claro si falta (sin fallback a archivo) | `src/utils/secrets.ts` | Test: sin env → throw con mensaje útil; con env → keypair válido |
| T0.4 | `.env.example` completo (BOT_PRIVATE_KEY, API_TOKEN, RPC_*, JITO_*, TELEGRAM_*) y validar carga al boot | `.env.example`, `src/config.ts` | Boot sin .env falla rápido con lista de vars faltantes |
| T0.5 | Instalar dependencias y dejar `npm run build && npm test` ejecutables; tests v1 que fallen se corrigen o marcan `@net` | `package.json`, `tests/` | Suite verde offline |
| T0.6 | Limpiar raíz (archivos basura/duplicados) y poblar README mínimo (qué es, cómo arrancar, punteros a docs) | `README.md` | README ≥ 40 líneas verídico; raíz ordenada |

## Fase F1 — Motor integrado end-to-end (~2 días)

| ID | Tarea | Archivos | Criterio de aceptación |
| --- | --- | --- | --- |
| T1.1 | Bootstrap real: config→red→monitor→orquestador→API; graceful shutdown (SIGINT) | `src/index.ts` | `npm start` sube todo; 1 h en devnet sin caídas del loop |
| T1.2 | Conectar PriceFetcher→ArbitrageCalculator→StrategyOrchestrator (ciclo completo con log por etapa) | `src/index.ts`, `src/strategy/strategyOrchestrator.ts` | Señales detectadas visibles en log con latencias |
| T1.3 | Kill-switch: estado compartido + `POST /api/kill` (auth) + aborta reintentos de RetryHandler | `src/execution/retryHandler.ts`, `src/api/*` | Prueba curl: kill durante reintentos detiene en <2 s |
| T1.4 | Resolver TODO mempoolWatcher (filtro programas DEX Raydium/Orca/Meteora) o flag `MEMPOOL_ENABLED=false` por defecto | `src/monitor/mempoolWatcher.ts` | Filtrado probado con fixtures o watcher desactivado explícitamente |
| T1.5 | WS feed básico: señales y resultados de ejecución al dashboard | `src/api/ws.ts` | Cliente de prueba recibe eventos en vivo |

## Fase F2 — Persistencia, métricas y paper (~3 días)

| ID | Tarea | Archivos | Criterio de aceptación |
| --- | --- | --- | --- |
| T2.1 | Esqueleto db/: better-sqlite3 + runner de migraciones (`PRAGMA user_version`) | `src/db/index.ts`, `src/db/migrate.ts` | Migraciones idempotentes sobre DB nueva y existente |
| T2.2 | Tablas trades/opportunities/settings/signals/price_snapshots según ARCHITECTURE.md | `src/db/migrations/001_init.sql` | Schema coincide con doc; índices creados |
| T2.3 | Repositorios tipados (TradeRepo, OpportunityRepo, SettingsRepo) + tests sobre `:memory:` | `src/db/repos/*.ts`, `tests/db.test.ts` | Cobertura >80% del módulo db |
| T2.4 | Cablear orquestador→repos: toda señal y decisión (incluso no-ejecutar) persiste | `src/strategy/strategyOrchestrator.ts` | Tras 10 min devnet: filas en opportunities coherentes con log |
| T2.5 | Paper mode: balance virtual en settings, fills simulados con slippage conservador, registro `status=simulated`; default del sistema | `src/strategy/paperEngine.ts` | Reinicio conserva balance/historial; imposible enviar a relay en paper |
| T2.6 | Endpoints de lectura: `/api/trades`, `/api/stats/daily`, `/api/stats/winrate`, `/api/pnl`, `/api/health` | `src/api/stats.ts` | Respuestas <100 ms con datos reales de SQLite |
| T2.7 | Dashboard consume API persistente: P&L acumulado, win-rate, tabla de trades filtrable (elimina estado en memoria del navegador como fuente de verdad) | `dashboard/src/*` | Refrescar F5 no pierde historial; números coinciden con `sqlite3 data/bot.db` |

## Fase F3 — Trading manual y gating a live (~3 días)

| ID | Tarea | Archivos | Criterio de aceptación |
| --- | --- | --- | --- |
| T3.1 | Cola de señales: estados pending/approved/rejected/expired + expiración 15 s + WS | `src/strategy/signalQueue.ts` | Señal no aprobada expira y queda registrada |
| T3.2 | Panel "Señales" en dashboard: preview (precio impactado, fees, pnl est.) + botones aprobar/rechazar con token | `dashboard/src/SignalsPanel.tsx` | Aprobación end-to-end en devnet visible en tabla trades |
| T3.3 | `POST /api/trade/manual`: quote Jupiter → preview obligatorio → segundo paso confirma → ejecución vía orquestador | `src/api/trade.ts` | Flujo 2-pasos probado; sin confirmación no hay firma |
| T3.4 | Guardrails: pérdida diaria máx, tamaño máx/trade, tip máx; auto-stop a paper + alerta | `src/strategy/guardrails.ts` | Test: pnl diario < límite ⇒ modo cambia solo |
| T3.5 | Gating live: `PUT /api/mode` rechaza 'live' si paper_trades<N o kill armado; registra y alerta cambio | `src/api/mode.ts` | Intento prematuro devuelve 409 con motivo |
| T3.6 | Órdenes límite simples + alertas de precio objetivo (evaluadas por monitor, ejecutan con slippage máx) | `src/strategy/limitOrders.ts` | Orden límite toca precio en devnet → trade registrado `manual=1` |

## Fase F4 — Documentación y educación (~1 día)

| ID | Tarea | Archivos | Criterio de aceptación |
| --- | --- | --- | --- |
| T4.1 | `docs/API.md`: todos los endpoints con curl de ejemplo y auth | `docs/API.md` | Copiar/pegar funciona contra bot local |
| T4.2 | Ampliar glosario/dashboard: hit-rate, p95, fill simulado, cómo leer P&L, cuándo NO pasar a live | `MANUAL_EXPLOTACION.md`, sección glosario | Cada métrica nueva tiene definición + ejemplo numérico |
| T4.3 | Guía de operación segura: checklist paper→devnet→live, manejo de kill-switch, qué hacer tras alerta | `docs/RUNBOOK.md` | Un tercero podría operar el bot siguiéndola |

## Fase F5 — Hardening pre-live (~2 días)

| ID | Tarea | Archivos | Criterio de aceptación |
| --- | --- | --- | --- |
| T5.1 | Replay de paper: recalcular decisiones históricas ante distintos umbrales (backtesting simple) | `src/backtest/replay.ts` | Reporte comparativo de umbral vs hit-rate |
| T5.2 | Tests de integración devnet (`@net`): bundle completo vía contrato Anchor | `tests/integration/*` | Bundle confirmado en devnet al menos 5/5 |
| T5.3 | Revisión de seguridad final: scan de secretos, rate-limit, bind localhost, máscara de logs | varios | Checklist de spec.md §Seguridad 100% |
| T5.4 | Runbook de recuperación: crash con trade in-flight, RPC caído, DB corrupta (backup `data/bot.db`) | `docs/RUNBOOK.md` | Simulación de cada escenario documentada con resultado |

---

## Criterios globles de salida de la v2

1. Los 7 criterios de aceptación de `spec.md` cumplidos con evidencia enlazada a cada tarea.
2. 24 h de paper en mainnet-beta sin intervenciones, con reporte automático de métricas.
3. Decisión informada usuario→live documentada (nunca automática).

> **Nota para agentes:** no marcar `[x]` sin pegar la evidencia (salida de test, curl, captura). No saltarse fases: F0 es prerequisito duro de todo lo demás.
