# shipment-api

Spring Boot + MongoDB REST API for the **Ceylon Swift Shipping — Shipment Management System** (BECS 32263 / COSC 32133, Lab Sheet 12).

## Tech Stack
- Java 17+
- Spring Boot 3.4.5
- Spring Web
- Spring Data MongoDB
- Lombok

## Configuration
Set your MongoDB Atlas connection URI in `src/main/resources/application.properties`:

```properties
server.port=8080
spring.data.mongodb.uri=mongodb+srv://<username>:<password>@<cluster-url>/shipdb?retryWrites=true&w=majority
```

## REST API Endpoints
| Operation | Method | URL | Status |
| --- | --- | --- | --- |
| List all shipments | GET | `/api/shipments` | 200 |
| Get one shipment | GET | `/api/shipments/{id}` | 200 / 404 |
| Create a shipment | POST | `/api/shipments` | 201 |
| Update a shipment | PUT | `/api/shipments/{id}` | 200 / 404 |
| Delete a shipment | DELETE | `/api/shipments/{id}` | 204 / 404 |

CORS is enabled for `http://localhost:3000`.
