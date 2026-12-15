# Demo Script (presentation)

Run from the project folder with Docker running. Commands are indented below.

## 1. Clean start
Show that nothing is running, then start everything:

    ./scripts/reset.sh
    ./scripts/status.sh
    ./scripts/start.sh

Explain: start.sh creates the network and volume, starts PostgreSQL, waits with pg_isready, builds and runs the app image.

## 2. Idempotency
Run start.sh again — everything is reported as "already exists / already running":

    ./scripts/start.sh

## 3. Full CRUD cycle

    ./sis add --id 1001 --name Ali --surname Yilmaz --dept CSE --email ali@school.edu
    ./sis add --id 1002 --name Ayşe --surname Kaya --dept ceng --email AYSE@School.EDU
    ./sis list
    ./sis update --id 1001 --email ali.yilmaz@school.edu
    ./sis list
    ./sis delete --id 1002
    ./sis list

Point out: dept "ceng" was stored as CENG and the email in lower case (validation).

## 4. Error handling and transactions

    ./sis add --id 1001 --name X --surname Y --dept CSE --email x@school.edu
    ./sis add --id 1003 --name Ali3 --surname Demir --dept CSE --email a@school.edu
    ./sis delete --id 9999

Explain: duplicate id → the transaction rolls back, nothing is saved; bad input is rejected before the database.

## 5. Logs

    cat logs/sis.log

## 6. Data persistence (volume)

    ./scripts/stop.sh
    ./scripts/start.sh
    ./sis list

Explain: containers and network were removed, but Ali is still there because of the named volume sis-pgdata.

## 7. Network and volume

    ./scripts/status.sh
    docker network inspect sis-network
    docker volume ls

## 8. Tests

    ./scripts/test.sh

16/16 tests pass. Then show the green GitHub Actions run and the Docker Hub page.

## 9. Clean up

    ./scripts/reset.sh