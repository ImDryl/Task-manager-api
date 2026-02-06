# Task Manager API

A robust backend API for managing tasks, built with **Symfony**, **API Platform**, and **Docker**. This project demonstrates a full CRUD (Create, Read, Update, Delete) system with a MySQL database.

##  Tech Stack
* **Framework:** Symfony
* **API Engine:** API Platform
* **Database:** MySQL (via Docker)
* **Containerization:** Docker & Docker Compose

##  Key Features
* **Complete API:** Fully functional REST API endpoints for Tasks.
* **Automated Defaults:** Tasks automatically set `isCompleted` to `false` and `createdAt` to the current timestamp upon creation.
* **Database Management:** Includes phpMyAdmin for easy database visualization.

##  How to Run
1.  Start the Docker containers:
    ```bash
    docker-compose up -d
    ```
2.  Start the Symfony server:
    ```bash
    symfony server:start
    ```
3.  Access the API documentation at: `http://127.0.0.1:8000/api`
