# Student & Course Management System (Spring Boot)

A complete Spring Boot REST API project combining **Lab Experiments 3 through 9** (`com.example.ucs067:student-management`) for managing students, course enrollments, derived search queries, pagination, sorting, input validation, centralized exception handling, and HTTP Basic authentication backed by MySQL.

## Tech Stack

- **Java:** 21
- **Framework:** Spring Boot `4.0.0` (`spring-boot-starter-webmvc`)
- **Persistence:** Spring Data JPA (`spring-boot-starter-data-jpa`) + MySQL (`mysql-connector-j`)
- **Validation:** Jakarta Bean Validation (`spring-boot-starter-validation`)
- **Security:** Spring Security (`spring-boot-starter-security`)
- **Testing:** Spring Boot WebMVC Test (`spring-boot-starter-webmvc-test`, JUnit 5, `MockMvc`)
- **Build Tool:** Maven Wrapper (`./mvnw` / `mvnw.cmd`)

## Lab Experiments Covered

1. **Experiment 3 — CRUD REST API:** `Student` domain model and `GET`, `POST`, `PUT`, `DELETE` endpoints on `/students`.
2. **Experiment 4 — MySQL & Spring Data JPA:** Persistent storage in MySQL (`studentdb`), `Student` JPA `@Entity` mapped to `students`, and `StudentRepository` (`JpaRepository<Student, Integer>`).
3. **Experiment 5 — Derived Queries, Pagination & Sorting:**
   - Exact name, substring (`Containing`), and email derived query methods in `StudentRepository`
   - `Pageable` pagination (`/students/page`) and `Sort.by("name")` sorting (`/students/sort/name`)
4. **Experiment 6 — One-to-Many Relationship (`Student` ↔ `Course`):**
   - `Course` entity (`@ManyToOne`) and `CourseRepository`
   - `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)` on `Student`
   - `@JsonManagedReference` / `@JsonBackReference` to prevent infinite JSON recursion
   - `GET /courses` and `POST /students/{studentId}/courses`
5. **Experiment 7 — Validation & Centralized Exception Handling:**
   - `@NotBlank` and `@Email` constraints on `Student` with `@Valid` on `POST /students` and `PUT /students/{id}`
   - `GlobalExceptionHandler` (`@RestControllerAdvice`) handling `MethodArgumentNotValidException` and returning `400 Bad Request` field error maps
6. **Experiment 8 — Auto-Increment ID & Automated Testing:**
   - `GenerationType.IDENTITY` on `Student.id` (`Integer`)
   - `MockMvc` integration tests in `StudentManagementApplicationTests`
7. **Experiment 9 — HTTP Basic Authentication:**
   - `SecurityConfig` (`SecurityFilterChain`) leaving `GET /hello` public and requiring authentication on all other endpoints
   - Configured demo credentials: `admin` / `admin123`

## Project Structure

```text
student-management/
├── pom.xml
├── mvnw / mvnw.cmd
├── .mvn/wrapper/
└── src/
    ├── main/
    │   ├── java/com/example/ucs067/studentmanagement/
    │   │   ├── StudentManagementApplication.java
    │   │   ├── Student.java
    │   │   ├── Course.java
    │   │   ├── config/
    │   │   │   └── SecurityConfig.java
    │   │   ├── controller/
    │   │   │   └── HelloController.java
    │   │   ├── exception/
    │   │   │   └── GlobalExceptionHandler.java
    │   │   └── repository/
    │   │       ├── StudentRepository.java
    │   │       └── CourseRepository.java
    │   └── resources/
    │       └── application.properties
    └── test/
        └── java/com/example/ucs067/studentmanagement/
            └── StudentManagementApplicationTests.java
```

## Setup & Running Locally

### Prerequisites
- **Java JDK 21+**
- **MySQL 8.x** running on `localhost:3306`

### 1. Create the Database
```sql
CREATE DATABASE IF NOT EXISTS studentdb;
```

### 2. Configure Database Password
Set the `MYSQL_PASSWORD` environment variable (or update `spring.datasource.password` locally in `src/main/resources/application.properties`):

```powershell
$env:MYSQL_PASSWORD="your-mysql-password"
```

### 3. Run the Application
```bash
# Linux/macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```
The server starts on **`http://localhost:8081`**.

### 4. Run Automated Tests
Ensure MySQL is running with `studentdb` and `MYSQL_PASSWORD` set, then run:
```bash
# Linux/macOS
./mvnw test

# Windows
mvnw.cmd test
```

## API Endpoints

All endpoints except `GET /hello` require HTTP Basic Authentication (`admin` / `admin123`).

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/hello` | Public | Public greeting endpoint (`"Hello, Spring Boot!"`) |
| `GET` | `/student` | Required | Sample `Student` JSON object |
| `GET` | `/students` | Required | Retrieve all students and their enrolled courses |
| `GET` | `/students/{id}` | Required | Retrieve a student by ID (`404` if not found) |
| `POST` | `/students` | Required | Create a new student (`@Valid` enforced) |
| `PUT` | `/students/{id}` | Required | Update a student's `name` and `email` (`@Valid` enforced) |
| `DELETE` | `/students/{id}` | Required | Delete a student by ID (`404` if not found) |
| `GET` | `/students/search/name/{name}` | Required | Find students by exact name |
| `GET` | `/students/search/name/contains/{keyword}` | Required | Find students whose name contains `keyword` |
| `GET` | `/students/search/email/{email}` | Required | Find students by email |
| `GET` | `/students/page?page=0&size=2` | Required | Paginated student list (`Pageable`) |
| `GET` | `/students/sort/name` | Required | Students sorted alphabetically by `name` |
| `GET` | `/courses` | Required | Retrieve all courses |
| `POST` | `/students/{studentId}/courses` | Required | Assign a new course to student `{studentId}` |

### Sample `curl` Commands

```bash
# Public endpoint (200 OK)
curl -i http://localhost:8081/hello

# Unauthenticated request to protected endpoint (401 Unauthorized)
curl -i http://localhost:8081/students

# List all students (200 OK)
curl -i -u admin:admin123 http://localhost:8081/students

# Create a student (200 OK)
curl -i -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Karan Verma","email":"karan@example.com"}'

# Validation error handling (400 Bad Request)
curl -i -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"name":"","email":"not-an-email"}'

# Enroll student #1 in a course
curl -i -u admin:admin123 -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d '{"courseName":"Enterprise Java","credits":4}'

# Search, paginate, and sort
curl -i -u admin:admin123 http://localhost:8081/students/search/name/Rahul
curl -i -u admin:admin123 "http://localhost:8081/students/page?page=0&size=2"
curl -i -u admin:admin123 http://localhost:8081/students/sort/name

# Update and delete student #1
curl -i -u admin:admin123 -X PUT http://localhost:8081/students/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Rahul Sharma","email":"rahul.sharma@example.com"}'

curl -i -u admin:admin123 -X DELETE http://localhost:8081/students/1
```
