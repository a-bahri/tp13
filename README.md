# 🏦 TP13 - Banking Account Management API

A Spring Boot application providing SOAP Web Services for managing bank accounts using Apache CXF.

---

## 📋 Table of Contents

- [Features](#features)
- [API Endpoints](#api-endpoints)
- [Screenshots](#screenshots)
- [Technologies](#technologies)

---

## ✨ Features

This application provides complete account management functionality with four main operations:

- ✅ Create new bank accounts
- ❌ Delete existing accounts
- 🔍 Retrieve accounts by ID
- 📊 List all accounts

---

## 🔌 API Endpoints

### 1. Create Account (`createCompte`)

Create a new bank account with the specified details.

<div align="center">

![Create Account](screens/img.png)

</div>

---

### 2. Delete Account (`deleteCompte`)

Remove an existing bank account from the system.

<div align="center">

![Delete Account](screens/img_1.png)

</div>

---

### 3. Get Account by ID (`getCompteById`)

Retrieve a specific account using its unique identifier.

<div align="center">

![Get Account by ID](screens/img_2.png)

</div>

---

### 4. Get All Accounts (`getComptes`)

Retrieve a list of all accounts in the system.

<div align="center">

![Get All Accounts](screens/img_3.png)

</div>

---

## 🛠️ Technologies

- **Framework**: Spring Boot 3.5.8
- **Java Version**: 17
- **Web Services**: Apache CXF (SOAP)
- **Build Tool**: Maven
- **Server**: Embedded Tomcat

---

## 📦 Project Structure

```
├── src/main/java/com/example/demo/
│   ├── entities/           # Data models (Compte, TypeCompte)
│   ├── repositories/       # Data access layer
│   ├── ws/                 # SOAP Web Services
│   ├── config/             # CXF Configuration
│   └── Tp13Application.java
├── src/main/resources/
│   └── application.properties
└── pom.xml
```

---
