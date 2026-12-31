# Practice Project: TaskManager

## 1. Your assignment

Build a REST API for organizing tasks into projects. A client creates a project, adds tasks to it, moves them through statuses and finds tasks by filtering. Data is stored in PostgreSQL.

You design and write all the code: entities, DTOs, repositories, services, controllers, error handling and tests.

### Technology requirements

- Java 21 or newer, Maven, Spring Boot
- Spring Web, Spring Data JPA, Bean Validation
- PostgreSQL
- JUnit, Mockito and MockMvc for tests
- Spring Security and a frontend are out of scope

## 2. Setup

Generate the project at start.spring.io with these dependencies: Spring Web, Spring Data JPA, PostgreSQL Driver, Validation and Spring Boot DevTools.

Create a database named `taskmanager`, then add to `application.properties`:

```properties
spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/taskmanager}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.open-in-view=false
```

Set `DB_USERNAME` and `DB_PASSWORD` as environment variables. Never commit real credentials.

Run the application with `./mvnw spring-boot:run` and the tests with `./mvnw test`. The API is available at `http://localhost:8080`.

## 3. Domain model

```mermaid
classDiagram
    class Project {
        +Long id
        +String name
        +String description
        +LocalDateTime createdAt
    }
    class Task {
        +Long id
        +String title
        +String description
        +TaskStatus status
        +Priority priority
        +LocalDate dueDate
        +LocalDateTime createdAt
    }
    class Tag {
        +Long id
        +String name
    }
    Project "1" *-- "0..*" Task : contains
    Task "0..*" --> "0..*" Tag : labelled
```

- `TaskStatus`: `TODO`, `IN_PROGRESS`, `DONE`
- `Priority`: `LOW`, `MEDIUM`, `HIGH`

## 4. Architecture

Use three layers: Controller → Service → Repository.

- Controllers handle HTTP, validate requests and return DTOs. They never call repositories.
- Services hold business rules and transaction boundaries.
- Repositories are Spring Data JPA interfaces.
- Entities are never returned from controllers.

Suggested packages under your base package: `controller`, `service`, `repository`, `model`, `dto`, `exception`.

## 5. Service contracts

```java
public interface ProjectService {
    ProjectResponse create(ProjectRequest request);
    List<ProjectResponse> findAll();
    ProjectResponse getById(long projectId);
    ProjectResponse update(long projectId, ProjectRequest request);
    void delete(long projectId);
}

public interface TaskService {
    TaskResponse create(long projectId, TaskRequest request);
    TaskResponse getById(long taskId);
    Page<TaskResponse> search(TaskSearchCriteria criteria, Pageable pageable);
    TaskResponse update(long taskId, TaskRequest request);
    TaskResponse changeStatus(long taskId, TaskStatus status);
    void delete(long taskId);
    TaskResponse addTag(long taskId, String tagName);
    void removeTag(long taskId, long tagId);
}
```

## 6. Endpoints

| Method and path | Purpose | Success |
| --- | --- | --- |
| POST `/projects` | Create a project | 201 |
| GET `/projects` | List projects | 200 |
| GET `/projects/{id}` | Get a project | 200 |
| PUT `/projects/{id}` | Update a project | 200 |
| DELETE `/projects/{id}` | Delete a project and its tasks | 204 |
| POST `/projects/{id}/tasks` | Create a task | 201 |
| GET `/tasks` | Search tasks | 200 |
| GET `/tasks/{id}` | Get a task | 200 |
| PUT `/tasks/{id}` | Update a task | 200 |
| PATCH `/tasks/{id}/status` | Change status | 200 |
| DELETE `/tasks/{id}` | Delete a task | 204 |
| POST `/tasks/{id}/tags` | Add a tag | 200 |
| DELETE `/tasks/{id}/tags/{tagId}` | Remove a tag | 204 |

`GET /tasks` accepts the optional parameters `projectId`, `status`, `priority`, `query`, `overdue`, `page`, `size` and `sort`.

## 7. Business rules

1. A project name is required, unique regardless of letter case, and at most 100 characters.
2. A task title is required and at most 200 characters.
3. A new task has status `TODO`. Its priority defaults to `MEDIUM`.
4. A due date cannot be in the past when it is first set or changed.
5. Allowed status changes: `TODO` → `IN_PROGRESS`, `IN_PROGRESS` → `DONE` or `TODO`, `DONE` → `IN_PROGRESS`.
6. A task is overdue if its due date is before today and its status is not `DONE`.
7. Tag names are stored in lowercase and reused. A task cannot have the same tag twice.

## 8. Errors and logging

Handle errors in one `@RestControllerAdvice` class.

| Case | Status |
| --- | --- |
| Invalid input | 400, with a message per field |
| Missing project, task or tag | 404 |
| Duplicate name or forbidden status change | 409 |
| Unexpected failure | 500, with no stack trace or SQL in the response |

Log successful changes using IDs, and log unexpected failures with their stack trace.

## 9. Tests

Inject a `Clock` so date rules can be tested with a fixed date. Cover at least:

1. A task is created with the default status and priority.
2. A past due date is rejected.
3. Allowed status changes succeed and `TODO` → `DONE` fails.
4. A duplicate project name is rejected.
5. Deleting a project removes its tasks.
6. Search filters work, including `overdue`.
7. A missing task returns 404 and invalid input returns 400 (MockMvc).

## 10. Done when

- [ ] The project builds and all tests pass
- [ ] Every endpoint works from Postman or curl
- [ ] Business rules are enforced in services
- [ ] This README explains how to run the project and shows example requests

## 11. Stretch goals

- Replace `ddl-auto=update` with Flyway migrations and `validate`
- Add Docker Compose and Testcontainers
- Add OpenAPI documentation
- Add Spring Security with JWT so each user sees only their own projects