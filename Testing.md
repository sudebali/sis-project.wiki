# Testing

## How to run
Start the system, then run the tests:

    ./scripts/start.sh
    ./scripts/test.sh

`test.sh` builds the build stage of the Dockerfile and runs both test programs on sis-network against the running PostgreSQL container.

## Unit tests — tests/test_validator.cpp (10)
| Test | Checks |
|---|---|
| parseId_accepts_positive_number | "1001" → 1001 |
| parseId_rejects_text | "abc", "12a" are rejected |
| parseId_rejects_zero_negative_and_too_large | 0, -5, 11 digits are rejected |
| validateName_trims_and_accepts_turkish_letters | "  Ayşe " → "Ayşe" |
| validateName_rejects_digits_and_symbols | "Ali3", "Ali_" are rejected |
| validateName_rejects_empty_and_too_long | empty and 101 characters are rejected |
| validateDepartment_converts_to_upper_case | "ceng" → "CENG" |
| validateDepartment_rejects_bad_length_and_symbols | "C", "C-E", 11 characters are rejected |
| validateEmail_accepts_and_lowercases_valid_address | "Ali@School.EDU" → "ali@school.edu" |
| validateEmail_rejects_invalid_addresses | "ali@", "a@b.c", missing @, spaces are rejected |

## Integration tests — tests/test_repository.cpp (6)
They use the real database with test ids 900001–900003 and clean up after themselves.

| Test | Checks |
|---|---|
| add_then_list_contains_student | INSERT then SELECT finds the student |
| add_duplicate_id_throws_and_keeps_one_row | duplicate id fails, transaction rolls back, original row unchanged |
| add_duplicate_email_throws | duplicate email fails, second student not saved |
| update_changes_only_given_fields | only the given field changes |
| update_and_delete_unknown_id_return_false | unknown id is reported |
| remove_deletes_student | DELETE removes the row |

## Continuous integration
`.github/workflows/ci.yml` runs on every push and pull request: shellcheck → no docker-compose file → start.sh twice (idempotency) → all tests → CLI CRUD smoke test → status.sh → stop.sh → reset.sh.