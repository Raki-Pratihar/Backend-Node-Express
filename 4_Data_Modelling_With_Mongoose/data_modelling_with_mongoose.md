# **4** Data Modeling In Backend With Mongoose

## `1` **Objective of Data Modeling**\

The main objective of data modeling is to define how data will be structured, stored, organized, related, and managed in a database so that the backend can handle information efficiently and consistently.

### ♦️ Key Objectives
`1. Organize Data:` Structure data into collections, tables, documents, and fields.  

`2. Define Relationships:` Establish relationships between different data entities, such as Users, Products, and Orders. 

`3. Maintain Data Integrity:` Ensure that data remains accurate, valid, and consistent. 

`4. Avoid Data Duplication:` Reduce unnecessary repetition of information. 

`5. Improve Performance:` Design database structures that allow efficient data retrieval and storage. 

`6. Ensure Scalability:` Create a database structure that can handle increasing amounts of data as an application grows. 

`7. Define Data Validation:` Set rules for what type of data can be stored in specific fields. 


### ♦️ Example: E-commerce Application
Suppose you are building an e-commerce application.You might create four data models:
```
E-commerce Application
│
├── User Model
│   ├── Name
│   ├── Email
│   └── Password
│
├── Product Model
│   ├── Name
│   ├── Price
│   └── Stock
│
├── Category Model
│   ├── Name
│   └── Description
│
└── Order Model
    ├── User ID
    ├── Products
    ├── Total Price
    └── Order Status
```

## `2` **Fields in data modeling**

### 1️⃣ Definition 
Fields are individual attributes or properties of an entity that define what specific pieces of information will be stored in a database.

In simple words, fields represent the individual pieces of data inside a document or table.

### 2️⃣ Example: User Model
Suppose we are creating a User Model for an e-commerce application.
```javascript
{
    name: "Rahul",
    email: "rahul@gmail.com",
    password: "123456",
    age: 20
}
```
**Here, the fields are:**

| Field | Description |
|---|---|
| `name` | Stores the user's name |
| `email` | Stores the user's email |
| `password` | Stores the user's password hash |
| `age` | Stores the user's age |

### 3️⃣ Fields in Mongoose
In Mongoose, you define fields inside a schema.
```javascript
const userSchema = new mongoose.Schema({
    name: String,
    email: String,
    password: String,
    age: Number
});
```
Here:
- name, email, password, and age are fields.
- String and Number are data types.

### 4️⃣ Important Terminology
| Term | Meaning |
|---|---|
| Entity | An object you want to store (User) |
| Field | An attribute of an entity (Name, Email) |
| Value | Actual data stored in a field ("Rahul") |
| Data Type | Defines the type of value (String, Number) |

## `3` **Tool for data modeling**
We will use Mongoose for data modeling

### 1️⃣ Mongoose
Mongoose is an Object Data Modeling (ODM) library for MongoDB and Node.js. It provides a structured way to interact with MongoDB using JavaScript.

It helps backend developers define schemas, create models, validate data, and perform database operations.

### 2️⃣ Why Do We Use Mongoose?
1. **Schema Definition:** Define the structure of documents in a collection.
2. **Data Validation:** Ensure data follows predefined rules.
3. **Data Modeling:** Organize application data using models.
4. **Relationships:** Manage references between different documents.
5. **CRUD Operations:** Create, read, update, and delete documents.
6. **Middleware:** Execute functions before or after certain database operations.

### 3️⃣ How Mongoose Works
```
       Node.js Application
                |
                ▼
             Mongoose
                |
         ┌──────┴──────┐
         ▼             ▼
       Schema        Model
         |             |
         └──────┬──────┘
                |
                ▼
             MongoDB
                |
                ▼
             Database
```

### 4️⃣ Example: Creating a User Schema
`Step 1: Install Mongoose` 
```bash
npm install mongoose
```

`Step 2: Create a Schema` 
```javascript
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true
    },

    email: {
        type: String,
        required: true,
        unique: true
    },

    age: {
        type: Number
    }
});
```

`Step 3: Create a Model` 
```javascript
const User = mongoose.model("User", userSchema);

module.exports = User;
```

### 5️⃣ Important Mongoose Terminology
| Term | Meaning |
|---|---|
| Schema | Defines the structure of documents. |
| Model | Provides an interface to interact with a collection. |
| Document | An individual record in a collection. |
| Validation | Checks whether data follows predefined rules. |
| Middleware | Functions executed during specific operations. |
| Population | Replaces document references with related documents. |

### 6️⃣ Mongoose vs MongoDB
| MongoDB | Mongoose |
|---|---|
| NoSQL database | ODM library |
| Stores actual data | Helps interact with MongoDB |
| Database management system | Runs inside Node.js |
| Stores documents in collections | Defines schemas and models |

