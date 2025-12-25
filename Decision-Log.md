This page records key technical and organizational decisions made during the project.

## Week 1 – Project Setup and Workflow Decisions

## Branching Strategy
We decided to use a GitFlow-like branching strategy consisting of main, develop, and feature/* branches. This approach ensures controlled integration, prevents direct pushes to critical branches, and supports code review.

## Pull Request and Review Workflow
All changes are introduced via pull requests. Direct pushes to main and develop branches are prohibited. At least one approving review is required before merging to ensure code quality and team collaboration.

## Project Management Tool
GitHub Projects was selected to track tasks, assign responsibilities, and visualize weekly progress using a Kanban-style board.

## Documentation Strategy
Project documentation is maintained using Markdown files (README.md, INSTALL.md, etc.) and GitHub Wiki pages for weekly reports, meeting notes, and decision tracking.

## Team Communication
Weekly meetings are documented in the GitHub Wiki to ensure transparency and maintain a clear record of discussions and decisions.

--

## Week 2 – Containerization and Deployment Decisions

## Docker Orchestration
Docker Compose was selected to manage multi-container services, enabling coordinated startup and communication between the PostgreSQL database and the C++ application.

## Docker Hub Publishing Strategy
Docker images were decided to be published as public repositories on Docker Hub to allow instructors and reviewers to easily pull and test the system.

## Image Versioning Strategy
Docker images are tagged using week-based tags (e.g., week2) to clearly reflect development progress and ensure version traceability.

## Environment Variable Management
All database connection parameters are managed through environment variables defined in docker-compose.yml to avoid hardcoded credentials and improve security.

## Service Naming and Networking
Docker service names are used as internal hostnames to simplify container-to-container communication within the Docker Compose network.