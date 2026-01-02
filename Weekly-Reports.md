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