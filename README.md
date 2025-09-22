# Spring Boot CRUD Application

This is a simple CRUD (Create, Read, Update, Delete) application built using Spring Boot. The application allows users to manage items with basic operations.

## Project Structure

```
springboot-crud-app
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── example
│   │   │           └── crud
│   │   │               ├── CrudApplication.java
│   │   │               ├── controller
│   │   │               │   └── ItemController.java
│   │   │               ├── model
│   │   │               │   └── Item.java
│   │   │               ├── repository
│   │   │               │   └── ItemRepository.java
│   │   │               └── service
│   │   │                   └── ItemService.java
│   │   └── resources
│   │       ├── application.properties
│   │       └── README.md
│   └── test
│       └── java
│           └── com
│               └── example
│                   └── crud
│                       └── CrudApplicationTests.java
├── pom.xml
└── README.md
```

## Features

- Create new items
- Retrieve existing items
- Update item details
- Delete items

## Technologies Used

- Spring Boot
- Spring Data JPA
- H2 Database (for in-memory storage)
- Maven

## Getting Started

1. Clone the repository:
   ```
   git clone <repository-url>
   ```

2. Navigate to the project directory:
   ```
   cd springboot-crud-app
   ```

3. Run the application:
   ```
   mvn spring-boot:run
   ```

4. Access the application at `http://localhost:8080`.

## API Endpoints

- `POST /items` - Create a new item
- `GET /items/{id}` - Retrieve an item by ID
- `PUT /items/{id}` - Update an existing item
- `DELETE /items/{id}` - Delete an item by ID

## License

This project is licensed under the MIT License.
