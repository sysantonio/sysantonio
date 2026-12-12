# Antonio Diánez Fernández

**Desarrollador backend sénior** · España · Remoto

Trabajo con empresas y agencias que necesitan ampliar una aplicación Laravel, integrar pagos o procesar grandes volúmenes de eventos. Mi trabajo diario incluye PHP, MySQL, PostgreSQL, Kafka y ClickHouse.

[Contactar en Malt](https://www.malt.com/es-es/profile/antoniodianezfernandez) · [Abrir LateFrame en el navegador](https://sysantonio.github.io/lateframe/)

## Antes de desplegar un cambio\n\n**[Prueba SQL Change Review en tu navegador](https://sysantonio.github.io/migration-guard/)** · Analiza una migración y compara planes de PostgreSQL sin subir tus archivos. Elige «Sin índice» para ver qué consulta pierde rendimiento o [repite el ensayo con 100.000 filas y tres consultas](https://github.com/sysantonio/migration-guard/blob/v0.2.0/docs/combined.md#measure-an-isolated-database-change).

| Herramienta | Qué puedes comprobar | Tecnología |
| --- | --- | --- |
| [Migration Guard](https://github.com/sysantonio/migration-guard) | ¿Una migración de PostgreSQL o MySQL elimina datos o puede bloquear escrituras? | JavaScript · GitHub Actions |
| [SQL Time Machine](https://github.com/sysantonio/sql-time-machine) | ¿La misma consulta tarda más o ha dejado de usar un índice? Compara planes de PostgreSQL. | Rust · WebAssembly |
| [API Flight Recorder](https://github.com/sysantonio/api-flight-recorder) | ¿Una refactorización ha cambiado el resultado de una petición aunque siga devolviendo HTTP 200? | Go |
| [AI Code Auditor](https://github.com/sysantonio/ai-code-auditor) | ¿Qué problemas nuevos introduce un cambio en Python? Genera una revisión para tu asistente y valida su respuesta. | Python · AST |

## Reservas, eventos y pagos

- **[SlotProof](https://github.com/sysantonio/slotproof)** busca huecos libres y evita dobles reservas incluso cuando varios clientes eligen el mismo horario. [Integración con PHP y Laravel](https://github.com/sysantonio/slotproof/blob/main/docs/integration.md).
- **[LateFrame](https://github.com/sysantonio/lateframe)** analiza eventos desordenados de un archivo NDJSON para medir cuántos se perderían al cerrar antes cada intervalo.
- **[Webhook Ledger](https://github.com/sysantonio/webhook-ledger)** detecta diferencias entre dos exportaciones de pagos y devoluciones. [Guía para conciliar CSV](https://github.com/sysantonio/webhook-ledger/blob/main/docs/reconcile.md).

**In English** · I'm a senior backend developer based in Spain. I work remotely on Laravel applications, payment integrations and event processing. [Try SQL Change Review in your browser](https://sysantonio.github.io/migration-guard/) and select EN to review a migration with its query plans. All seven projects include English documentation, runnable examples and automated tests.
