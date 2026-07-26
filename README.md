# To-Do List Application

Al-Aqsa University — Faculty of Computers and IT — Software Engineering Project
Student: Abd Al-Rahman Abd Al-Qader Ibrahim Hamad (1320251317)
Supervisor: Professor Firas Fouad Al-Ajla

## Description

A desktop To-Do List application built with **JavaFX** and **MySQL**.
Users can add, edit, delete, search, filter, and complete tasks.
Admins can additionally manage task categories.

## Tech Stack

- Java 17
- JavaFX 17 (UI)
- MySQL 8 (database)
- Maven (build tool)
- JUnit 5 (testing)

## Design Patterns Used

| Pattern | Where | Purpose |
|---|---|---|
| Singleton | `util/DatabaseConnection.java` | Ensures only one database connection object exists for the whole app |
| DAO (Data Access Object) | `dao/TaskDAO.java`, `dao/CategoryDAO.java`, `dao/UserDAO.java` | Separates SQL/database code from the UI and business logic |
| MVC | overall project structure | `model/` = Model, `fxml/` = View, `controller/` = Controller |

## Project Structure

```
todolist-app/
├── pom.xml
├── src/main/java/com/aqsa/todolist/
│   ├── Main.java
│   ├── controller/       (LoginController, MainController, TaskDialogController, CategoryController)
│   ├── model/            (Task, User, Category)
│   ├── dao/               (TaskDAO, UserDAO, CategoryDAO)
│   └── util/              (DatabaseConnection - Singleton, Session)
├── src/main/resources/
│   ├── fxml/               (login.fxml, main.fxml, task_dialog.fxml, category.fxml)
│   └── database/schema.sql
└── src/test/java/com/aqsa/todolist/dao/TaskDAOTest.java
```

## How to Run

1. Install MySQL and run the script in `src/main/resources/database/schema.sql`.
2. Update the username/password in `util/DatabaseConnection.java` if needed.
3. Open the project in NetBeans (or run `mvn javafx:run` from the terminal).
4. Log in with:
   - User: `abed` / `1234`
   - Admin: `admin` / `admin123`

## Testing

Unit tests are in `src/test/java`. Run them with:

```
mvn test
```

## Status

This is the Part 3 submission: full implementation, design patterns, and unit tests.
See the project documentation (Word file) for the Analysis, Design, Testing, and
submission sections (Trello board, screenshots, and demo video).
