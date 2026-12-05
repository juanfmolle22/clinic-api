# clinic-api

REST API for medical appointment management, built with Java 21 and Spring Boot.

## Tech stack
- Java 21
- Spring Boot 4 (Web, Data JPA, Validation)
- PostgreSQL 17 (Docker)
- Maven

## Run locally

1. Start the database:
   docker run --name clinic-db -e POSTGRES_DB=clinic -e POSTGRES_USER=clinic -e POSTGRES_PASSWORD=clinic -p 5432:5432 -d postgres:17
2. Run the application:
   ./mvnw spring-boot:run
3. Check it works:
   GET http://localhost:8080/health → {"status":"UP"}

## Roadmap
- [x] Project setup + PostgreSQL connection
- [x] Health endpoint
- [ ] Patients and doctors CRUD
- [ ] Appointments with overlap validation
- [ ] Global error handling
- [ ] Unit and integration tests