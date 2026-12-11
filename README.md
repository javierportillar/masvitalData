# MasVital · Plataforma de transformación digital (tenant)

> **Tenant MasVital · Cali, Colombia.** MasVital comparte el backend FastAPI, el frontend multi-tenant `frontfambus` y la infraestructura con MotoShop. Su operación de datos vive en este repo; la API transaccional y la analítica común viven en `motoshopData`.

> **Documentos vivos del proyecto.** Estado al día: [`SEGUIMIENTO.md`](SEGUIMIENTO.md) · Backlog del PO: [`PENDIENTES.md`](PENDIENTES.md) · Sprint M3 (este repo): [`docs/sprint-m3-onboarding.md`](docs/sprint-m3-onboarding.md) · Plan canónico multi-tenant: [`motoshopData/docs/plan-multi-tenant.md`](https://github.com/javierportillar/motoshopData/blob/main/docs/plan-multi-tenant.md).

```mermaid
flowchart LR
    USER["Personal y gerente"] --> WEB["frontfambus<br/>PWA en Vercel"]
    WEB -->|"X-Tenant: masvital · BI"| CLOUD["FastAPI compartido<br/>Render"]
    WEB -->|"POS · nodo del tenant"| TUNNEL["Cloudflare Tunnel<br/>masvital-local"]
    TUNNEL --> API["FastAPI local<br/>código en motoshopData"]
    API <--> MYSQL[("sgHermes MySQL<br/>MasVital")]
    API --> BANK["Worker Bancolombia<br/>en el nodo local"]
    MYSQL -->|"SELECT-only · cada 30 min"| ETL["Pipeline<br/>masvitalData"]
    ETL --> GOLD[("masvital_gold.duckdb")]
    GOLD -->|"gold + metrics + runs"| R2[("Cloudflare R2")]
    R2 --> CLOUD
    WEB -->|"foto opcional"| STORAGE[("Supabase Storage<br/>privado")]
```

---

## 1 · Índice

1. [Visión](#2--visión)
2. [Por qué este repo existe separado](#3--por-qué-este-repo-existe-separado)
3. [Arquitectura — conexión de los tres repositorios](#4--arquitectura--conexión-de-los-tres-repositorios)
4. [Stack tecnológico](#5--stack-tecnológico)
5. [Componentes](#6--componentes)
   - [PC Windows MasVital · origen del dato](#61--pc-windows-masvital--origen-del-dato)
   - [Pipeline ETL · Bronze → Silver → Gold](#62--pipeline-etl--bronze--silver--gold)
   - [Cloudflare R2 · transporte compartido](#63--cloudflare-r2--transporte-compartido)
   - [Backend · FastAPI multi-tenant](#64--backend--fastapi-multi-tenant)
   - [Frontend · Next.js 14 PWA con tenant picker](#65--frontend--nextjs-14-pwa-con-tenant-picker)
   - [Capa IA · degradación elegante con poco histórico](#66--capa-ia--degradación-elegante-con-poco-histórico)
   - [Telegram bot · configuración actual](#67--telegram-bot--configuración-actual)
   - [Auto-deploy · GitHub Actions](#68--auto-deploy--github-actions)
6. [Features habilitadas vs diferidas](#7--features-habilitadas-vs-diferidas)
7. [Modelo de datos](#8--modelo-de-datos)
8. [Catálogo de endpoints API](#9--catálogo-de-endpoints-api)
9. [Catálogo de rutas frontend (vista MasVital)](#10--catálogo-de-rutas-frontend-vista-masvital)
10. [Flujos críticos · diagramas de secuencia](#11--flujos-críticos--diagramas-de-secuencia)
11. [Deploy y operación](#12--deploy-y-operación)
12. [Cómo el costo sigue siendo $0/mes](#13--cómo-el-costo-sigue-siendo-0mes)
13. [Variables de entorno (PC MasVital)](#14--variables-de-entorno-pc-masvital)
14. [Quickstart Dev W](#15--quickstart-dev-w)
15. [Estructura de este repo](#16--estructura-de-este-repo)
16. [Roles operativos](#17--roles-operativos)
17. [Roadmap MasVital](#18--roadmap-masvital)

---

## 2 · Visión

| Antes (negocio sin sistema) | Después (con la plataforma) |
|---|---|
| Las ventas del día solo las ve el dueño desde el PC físico. | El gerente ve KPIs del día desde el celular en cualquier lugar. |
| Para saber qué hay en inventario hay que mirar bodega física o reportes manuales. | Dashboard de inventario por bodega + búsqueda híbrida (sinónimos + embeddings) del catálogo. |
| Buscar un producto requiere saber el nombre exacto. | Búsqueda inteligente: "amortiguador" encuentra "AMORTIG TRAS" aunque el nombre sea distinto. |
| No hay forma de hacer preguntas sobre el negocio sin saber SQL. | Chat con IA: las herramientas consultan datos del tenant y avisan cuando falta histórico. |
| El briefing puede quedar sin entregar si faltan las variables de Telegram. | El job diario está habilitado en la configuración del tenant; la entrega requiere `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID_MASVITAL` en Render. |

**Estado de features en `tenants.yaml`:**

| Estado en `tenants.yaml` | Features de MasVital |
|---|---|
| Habilitadas | `products`, `stock`, `sales`, `ventas-summary`, `ventas-daily`, `inventario`, `decisiones`, `analisis`, `chat-ia`, `briefing-diario`, `pipeline-observability`, `expiry-lots`, `bank-reconciliation`; también `erp.enabled: true`. |
| Deshabilitadas para MasVital | `abc`, `dormidos`, `cohortes`, `drift`, `forecast`, `plan-compras`, `vendedores`. Su activación depende de los datos y de la decisión operativa del tenant. |

`briefing.activo` está en `true` en `tenants.yaml`. La configuración tiene `telegram_chat_id_gerente: null`; la API usa las variables `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID_MASVITAL` en Render. No se da por confirmada la entrega hasta validar esas variables y una ejecución real.

**Las dos rutas de MySQL tienen permisos distintos:** el pipeline de `masvitalData` solo lee con `api_read` (SELECT-only); el POS web usa la API local del ERP para registrar ventas, caja y anulaciones en la misma base de `sgHermes`. El pipeline no escribe en MySQL.

---

## 3 · Por qué este repo existe separado

`masvitalData/` es el **checkout operativo del PC Windows de MasVital**, NO un fork de la plataforma. La plataforma se divide en tres repos:

- [`motoshopData`](https://github.com/javierportillar/motoshopData) — backend FastAPI, pipeline ETL MotoShop, infra Windows MotoShop
- [`frontfambus`](https://github.com/javierportillar/frontfambus) — frontend único multi-tenant (Next.js, Vercel)
- `masvitalData` (este repo) — pipeline ETL MasVital + infra Windows MasVital

Este repo solo tiene lo que el PC Windows MasVital necesita.

| Razón | Detalle |
|---|---|
| Aislamiento operativo | El PC de MasVital es independiente del PC de MotoShop. Cada uno tiene su `.env`, su Task Scheduler, su Auto-Pull. |
| Separación por tenant | El ETL y los secretos del PC se configuran para `masvital`; la API compartida valida `X-Tenant` y el acceso del JWT. |
| Independencia de despliegue | Bug en pipeline MasVital no bloquea deploys de MotoShop. |
| Audit trail | Cada commit acá es operación de MasVital. Mezclar repos diluye trazabilidad. |

---

## 4 · Arquitectura — conexión de los tres repositorios

```mermaid
flowchart LR
    subgraph REPOS["Código: tres repositorios"]
        FRONT["frontfambus<br/>PWA Next.js"]
        BACK["motoshopData<br/>FastAPI compartida + ERP local"]
        DATA["masvitalData<br/>ETL + operación Windows MasVital"]
    end

    USER["Usuario"] --> FRONT
    FRONT -->|"dashboards · JWT + X-Tenant"| CLOUD["FastAPI analítica<br/>Render"]
    CLOUD -->|"lee artefactos del tenant"| R2[("Cloudflare R2<br/>gold · metrics · pipeline runs")]

    FRONT -->|"POS · vía proxy y túnel del tenant"| ERP["FastAPI ERP local<br/>en nodo MasVital"]
    ERP -->|"ventas · caja · anulaciones"| MYSQL[("sgHermes MySQL<br/>MasVital")]
    FRONT -->|"foto opcional"| STORAGE[("Supabase Storage<br/>privado")]

    MYSQL -->|"SELECT-only · cada 30 min"| ETL["Pipeline en masvitalData"]
    ETL -->|"construye gold, metrics y runs"| LOCAL["DuckDB local"]
    LOCAL -->|"sube artefactos"| R2

    FRONT -. "deploy nativo desde main" .-> VERCEL["Vercel"]
    BACK -. "backend compartido" .-> CLOUD
    BACK -. "código ERP" .-> ERP
    DATA -. "auto-pull del nodo" .-> ETL
```

---

## 5 · Stack tecnológico

MasVital usa **el mismo stack que MotoShop**. No hay duplicación. Detalle completo del stack en [`motoshopData/README.md`](https://github.com/javierportillar/motoshopData/blob/main/README.md#4--stack-tecnológico).

Lo único específico de MasVital es:

| Pieza | Específico de MasVital |
|---|---|
| Origen del dato | POS local del PC Windows MasVital (MySQL) |
| Artefactos R2 | `masvital_gold.duckdb`, `masvital_metrics.duckdb`, `masvital_pipeline_runs.duckdb` |
| Path local DuckDB | `LOCAL_DB_PATH` en el PC y `/tmp/masvital_gold.duckdb` en Render |
| Header de requests | `X-Tenant: masvital` |
| Telegram | `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID_MASVITAL` en Render; falta validar una entrega real |
| ERP local | `erp.enabled: true` en `tenants.yaml`; comparte el código FastAPI de `motoshopData` |
| Features habilitadas | Lista del tenant en `motoshopData/motoshop-app/api/tenants.yaml` (ver §7) |

---

## 6 · Componentes

### 6.1 · PC Windows MasVital · origen del dato

> **Política operativa.** Todo lo del PC Windows lo opera el rol **Dev W**. El PO NO toca el PC. Dev Back tampoco — solo deja código en este repo para que Dev W lo despliegue.

**Hardware.** PC Windows 10/11 con el POS de MasVital y su MySQL local. El pipeline y las tareas programadas ya están instalados; ver el estado operativo en [`PENDIENTES.md`](PENDIENTES.md).

**Lo que vive en el PC (todo bajo la ruta acordada, ej. `C:\Users\MasVital\Documents\masvitalData`):**

| Componente | Archivo / Servicio | Función |
|---|---|---|
| Pipeline ETL | `pipeline/run_all.py` | Lee MySQL local → genera DuckDB con bronze/silver/gold. Parametrizado por `TENANT=masvital`. |
| Refresh script | `infra/refresh.ps1` | Wrapper PowerShell: corre pipeline + sube a R2. |
| Auto-pull | `infra/auto_pull_and_apply.ps1` | Cada 5 min, `git fetch + pull` si hay commits nuevos. |
| Task Scheduler | (Windows nativo) | Dispara `refresh.ps1`; ventana y frecuencias están en `infra/setup_scheduled_tasks.ps1`. |
| Backup MySQL | `infra/backup_mysql.ps1` | Snapshot diario del MySQL — protección operativa. |
| DuckDB de métricas | `scripts/build_metrics_duckdb.py` | Construye el artefacto compacto a partir del gold. |
| Publicador R2 | `scripts/upload_duckdb_to_r2.py` | Publica gold, metrics y pipeline runs con las claves del tenant. |
| Logs | `infra/logs/refresh_*.log` | Bitácora del pipeline. |

**Usuario MySQL de lectura.** Mismo patrón que MotoShop:

```sql
CREATE USER 'api_read'@'localhost' IDENTIFIED BY '...';
GRANT SELECT ON <basededatos_masvital>.* TO 'api_read'@'localhost';
```

El pipeline se conecta con `api_read`, usuario MySQL de solo lectura. El ERP web usa una ruta separada con el usuario de escritura de la aplicación para registrar ventas, caja y anulaciones. El pipeline nunca modifica MySQL.

**Flujo de actualización programada:**

```
Ventana programada por Task Scheduler
           ├─ refresh.ps1 ejecuta pipeline/run_all.py
           │  ├─ MySQL → bronze (DuckDB)
           │  ├─ bronze → silver (limpieza, business_date, dedup)
           │  └─ silver → gold (marts habilitados para MasVital)
           ├─ scripts/upload_duckdb_to_r2.py
           │  ├─ publica masvital_gold.duckdb
           │  ├─ construye y publica masvital_metrics.duckdb
           │  └─ publica masvital_pipeline_runs.duckdb
           ├─ solicita refresh de caché a la API compartida
           └─ Log resultado en infra/logs/
```

### 6.2 · Pipeline ETL · Bronze → Silver → Gold

Pipeline parametrizado por `TENANT=masvital` y variables de entorno. Vive y se opera en `pipeline/` de este repo; M3.3 y la puesta en marcha del PC están cerrados según [`PENDIENTES.md`](PENDIENTES.md).

**Etapas:**

1. **bronze** — lee MySQL local de MasVital, crea tablas `bronze_*` en DuckDB. Las tablas NO llevan prefijo `masvital_` — el tenancy lo da el archivo (`masvital_gold.duckdb`).
2. **silver** — limpia, deduplica, deriva `business_date`. Calcula embeddings de productos nuevos vía HuggingFace.
3. **gold** — construye los marts del pipeline. La PWA controla su visibilidad con `enabled_features`; un mart puede tener poca información si falta histórico.

**Salida del run:** gold completo, artefacto reducido para endpoints de métricas y registro de ejecución. El uploader actualiza R2 y `refresh.ps1` solicita la recarga de caché de la API compartida cuando están configuradas las credenciales de plataforma.

### 6.3 · Cloudflare R2 · transporte compartido

R2 hace el papel que en otros stacks haría S3 — pero a $0 hasta 10 GB. MotoShop + MasVital juntos usan <100 MB.

**Configuración compartida:**
- Bucket: `motoshop-gold` (el nombre quedó del primer tenant, no lo cambiamos)
- Endpoint: `https://4bd1502b7fa3f33d1d3c45ae2d252cfd.r2.cloudflarestorage.com`
- Artefactos por tenant: `{tenant}_gold.duckdb`, `{tenant}_metrics.duckdb` y `{tenant}_pipeline_runs.duckdb`.

Los PCs comparten el bucket y las credenciales. `R2_OBJECT_KEY` identifica el gold; el uploader genera las claves `_metrics` y `_pipeline_runs` automáticamente.

En Render, `R2_METRICS_ARTIFACT=1` permite servir primero el DuckDB reducido. La API comprueba la fecha del gold y vuelve a descargar el gold cuando sea más nuevo; si no existe el artefacto reducido, usa el gold como respaldo. La ruta de observabilidad carga el DuckDB de ejecuciones por separado.

### 6.4 · Backend · FastAPI multi-tenant

Vive en `motoshopData/motoshop-app/api/`. **No hay backend separado para MasVital.**

El backend lee `X-Tenant` en cada request, valida contra `tenants_allowed` del JWT y carga los artefactos R2 del tenant. Con `R2_METRICS_ARTIFACT=1`, las consultas de métricas prefieren `masvital_metrics.duckdb`; el gold completo se usa como fallback o cuando es más reciente. La caché de consultas incluye el tenant para mantener separados los datos.

**Endpoints relevantes:**

- `POST /api/auth/login` — credenciales válidas devuelven un `TokenPair` (`access_token`, `refresh_token`, `token_type`, `expires_in`). El JWT incluye el claim `tenants_allowed: [motoshop, masvital]`.
- `GET /api/auth/me` — con `Authorization: Bearer <access_token>` devuelve `{ username, email, role, tenants_allowed, current_tenant, enabled_features }`. El `current_tenant` y `enabled_features` dependen del header `X-Tenant` enviado (sin header → default `motoshop`).
- `GET /api/metrics/*` con header `X-Tenant: masvital` — sirve datos del tenant

Catálogo completo: [`motoshopData/README.md §7`](https://github.com/javierportillar/motoshopData/blob/main/README.md#7--catálogo-de-endpoints-api).

### 6.5 · Frontend · Next.js 14 PWA con tenant picker

Vive en [`frontfambus`](https://github.com/javierportillar/frontfambus) (raíz del repo). **No hay frontend separado por tenant** — un único codebase Next.js sirve a MotoShop y a MasVital, decidiendo qué mostrar por el header `X-Tenant` que envía a la API.

> **Histórico:** hasta 2026-06-14 el frontend vivía dentro de `motoshopData/motoshop-app/web/`. Se separó a su propio repo para que el ciclo de deploy del front no dependa del backend.

**Flujo de entrada multi-tenant:**

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────────┐
│   /login        │      │  /select-tenant  │      │   /  (home)         │
│                 │      │                  │      │                     │
│ credenciales de │ ───► │  Cards: 2 negs.  │ ───► │  KPIs del tenant    │
│ usuario         │      │  Clic uno        │      │  activo + sidebar   │
└─────────────────┘      └──────────────────┘      └─────────────────────┘
```

**Página `/select-tenant`:**

```
┌────────────────────────────────────────────────────────────────┐
│  Plataforma                              [admin] [Salir]       │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│           ¿Con qué negocio querés trabajar?                    │
│           Tenés acceso a 2 negocios.                           │
│                                                                │
│   ┌─────────────────────────┐  ┌─────────────────────────┐    │
│   │     [Logo MotoShop]     │  │    [Logo MasVital]      │    │
│   │      MotoShop           │  │      MasVital           │    │
│   │      Repuestos moto     │  │      (línea negocio)    │    │
│   │      Cali, Colombia     │  │      Cali, Colombia     │    │
│   │                         │  │                         │    │
│   │  ✓ Funciones del tenant │  │  ✓ Funciones habilitadas│    │
│   │                         │  │  ⏳ Algunas requieren    │    │
│   │                         │  │     más histórico        │    │
│   │                         │  │                         │    │
│   │  [Entrar →]             │  │  [Entrar →]             │    │
│   └─────────────────────────┘  └─────────────────────────┘    │
└────────────────────────────────────────────────────────────────┘
```

**Sidebar con MasVital activo** (logo verde, features reducidas):

```
┌──────────────────┐
│ [Logo MasVital]  │ ← color brand verde
│ MasVital         │
│ [Cambiar ▾]      │ ← click → vuelve a /select-tenant sin re-login
├──────────────────┤
│ 🏠 Inicio        │
│ 📊 Dashboards   ▼│
│   ├ Ventas       │
│   └ Inventario   │ ← solo features habilitadas
│ 📦 Productos     │
│ 💬 Chat IA       │
│                  │ ← ABC, Dormidos, Cohortes, Drift, Forecast,
│                  │   Plan-compras NO aparecen en MasVital
└──────────────────┘
```

**Empty state para features no habilitadas.** Si por URL manual entrás a una ruta sin acceso (ej. `/dashboards/abc`):

```
┌────────────────────────────────────────────────┐
│  📊 ABC                                        │
├────────────────────────────────────────────────┤
│                                                │
│             🔒 No disponible aún               │
│                                                │
│   El análisis ABC requiere al menos 30 días    │
│   de histórico de ventas. MasVital lleva       │
│   solo 12 días.                                │
│                                                │
│   Se habilitará automáticamente cuando         │
│   cumplas el umbral.                           │
│                                                │
│   [← Volver al inicio]                         │
└────────────────────────────────────────────────┘
```

**Cómo el frontend identifica el tenant.** Tras escoger MasVital en el picker, Zustand guarda `currentTenant=masvital` en localStorage. El fetcher centralizado de SWR inyecta el header `X-Tenant: masvital` en TODAS las requests. El backend valida contra el claim del JWT y abre el DuckDB correcto.

### 6.6 · Capa IA · degradación elegante con poco histórico

El **chat IA con tools tipadas** usa el contexto del tenant activo. Cuando una consulta necesita un período o histórico que aún no existe, devuelve un aviso en lugar de inventar datos:

| Tool | Respuesta con histórico limitado | Con histórico suficiente |
|---|---|---|
| `get_kpis_today` | ✅ | ✅ |
| `get_top_skus(period=day)` | ✅ | ✅ |
| `get_top_skus(period=month)` | ⚠️ El período puede estar incompleto | ✅ Comparación sobre período completo |
| `get_inventory_value` | ✅ | ✅ |
| `get_dormidos` | ⚠️ Requiere ventana de 90 días | ✅ Con la ventana cubierta |
| `get_alerts_by_urgency` | ✅ | ✅ |
| `compare_periods` | ⚠️ Puede faltar el período de comparación | ✅ Con períodos comparables |
| `get_abc_distribution` | ⚠️ La clasificación mejora con histórico representativo | ✅ Con base suficiente |
| `get_forecast_summary` | ⚠️ Señal limitada | ✅ Con histórico suficiente para el modelo |
| `get_vendedor_performance` | ✅ si hay vendedores registrados | ✅ |

El LLM redacta una respuesta natural usando las tools que sí funcionan + explica al usuario qué falta acumular.

**Embeddings** se calculan offline en cada run del pipeline (HuggingFace Inference API) para los productos nuevos. La búsqueda híbrida combina sinónimos, similitud coseno y coincidencia por texto.

### 6.7 · Telegram bot · configuración actual

Bot compartido con MotoShop. El tenant tiene `briefing.activo: true` y `telegram_chat_id_gerente: null` en `tenants.yaml`. El backend necesita `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID_MASVITAL` configurados en Render.

`briefing-daily.yml` (en `motoshopData/.github/workflows/`) llama al endpoint por tenant con `BRIEFING_REFRESH_TOKEN`. La configuración está habilitada para MasVital, pero la entrega requiere que Render tenga las variables de Telegram y debe verificarse con una ejecución real.

### 6.8 · Auto-deploy · GitHub Actions

Reutiliza los workflows de `motoshopData`:

| Workflow | Trigger | Afecta a MasVital? |
|---|---|---|
| `briefing-daily.yml` | Cron diario 06:00 COL | Sí, si están configurados `BRIEFING_REFRESH_TOKEN` (GitHub) y las variables de Telegram (Render) |
| Deploy nativo de Vercel | Push a `frontfambus/main` | Sí — el frontend compartido se despliega desde su propio repo |
| Render | Integración nativa con `motoshopData/main` | Sí — sirve la API compartida |

**Auto-pull del PC MasVital** se dispara cada 5 min en el propio PC (`infra/auto_pull_and_apply.ps1`). Cuando se hace push a `masvitalData/main`, el PC aplica el cambio del pipeline en el siguiente ciclo de auto-pull.

---

## 7 · Features habilitadas vs diferidas

| Feature | Estado configurado hoy | Horizonte o condición | Nota |
|---|---|---|---|
| Productos, stock, ventas, dashboards diarios e inventario | Habilitados | Datos del MySQL | Features activas en `tenants.yaml`. |
| Decisiones, análisis y chat IA | Habilitados | Datos disponibles en el tenant | Tools que requieren más historia pueden indicar límites de datos. |
| Lotes por vencer y conciliación bancaria | Habilitados | ERP/configuración de MasVital | Requieren datos y operación en el nodo local. |
| ERP transaccional (`erp.enabled`) | Habilitado en config | Requiere permisos MySQL locales y validación operativa | El código de escritura está en `motoshopData`; el ETL sigue siendo solo lectura. |
| Briefing Telegram | Flag activo | Requiere `TELEGRAM_CHAT_ID_MASVITAL` y una ejecución validada | La config por sí sola no confirma entrega. |
| ABC, productos dormidos, cohortes, drift, forecast, plan de compras y vendedores | Deshabilitados para MasVital | Activar según histórico y decisión del negocio | Se habilitan por feature en `tenants.yaml`. |

Para cambiar una feature, se edita `tenants.yaml` en `motoshopData` y se agrega o retira el feature ID de `enabled_features` para `masvital`. Habilitar una bandera no reemplaza la validación de permisos ni la disponibilidad de datos.

---

## 8 · Modelo de datos

Mismo modelo medallion que MotoShop. El archivo `masvital_gold.duckdb` tiene la **misma estructura de tablas** (sin prefijo de tenant — el tenancy lo da el archivo).

### Bronze (réplica cruda de MySQL MasVital)

Generadas en runtime, no se persisten en R2:

| Tabla bronze | Origen MySQL MasVital |
|---|---|
| `bronze_productos` | tabla de productos del POS |
| `bronze_bodegas` | tabla de bodegas |
| `bronze_faccompras` / `_detfcompras` | cabecera + detalle compras |
| `bronze_facventas` / `_detfventas` | cabecera + detalle ventas |
| `bronze_auxinventario` | snapshot stock por bodega |

El snapshot confirmado en [`docs/mysql-schema-snapshot.md`](docs/mysql-schema-snapshot.md) muestra que el MySQL de MasVital también corresponde a sgHermes. El mapeo común del pipeline se puede revisar en `pipeline/mysql_source.py`.

### Silver (limpio, deduplicado, derivado)

7 tablas idénticas en estructura a MotoShop:

| Tabla | Granularidad |
|---|---|
| `silver_dim_producto` | cod_producto único + embedding |
| `silver_dim_bodega` | cod_bodega + nom_bodega |
| `silver_fact_ventas` | cabecera de factura |
| `silver_fact_ventas_detalle` | línea (SKU + cantidad + business_date) |
| `silver_fact_compras` / `_detalle` | compras al proveedor |
| `silver_fact_inventario` | snapshot stock |

### Gold (marts de analítica)

`pipeline/gold.py` construye los marts en cada ejecución. La interfaz los muestra o los oculta según `enabled_features` del tenant; un mart puede existir aunque MasVital todavía no tenga suficiente histórico para producir resultados útiles. El artefacto `masvital_metrics.duckdb` incluye las 16 tablas que consume la API y limita el inventario a los últimos 7 días.

| Mart | Qué representa | Estado de la feature en MasVital |
|---|---|---|
| `gold_mart_ventas_diarias_sku` | Ventas por día, producto y bodega | Disponible (`sales`, `ventas-daily`) |
| `gold_mart_inventario_actual` | Stock y valoración actual | Disponible (`stock`, `inventario`) |
| `gold_alertas_quiebre` | Productos con riesgo de agotarse | Se calcula en el ETL; la PWA muestra módulos según la configuración del tenant |
| `gold_mart_rotacion_abc`, `gold_mart_abc_xyz` | Clasificación por contribución/rotación | Ocultos: `abc` no está habilitada |
| `gold_mart_productos_dormidos` | Productos sin venta reciente | Oculto: `dormidos` no está habilitada |
| `gold_mart_cohortes_clientes` | Recompra y retención por cohorte | Oculto: `cohortes` no está habilitada |
| `gold_alertas_drift`, `gold_forecast_categoria` | Cambio de demanda y proyección | Ocultos: `drift` y `forecast` no están habilitadas |
| `gold_mart_rotacion_promedio` | Rotación promedio de inventario | Se calcula en ETL; acceso sujeto a la configuración del tenant |

---

## 9 · Catálogo de endpoints API

Idéntico al de MotoShop. Todos los endpoints aceptan `X-Tenant: masvital` y sirven datos del tenant.

Para los endpoints que aún no tienen datos (porque el feature está diferido), la respuesta es un payload bien estructurado con totales = 0 o lista vacía, NO un 500. El frontend ya está preparado para mostrar empty state en esos casos.

Catálogo completo: [`motoshopData/README.md §7`](https://github.com/javierportillar/motoshopData/blob/main/README.md#7--catálogo-de-endpoints-api).

---

## 10 · Catálogo de rutas frontend (vista MasVital)

Cuando el usuario tiene tenant activo = `masvital`, el sidebar muestra solo las rutas con feature habilitado:

| Ruta o módulo | Estado de configuración | Permiso/condición |
|---|---|---|
| `/`, `/dashboards/ventas`, `/dashboards/inventario` | Habilitados | `sales`, `ventas-summary`, `ventas-daily`, `stock`, `inventario` |
| `/chat`, `/products`, `/products/[sku]`, `/admin/pipeline`, `/profile` | Habilitados | Depende de la sesión y del tenant activo |
| `/dashboards/abc`, `/dashboards/dormidos`, `/cohortes` | Ocultos | Activar `abc`, `dormidos` o `cohortes` en `tenants.yaml` |
| `/drift`, `/forecast`, `/plan-compras` | Ocultos | Activar `drift`, `forecast` o `plan-compras` en `tenants.yaml` |
| `/pos`, `/pos/caja`, `/pos/facturas` | ERP habilitado | Los botones y operaciones dependen de `erp-invoicing`, `erp-cash` y `erp-anulaciones` |
| `/dashboards/movimientos` | Disponible en el frontend | Requiere acceso autenticado al ERP y sus datos |

La visibilidad de dashboards se gobierna por `enabled_features`; las páginas del ERP además requieren los permisos del usuario (`erp-invoicing`, `erp-cash`, `erp-anulaciones`). El backend local y los grants MySQL deben estar listos para completar operaciones.

---

## 11 · Flujos críticos · diagramas de secuencia

### 11.1 · Login + selección de tenant MasVital

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuario
    participant W as PWA Next.js
    participant R as Route Handler
    participant A as FastAPI

    U->>W: Envía credenciales de acceso
    W->>R: POST /api/auth/login
    R->>A: POST /api/auth/login
    A-->>R: TokenPair (access_token JWT con<br/>claim tenants_allowed: [motoshop, masvital])
    R-->>W: Set-Cookie HttpOnly<br/>+ JSON {sub, role}
    W->>W: setUser + hard nav a /select-tenant
    W->>A: GET /api/auth/me<br/>Bearer <access_token><br/>(sin X-Tenant — default motoshop)
    A-->>W: { username, role, tenants_allowed,<br/>current_tenant: "motoshop", enabled_features }
    W->>W: Render cards MotoShop + MasVital
    U->>W: Clic MasVital
    W->>W: Zustand currentTenant = masvital<br/>+ hard nav a /
    W->>A: GET /api/auth/me<br/>Bearer + X-Tenant: masvital
    A-->>W: enabled_features para MasVital
    W-->>U: Home con sidebar verde + features filtradas
```

### 11.2 · Pipeline ETL MasVital + sync a R2

```mermaid
sequenceDiagram
    autonumber
    participant S as Task Scheduler<br/>PC MasVital
    participant P as run_all.py
    participant M as MySQL local
    participant D as DuckDB local
    participant H as HuggingFace API
    participant R as R2 (motoshop-gold)
    participant A as FastAPI Render

    S->>P: Según Task Scheduler<br/>(config en repo)
    P->>M: SELECT bronze tables
    M-->>P: rows
    P->>D: INSERT bronze_*
    P->>D: transformar silver (7)
    P->>H: embedding nuevos SKUs MasVital
    H-->>P: vectores 384d
    P->>D: UPDATE silver_dim_producto.embedding
    P->>D: build gold (marts habilitados)
    P->>R: publica masvital_gold.duckdb
    P->>P: construye masvital_metrics.duckdb
    P->>R: publica metrics + pipeline_runs
    P->>A: solicita refresco opcional de caché
```

### 11.3 · Q&A chat cuando falta histórico

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuario
    participant W as Chat UI
    participant A as FastAPI
    participant L as LLM
    participant D as DuckDB MasVital

    U->>W: "¿Cuál es mi producto top vendido del mes?"
    W->>A: POST /api/qa/chat<br/>X-Tenant: masvital
    A->>L: messages + tools schema
    L-->>A: tool_call get_top_skus(period=month)
    A->>D: query ventas mes
    D-->>A: histórico disponible para el período
    A->>L: resultados + aviso si falta histórico
    L-->>A: respuesta con el rango real disponible
    A-->>W: respuesta natural
    W-->>U: render con contexto claro
```

---

## 12 · Deploy y operación

### Backend Render — sin cambios para MasVital

El mismo servicio Render que sirve MotoShop sirve MasVital. Cada request analítico lleva `X-Tenant`. Render carga los artefactos de ese tenant en caché; con `R2_METRICS_ARTIFACT=1` sirve primero `masvital_metrics.duckdb` y usa el gold completo como fallback o cuando el gold sea más reciente. La observabilidad consulta el DuckDB de pipeline runs.

### Frontend Vercel — sin cambios para MasVital

La misma PWA, desplegada desde `frontfambus/main`. El picker post-login muestra los tenants autorizados y el menú cambia según las features de MasVital.

### Cloudflare R2 — sin cambios

Mismo bucket y credenciales. MasVital publica `{tenant}_gold.duckdb`, `{tenant}_metrics.duckdb` y `{tenant}_pipeline_runs.duckdb`.

### ERP local y POS transaccional

El ERP comparte el código de `motoshopData` y el frontend de `frontfambus`; `erp.enabled: true` está configurado para MasVital. El ETL de este repo sigue siendo SELECT-only. La API local procesa las escrituras del POS y las anulaciones. La anulación requiere aplicar la migración [`F8-005-grant_app_writer_annulment.sql`](https://github.com/javierportillar/motoshopData/blob/main/infra/migrations/F8-005-grant_app_writer_annulment.sql) en la base local; validar una factura y una anulación reales en cada tenant sigue pendiente.

### PC Windows MasVital

| Item | Detalle |
|---|---|
| Path repo | `C:\Users\ProDesk\Documents\javdevmasv\masvitalData` (según `PENDIENTES.md`) |
| Python | 3.11+ con pymysql, duckdb, boto3, httpx, huggingface-hub |
| Task Scheduler refresh | Cada 30 min según `infra/setup_scheduled_tasks.ps1` → `infra/refresh.ps1` |
| Task Scheduler auto-pull | Trigger 5 min → `infra/auto_pull_and_apply.ps1` |
| Task Scheduler backup | Trigger 02:00 diario → `infra/backup_mysql.ps1` |
| MySQL local | `localhost:3306`, usuario `api_read` SELECT-only |

---

## 13 · Cómo el costo sigue siendo $0/mes

Agregar MasVital NO cambia la cuenta de costos. Verificación:

| Servicio | Antes solo MotoShop | Con MotoShop + MasVital | Margen free tier |
|---|---|---|---|
| Render Free | 1 servicio | mismo servicio (multi-tenant) | ✅ 750 hrs/mes |
| Vercel Hobby | <1 GB bandwidth | <1.5 GB | ✅ 100 GB |
| R2 Free | ~50 MB + 5k ops | ~100 MB + 10k ops | ✅ 10 GB + 1M Class A + 10M Class B |
| HuggingFace | ~50 SKUs nuevos/mes | ~150 (suma 2 negocios) | ✅ generoso |
| GitHub Actions | ~60 min/mes | ~80 min/mes | ✅ 2000 min |
| Telegram Bot | 1 msg/día | Hasta 2 msg/día si se confirma la entrega dual | ✅ sin límite |
| **Total infra recurrente** | **$0/mes** | **$0/mes** | ✅ se mantiene |

---

## 14 · Variables de entorno (PC MasVital)

Plantilla completa: [`.env.example`](.env.example).

| Variable | Tipo | Específica MasVital? | Ejemplo |
|---|---|---|---|
| `TENANT` | str | ✅ | `masvital` |
| `MYSQL_HOST` | str | (local) | `localhost` |
| `MYSQL_USER` | str | (local) | `api_read` |
| `MYSQL_PASSWORD` | secret | ✅ específica del PC | `<COMPLETAR>` |
| `MYSQL_DATABASE` | str | ✅ específica del POS | `<COMPLETAR>` |
| `R2_ACCESS_KEY_ID` | secret | compartida con MotoShop | mismas |
| `R2_SECRET_ACCESS_KEY` | secret | compartida | mismas |
| `R2_BUCKET` | str | compartido | `motoshop-gold` |
| `R2_OBJECT_KEY` | str | ✅ | `masvital_gold.duckdb` |
| `METRICS_DB_PATH` | path | local | `out/masvital_metrics.duckdb` |
| `HF_API_TOKEN` | secret | compartida | mismo token |
| `LOCAL_DB_PATH` | path | local | `C:\...\masvital_gold.duckdb` |
| `PLATFORM_API_URL` | url | compartida | `https://api.fragloesja.uk` |
| `PLATFORM_ADMIN_USER` / `PLATFORM_ADMIN_PASSWORD` | secret | por nodo | Solicitan el refresh opcional de la caché de API |

---

## 15 · Quickstart Dev W

El setup inicial del PC ya se completó. Para mantenimiento o reinstalación, seguí [`INICIAR_DEV_W.md`](INICIAR_DEV_W.md) y consulta [`PENDIENTES.md`](PENDIENTES.md) para los asuntos operativos que siguen abiertos.

---

## 16 · Estructura de este repo

```
masvitalData/
├── README.md                       (este archivo)
├── INICIAR_DEV_W.md                Punto de entrada Dev W (14 pasos)
├── INICIAR_DEV_BACK.md             Punto de entrada Dev Back (qué hace acá)
├── INICIAR_REVIEWER.md             Punto de entrada Reviewer (gates M1-M4)
├── PENDIENTES.md                   Tareas humanas pendientes (bloqueantes)
├── SEGUIMIENTO.md                  Bitácora viva por sesión
├── .env.example                    Plantilla de variables
├── .gitignore
├── docs/
│   ├── sprint-m3-onboarding.md     Contexto de onboarding
│   └── mysql-schema-snapshot.md    Esquema confirmado de sgHermes
├── pipeline/                       ETL Bronze → Silver → Gold
├── infra/                          Refresh, auto-pull, backups y tareas Windows
├── scripts/                        Publicación R2, metrics y pipeline runs
└── tests/                          Pruebas del pipeline y mapeo
```

---

## 17 · Roles operativos

| Rol | Quién | Qué hace acá | Qué NO hace |
|---|---|---|---|
| **Product Owner (PO)** | Javier (humano) | Confirma bloqueantes de `PENDIENTES.md`, valida UX y briefing dual. | NO toca el PC Windows. NO escribe código. |
| **Reviewer / Arquitecto** | Agente IA reviewer | Gates M1-M4 con tests cURL, audita trazabilidad, valida $0/mes. | NO implementa sin handoff. |
| **Dev Back** | Agente IA dev | Mantiene la API compartida y el pipeline de este repo; M1 y M3.3 están cerrados. | NO opera el PC físico. |
| **Dev Front** | Agente IA dev | Mantiene el frontend compartido en `frontfambus`, incluido tenant picker y POS web. | NO opera el PC físico. |
| **Dev W (PC MasVital)** | Agente IA dev | Mantiene `.env`, Task Scheduler, auto-pull, pipeline y backups en el PC MasVital. | NO toma decisiones arquitectónicas. NO valida producto. |

Reglas formales por rol en [`INICIAR_DEV_W.md`](INICIAR_DEV_W.md), [`INICIAR_DEV_BACK.md`](INICIAR_DEV_BACK.md), [`INICIAR_REVIEWER.md`](INICIAR_REVIEWER.md).

---

## 18 · Roadmap MasVital

| Fase | Estado | Qué entrega |
|---|---|---|
| **M1 — Backend multi-tenant** | ✅ Completado | API compartida en `motoshopData`, `X-Tenant`, configuración por tenant y aislamiento de DuckDB. |
| **M2 — Frontend multi-tenant** | ✅ Completado | PWA compartida en `frontfambus`, selector de tenant y filtrado de funciones. |
| **M3 — Onboarding MasVital** | ✅ Completado | ETL, PC Windows, tareas programadas, auto-pull y publicación a R2; operación activa según `PENDIENTES.md`. |
| **POS web, verificación bancaria, comprobantes y anulaciones** | ✅ Implementado en repos compartidos | Frontend en `frontfambus`, API transaccional en `motoshopData`; falta validar factura y anulación reales en cada tenant. |
| **M4 — Trazabilidad cross-tenant** | ⏳ Pendiente, no bloquea operación | Filtros de tenant en observabilidad/admin y audit log según el backlog del sprint. |
| **Features que dependen de histórico** | ⏳ Deshabilitadas para MasVital | ABC, dormidos, cohortes, drift, forecast, plan de compras y vendedores; activar según datos y decisión operativa. |

---

## Licencia y atribución

Software propietario de MasVital y MotoShop (plataforma compartida). Documentación abierta para revisión técnica.
