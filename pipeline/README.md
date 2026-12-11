# Pipeline ETL MasVital

Este repo contiene el ETL del tenant MasVital. Lee `sgHermes` con `api_read` (SELECT-only), construye el DuckDB local y deja que `infra/refresh.ps1` publique los artefactos.

## Flujo

```mermaid
flowchart LR
    MYSQL[("MySQL sgHermes<br/>api_read")]
    BRONZE["Bronze<br/>réplica de tablas POS"]
    SILVER["Silver<br/>limpieza y claves de negocio"]
    GOLD["Gold<br/>marts analíticos"]
    EMB["Embeddings de producto<br/>HuggingFace, si aplica"]
    MYSQL --> BRONZE --> SILVER --> GOLD
    SILVER --> EMB
    EMB --> GOLD
```

## Módulos

| Archivo | Responsabilidad |
|---|---|
| `run_all.py` | Orquesta la lectura del MySQL, bronze, silver, embeddings y marts gold. |
| `mysql_source.py` | Lee tablas de `sgHermes` desde variables `MYSQL_*`. |
| `silver.py` | Normaliza y deduplica ventas, compras, inventario y dimensiones. |
| `gold.py` | Construye marts de ventas, inventario, ABC, productos dormidos, cohortes, alertas y forecast. |
| `embeddings_skus.py` | Calcula embeddings para productos nuevos cuando están configuradas las credenciales. |
| `artefacto.py` | Define las tablas que el uploader copia a `*_metrics.duckdb` y la ventana de inventario. |
| `explore_mysql_schema.py` | Genera el snapshot de esquema para documentar las tablas del POS. |

## Salidas y operación

- Gold completo: `out/{TENANT}_gold.duckdb` (MasVital usa `TENANT=masvital`).
- El uploader genera el artefacto compacto `out/{TENANT}_metrics.duckdb`.
- `pipeline_runs.duckdb` registra ejecuciones y pasos; el publicador usa la clave `{TENANT}_pipeline_runs.duckdb` en R2.
- Para programar el ciclo completo, usa `infra/refresh.ps1`. Para ejecutar solo el ETL manualmente: `python -m pipeline.run_all` desde la raíz del repo.
- El ETL nunca escribe en MySQL; las transacciones del POS pasan por la API ERP local compartida, que está en `motoshopData`.

El histórico limitado puede dejar algunos marts con pocos datos o sin resultados útiles. La disponibilidad en la PWA se controla por tenant desde `tenants.yaml` en `motoshopData/motoshop-app/api/`.
