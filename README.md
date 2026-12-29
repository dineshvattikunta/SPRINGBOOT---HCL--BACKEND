
# Spring Boot – Product Management API

A RESTful backend application developed as part of my HCL Java Full Stack Development training using Spring Boot and MySQL.

## Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Postman

## Features

- REST API development
- Complete CRUD operations
- MySQL database integration
- Input validation
- Custom and global exception handling
- Structured error responses
- Environment-based database configuration

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/products` | Get all products |
| GET | `/products/{id}` | Get product by ID |
| POST | `/products` | Create a product |
| PUT | `/products/{id}` | Update a product |
| PATCH | `/products/{id}` | Partially update a product |
| DELETE | `/products/{id}` | Delete a product |

## Running the Application

Configure MySQL and set the `DB_PASSWORD` environment variable.

```bash
cd SpringBoot
./mvnw spring-boot:run
```

The application runs at `http://localhost:8080`.

## Author

**Vattikunta Dinesh Chowdary**

