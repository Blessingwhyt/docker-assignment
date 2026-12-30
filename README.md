# Attendance Management System

## Application Description
A simple web-based Attendance Management System built with Python Flask and PostgreSQL. It allows users to record attendance and view saved attendance records.

## Technologies Used
- Python
- Flask
- PostgreSQL
- Docker
- Docker Compose

## How to Build and Run

Clone the repository:

git clone https://github.com/Blessingwhyt/docker-assignment.git

Navigate into the project directory:

cd docker-assignment

Build the application:

docker compose build

Start the application:

docker compose up -d

Open your browser and visit:

http://localhost:5000

To stop the application:

docker compose down

## Docker Volume and Data Persistence

The application uses a Docker volume named attendance_data to store PostgreSQL database files. This ensures that attendance records remain preserved even when containers are stopped or removed, provided the volume is not deleted.

## Container Communication

The Flask application and PostgreSQL database run in separate containers. Docker Compose creates a network that allows the containers to communicate. The web application connects to the database using the service name db.

## Starting with Docker Compose

Run:

docker compose up -d

To check running containers:

docker compose ps

## Docker Hub Repository

Docker Hub repository:
https://hub.docker.com/r/blessing89/attendance-app

Docker image:
blessing89/attendance-app:latest

## GitHub Repository

GitHub repository:
https://github.com/Blessingwhyt/docker-assignment

## Screenshots

The screenshots folder contains evidence of:
- Attendance application running.
- Docker images.
- Docker Compose images and containers.
- Docker volumes.
- Docker network.
- Data persistence.
- GitHub repository.
