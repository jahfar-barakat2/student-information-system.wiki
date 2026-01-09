# Weekly Reports

## Weekly Activity Report - Week 1
**Date:** 19/12/2025
**Status:** Started repository, created initial pages, planned tasks.  
**Done:**
- Repo created
- Initial Wiki pages created
- Initial Docker research


**Next:**
- Setup Docker compose and DB container







## Weekly Activity Report - Week 2
**Date:** 26/12/2025

### 🎯 Goals
- Configure PostgreSQL Container
- Create C++ Application Dockerfile
- Establish Network Communication (docker-compose)
- Push Initial Images to Docker Hub

### 🛠 Technical Details
- **Database:** Used official `postgres:latest` image. Configured `POSTGRES_DB`, `POSTGRES_USER` variables in `docker-compose.yml`.
- **App Container:** Created custom Dockerfile installing `libpqxx-dev` and `cmake`.
- **Networking:** Created `sis_network` (bridge) to allow containers to talk via hostname `db`.

### 🚀 Status
- [x] Dockerfile created
- [x] docker-compose.yml working
- [x] Containers communicate successfully
- [x] Initial images pushed to Docker Hub ([Link to DockerHub])

### 🔗 Docker Hub Links
- App: https://hub.docker.com/r/user/sis-app
- DB: https://hub.docker.com/r/user/sis-db











## Weekly Activity Report – Week 3
**Date Range:** 02/01/2026 – 08/01/2026  
**Status:** Core application logic completed

### 🎯 Goals
- Implement PostgreSQL database connection using `libpqxx`
- Develop full CRUD operations
- Apply Repository Pattern
- Improve CLI usability
- Refactor project structure

### 🛠 Technical Details
- **Database Layer:**
  - Implemented `Database` class using Singleton Pattern to avoid multiple connections.
  - Connection handled via `std::unique_ptr<pqxx::connection>` for safe resource management.

- **Repository Pattern:**
  - Created `StudentRepository` to isolate SQL logic from UI/menu logic.
  - All database operations (`INSERT`, `SELECT`, `UPDATE`, `DELETE`) handled inside repository.

- **CRUD Operations:**
  - `save()` → Insert new student
  - `getAllStudents()` → List all students
  - `findById()` → Search student by ID
  - `updateStudent()` → Partial update support
  - `deleteStudent()` → Safe deletion with confirmation

- **CLI Menu System:**
  - Implemented interactive menu (`Menu` class).
  - Added input validation for numeric and string inputs.
  - Improved UX with clear messages and confirmations.

- **Transactions:**
  - Used `pqxx::work` for atomic database operations.
  - Ensured rollback safety on failure.

- **Project Structure:**
  - Organized code into `include/` and `src/`.
  - Improved maintainability and readability.

### 🚀 Status
- [x] PostgreSQL connection stable
- [x] Full CRUD functionality implemented
- [x] Repository pattern applied
- [x] Menu-driven CLI completed
- [x] Code refactored and cleaned

### 📝 Next Steps
- Finalize documentation
- Prepare presentation and demo
- Perform final testing
- Tag release version







## Weekly Activity Report – Week 4
**Date:** 09/01/2026
**Status:** Finalization & submission preparation

### 🎯 Goals
- Final testing of the system
- Complete project documentation
- Prepare for presentation and demo
- Create release version

### 🛠 Technical Details
- **Testing:**
  - Performed manual testing for all CRUD operations.
  - Verified database persistence across application restarts.
  - Tested invalid input scenarios and error handling.

- **Docker Validation:**
  - Confirmed containers start correctly via `docker-compose`.
  - Verified application and database container communication.
  - Ensured database volume persistence.

- **Documentation:**
  - Updated `README.md` with accurate project description.
  - Created `INSTALL.md` for installation instructions.
  - Created `MANUAL.md` explaining system usage and menu options.
  - Updated Weekly Reports and project Wiki.

- **Versioning:**
  - Tagged final release as **v1.0.0**

### 🚀 Status
- [x] System fully operational
- [x] Documentation completed
- [x] Docker setup validated
- [x] Final version tagged
- [x] Project ready for submission and presentation
