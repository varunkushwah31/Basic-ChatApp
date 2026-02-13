
# Chat Application

A Spring Boot-based real-time chat application.

## Features
- Real-time WebSocket communication
- Private and group messaging
- User profiles and avatars
- Message notifications
- Typing indicators
- User authentication and registration
- Real-time messaging
- User online status
- Message history

## Prerequisites

- Java 11 or higher
- Maven 3.6+
- Spring Boot 2.x

## Installation

1. Clone the repository
2. Navigate to the project directory
3. Run `mvn clean install`
4. Start the application: `mvn spring-boot:run`

## Configuration

Update `application.properties` or `application.yml` with your database and server settings.

## Usage

Access the application at `http://localhost:8080`

## Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/embarx/chatapp/
│   │       ├── controller/
│   │       ├── service/
│   │       ├── model/
│   │       └── ChatAppApplication.java
│   └── resources/
└── test/
```

