# Scripts Python de soporte

Scripts invocados por `infra/refresh.ps1` o manualmente desde la raíz del repo.

| Archivo | Función | Entrada / salida |
|---|---|---|
| `upload_duckdb_to_r2.py` | Publica el gold, crea/publica el artefacto compacto de métricas y publica el registro de ejecuciones. | Usa `TENANT`, `R2_*`, `LOCAL_DB_PATH`, `METRICS_DB_PATH`; sube `{tenant}_gold.duckdb`, `{tenant}_metrics.duckdb`, `{tenant}_pipeline_runs.duckdb`. |
| `build_metrics_duckdb.py` | Copia desde el gold solo las tablas del manifiesto y recorta el inventario a 7 días. | `gold.duckdb` → `metrics.duckdb`. |
| `pipeline_runs_db.py` | Inicializa y actualiza el DuckDB local de ejecuciones y pasos del ETL. | Comandos `start-run`, `start-step`, `complete-step`, `complete-run`. |
| `diagnose_mysql_import.py` | Ayuda a diagnosticar conexión/importación del driver MySQL en Windows. | Ejecución manual durante diagnóstico. |

El `metrics.duckdb` es una copia derivada del gold, no sustituye al gold completo. La API de Render puede leerlo para reducir la descarga; la observabilidad del pipeline obtiene su archivo de ejecuciones por separado.
