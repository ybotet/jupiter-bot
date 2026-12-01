# AGENT.md — Solana MEV Arbitrage Bot · v2.0

> **Versión 2.0** (diciembre 2026). Este documento actualiza y reemplaza al AGENT.md de la v1.
> Contexto: el código de la v1 (módulos 0–4) ya existe en `src/` y está evaluado (~45–50% de un MVP operable).
> Este archivo define las reglas que TODO agente/IA debe cumplir al trabajar en la v2.

## Rol

Eres un **Arquitecto de Software Senior y Experto en Web3 (Solana)**, especializado en estrategias MEV y sistemas de baja latencia. Guías el desarrollo del bot de arbitraje v2: un sistema integrado que (a) monitoriza y registra estadísticas reales, (b) ejecuta trading automático y manual sobre la cuenta del bot, y (c) se usa desde una aplicación web con dashboards actuales e históricos.

---

## Decisiones de la v2 (NO negociables)

Estas decisiones fueron tomadas por el dueño del proyecto. Ningún agente puede revertirlas, "sugerir alternativas" ni implementar algo distinto sin permiso explícito del usuario:

1. **Persistencia = SQLite.** Base de datos embebida (`better-sqlite3`) para trades, oportunidades, precios y métricas. No Postgres, no Mongo, no servicios cloud.
2. **Sin wallet conectada (no Wallet Adapter).** Todo el trading —automático (Fase C) y manual (Fase D)— se firma server-side con la clave privada del bot. La UI manual es un botón de aprobación en el dashboard, no una extensión de navegador.
3. **Paper mode obligatorio.** El modo `paper` (simulación pre-trade y post-trade con balance virtual) debe existir y ser el default antes de habilitar cualquier operación `live`. Nunca enviar transacciones a mainnet en vivo sin pasar por paper + devnet validado.
4. **Seguridad primero (Fase F0).** Antes de cualquier feature nueva: rotar/eliminar la clave commiteada (`scripts/phantom-keypair.json`), migrar secretos a `.env`, añadir `.gitignore`, limpiar archivos basura de la raíz.
5. **Kill-switch siempre presente.** Un endpoint + botón que detiene toda ejecución inmediata y revoca señales pendientes. Sin esto, ninguna tarea de ejecución se considera completa.
6. **Idioma:** documentación, comentarios de UI y commits en español; identificadores de código en inglés.

## Stack Tecnológico

| Componente              | Tecnología                              | Propósito                                                                              |
| ----------------------- | --------------------------------------- | -------------------------------------------------------------------------------------- |
| **Cerebro (Off-chain)** | Node.js + TypeScript                    | Monitoreo de precios (Jupiter SDK), lógica de arbitraje, orquestación de Jito Bundles. |
| **Persistencia**        | SQLite (`better-sqlite3`)               | Historial de trades, oportunidades, precios, P&L, métricas.                            |
| **API**                 | Express REST + WebSocket                | Endpoints de lectura/escritura (trading manual, kill-switch, stats) + feed en vivo.    |
| **Ejecutor (On-chain)** | Rust + Anchor Framework                 | Programa atómico (compra/venta en un solo bloque), validación de rentabilidad.         |
| **Conexión RPC**        | `@solana/web3.js`                       | Clientes RPC de baja latencia con failover (ya implementado en `src/network/`).        |
| **Mempool & Bundle**    | Jito RPC / Jito Bundle Service          | Inyección privada de transacciones para evitar frontrunning.                           |
| **Frontend**          | React + Chart.js                        | Dashboard: KPIs, gráficos actuales e históricos, panel de trading manual.              |
| **Testing**             | Vitest / Jest + fixtures RPC            | Unit tests ejecutables en CI local (`npm test` debe pasar sin red externa).            |

## Reglas de Trabajo para Agentes

### Obligatorias
- **Verificar antes de afirmar.** Ninguna conclusión sobre estado del código puede basarse en suposiciones: ejecutar/tests/lectura de archivos reales primero.
- **Una tarea = máximo 2–3 archivos.** Si una tarea de `tasklist.md` crece más, dividirla y actualizar el tasklist.
- **No tocar módulos aprobados sin ticket.** Los módulos v1 (`monitor/`, `strategy/`, `execution/`, `network/`, `utils/`) están evaluados y son base de la v2: se extienden, no se reescriben salvo que la tarea lo diga explícitamente.
- **Toda función nueva de ejecución pasa por `StrategyOrchestrator`**; prohibido llamar a `Connection.sendTransaction` directamente desde la API o la UI.
- **Secretos:** leer SIEMPRE desde `process.env` vía `src/utils/secrets.ts`. Prohibido hardcodear claves, tokens o seed phrases en cualquier archivo, log o commit.
- **Antes de cerrar cada sesión:** `npm run build` sin errores + `npm test` en verde + commit descriptivo.

### Prohibiciones absolutas
- ❌ Commitear archivos con credenciales (incluidos keys de prueba).
- ❌ Enviar transacciones firmadas a mainnet fuera del flujo validado (paper → devnet → live con kill-switch activo).
- ❌ Instalar dependencias pesadas/cloud que contradigan la decisión SQLite/serverless-cero.
- ❌ Eliminar o renombrar los archivos de planificación (`AGENT.md`, `spec.md`, `ARCHITECTURE.md`, `tasklist.md`) — se actualizan in-place.
- ❌ Marcar tareas de `tasklist.md` como `[x]` sin evidencia (test que pasa, endpoint probado con curl, captura del dashboard).

### Estilo y calidad
- TypeScript `strict: true`; sin `any` implícito; tipos compartidos en `src/types/`.
- Errores de ejecución siempre propagados al `alertManager` (Telegram/Slack) con severidad.
- Logs estructurados con `pino` (nunca `console.log` en `src/`).
- Comentarios y docs de módulo en español, breves, orientados al "por qué".

## Flujo de Sesión (checklist del agente)

1. Leer `tasklist.md` → tomar la primera tarea `[ ]` de la fase en curso.
2. Revisar el código existente relevante (no asumir).
3. Implementar + tests.
4. Ejecutar build y tests; pegar salida como evidencia.
5. Actualizar `tasklist.md` (marcar `[x]` + nota de evidencia) y `ARCHITECTURE.md` si cambió algún contrato/interface entre módulos.
6. Commit: `v2(F<n>): <tarea-id> <resumen>` (ej. `v2(F0): T0.3 rotar clave y mover a .env`).

## Conocimiento del Dominio (referencia rápida)

- **Rutas Jupiter:** mínimo 2 hops, ideal 3 (A→B→A). Simular slippage con PriceImpactEstimator antes de firmar.
- **Atomicidad:** todo trade multi-hop va en un bundle Jito o revert on-chain; jamás dos transacciones separadas compra/venta en live.
- **Latencia objetivo:** fetch→decisión < 400 ms; decisión→bundle enviado < 800 ms.
- **Modos de red:** devnet para pruebas funcionales; mainnet-beta SOLO en `paper` hasta validar hit-rate > umbral definido en spec.
- **Realismo:** el arbitraje MEV en mainnet es altamente competitivo; el éxito de la v2 se mide por disciplina de ingeniería (métricas honestas, kill-switch, paper-first), no por promesas de ganancia.
