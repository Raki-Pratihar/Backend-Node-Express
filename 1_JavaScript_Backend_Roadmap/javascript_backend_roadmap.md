# **1.** JavaScript Backend Roadmap

## `1` **Objective of the backend journey**

In this backend roadmap we will learn production level backend. After that you can make any type of backend.
1. Instagram Backend
2. X backend
3. LMS System (Learning Management System)
4. Student Management Portal

## `2` **Backend Technology**  

Backend is the server-side part of a web application that handles business logic, processes user requests, manages databases, and sends responses to the frontend.

In simple words The backend is responsible for everything that happens behind the scenes of a website or web application.
### ♦️ Main components of Backend:
1. `Server:` Receives and processes requests from the frontend.
2. `Database:` Stores and manages application data.
3. `API:` Enables communication between the frontend and backend.
4. `Business Logic:` Defines how the application works.
5. `Authentication & Authorization:` Manages user identity and access permissions.

### ♦️ Popular Backend Technologies:
- Node.js
- Express.js
- Python (Django, Flask, FastAPI)
- Java (Spring Boot)
- PHP (Laravel)
- Databases (MongoDB, PostgreSQL, MySQL)

**⭐ NOTE:** Server doesn't always mean large computers. Our laptop, desktop even mobile phones can become server. Server is only a software that can serve. 

## `3` **2 major Component of Backend**

```
                                Backend
                    _______________|_____________
                    |                           |
                Language                      Database
```

### ♦️ Language
We have to write backend code with the help of programming language. We also use language Library or Framework for write backend code fast and more efficient. Few languages and their frameworks are..
1. JavaScript (Express)
2. Java (Spring Boot)
3. PHP (Laravel)
4. golang
5. C++ (crow)

### ♦️ Database
For database we can use
1. MongoDB
2. MySQL
3. PostGresSQL 
4. sqlite

In database management, **ORM** and **ODM** are tools that help developers interact with databases using programming languages instead of writing database queries manually.

`ORM:`Object-Relational Mapping is a programming technique that allows developers to interact with relational databases using objects and classes instead of writing raw SQL queries. <br>
Example: **Prisma** , Sequelize, TypeORM

`ODM:`Object-Document Mapping is a programming technique that allows developers to interact with document-oriented NoSQL databases using objects and models instead of writing database queries manually. <br>
Example: **Mongoose**,MongoEngine,  Djongo

**⭐ NOTE:**
- MongoDB + Mongoose: Learn ODM.
- PostgreSQL + Prisma: Learn ORM.

## `4` **Interaction between frontend, API, Backend and Databases**

```
                                              _________________
 ----------------             | API |        |                 |
|                |            |     |        |   Backend       |
|    Browser     |<---------> |     |<------>|                 |---------
|                |            | API |        |_________________|         |
|                |            |     |                                    |   
 ----------------             |     |                                  __|___
                              | API |                                 |  D   |
                              |     |                                 |  A   |
                              |     |                                 |  T   |
                              | API |                                 |  A   |     
        -------               |     |                                 |______|
       |  P    |              |     |         _________________         |
       |  H    |              | API |        |                 |        |
       |  O    |<-----------> |     |<------>|  Backend        |---------
       |  N    |              |     |        |                 |
       |  E    |              | API |        |_________________|
        -------               |     |
                             
```

## `5` **Things to deal in backend**
`1️⃣` **Data**
1. username , password (string)
2. Is active or not (bullion)
3. mobile number (number)
4. Add to curt list (object)
5. Array

`2️⃣` **File**
1. Image
2. video 
3. pdf
4. Doc file

`3️⃣`**Third Party API**
1. gmail verification 
2. github verification

## `6` **Run time environments if JS**
Popular run time environments of javascript are <br>
1️⃣ **Node.js** <br>
2️⃣ **Deno** <br>
3️⃣ **Bun**  <br>
You can write backend code with any of the three run time environments. The fun fact is you also write half of the backend code on node.js and half on deno.

## `7` **File structure of backend projects**

```
Backend/
│
├── src/
│   │
│   ├── config/
│   │   ├── db.js
│   │   └── cloudinary.js
│   │
│   ├── controllers/
│   │   ├── user.controller.js
│   │   ├── product.controller.js
│   │   └── order.controller.js
│   │
│   ├── models/
│   │   ├── user.models.js
│   │   ├── product.models.js
│   │   └── order.models.js
│   │
│   ├── routes/
│   │   ├── user.routes.js
│   │   ├── product.routes.js
│   │   └── order.routes.js
│   │
│   ├── middlewares/
│   │   ├── auth.middleware.js
│   │   ├── error.middleware.js
│   │   └── upload.middleware.js
│   │
│   ├── services/
│   │   ├── user.service.js
│   │   └── email.service.js
│   │
│   ├── utils/
│   │   ├── ApiError.js
│   │   ├── ApiResponse.js
│   │   └── asyncHandler.js
│   │
│   ├── validators/
│   │   └── user.validator.js
│   │
│   ├── app.js
│   └── index.js
│
├── public/
│   └── images/
│
├── .env
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

<-- 14-12-2026 -->