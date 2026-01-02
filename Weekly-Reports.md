# Weekly Reports

## Week 1 (YYYY-MM-DD to YYYY-MM-DD)
**Status:** Started repository, created initial pages, planned tasks.  
**Done:**
- Repo created
- Initial Wiki pages created
- Initial Docker research


**Next:**
- Setup Docker compose and DB container







## Week 2 (YYYY-MM-DD to YYYY-MM-DD)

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











## Weekly Activity Report - Week 3
**Date:** 02/01/2026

### 🎯 Goals
- Implement Database Connection (libpqxx)
- Develop CRUD Operations
- Implement Transaction Management
- Refactor Code to Repository Pattern

### 🛠 Technical Details
- **Architecture:** Implemented Singleton pattern for `Database` class to manage connections.
- **Repository Pattern:** Created `StudentRepository` to separate SQL logic from business logic.
- **Transactions:** Used `pqxx::work` for atomic INSERT/UPDATE operations to ensure data integrity.
- **CRUD:** Implemented `addStudent`, `listStudents`, `updateStudent`, `deleteStudent`.

### 🚀 Status
- [x] Database connection stable
- [x] CRUD functions operational
- [x] Code refactored into include/src structure
- [x] CMake build system configured

### 📝 Next Steps
- Write Unit Tests
- Finalize Documentation