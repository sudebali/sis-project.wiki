# Architecture

## Containers
| Container | Image | Role |
|---|---|---|
| sis-postgres | official postgres:latest | Stores student data |
| sis-app | sudebali/sis-project-app (own Dockerfile) | C++ CLI, runs one command and exits |

- Both containers are on the private bridge network **sis-network**; the app reaches the database by its container name (`sis-postgres`).
- Database files are kept in the named volume **sis-pgdata**, so data survives `stop.sh` / `start.sh`. Only `reset.sh` deletes it.
- Settings come from `.env` (copied from `.env.example`) and are passed to the app with `--env-file`.
- Orchestration is done with Bash scripts only (no Docker Compose).

## C++ code
| File | Responsibility |
|---|---|
| `src/main.cpp` | Parses the command line, validates input, calls the repository, prints results |
| `Database` | Reads DB settings from the environment, opens the libpqxx connection, creates the table |
| `StudentRepository` | All SQL: INSERT, SELECT, UPDATE, DELETE — each in a transaction, values passed as parameters |
| `Validator` | Checks id, names, department and email before any database access |
| `Logger` | Writes timestamped INFO/ERROR lines to `logs/sis.log` |

## Docker image
Multi-stage build: the first stage compiles with CMake and libpqxx-dev (and builds the tests); the runtime stage contains only the `sis` binary and the libpqxx runtime library, runs as the non-root user `sis`, and is about 30 MB. It is published for linux/amd64 and linux/arm64.

## Request flow
`./sis add ...` → `docker run` on sis-network → `sis` validates input → `StudentRepository` opens a transaction → PostgreSQL → commit (or rollback on error) → result printed and logged.