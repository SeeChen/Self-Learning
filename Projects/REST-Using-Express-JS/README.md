<div align=center>

# REST Using Express JS

[Summary](#1-summary)<br>
[Project Setup](#2-project-setup)<br>
[Project Architecture](#3-project-architecture)<br>
[API Test](#4-api-test)<br>
[API Documentation](#5-api-documentation)<br>

</div>

## 1. Summary
I built this REST API with Express and TypeScript to practice managing users, companies and membership roles. Prisma handles persistence in SQLite.

## 2. Project Setup
### 2.1 Dependencies
The dependencies for this project are as follows:
```
rest_using_express_js@1.0.0
+-- @prisma/client@5.21.0
+-- @types/bcryptjs@2.4.6
+-- @types/express@5.0.0
+-- @types/jsonwebtoken@9.0.7
+-- @types/node@22.7.6
+-- bcryptjs@2.4.3
+-- cookie-parser@1.4.7
+-- express@4.21.1
+-- jsonwebtoken@9.0.2
+-- prisma@5.21.0
+-- ts-node@10.9.2
+-- tsx@4.19.1
`-- typescript@5.6.3
```

Additionally, you can view the [package.json](./package.json) or [package-lock.json](./package-lock.json) for more details.

### 2.2 Database
I use SQLite for development. The schema is defined in [schema.prisma](./prisma/schema.prisma).

The database structure is as follows:
```prisma
model User {
  id          Int    @id @default(autoincrement())
  name        String
  email       String @unique
  password    String
  address     String
  userCompany UserCompany?
}

model Company {
  id      Int     @id @default(autoincrement())
  name    String  @unique 
  address String
  users   UserCompany[]
}

model UserCompany {
  userId    Int   @unique
  companyId Int
  role      Int // 0: Admin, 1: User

  user      User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  company   Company @relation(fields: [companyId], references: [id], onDelete: Cascade)

  @@id([userId, companyId])
}
```

## 3. Project Architecture
Requests enter through [src/server.ts](./src/server.ts). The server mounts three routers and exposes 12 API endpoints.

| Resource | Base path | Routes |
| --- | --- | --- |
| Users | `/api/users` | [Create, log in, read, update and delete](./src/routes/user.routes.ts) |
| Companies | `/api/company` | [Create, read, update and delete](./src/routes/company.routes.ts) |
| Membership | `/api/company/manage` | [Assign, remove and change roles](./src/routes/company-management.routes.ts) |

### Auth

[auth.service.ts](./src/auth/auth.service.ts) provides password hashing, password verification and token generation and verification.

### Controller

[Controllers](./src/controllers/) handle incoming requests, call services and prepare responses.

### Routes

[Routers](./src/routes/) map HTTP methods and paths to middleware or controllers.

### Middleware

[Middleware](./src/middleware/) checks protected requests before passing them to the corresponding controller.

### DAO (Data Access Object)

[Data access objects](./src/dao/) use Prisma to query and update the database.

### Services

[Services](./src/services/) coordinate business rules and data access for users, companies and memberships.

## 4. API Test
From `Projects/REST-Using-Express-JS/`, with dependencies installed, Prisma Client generated and the local SQLite schema ready, run `npx tsx src/server.ts`.

To test my API and understand its functionality, you can use Postman. Download the collection file [REST.postman_collection.json](./docs/REST.postman_collection.json) or [click here](https://yiyingpiaopiao.postman.co/workspace/user-api~6adfe4bb-2bc2-4b1d-8ba6-66928967946e/collection/25397697-e8cf12f6-9fa3-44d8-a088-68589638c2f2?action=share&creator=25397697) to access the Postman website.

## 5. API Documentation
[API Documentation](./docs/API-Doc.md)

---
<div align="right">

###### *Last Modified by [SeeChen](https://github.com/SeeChen/) @ 25-OCT-2024 19:01 UTC +08:00*
</div>