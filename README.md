# Java To-Do List

A simple console-based To-Do List application written in Java. This project allows users to manage daily tasks through a command-line interface.

## Features

* Add a new task
* View all tasks
* Delete a task
* Exit the application

## Project Structure

```text
java-todo-list/
├── src/
│   └── ToDoList.java
├── Dockerfile
└── README.md
```

## Prerequisites

* Java JDK 17 or later
* Docker (optional)

## Compile and Run Locally

Compile the application:

```bash
javac src/ToDoList.java
```

Run the application:

```bash
java -cp src ToDoList
```

## Build and Run with Docker

Build the Docker image:

```bash
docker build -t java-todo-list .
```

Run the container:

```bash
docker run -it java-todo-list
```

## Example

```text
===== TO-DO LIST =====
1. Add Task
2. View Tasks
3. Delete Task
4. Exit

Choose an option: 1
Enter task: Learn Docker
Task added!

Choose an option: 2

Your Tasks:
1. Learn Docker
```

## Technologies Used

* Java 17
* Docker
* Eclipse Temurin JDK

## Future Improvements

* Save tasks to a file or database
* Mark tasks as completed
* Edit existing tasks
* Add task priorities
* Add due dates

## License

This project is open source and available under the MIT License.
