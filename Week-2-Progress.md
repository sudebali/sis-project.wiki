# Week 2 Progress (02.12 – 08.12)

## Completed
- start.sh: creates private bridge network and named volume (idempotent), starts official postgres container, waits with pg_isready, builds and runs the app container
- stop.sh: removes containers and network, keeps the volume
- status.sh: shows container state, network and volume status
- push.sh: multi-platform build (amd64 + arm64) and push to Docker Hub
- Dockerfile for the C++ app (multi-stage build, non-root user; image size reduced from 344 MB to 30 MB)
- C++ CLI skeleton with CMake (command and option parsing)
- Initial Docker Hub image pushed: sudebali/sis-project-app:v0.1.0 and :latest
- All scripts pass shellcheck

## Problems and solutions
- Docker Desktop was launched from the Desktop instead of /Applications and kept freezing → moved to Applications
- First Docker Hub push was too slow (large image) → switched to a multi-stage build

## Next Week
- Database connection layer with libpqxx
- CRUD operations with transactions, input validation and logging
- Unit and integration tests
- GitHub Actions CI, reset.sh, final documentation and v1.0 release