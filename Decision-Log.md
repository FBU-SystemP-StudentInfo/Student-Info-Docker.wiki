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

--

## Week 3 – C++ Application Development and Testing Decisions

## C++ Application Architecture
The C++ application was structured using a layered architecture to separate concerns and improve maintainability.
Database connection logic, business logic, and application entry points were separated into distinct source and header files under src/ and include/ directories.
This decision improves code readability, simplifies testing, and supports future feature expansion.

## Database Connection Strategy
The PostgreSQL connection was implemented using libpqxx as the official C++ client library.
Database connection parameters (host, port, database name, user, password) are injected via environment variables instead of hardcoded values.

This approach ensures portability across environments and aligns with container-based deployment best practices.

## CRUD Implementation Scope
For Week 3, the scope of the C++ application was limited to basic CRUD operations:
Create student record
List student records
Update student record
Delete student record
Advanced features such as pagination and role-based access were intentionally deferred to keep the implementation aligned with the Week 3 milestone requirements.

## Error Handling and Logging
Basic error handling was implemented using try-catch blocks to capture database and runtime errors.
Meaningful error messages are printed to standard output to assist debugging during containerized execution.
This decision prioritizes application stability and debuggability during early development stages.

## Testing Strategy

A basic test execution strategy was adopted for Week 3.
The C++ application was built and executed inside the Docker container to verify:
Successful compilation
Correct database connectivity
Proper execution of CRUD operations
Test outputs were recorded and documented as test results to provide verifiable evidence of correct functionality.

## Test Results Documentation
Instead of relying solely on verbal confirmation, test results were documented using:
Terminal command outputs
Execution logs from the Docker container
These results were added to the project documentation to ensure transparency and allow instructors to reproduce the tests.

## Pull Request and Verification Policy
All Week 3 development tasks were completed via feature branches and merged into the develop branch through pull requests.
Each pull request required review and verification before merging to ensure correctness and compliance with project standards.
This policy enforces accountability and consistent code quality across the team.


## Docker Image Update Policy
After validating the C++ application functionality, Docker images were rebuilt and re-tested locally.
Only verified images were considered ready for future tagging and publishing.
This decision prevents unstable or unverified builds from being propagated.




