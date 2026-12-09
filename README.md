# Estudio Comparativo de Mecanismos de Autenticación y Autorización en APIs GraphQL sobre Microservicios

Repositorio experimental del entorno de pruebas basado en el **Brazilian E-Commerce Public Dataset (Olist)** para evaluar 6 tratamientos (3 × 2) combinando autenticación (**API Keys**, **JWT**, **OAuth 2.0**) y autorización (**RBAC**, **ABAC**) frente a vectores OWASP API Security Top 10 (**API1:2023 BOLA** y **API2:2023 Broken Authentication**).

---

## Requisitos previos

- **Node.js** ≥ 20 y **pnpm**
- **PostgreSQL** ≥ 13 instalado y en ejecución
- Cliente `psql` disponible en el `PATH`
- **Postman** (para importar y ejecutar las colecciones de prueba)

---

## 1. Instalación de la base de datos

Los archivos CSV del dataset se encuentran incluidos dentro de [`dataset/Brazilian E-Commerce Public Dataset by Olist/`](dataset/Brazilian%20E-Commerce%20Public%20Dataset%20by%20Olist/) y [`dataset/setup_database.sql`](dataset/setup_database.sql) utiliza **rutas relativas** (`./Brazilian E-Commerce Public Dataset by Olist/...`) mediante el metacomando `\copy` de `psql`.

Por ello, el script debe ejecutarse **ubicado dentro de la carpeta `dataset/`** con un superusuario de PostgreSQL:

```powershell
cd dataset
psql -U postgres -f "setup_database.sql"
```

> **Nota:** Si `psql` no está en el `PATH`, usa la ruta completa, por ejemplo:  
> `& "C:\Program Files\PostgreSQL\16\bin\psql.exe" -U postgres -f "setup_database.sql"`

El script [`setup_database.sql`](dataset/setup_database.sql) realiza automáticamente:

1. Crea la base de datos `olist_ecommerce` (si no existe).
2. Crea las 9 tablas principales del dataset con sus índices y llaves foráneas.
3. Carga los 9 archivos CSV usando rutas relativas a `dataset/`.
4. Muestra una verificación final con el conteo de filas por tabla.
5. Ejecuta automáticamente [`init-db.sql`](dataset/init-db.sql) (`\ir init-db.sql`) al finalizar para crear las tablas `oauth_clients` y `oauth_tokens` requeridas por **T5** y **T6**.

> Si necesitas ejecutar [`init-db.sql`](dataset/init-db.sql) de forma independiente en una base de datos ya existente:
> ```powershell
> cd dataset
> psql -U postgres -d olist_ecommerce -f "init-db.sql"
> ```

---

## 2. Configuración de variables de entorno (`.env`)

Cada microservicio incluye su plantilla `.env.example`. Copia cada plantilla a `.env` y ajusta las credenciales de tu instancia local de PostgreSQL y secretos:

```powershell
# Desde la raíz del repositorio
Copy-Item ms-data\.env.example ms-data\.env
foreach ($t in @("T1","T2","T3","T4","T5","T6")) {
    Copy-Item "$t\.env.example" "$t\.env"
}
```

> **Importante:** En `ms-data/.env`, actualiza la variable `MS_AUTH_URL` para apuntar al puerto del tratamiento activo antes de iniciar `ms-data`:
> - **T1:** `http://localhost:3101`
> - **T2:** `http://localhost:3102`
> - **T3:** `http://localhost:3103`
> - **T4:** `http://localhost:3104`
> - **T5:** `http://localhost:3105`
> - **T6:** `http://localhost:3106`

---

## 3. Instalación y ejecución de los microservicios

Instala las dependencias y levanta el servicio de autenticación del tratamiento a evaluar junto con `ms-data`:

```powershell
# Terminal 1: Microservicio de autenticación (ejemplo con T4)
cd T4
pnpm install
pnpm start

# Terminal 2: Microservicio de datos GraphQL (puerto 3001)
cd ms-data
pnpm install
pnpm start
```

| Tratamiento | Carpeta | Autenticación | Autorización | Puerto `ms-auth` |
|:---:|:---:|---|---|:---:|
| **T1** | `T1/` | API Keys | RBAC | `3101` |
| **T2** | `T2/` | API Keys | ABAC | `3102` |
| **T3** | `T3/` | JWT (HS256) | RBAC | `3103` |
| **T4** | `T4/` | JWT (HS256) | ABAC | `3104` |
| **T5** | `T5/` | OAuth 2.0 (Tokens opacos) | RBAC | `3105` |
| **T6** | `T6/` | OAuth 2.0 (Tokens opacos) | ABAC | `3106` |

---

## 4. Pruebas en Postman y resultados

Importa en Postman la colección correspondiente al tratamiento activo (cada colección ejecuta 30 pruebas individuales distribuidas en 6 escenarios: `ESC-01` a `ESC-06`):

- `T1 — API KEYs + RBAC (30 pruebas individuales).postman_collection.json`
- `T2 — ABAC + API KEY (30 pruebas individuales).postman_collection.json`
- `T3 — JWT + RBAC (30 pruebas individuales).postman_collection.json`
- `T4 — JWT + ABAC (30 pruebas individuales).postman_collection.json`
- `T5 — OAuth 2.0 + RBAC (30 pruebas individuales).postman_collection.json`
- `T6 — OAuth 2.0 + ABAC (30 pruebas individuales).postman_collection.json`

Los resultados consolidados de las 180 ejecuciones experimentales se encuentran registrados en [`Resultados T1 a T6.csv`](Resultados%20T1%20a%20T6.csv).

---

## Estructura del proyecto

```text
Laboratorio/
├── dataset/
│   ├── Brazilian E-Commerce Public Dataset by Olist/   # 9 CSV del dataset Olist
│   ├── setup_database.sql                              # Creación de BD y carga relativa (\copy)
│   └── init-db.sql                                     # DDL de oauth_clients y oauth_tokens (T5/T6)
├── ms-data/                                            # API GraphQL protegida (puerto 3001)
│   └── .env.example
├── T1/ … T6/                                           # Variantes de ms-auth (puertos 3101–3106)
│   └── .env.example
├── T1 … T6 (...).postman_collection.json               # Colecciones de 30 pruebas por tratamiento
├── Resultados T1 a T6.csv                              # Dataset experimental depurado (180 registros)
└── README.md
```

---

## Tablas cargadas (Olist)

| Tabla | Archivo CSV (relativo a `dataset/`) |
|---|---|
| `customers` | `./Brazilian E-Commerce Public Dataset by Olist/olist_customers_dataset.csv` |
| `geolocation` | `./Brazilian E-Commerce Public Dataset by Olist/olist_geolocation_dataset.csv` |
| `sellers` | `./Brazilian E-Commerce Public Dataset by Olist/olist_sellers_dataset.csv` |
| `product_category_name_translation` | `./Brazilian E-Commerce Public Dataset by Olist/product_category_name_translation.csv` |
| `products` | `./Brazilian E-Commerce Public Dataset by Olist/olist_products_dataset.csv` |
| `orders` | `./Brazilian E-Commerce Public Dataset by Olist/olist_orders_dataset.csv` |
| `order_items` | `./Brazilian E-Commerce Public Dataset by Olist/olist_order_items_dataset.csv` |
| `order_payments` | `./Brazilian E-Commerce Public Dataset by Olist/olist_order_payments_dataset.csv` |
| `order_reviews` | `./Brazilian E-Commerce Public Dataset by Olist/olist_order_reviews_dataset.csv` |