## `4` **Tools for sketch data modeling**
There are some tools where you can draw your data modeling and will get the mongoose source code. Some tools are... 

1. Moon modeler
2. eraser.io

| Tool | Best For | Free Option |
|---|---|---|
| [dbdiagram.io](https://dbdiagram.io/?utm_source=chatgpt.com) | Database schema and ER diagrams | Yes |
| [DrawSQL](https://drawsql.app/?utm_source=chatgpt.com) | Visual database modeling | Yes, limited |
| [ERDPlus](https://erdplus.com/?utm_source=chatgpt.com) | ER diagrams | Yes |
| [Lucidchart](https://www.lucidchart.com/?utm_source=chatgpt.com) | Database architecture diagrams | Yes, limited |
| [diagrams.net (Draw.io)](https://app.diagrams.net/?utm_source=chatgpt.com) | Custom database diagrams | Yes |
| [Hackolade](https://hackolade.com/?utm_source=chatgpt.com) | NoSQL data modeling | Limited free option |


**⭐ NOTE:** If you don't have access of any of the tools. You can simply draw and structure data with pen and paper and make the source code manually. 

## `5` **Make a TO-DO app data model from scratch**
When i have to make a TO-DO app backend firs i don't have to concern about how i put data in the app. This is the work of **controller**. Now we will only focusing on the way and structure of storing the data.

### 1️⃣ Start an empty npm project
write the command in the terminal 
```bash
npm init 
```
and after that we will followed the stapes afterword.

### 2️⃣ Install mongoose in project
write the command in the terminal 
```bash
npm install mongoose
```

### 3️⃣ Create a todo folder for data modeling 
we have to create a todo folder for the upcoming folders and files.

### 4️⃣ Make the Entities for the todo app
inside the todo folder we cerate the entity files according to the features of the todo. In our example we will use 3 entity files...
1. user.models.js
2. todo.models.js
3. sub_todo.models.js

**NOTE:** there are 2 conventional methods to name the entity files You can pick any of these but use format in the antiar project `user.model.js` or `user.models.js`  

### 5️⃣ write user entity code
1. `Import mongoose:` First of all we import mongoose features from "mongoose"
2. `Make Schema:` Then we make the **schema**.
3. `Design Modeling` Design the schema according to data modeling. Add fields as an object like structure. Make the field name as the key of the object and the the value would be an another object. And in that object positioned as value can define many properties like **type**, **required**, **unique**, **lowercase**.
4. `timestamps:` mongoose give to two timestamps functionalities **createdAt** **updatedAt**.
5. `Export schema:` export the schema making a model. In the mongoose.model()...model is a method which take two parameters **model name** and **model based on which schema**. There is an interesting thing when the model name goes to MongoDB it automatically becomes plural and in lowercase. "User" becomes "users". And one additional thing to remember is always the export const name and the model name should be same. 

After doing all of this when we connect the MongoDB database with the project. This code code will make the user schema in MongoDB database.

```javascript
import mongoose from "mongoose"

const userSchema = new mongoose.Schema({
    username: {
        type: String,
        required: true,
        unique: true,
        lowercase: true
    },
    email: {
        type: String,
        required: true,
        unique: true,
        lowercase: true
    },
    password: {
        type: String,
        required: [true, "password is required"]
    }
}, {timestamps: true}
)

export const User = mongoose.model("User", userSchema )
```

### 6️⃣ Write todo entity code

**⭐ Make relation between two different schema:** To make relation between field of a schema and another schema model we have to remember 2 things in our mind. <br> 
`first:` It is special type like string and boolean.<br>
`second:`It must have a reference. And the reference is the model name of the other schema.

```javascript
import mongoose from "mongoose"

const todoSchema = new mongoose.Schema({
    content: {
        type: String,
        required: true
    },
    complete: {
        type: Boolean,
        default: false
    },
    createdBy:{
        type: mongoose.Schema.Types.ObjectId,
        ref:"User"
    },
    subTodos: [
       {
        type: mongoose.Schema.Types.ObjectId,
        ref: "SubTodo"
       } 
    ] // Array of sub-todos
}, {timestamps: true})

export const Todo = mongoose.model("Todo", todoSchema)
```

### 7️⃣ Write sub_todo entity code

```javascript
import mongoose from "mongoose";

const subTodoSchema = new mongoose.Schema({
    content: {
        type: String,
        required: true
    },
    complete: {
        type: Boolean,
        default: false
    },
    createdBy: {
        type: mongoose.Schema.Types.ObjectId,
        ref: "User"
    }
}, {timestamps: true});

export const SubTodo = mongoose.model("SubTodo", subTodoSchema);
```

<!-- 15-12-2026 -->