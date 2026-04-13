# Online Banking System (Hackathon Project)

## Project Overview

This project is a simplified Online Banking System developed as part of the HCL Hackathon.
It demonstrates core banking functionalities such as user authentication, account management, and secure fund transfers using a modular and scalable architecture.

---

## Architecture

We implemented a 3-tier architecture:

* Frontend → User interaction (UI/Client)
* Backend (FastAPI) → API layer and business logic
* Database (Relational DB) → Data storage (Users, Accounts, Transactions)

### Flow

1. User interacts with the system
2. Request is sent to backend APIs
3. Backend processes logic via service layer
4. Data is stored/retrieved from database
5. Response is returned to user

---

## Tech Stack

  Backend: Python (FastAPI)
  Database: SQLite / PostgreSQL
  Authentication: JWT (JSON Web Token)
  Tools: VS Code, Postman

---

## Database Design

### Key Tables:

  Users → Stores user details
  Accounts → Stores account and balance
  Transactions → Records fund transfers

### Design Highlights:

  One user can have multiple accounts
  Transactions store both sender and receiver
  Ensures data consistency and traceability

---

## Core Features

### Authentication

  User registration and login
  JWT-based secure session handling

### Account Management

  Create account
  View balance

### Fund Transfer

  Transfer money between accounts
  Balance validation before transfer
  Transaction recording

### Security Features

  Password hashing
  OTP simulation
  Basic fraud detection (rule-based)

---

## Project Structure

```text
backend/
│
├── app/
│   ├── routes/
│   ├── services/
│   ├── models/
│   ├── schemas/
│   ├── utils/
│   ├── dependencies/
│   ├── constants/
```

---

## My Contribution

Name: Shaik Roshan

I was responsible for designing and implementing the API layer and business logic, specifically:

### Routes (API Layer)

  auth_routes.py → Authentication APIs
  account_routes.py → Account operations
  transaction_routes.py → Fund transfer APIs
  admin_routes.py → Admin functionalities

### Services (Business Logic Layer)

  auth_service.py → Login and registration logic
  account_service.py → Account creation and balance handling
  transaction_service.py → Secure fund transfer logic
  admin_service.py → Transaction monitoring

### Key Responsibilities:

  Implemented RESTful APIs
  Designed business logic for transactions
  Added validation (balance check, transfer rules)
  Ensured modular and clean architecture

---

## Key Concepts Used

  REST API design
  Separation of concerns (Routes vs Services)
  Validation and error handling
  Modular backend architecture

---

## Future Enhancements

Real-time transaction notifications
Advanced fraud detection using ML
Multi-user authentication system
Cloud deployment (AWS/GCP)

---

## Conclusion

This project demonstrates a scalable and modular approach to building a banking system with secure transaction handling and clean architecture design.

Developed as part of HCL Hackathon by Team
