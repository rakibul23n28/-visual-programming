# vLearn

vLearn is a desktop learning application built with Java 22 and JavaFX. It provides interactive visualizations for programming basics, data structures, and algorithms, along with account login, signup, and a local help/chat network.

## Features

### Programming basics
- Variables and data types
- Operators
- If/else statements
- Switch statements
- Loops
- Functions and methods
- Arrays and lists
- Strings
- Input/output

### Data structures
- Array
- Linked list
- Stack
- Queue
- Binary tree
- Graph
- HashMap/dictionary

### Algorithms
- Bubble sort
- Merge sort
- Dijkstra's algorithm
- Breadth-first search (BFS)
- Depth-first search (DFS)

### Accounts and collaboration
- Signup and login with MySQL-backed users
- PBKDF2 password hashing
- Local token persistence for automatic login
- A socket-based help request system
- Private chat windows between connected users

## Technology stack

- Java 22
- JavaFX 22
- JavaFX FXML
- Maven
- MySQL 8 and MySQL Connector/J
- MQTT, Jackson, MaterialFX, and TilesFX libraries
- Java sockets for the help/chat server

## Project structure

```text
src/main/java/com/example/vlearn/
├── HelloApplication.java       # JavaFX application entry point
├── Launcher.java               # Launch helper
├── controller/                 # Dashboard and feature controllers
├── db/                         # MySQL connection configuration
├── models/                     # User model
├── network/                    # Socket client and chat window
├── server/                     # Help/chat TCP server
├── services/                   # Account persistence services
└── util/                       # Password hashing and token storage

src/main/resources/com/example/vlearn/
├── *.fxml and *.css            # Login, signup, dashboard, and visualizer UI
├── topics/                     # Programming-basic visualizers
├── dataStructure/              # Data structure visualizers
├── algorithm/                  # Algorithm visualizers
└── img/                        # Application images
```

## Prerequisites

Install or prepare the following:

1. **JDK 22** and set `JAVA_HOME` to its installation directory.
2. **MySQL 8** (a local MySQL server must be running).
3. **Windows PowerShell** or a compatible terminal. The project includes Maven Wrapper scripts for Windows and Unix-like systems.

The JavaFX, MySQL Connector/J, and other Java dependencies are downloaded by Maven; no manual library setup is required.

## MySQL setup

The application currently uses the following database settings in `DatabaseConnector`:

- Host: `localhost`
- Port: `3306`
- Database: `company_db`
- Username: `root`
- Password: `123456`

Create the database and user table:

```sql
CREATE DATABASE IF NOT EXISTS company_db;
USE company_db;

CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(512) NOT NULL,
    firstName VARCHAR(255) NOT NULL,
    lastName VARCHAR(255) NOT NULL
);
```

If MySQL uses different credentials or a different database name, update:

```text
src/main/java/com/example/vlearn/db/DatabaseConnector.java
```

Passwords are hashed with PBKDF2 using the username as the salt. User login state is stored in `user_authenticate.txt` in the project working directory.

## Run the application

Open a terminal in the project root.

### 1. Start the help/chat server

On Windows:

```powershell
.\mvnw.cmd clean compile
.\mvnw.cmd exec:java -Dexec.mainClass="com.example.vlearn.server.ServerMain"
```

The server listens on TCP port `5000` on `localhost`. Keep this terminal running.

### 2. Start the JavaFX application

Open a second terminal in the project root:

```powershell
.\mvnw.cmd clean javafx:run
```

Alternatively, launch `com.example.vlearn.Launcher` from IntelliJ IDEA or another Java IDE. Configure the project SDK as JDK 22 and enable Maven dependency import.

## Usage

1. Create an account from the signup screen.
2. Log in with the username and password.
3. Open **Programming Basics**, **Data Structure**, or **Algorithm** from the dashboard.
4. Select a topic or visualizer and interact with its controls.
5. Use the dashboard help panel to broadcast a help request or join another connected user's request.

## Building

Compile the project with:

```powershell
.\mvnw.cmd clean compile
```

Run the test lifecycle with:

```powershell
.\mvnw.cmd test
```

The project currently does not include a populated test suite.

## Configuration notes

- Database connection settings are embedded in `DatabaseConnector.java` and should be externalized before production use.
- The login token is only persisted locally and is not a cryptographically verified server session.
- The chat server does not implement authentication or encryption and is intended for local development or a trusted network.
- The network client and chat server use `localhost:5000`; change the host or port consistently in `HelloController`, `NetworkClient`, and `ServerMain` if needed.

## Main entry points

| Purpose | Class |
|---|---|
| JavaFX application | `com.example.vlearn.Launcher` |
| JavaFX application implementation | `com.example.vlearn.HelloApplication` |
| Help/chat server | `com.example.vlearn.server.ServerMain` |

## License

No license has been specified for this project. All rights remain with the project author unless a license is added.
