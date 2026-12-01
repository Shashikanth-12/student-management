# Student Management System

A REST API for managing student records and the courses associated with each student. The application is built with Java 21, Spring Boot, Spring Data JPA, Spring Security, and MySQL.

## Features

- Create, view, update, and delete student records
- Find students by ID, exact name, partial name, or email
- Retrieve students with pagination
- Retrieve students sorted by name
- View all courses
- Add a course to a student
- Validate student names and email addresses
- Return field-level validation errors
- Protect API endpoints with HTTP Basic Authentication

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 21 | Programming language |
| Spring Boot 4.1.1 | Application framework |
| Spring Web MVC | REST API endpoints |
| Spring Data JPA / Hibernate | Database persistence |
| MySQL | Relational database |
| Spring Security | HTTP Basic Authentication |
| Jakarta Bean Validation | Request validation |
| Maven | Build and dependency management |

## Prerequisites

Install the following before running the application:

- JDK 21
- MySQL Server
- Git (optional)

## Project Structure

```text
student-management/
├── src/
│   ├── main/
│   │   ├── java/com/example/ucs067/studentmanagement/
│   │   │   ├── config/
│   │   │   │   └── SecurityConfig.java
│   │   │   ├── controller/
│   │   │   │   └── HelloController.java
│   │   │   ├── exception/
│   │   │   │   └── GlobalExceptionHandler.java
│   │   │   ├── repository/
│   │   │   │   ├── CourseRepository.java
│   │   │   │   └── StudentRepository.java
│   │   │   ├── Course.java
│   │   │   ├── Student.java
│   │   │   └── StudentManagementApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── .mvn/
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## Setup and Installation

### 1. Get the project

If you are using Git:

```bash
git clone <repository-url>
cd student-management
```

Alternatively, extract the project ZIP file and open the `student-management` folder in your IDE.

### 2. Create the MySQL database

Open MySQL Workbench or the MySQL command line and execute:

```sql
CREATE DATABASE studentdb;
```

### 3. Configure environment variables

The application reads database and login credentials from environment variables. Set the following values before starting it:

| Variable | Example value | Description |
|---|---|---|
| `DB_URL` | `jdbc:mysql://localhost:3306/studentdb` | MySQL connection URL |
| `DB_USERNAME` | `root` | MySQL username |
| `DB_PASSWORD` | `your_mysql_password` | MySQL password |
| `APP_USERNAME` | `admin` | Username for API authentication |
| `APP_PASSWORD` | `your_app_password` | Password for API authentication |

**Windows PowerShell:**

```powershell
$env:DB_URL="jdbc:mysql://localhost:3306/studentdb"
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_mysql_password"
$env:APP_USERNAME="admin"
$env:APP_PASSWORD="your_app_password"
```

**macOS / Linux (bash):**

```bash
export DB_URL="jdbc:mysql://localhost:3306/studentdb"
export DB_USERNAME="root"
export DB_PASSWORD="your_mysql_password"
export APP_USERNAME="admin"
export APP_PASSWORD="your_app_password"
```

Replace the example values with your own credentials. Do not commit real passwords or other secrets to Git.

### 4. Run the application

The project includes the Maven Wrapper, so a separate Maven installation is not required.

**Windows:**

```powershell
.\mvnw.cmd spring-boot:run
```

**macOS / Linux:**

```bash
./mvnw spring-boot:run
```

The server runs on:

```text
http://localhost:8081
```

The application uses Hibernate `ddl-auto=update` to update the database schema based on the entity mappings.

## API Documentation

Base URL: `http://localhost:8081`

| HTTP Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/hello` | Returns a welcome message | Not required |
| GET | `/student` | Returns a sample student object | Required |
| GET | `/students` | Returns all students | Required |
| POST | `/students` | Creates a student | Required |
| GET | `/students/{id}` | Returns a student by ID | Required |
| PUT | `/students/{id}` | Updates a student | Required |
| DELETE | `/students/{id}` | Deletes a student | Required |
| GET | `/students/search/name/{name}` | Searches by exact name | Required |
| GET | `/students/search/name/contains/{keyword}` | Searches names containing a keyword | Required |
| GET | `/students/search/email/{email}` | Searches by email | Required |
| GET | `/students/page` | Returns a paginated student list | Required |
| GET | `/students/sort/name` | Returns students sorted by name | Required |
| GET | `/courses` | Returns all courses | Required |
| POST | `/students/{studentId}/courses` | Adds a course to a student | Required |

All endpoints other than `GET /hello` require HTTP Basic Authentication. Use the `APP_USERNAME` and `APP_PASSWORD` values configured above.

### Example requests

The following examples use `curl`. Add `-u "$APP_USERNAME:$APP_PASSWORD"` to protected requests. In PowerShell, replace the environment-variable references as appropriate.

**Create a student**

```bash
curl -u "$APP_USERNAME:$APP_PASSWORD" \
  -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Rahul","email":"rahul@example.com"}'
```

**Get all students**

```bash
curl -u "$APP_USERNAME:$APP_PASSWORD" http://localhost:8081/students
```

**Get a student by ID**

```bash
curl -u "$APP_USERNAME:$APP_PASSWORD" http://localhost:8081/students/1
```

**Update a student**

```bash
curl -u "$APP_USERNAME:$APP_PASSWORD" \
  -X PUT http://localhost:8081/students/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Rahul Sharma","email":"rahul.sharma@example.com"}'
```

**Delete a student**

```bash
curl -u "$APP_USERNAME:$APP_PASSWORD" \
  -X DELETE http://localhost:8081/students/1
```

**Add a course to a student**

```bash
curl -u "$APP_USERNAME:$APP_PASSWORD" \
  -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d '{"courseName":"Database Management Systems","credits":4}'
```

**Search students by partial name**

```bash
curl -u "$APP_USERNAME:$APP_PASSWORD" \
  http://localhost:8081/students/search/name/contains/Rah
```

**Get a page of students**

```bash
curl -u "$APP_USERNAME:$APP_PASSWORD" \
  "http://localhost:8081/students/page?page=0&size=5"
```

## Data Model

### Student

A student record contains:

- `id` — automatically generated identifier
- `name` — student name; cannot be blank
- `email` — student email; cannot be blank and must have a valid email format
- `courses` — courses associated with the student

### Course

A course record contains:

- `id` — automatically generated identifier
- `courseName` — course name
- `credits` — course credit value
- `student` — the student associated with the course

The relationship is one-to-many: one student can have multiple courses.

## Validation and Error Handling

- Student names must not be blank.
- Student emails must not be blank and must have a valid email format.
- Invalid student request data returns `400 Bad Request` with field-level validation messages.
- A student ID that does not exist returns `404 Not Found` for the get, update, and delete operations.

## Running Tests

**Windows:**

```powershell
.\mvnw.cmd test
```

**macOS / Linux:**

```bash
./mvnw test
```

## License

See the `LICENSE` file included in this repository.
