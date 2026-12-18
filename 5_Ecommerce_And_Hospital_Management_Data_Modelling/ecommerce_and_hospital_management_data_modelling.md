# **5** E-commerce And Hospital Management Data Modelling

## `1` **E-commerce App data modeling**

### Create folders and files 
First of all we create a folder named ecommerce where we put all our entity files. In this project we will use 4 entity files in javascript.
1. user.models.js
2. category.models.js
3. product.models.js 
4. order.models.js

### Code of user.models.js entity

```javascript
import mongoose from "mongoose"

const userSchema = new mongoose.Schema({
    username:{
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
        required: true
    }
}, {timestamps: true})

export const User = mongoose.model("User", userSchema)
```

 ### Code of category.models.js entity

 ```javascript
import mongoose from "mongoose"

const categorySchema = new mongoose.Schema({
    name: {
        type: String,
        required: true
    }
}, {timestamps: true})

export const Category = mongoose.model("Category", categorySchema)
```

### Code of product.models.js entity

`1` **About Image:** 

 As MongoDB is a strong database you can store images in **buffer** formate. But you should not put images in your server database as it make the database heavy. Instead doing that we store our images, Pdf in a different folder in a server or a third party service and put the public url in the database. (Example of third party service are Cloudinary , AWS SDK )

 You can also show different formate of a image giving an array of img urls.

 ```javascript
import mongoose from "mongoose"

const productSchema = new mongoose.Schema({
    description: {
        required: true,
        type: String
    },
    name: {
        required: true,
        type: String
    },
    productImage: {
        type: String
    },
    price: {
        type: Number,
        default: 0
    },
    stock: {
        type: Number,
        default: 0
    },
    category: {
        type: mongoose.Schema.Types.ObjectId,
        ref: "category",
        required: true
    },
    owner:{
        type: mongoose.Schema.Types.ObjectId,
        tef: "User"
    }
}, { timestamps: true })

export const Product = mongoose.model("Product", productSchema);
 ```

### Code of order.models.js entity

`1` **Quantity Of the product:**

To track quantity of the product we have to make a new schema and give that reference to the main orderSchema.

`2` **enum**

In Mongoose, enum is a validation property that restricts a field to a predefined set of allowed values.It ensures that a field can only accept specific values instead of allowing any arbitrary input.

```javascript
import mongoose from "mongoose"

const orderItemSchema = new mongoose.Schema({
    productId: {
        type: mongoose.Schema.Types.ObjectId,
        ref: "product"
    },
    quantity: {
        type: Number,
        required: true
    }
})

const orderSchema = new mongoose.Schema({
    orderPrice: {
        type: Number,
        required: true
    },
    customer: {
        type: mongoose.Schema.Types.ObjectId,
        ref: "User"
    },
    orderItems: {
        type: [orderItemSchema]
    },
    address: {
        type: String,
        required: true 
    },
    status: {
        type: String,
        enum: ["PENDING", "CANCELLED", "DELIVERED"],
        default: "PENDING"
    }
}, {timestamps: true})

export const Order = mongoose.model("Order", orderSchema)
```

## `2` **Hospital Management System data modeling**

### 1️⃣ Create folders and files 
First of all we create a folder named hospital_management where we put all our entity files. In this project we will use 4 entity files in javascript.
1. doctor.models.js
2. patient.models.js
3. hospital.models.js 
4. medical_record.models.js

### 2️⃣ Code of doctor.models.js entity

```javascript
import mongoose from "mongoose"

const doctorSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true
    },
    salary: {
        type: String,
        required: true
    },
    qualification: {
        type: String,
        required: true
    },
    experienceInYears: {
        type: Number,
        default: 0
    },
    worksInHospitals: [
        {
            type: mongoose.Schema.Types.ObjectId,
            ref: 'Hospital'
        },
    ]
}, { timestamps: true })

export const Doctor = mongoose.model("Doctor", doctorSchema)
```


### 3️⃣ Code of patient.models.js entity

```javascript
import mongoose from "mongoose"

const patientSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true
    },
    diagnosedWith: {
        type: String,
        required: true
    },
    address: {
        type: String,
        required: true
    },
    age: {
        type: Number,
        required: true
    },
    bloodGroup: {
        type: String,
        required: true
    },
    gender: {
        type: String,
        enum: ["M", "F", "O"],
        required: true
    },
    admittedIn: {
        type: mongoose.Schema.Types.ObjectId,
        ref: "Hospital"
    }
}, {timestamps: true})

export const Patient = mongoose.model("Patient", patientSchema)
```


### 4️⃣ Code of hospital.models.js entity

```javascript
import mongoose from "mongoose"

const hospitalSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true
    },
    addressLine1: {
        type: String,
        required: true
    },
    addressLine2: {
        type: String,
        required: true
    },
    city: {
        type: String,
        required: true
    },
    pinCode: {
        type: String,
        required: true
    },
    specializedIn: [
        {
            type: String
        }
    ]
}, {timestamps: true})

export const Hospital = mongoose.model("Hospital", hospitalSchema)
```


### 5️⃣ Code of medical_record.models.js entity

```javascript
import mongoose from "mongoose"

const medicalRecordSchema = new mongoose.Schema({}, {timestamps: true})

export const MedicalRecord = mongoose.model("MedicalRecord", medicalRecordSchema)
```

<-- 18-12-2026 -->