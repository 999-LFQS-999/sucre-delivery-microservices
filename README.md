<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:059669,100:10B981&height=200&section=header&text=Delivery%20Sucre%20Microservices&fontSize=42&fontColor=F8FAFC&desc=Nginx%20API%20Gateway%20%2B%20Node.js%20%2B%20Laravel%2012%20%2B%20MongoDB%2C%20MySQL%20%2B%20PostgreSQL&descSize=16&descColor=D1FAE5" width="100%" />

# 🛵 Delivery Sucre — Arquitectura de Microservicios Políglota en Docker + Nginx

[![Nginx](https://img.shields.io/badge/API%20Gateway-Nginx%20Rate%20Limit-009639?logo=nginx&logoColor=white&style=for-the-badge)](nginx/) [![Docker](https://img.shields.io/badge/Orquestaci%C3%B3n-Docker%20Compose-2496ED?logo=docker&logoColor=white&style=for-the-badge)](docker-compose.yml) [![Node.js](https://img.shields.io/badge/Servicios-Node.js%2024%20%2B%20Express-339933?logo=nodedotjs&logoColor=white&style=for-the-badge)](serviceUsers/) [![Laravel](https://img.shields.io/badge/Orders-Laravel%2012%20%28PHP%208.4%29-FF2D20?logo=laravel&logoColor=white&style=for-the-badge)](serviceOrders/) [![Databases](https://img.shields.io/badge/Persistencia-MongoDB%20%7C%20MySQL%20%7C%20PostgreSQL-4169E1?style=for-the-badge)](#1-diagrama-de-arquitectura-final) [![JWT](https://img.shields.io/badge/Auth-JWT%20HS256-000000?logo=jsonwebtokens&logoColor=white&style=for-the-badge)](#3-credenciales-y-usuarios-iniciales)

</div>

---

### 🌟 Resumen Ejecutivo & Arquitectura Políglota

**Delivery Sucre** es una plataforma distribuida de logística y pedidos construida bajo una arquitectura real de **microservicios desacoplados con persistencia políglota**. Cuatro servicios autónomos en **Node.js 24 (Express)** y **Laravel 12 (PHP 8.4)** operan sobre tres motores de bases de datos distintos (**MongoDB 7**, **MySQL 8.4** y **PostgreSQL 16**), orquestados en red privada vía **Docker Compose** y expuestos únicamente a través de un **API Gateway Nginx** con *Rate Limiting* en autenticación y versionado transparente por cabeceras (`X-Api-Version: 2`).

---

## 1. Diagrama de Arquitectura Final

### Arquitectura de Despliegue y Red Interna

```mermaid
flowchart TD
    Client["Cliente / Postman / Navegador"] -->|HTTP :80| Gateway["Nginx API Gateway (Rate Limit + Versionado v2)"]

    subgraph DockerNet["DOCKER NETWORK: appnet"]
        Gateway -->|/api/v1/users, /api/v1/login| ServiceUsers["users :3001 (Node.js 24 + Express)"]
        Gateway -->|/api/v1/restaurants, /api/v1/dishes| ServiceRestaurants["restaurants :3002 (Node.js 24 + Express)"]
        Gateway -->|/api/v1/orders, /api/v2/orders| ServiceOrders["orders :8000 (Laravel 12 + PHP 8.4)"]
        Gateway -->|/api/v1/deliveries| ServiceDeliveries["deliveries :3004 (Node.js 24 + Express)"]

        ServiceUsers -->|Mongoose| MongoDB[("MongoDB 7 (bd_usuarios :27017)")]
        ServiceRestaurants -->|mysql2| MySQL[("MySQL 8.4 (bd_restaurantes :3306)")]
        ServiceOrders -->|PDO pgsql| PostgresOrders[("PostgreSQL 16 (bd_pedidos :5432)")]
        ServiceDeliveries -->|pg Pool| PostgresDeliv[("PostgreSQL 16 (bd_entregas :5432)")]

        ServiceOrders -.->|GET /dishes/:id| ServiceRestaurants
        ServiceDeliveries -.->|GET /orders/:id + PATCH status| ServiceOrders
    end

    classDef cli fill:#1E293B,stroke:#38BDF8,stroke-width:2px,color:#F1F5F9;
    classDef gw fill:#311042,stroke:#EC4899,stroke-width:2px,color:#F1F5F9;
    classDef svc fill:#0F172A,stroke:#6366F1,stroke-width:2px,color:#F1F5F9;
    classDef db fill:#064E3B,stroke:#10B981,stroke-width:2px,color:#F1F5F9;

    class Client cli;
    class Gateway gw;
    class ServiceUsers,ServiceRestaurants,ServiceOrders,ServiceDeliveries svc;
    class MongoDB,MySQL,PostgresOrders,PostgresDeliv db;
```

---

### Flujo de Secuencia: Pedido, Validación Cross-Service y Entrega

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as Cliente / Repartidor
    participant GW as Nginx Gateway (:80)
    participant Users as users (MongoDB)
    participant Orders as orders Laravel (PostgreSQL)
    participant Rest as restaurants (MySQL)
    participant Deliv as deliveries (PostgreSQL)

    Cliente->>GW: POST /api/v1/login (Rate Limit 5r/m)
    GW->>Users: Valida credenciales y firma JWT HS256
    Users-->>Cliente: Token Bearer JWT
    Cliente->>GW: POST /api/v2/orders (Inyecta X-Api-Version: 2)
    GW->>Orders: Reenvía solicitud autenticada
    Orders->>Rest: GET /api/v1/dishes/:id (Precio real en MySQL)
    Rest-->>Orders: Confirmación de plato y monto
    Orders-->>Cliente: Pedido creado en PostgreSQL
    Cliente->>GW: PUT /api/v1/deliveries/:id/status (entregado)
    GW->>Deliv: Actualiza reparto y propaga PATCH /orders/:id/status
```

---

## 2. Despliegue Limpio y Verificación

```bash
# 1. Copiar plantillas .env limpias
cp .env.example .env
cp serviceUsers/.env.example serviceUsers/.env
cp serviceRestaurants/.env.example serviceRestaurants/.env
cp serviceOrders/.env.example serviceOrders/.env
cp serviceDeliveries/.env.example serviceDeliveries/.env

# 2. Construir y levantar los 8 contenedores
docker compose down -v
docker compose up -d --build

# 3. Verificar healthchecks activos
docker compose ps
```

Servicios activos esperados: `mongodb_usuarios` (`27017`), `mysql_restaurantes` (`3306`), `postgres_pedidos` (`5432` con `bd_pedidos` y `bd_entregas`), `service_users` (`3001`), `service_restaurants` (`3002`), `service_orders` (`8000`), `service_deliveries` (`3004`) y `nginx_gateway` (`80`).

---

## 3. Credenciales y Usuarios Iniciales

* **Secreto JWT compartido:** configurado en `.env` (`JWT_SECRET`, tomar plantilla de `.env.example`).
* **Administrador inicial (`mongo/init/01-admin.js`):** `admin@delivery.bo` / `admin123` (rol `admin`).
* **Usuarios de prueba sugeridos:** `ana@correo.bo` / `ana123` (`cliente`) · `luis@correo.bo` / `luis123` (`repartidor`).

---

## 4. Tabla Completa de Endpoints (`http://localhost`)

| Método | Endpoint | Microservicio | Base de Datos | Rol / Permiso | Descripción |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/` | Nginx Gateway | — | Público | Estado del API Gateway y servicios activos. |
| **POST** | `/api/v1/login` | `users` | MongoDB | Público | Autenticación con email/password. Retorna JWT (`HS256`). |
| **POST** | `/api/v1/users` | `users` | MongoDB | Público / Admin | Registro de nuevos usuarios (`cliente`, `repartidor`, `admin`). |
| **GET** | `/api/v1/users` | `users` | MongoDB | Admin | Lista usuarios registrados con filtros por rol. |
| **GET** | `/api/v1/login/me` | `users` | MongoDB | Autenticado | Devuelve perfil del usuario según el token JWT. |
| **GET** | `/api/v1/restaurants` | `restaurants` | MySQL | Autenticado | Catálogo de restaurantes registrados. |
| **POST** | `/api/v1/restaurants` | `restaurants` | MySQL | Admin | Registra un nuevo restaurante en el catálogo. |
| **GET** | `/api/v1/restaurants/:id/dishes` | `restaurants` | MySQL | Autenticado | Menú de platos del restaurante especificado. |
| **GET** | `/api/v1/dishes/:id` | `restaurants` | MySQL | Autenticado | Obtiene plato y precio real (usado por `orders`). |
| **POST** | `/api/v1/dishes` | `restaurants` | MySQL | Admin | Agrega un nuevo plato asociado a un restaurante. |
| **POST** | `/api/v1/orders` | `orders` | PostgreSQL (`bd_pedidos`) | Cliente / Admin | Crea un pedido calculando el total real vía MySQL. |
| **GET** | `/api/v1/orders` | `orders` | PostgreSQL (`bd_pedidos`) | Autenticado | Cliente ve solo sus pedidos; Admin/Repartidor ven todos. |
| **GET** | `/api/v1/orders/:id` | `orders` | PostgreSQL (`bd_pedidos`) | Autenticado | Detalle completo de un pedido y sus ítems. |
| **PATCH** | `/api/v1/orders/:id/status` | `orders` | PostgreSQL (`bd_pedidos`) | Admin / Repartidor | Actualiza estado (`confirmado`, `en_preparacion`, etc.). |
| **DELETE** | `/api/v1/orders/:id` | `orders` | PostgreSQL (`bd_pedidos`) | Admin | Elimina un pedido y sus ítems en cascada. |
| **POST** | `/api/v1/deliveries` | `deliveries` | PostgreSQL (`bd_entregas`) | Admin | Asigna entrega si pedido existe y está `en_preparacion`. |
| **GET** | `/api/v1/deliveries` | `deliveries` | PostgreSQL (`bd_entregas`) | Admin / Repartidor | Admin ve todas; Repartidor ve solo sus asignaciones. |
| **GET** | `/api/v1/deliveries/:id` | `deliveries` | PostgreSQL (`bd_entregas`) | Autenticado | Consulta la entrega e incluye el pedido consultado a `orders`. |
| **GET** | `/api/v1/deliveries/order/:orderId` | `deliveries` | PostgreSQL (`bd_entregas`) | Autenticado | Busca la entrega asociada a un ID de pedido. |
| **PUT** | `/api/v1/deliveries/:id/status` | `deliveries` | PostgreSQL (`bd_entregas`) | Repartidor / Admin | Avanza estado (`recogido` → `en_camino` → `entregado`). |
| **DELETE** | `/api/v1/deliveries/:id` | `deliveries` | PostgreSQL (`bd_entregas`) | Admin | Elimina una entrega registrada. |

---

## 5. Resiliencia en API Gateway & Colección Postman

* **Rate Limiting en Login:** Zona `10m` a **`5r/m`** (`burst=3 nodelay`), devolviendo `429 Too Many Requests` ante exceso de intentos.
* **Versionado Transparente:** `/api/v2/orders` inyecta `X-Api-Version: 2` hacia Laravel 12.
* **Pruebas de Integración:** Importa [`Delivery.postman_collection.json`](./Delivery.postman_collection.json) y ejecuta en orden `0. Gateway` → `1. Users` → `2. Restaurants` → `3. Orders` → `4. Deliveries`.
