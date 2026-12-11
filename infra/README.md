# Operación Windows MasVital

Estos scripts mantienen el ETL, la publicación de datos y el checkout del repo en el PC del negocio. El setup inicial y las tareas programadas están documentados en [`../INICIAR_DEV_W.md`](../INICIAR_DEV_W.md).

## Scripts

| Archivo | Qué hace | Uso |
|---|---|---|
| `load_env.ps1` | Carga las variables de `.env` en la sesión de PowerShell. | Helper de otros scripts. |
| `refresh.ps1` | Corre el ETL, registra run/pasos, publica artefactos a R2 y solicita refresh de caché si hay credenciales de plataforma. Acepta `-DryRun`. | Task Scheduler o ejecución manual. |
| `start_pipeline.ps1` | Ejecuta solo el ETL, sin publicar a R2. | Diagnóstico o ejecución manual. |
| `setup_scheduled_tasks.ps1` | Crea/actualiza las tareas de refresh y auto-pull de Windows. | Ejecutar durante setup/reinstalación con permisos adecuados. |
| `auto_pull_and_apply.ps1` | Hace fetch/pull de cambios de `masvitalData/main`. | Task Scheduler, cada 5 min según setup. |
| `backup_mysql.ps1` | Hace copia de seguridad del MySQL local. | Tarea diaria configurada en Windows. |
| `run_refresh.vbs`, `run_auto_pull.vbs` | Lanzadores de tareas programadas sin ventana visible. | Invocados por Task Scheduler. |

## Ciclo de datos

```mermaid
flowchart TD
    S["Task Scheduler"] --> REF["refresh.ps1"]
    S --> PULL["auto_pull_and_apply.ps1"]
    S --> BACKUP["backup_mysql.ps1"]
    REF --> ETL["python -m pipeline.run_all"]
    MYSQL[("MySQL local")] -->|"SELECT-only"| ETL
    ETL --> GOLD["out/masvital_gold.duckdb"]
    REF --> UPLOAD["scripts/upload_duckdb_to_r2.py"]
    UPLOAD --> R2[("Cloudflare R2<br/>gold · metrics · pipeline runs")]
    REF -. "si hay credenciales de plataforma" .-> API["API compartida<br/>refresh de caché"]
    PULL --> CHECKOUT["Actualiza checkout local"]
    MYSQL --> BACKUP --> BACKUPFILE["Copia diaria"]
```

Las tareas instaladas y su configuración se consultan con `Get-ScheduledTask` en el PC. La lista de tareas y la ventana de ejecución puede variar respecto a comentarios históricos del script; `setup_scheduled_tasks.ps1` es la fuente de configuración para la instalación actual.
