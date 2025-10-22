# Product Catalog API

A Spring Boot REST API for managing products. This project allows you to **create, read, update, and delete (CRUD) products** with basic fields like name, price, and category.

## Features
- RESTful endpoints for CRUD operations
- In-memory H2 database for development/testing
- JSON request and response format
- Easily testable using Postman or curl

## Tech Stack
- Java 25
- Spring Boot 3
- Maven
- H2 Database

## API Endpoints
| Method | Endpoint | Description |
|--------|---------|-------------|
| GET | `/api/products` | Get all products |
| GET | `/api/products/{id}` | Get a product by ID |
| POST | `/api/products` | Create a new product |
| PUT | `/api/products/{id}` | Update an existing product |
| DELETE | `/api/products/{id}` | Delete a product |

## Getting Started

1. **Clone the repository**
```bash
git clone https://github.com/AmitRzk77/Product-Catalog---Java-Api.git
cd Product-Catalog---Java-Api
