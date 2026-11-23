# Full-Stack Library Service

## Introduction

A full-stack library application for browsing a library catalog and managing book loans. The React frontend communicates with a Spring Boot backend, which provides the application’s API and handles data operations.

## Features

- Browse and search the book catalog
- View book details and availability
- Borrow and return books
- Track borrowed books and loan status
- Manage book records through the application
- Responsive web interface
- REST API backed by a relational database

## Tech Stack

- **Frontend:** React, TypeScript, HTML, CSS
- **Backend:** Java, Spring Boot, Spring Data JPA
- **API:** REST
- **Database:** MySQL
- **Build tools:** npm for the frontend; Maven for the backend

## Project Structure

The exact folder names may differ. A typical layout is:

```text
Final Project/
├── frontend/              # React client application
│   ├── public/
│   └── src/
│       ├── components/    # Reusable UI components
│       ├── pages/         # Application views
│       ├── services/      # API communication
│       └── models/        # Frontend types and interfaces
└── backend/               # Spring Boot application
    └── src/
        └── main/
            ├── java/      # Controllers, services, entities, repositories
            └── resources/ # Configuration and database settings

```
