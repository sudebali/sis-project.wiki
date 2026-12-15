# Week 3 Progress (09.12 – 18.12)

## Completed
- Database layer with libpqxx: connection settings from environment variables, students table created automatically
- CRUD commands: add, list, update, delete — every write runs inside a transaction (commit / rollback)
- ./sis wrapper to run commands inside the application container
- Input validation (id, name, surname, department, email) before any database access
- Error handling with clear messages (duplicate id/email, unknown id, bad input, connection errors)
- Logging of every command and error to logs/sis.log
- 16 automated tests: 10 unit tests (validation) + 6 integration tests (real PostgreSQL)
- GitHub Actions CI: shellcheck, start.sh twice, tests, CRUD smoke test, stop.sh and reset.sh — green
- reset.sh (removes containers, network and volume)
- Documentation: README.md, INSTALL.md, MANUAL.md

## Problems and solutions
- A long terminal paste was cut and broke main.cpp → found with the build log, fixed in a separate commit
- Docker CLI hints cluttered the output → disabled in the ./sis wrapper

## Next
- v1.0 release (develop → main, tag, Docker Hub image)
- Blackboard submission and presentation preparation