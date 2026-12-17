# Crate Tracking & Inventory Management System

A full-stack application designed to manage crate inventory, farmer and customer transactions, and pending crate balances for a fruit trading business.

The system helps businesses maintain crate records, track incoming and outgoing transactions, and monitor inventory through a centralized dashboard.

## Project Overview

The Crate Tracking System provides a digital solution for managing reusable crates distributed to farmers and customers.

Instead of maintaining manual records, users can manage crate transactions, monitor available stock, and view individual farmer and customer ledgers.

## Key Features

### 1. Dashboard
- View total crates available in the shop.
- Monitor crates currently with farmers.
- Monitor crates currently with customers.
- View recent crate transactions.
- Access quick actions for crate IN and crate OUT operations.

### 2. Farmer Management
- Add and manage farmer records.
- View farmer details.
- Search farmers by name or village.
- Track pending crate balances.
- View individual farmer transaction ledgers.

### 3. Customer Management
- Add and manage customer records.
- Search customers by name or address.
- Monitor crates currently with customers.
- View individual customer transaction ledgers.

### 4. Crate Transaction Management
- Record crate OUT transactions.
- Record crate IN / return transactions.
- Select farmers or customers for transactions.
- Enter transaction quantities and dates.
- Track transaction history.

### 5. Inventory Management
- Record new stock entries.
- Monitor available crate inventory.
- Track crate movement between the shop, farmers, and customers.

### 6. Ledger Management
- View individual farmer and customer ledgers.
- Monitor current pending crate balances.
- View transaction history with running balances.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Angular 17, Ionic |
| Programming Languages | TypeScript, Java, JavaScript |
| UI | HTML5, CSS3, Bootstrap |
| Backend | Java, Spring Boot |
| Database | PostgreSQL |
| API Communication | REST APIs |
| Microservices Infrastructure | Spring Cloud Gateway, Eureka |
| Messaging | RabbitMQ |
| Development Tools | Git, GitHub, Postman |

## Project Architecture

The application follows a frontend-backend architecture with backend services organized into separate modules.

### Frontend
- Angular 17
- Ionic UI components
- REST API integration

### Backend Services
- `crate-management` – Crate-related business operations.
- `inventory-service` – Inventory and balance management.
- `api-gateway` – API Gateway for routing requests.
- `service-registry` – Eureka service discovery.
- `notification` – Notification service module.

### Database
- PostgreSQL

## Repository Structure

```text
Crate-Tracking/
│
├── crate-management/
├── inventory-service/
├── api-gateway/
├── service-registry/
├── notification/
│
├── khataBook/
│   └── Frontend application
│
└── README.md
```

## Local Setup and Installation

This project is currently configured for local development.

### Prerequisites

Install the following tools:

- Node.js and npm
- Angular CLI
- Ionic CLI
- Java JDK 17
- Maven
- PostgreSQL
- RabbitMQ (if running the messaging functionality)

### 1. Clone the Repository

```bash
git clone https://github.com/saklenShaikh01/Crate-Tracking.git

cd Crate-Tracking
```

### 2. Configure PostgreSQL

- Create a PostgreSQL database.
- Configure the database URL, username, and password in the relevant Spring Boot application configuration files.
- Use your own local database credentials.
- Do not commit passwords or secret configuration values.

### 3. Start Backend Services

Configure each Spring Boot service and start the required services in the appropriate order.

For Windows:

```bash
mvnw.cmd spring-boot:run
```

For Linux/macOS:

```bash
./mvnw spring-boot:run
```

If Maven Wrapper is not included, use Maven installed on your system.

### 4. Start the Frontend

Navigate to the frontend directory:

```bash
cd khataBook
```

Install dependencies:

```bash
npm install
```

Start the application:

```bash
ionic serve
```



Suggested screenshots:

1. Dashboard
2. Crate OUT Transaction
3. Crate IN Transaction
4. Farmers List
5. Customers List
6. Farmer / Customer Ledger
7. Inventory Stock Entry


## Current Project Status

- Frontend: Developed using Angular 17 and Ionic.
- Backend: Developed using Java and Spring Boot.
- Database: PostgreSQL.
- API Integration: REST API integration implemented.
- Authentication: Not implemented currently.
- Deployment: Localhost development environment.
- Project Type: Personal Full-Stack Development Project.

## Future Improvements

- User authentication and role-based access.
- Automated SMS notifications and reminders.
- Advanced inventory and transaction reports.
- Improved reporting and analytics.
- Cloud deployment.

## Author

**Saklen Shaikh**

Angular Frontend Developer | Full-Stack Development

- GitHub: https://github.com/saklenShaikh01

---

*This project was independently developed as a practical business management solution using Angular, Java Spring Boot, and PostgreSQL.*
