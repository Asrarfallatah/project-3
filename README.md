# 🏦 Banking Management System (Spring Boot)

## 📌 Project Overview
The **Banking Management System** is a **Spring Boot–based backend application** developed during the **Tuwaiq Academy Bootcamp**.  
It simulates a real-world banking environment by managing users, bank accounts, and financial transactions such as **deposits, withdrawals, and transfers** through **RESTful APIs**.

The project focuses on applying **Object-Oriented Programming (OOP)** principles, layered architecture, and service-level validations to enforce business rules and ensure secure and reliable banking operations.

---

## 🎯 Project Objective
The system aims to:
- Manage bank users and their accounts
- Support core banking operations (deposit, withdraw, transfer)
- Enforce balance and transaction rules
- Prevent unauthorized or invalid operations
- Apply clean OOP design and **Spring Boot layered architecture**
- Simulate real backend banking logic

---

## 🧱 System Design & Architecture
The system follows a **layered architecture**:

- **Controller Layer** → Handles HTTP requests and responses  
- **Service Layer** → Contains business logic and validations  
- **Repository Layer** → Manages database access  
- **Model Layer** → Represents system entities  

This structure improves maintainability, scalability, and code clarity.

---

## 👤 User Entity
Each user includes:
- `id`
- `name`
- `role` (User / Admin / Employee)
- `accounts`

Responsibilities:
- Owns one or more bank accounts
- Performs banking operations through API endpoints
- Role is validated before sensitive operations

---

## 💳 Account Entity
Each account includes:
- `accountId`
- `balance`
- `userId`

Responsibilities:
- Stores account balance
- Supports deposit and withdrawal operations
- Participates in money transfer transactions

---

## 🔁 Banking Operations

### 💰 Deposit
- Adds a specified amount to an account balance
- Only **positive values** are allowed

### 💸 Withdraw
- Deducts a specified amount from the account balance
- Operation is denied if the balance is insufficient

### 🔄 Transfer
- Transfers money from one account to another
- Validates:
  - Sender account balance
  - Target account existence
  - Transaction amount correctness

---

## 🔐 Business Rules & Validations
- Withdrawal is denied if balance is insufficient
- Transfer is denied if:
  - Sender has insufficient balance
  - Target account does not exist
- Role-based checks prevent unauthorized actions
- All validations are enforced in the **service layer**

---

## ⚠️ Exception Handling
- Custom exceptions are used to handle:
  - Invalid account operations
  - Insufficient balance
  - Unauthorized actions
- Ensures system stability and meaningful error responses

---

## 🧪 Application Flow
1. Users are created and assigned bank accounts
2. Initial balances are set
3. Deposit operations update account balances
4. Withdrawals validate balance availability
5. Transfers move funds between accounts securely
6. Invalid operations are caught and handled gracefully

---

## 🛠 Technologies Used
- Java
- Spring Boot
- RESTful APIs
- Spring Data JPA
- Object-Oriented Programming (OOP)
- Exception Handling
- Postman (API testing)

---

## 📚 Learning Outcomes
Through this project, I learned how to:
- Build a backend banking system using Spring Boot
- Apply OOP principles in real-world applications
- Implement secure financial transaction logic
- Handle errors using custom exceptions
- Design clean, maintainable, and scalable backend code
- Structure applications using layered architecture

---

## 👨‍💻 Developed By
**Asrar Fallatah**
