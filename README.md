# E-Commerce CQRS : micro-services pilotés par les événements

Examen Systèmes Distribués (ENSET). Ce système distribué gère des **commandes de produits appartenant à des clients**. Il respecte les patterns **CQRS** et **Event Sourcing** (Axon Framework + Axon Server), propose une analytique temps réel avec **Kafka Streams**, s'appuie sur les services techniques **Spring Cloud** (Gateway, Eureka, Config) et une sécurité **Spring Security + JWT**. Le front est en **Angular** et toute la stack se lance avec **Docker Compose**.

L'architecture et les choix techniques reprennent l'exemplaire `ebank-ms-app`.

## Démarrage rapide

Seul Docker Desktop est nécessaire :

```bash
cp .env.example .env          # sous Windows : copy .env.example .env
docker compose up -d --build
```

| Interface | URL |
| --- | --- |
| Application | http://localhost:8080 |
| Gateway | http://localhost:9999 |
| Eureka | http://localhost:8761 |
| Config Service | http://localhost:8888/order-service/default |
| Axon Server | http://localhost:8024 |
| Swagger (customer / inventory / order) | http://localhost:8081/swagger-ui.html · 8082 · 8083 |
| MySQL (client SQL) | localhost:3307 (`MYSQL_HOST_PORT` dans `.env`) |

Comptes de démo : `admin` / `admin123` (administrateur), `user` / `1234` (utilisateur).

## Réponses aux questions de l'énoncé

| # | Question | Où |
| --- | --- | --- |
| 1 | Architecture technique | [Architecture](#architecture) |
| 2 | Diagramme de classes global | `commonapi/` + `query/entities/` de chaque service |
| 3 | Axon Server et Kafka | `docker-compose.yml` |
| 4 | Customer-Service | `customer-service/` |
| 5 | Inventory-Service | `inventory-service/` |
| 6 | Order-Service | `order-service/` |
| 7 | Gateway, Eureka, Config Service | `gateway-service/`, `discovery-service/`, `config-service/` + `config-repo/` |
| 8 | Analytics Kafka Streams (fenêtre de 5 s) | `analytics-service/` |
| 9 | Frontend Angular | `angular-front/` |
| 10 | Sécurité Spring Security + JWT | `auth-service/` + `security/` de chaque service |
| 11 | docker-compose.yml | `docker-compose.yml` |

## Architecture

```
                         Angular + nginx (:8080)
                                   │
   discovery-service (:8761) ── gateway-service (:9999) ── config-service (:8888) ← config-repo/
                                   │
   ┌───────────────┬───────────────┼───────────────┬──────────────────┐
auth-service   customer-service  inventory-service  order-service   analytics-service
  (:8084)        (:8081)           (:8082)          (:8083)           (:8085)
     │              └───────── Axon Server (:8124) ──────┘   │  Kafka   ▲
   MySQL ◄──── bases de lecture (customer_db, inventory_db, order_db)  └─(orders)┘
```

Chaque service métier est découpé en une partie **Command** (agrégat Axon, API `/commands/**`) et une partie **Query** (projection MySQL, API `/queries/**`), qui ne communiquent que par les événements d'Axon Server.

## Technologies

Java 21 · Spring Boot 3.5 · Spring Cloud 2025.0 · Axon Framework 4.13 / Axon Server 2025.2 · Apache Kafka 4.2 (KRaft) / Kafka Streams · MySQL 8.4 · Angular 22 · Docker Compose.

> Spring Boot 3.5 (et non 4 comme l'exemplaire) : Axon Framework 4.x n'est pas compatible avec Spring Boot 4.

## Structure

```
EXAM/
├── config-repo/         configuration centralisée
├── config-service/      Spring Cloud Config Server
├── discovery-service/   Eureka
├── gateway-service/     Spring Cloud Gateway
├── auth-service/        comptes + JWT
├── customer-service/    clients (CQRS / ES)
├── inventory-service/   catégories et produits (CQRS / ES)
├── order-service/       commandes (CQRS / ES, Feign, Kafka)
├── analytics-service/   Kafka Streams
├── angular-front/       front Angular + nginx
├── docker/mysql/        script de création des bases
└── docker-compose.yml
```
