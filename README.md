# Student Management (Spring Boot Lab Experiments 3–9)

A single, complete Spring Boot REST API project combining Lab Experiments 3 through 9.

## Features Implemented

- **Experiment 3 — CRUD REST API**: `Student` model and `GET`, `POST`, `PUT`, `DELETE` endpoints on `/students`.
- **Experiment 4 — MySQL & Spring Data JPA**: Persistent storage in MySQL (`studentdb`), `Student` JPA entity mapped to `students` table, and `StudentRepository`.
- **Experiment 5 — Derived Queries, Pagination & Sorting**:
  - `GET /students/search/name/{name}`
  - `GET /students/search/name/contains/{keyword}`
  - `GET /students/search/email/{email}`
  - `GET /students/page?page=0&size=2`
  - `GET /students/sort/name`
- **Experiment 6 — One-to-Many Relationship (`Student` ↔ `Course`)**:
  - `Course` entity and `CourseRepository`
  - `@OneToMany` / `@ManyToOne` with `@JsonManagedReference` / `@JsonBackReference`
  - `GET /courses` and `POST /students/{studentId}/courses`
- **Experiment 7 — Validation & Centralized Exception Handling**:
  - Bean Validation (`@NotBlank`, `@Email`) on `Student` with `@Valid` on `POST` and `PUT`
  - `GlobalExceptionHandler` (`@RestControllerAdvice`) returning `400 Bad Request` field error maps
- **Experiment 8 — Automated Testing**:
  - Auto-increment `Integer id` on `Student`
  - `MockMvc` integration tests in `StudentManagementApplicationTests`
- **Experiment 9 — Spring Security (HTTP Basic Auth)**:
  - `SecurityConfig` allowing public access to `GET /hello` and requiring authentication for all other endpoints
  - Configured demo credentials: `admin` / `admin123`

## Setup & Running

1. Create the MySQL database:
   ```sql
   CREATE DATABASE studentdb;
   ```
2. Set your MySQL password via environment variable `MYSQL_PASSWORD` or update `spring.datasource.password` in `src/main/resources/application.properties`.
3. Run `StudentManagementApplication` (listens on port `8081`).
4. Example requests:
   - Public endpoint: `curl -i http://localhost:8081/hello`
   - Protected endpoint: `curl -i -u admin:admin123 http://localhost:8081/students`
