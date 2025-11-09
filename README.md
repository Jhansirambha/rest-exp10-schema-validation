# 🧪 REST API Experiment 10 — Mongoose Schema Validation (Required Fields, Email Format)

## 📘 Objective
To implement **data validation** in Mongoose schemas such as **required fields**, **unique values**, and **email format validation** before saving data into MongoDB.

---

## 🧠 Learning Outcomes
- Understand Mongoose schema validation features.  
- Validate input fields like name, email, and age before saving.  
- Return proper error messages for invalid inputs.  
- Ensure consistent and clean data stored in the database.

---

## ⚙️ Tools & Technologies
- **Node.js**
- **Express.js**
- **MongoDB / Mongoose**
- **dotenv**
- **Postman**
- **VS Code**

---

## 🏗️ Folder Structure
rest-exp10-schema-validation/
│
├── server.js
├── models/
│ └── User.js
├── routes/
│ └── userRoutes.js
├── middleware/
│ └── errorHandler.js
├── .env
├── .env.example
├── package.json
└── README.md

---

## 🚀 Setup Instructions
```bash
# Step 1: Initialize Node project
npm init -y

# Step 2: Install dependencies
npm install express mongoose dotenv

# Step 3: Create folders
mkdir models routes middleware
touch server.js models/User.js routes/userRoutes.js middleware/errorHandler.js .env .env.example

# Step 4: Run the server
node server.js
```
## output
<img width="1070" height="721" alt="rest_10 (4)" src="https://github.com/user-attachments/assets/dadb2661-1135-4434-b79d-8af2a8a5db3d" />
<img width="1067" height="721" alt="rest_10 (3)" src="https://github.com/user-attachments/assets/3d4c1575-8719-48f9-b7d9-64fa005fbde9" />
<img width="1071" height="732" alt="rest_10 (2)" src="https://github.com/user-attachments/assets/7bff9c68-886f-44ff-af91-a3e5d84d0638" />
<img width="1079" height="792" alt="rest_10 (1)" src="https://github.com/user-attachments/assets/53a95f2d-893f-47e1-bd04-2bcc7e7c9e90" />
<img width="1078" height="709" alt="rest_10 (5)" src="https://github.com/user-attachments/assets/8cea984e-2c31-401b-8bf0-0bd1dfb5db80" />






