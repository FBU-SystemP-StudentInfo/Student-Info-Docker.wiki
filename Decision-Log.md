This page records key technical and organizational decisions made during the project.

## Week 1 – Project Setup and Workflow Decisions

Branching Strategy; 

We decided to use a GitFlow-like branching strategy consisting of main, develop, and feature/* branches. This approach ensures controlled integration, prevents direct pushes to critical branches, and supports code review.

Pull Request and Review Workflow; 

All changes are introduced via pull requests. Direct pushes to main and develop branches are prohibited. At least one approving review is required before merging to ensure code quality and team collaboration.

Project Management Tool;

GitHub Projects was selected to track tasks, assign responsibilities, and visualize weekly progress using a Kanban-style board.

Documentation Strategy;

Project documentation is maintained using Markdown files (README.md, INSTALL.md, etc.) and GitHub Wiki pages for weekly reports, meeting notes, and decision tracking.

Team Communication;

Weekly meetings are documented in the GitHub Wiki to ensure transparency and maintain a clear record of discussions and decisions.

--

## Week 2 – Containerization and Deployment Decisions

Docker Orchestration;

Docker Compose was selected to manage multi-container services, enabling coordinated startup and communication between the PostgreSQL database and the C++ application.

Docker Hub Publishing Strategy;

Docker images were decided to be published as public repositories on Docker Hub to allow instructors and reviewers to easily pull and test the system.

Image Versioning Strategy;

Docker images are tagged using week-based tags (e.g., week2) to clearly reflect development progress and ensure version traceability.

Environment Variable Management;

All database connection parameters are managed through environment variables defined in docker-compose.yml to avoid hardcoded credentials and improve security.

Service Naming and Networking;

Docker service names are used as internal hostnames to simplify container-to-container communication within the Docker Compose network.

--

## Week 3 – C++ Application Development and Testing Decisions

C++ Application Architecture;

The C++ application was structured using a layered architecture to separate concerns and improve maintainability.
Database connection logic, business logic, and application entry points were separated into distinct source and header files under src/ and include/ directories.
This decision improves code readability, simplifies testing, and supports future feature expansion.

Database Connection Strategy;

The PostgreSQL connection was implemented using libpqxx as the official C++ client library.
Database connection parameters (host, port, database name, user, password) are injected via environment variables instead of hardcoded values.

This approach ensures portability across environments and aligns with container-based deployment best practices.

CRUD Implementation Scope;

For Week 3, the scope of the C++ application was limited to basic CRUD operations:
Create student record
List student records
Update student record
Delete student record
Advanced features such as pagination and role-based access were intentionally deferred to keep the implementation aligned with the Week 3 milestone requirements.

Error Handling and Logging;

Basic error handling was implemented using try-catch blocks to capture database and runtime errors.
Meaningful error messages are printed to standard output to assist debugging during containerized execution.
This decision prioritizes application stability and debuggability during early development stages.

Testing Strategy;

A basic test execution strategy was adopted for Week 3.
The C++ application was built and executed inside the Docker container to verify:
Successful compilation
Correct database connectivity
Proper execution of CRUD operations
Test outputs were recorded and documented as test results to provide verifiable evidence of correct functionality.

Test Results Documentation;

Instead of relying solely on verbal confirmation, test results were documented using:
Terminal command outputs
Execution logs from the Docker container
These results were added to the project documentation to ensure transparency and allow instructors to reproduce the tests.

Pull Request and Verification Policy;

All Week 3 development tasks were completed via feature branches and merged into the develop branch through pull requests.
Each pull request required review and verification before merging to ensure correctness and compliance with project standards.
This policy enforces accountability and consistent code quality across the team.


Docker Image Update Policy;

After validating the C++ application functionality, Docker images were rebuilt and re-tested locally.
Only verified images were considered ready for future tagging and publishing.
This decision prevents unstable or unverified builds from being propagated.

--

## Week 4 – Integration, Finalization, and Release Decisions

System Integration Strategy;

In Week 4, it was decided to focus on full system integration using Docker Compose. All services, including the C++ application and PostgreSQL database, were required to run together within a single Docker Compose setup to validate real-world deployment behavior.
This decision ensures that the system operates as an integrated whole rather than as isolated components.

Integration Testing Approach;

Integration testing was selected as the primary testing approach for Week 4. Instead of adding new features, the focus was placed on validating existing functionality across containers.

Testing included:
-Container startup order and dependency resolution
-Environment variable injection
-Database connectivity
-Execution of CRUD operations within the integrated environment
This approach prioritizes system stability and deployment readiness.

Final Documentation Completion;

It was decided that all project documentation must be finalized in Week 4. This includes:

-README.md (project overview and architecture)

-INSTALL.md (installation and deployment steps)

-MANUAL.md (usage instructions and examples)

-GitHub Wiki pages (meeting notes, decision logs, test results, progress reports)

Completing documentation ensures transparency, reproducibility, and ease of evaluation.

Docker Image Finalization and Tagging;

Docker images were finalized and rebuilt after successful integration testing. A final tagging strategy was adopted using a stable release tag (e.g., v1.0 or final) instead of week-based tags.
Only verified and tested images were considered eligible for final publishing on Docker Hub to prevent unstable builds from being distributed.

GitHub Release Policy;

A GitHub Release was created as part of the final submission process. The release includes:

-Version tag

-Summary of completed features

-References to Docker Hub images

This decision provides a clear and structured entry point for reviewers and instructors to access the final project state.

Pull Request and Merge Policy (Final Phase);

All Week 4 changes were required to be merged into the main branch through approved pull requests. No direct commits to the main branch were allowed.

This policy ensures consistency, traceability, and compliance with the established review workflow even during the final phase.

Presentation and Demo Strategy;

It was decided that the final presentation would include a live demo of the system running via Docker Compose. The demo will demonstrate:

This policy ensures consistency, traceability, and compliance with the established review workflow even during the final phase.

Presentation and Demo Strategy;

It was decided that the final presentation would include a live demo of the system running via Docker Compose. The demo will demonstrate:

-Container startup

-Database connection

-Execution of basic CRUD operations

This decision emphasizes practical functionality and validates the system in a real deployment scenario.

Final Scope Lock Decision;

In Week 4, the project scope was officially frozen. No new features or architectural changes were allowed beyond this point.

This decision ensured project stability and allowed the team to focus on testing, documentation, and presentation quality.


