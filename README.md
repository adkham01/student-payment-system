# Student Payment System

A REST API for keeping track of students and their payments. Staff record
payments against each student, filter and page through transactions, and get
a summary report of totals for a date range. Built with Java 17, Spring Boot,
Spring Security, Spring Data JPA, Bean Validation, Gradle, and MySQL.

## Install

Requirements:

- Java 17 or later (JDK).
- [Docker Engine](https://docs.docker.com/engine/) to run MySQL, or a MySQL 8
  server on `localhost:3306`.
- `htpasswd` to hash the first user's password (`apache2-utils` on
  Debian/Ubuntu, `httpd-tools` on Fedora).

Gradle doesn't need to be installed: the `./gradlew` wrapper downloads it.

## Quick start

Start MySQL in a container. Choose your own passwords:

```sh
docker run -d --name student-payments-db \
  -e MYSQL_ROOT_PASSWORD=change-me-root \
  -e MYSQL_DATABASE=student_payments \
  -e MYSQL_USER=appuser \
  -e MYSQL_PASSWORD=change-me \
  -p 3306:3306 mysql:8.0
```

The repository has no database settings, so create
`src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_payments
spring.datasource.username=appuser
spring.datasource.password=change-me
spring.jpa.hibernate.ddl-auto=update
```

Start the API on port 8080. Hibernate creates the tables on startup:

```sh
./gradlew bootRun
```

Every endpoint needs HTTP Basic sign-in, and there is no sign-up endpoint, so
add the first user to the database. Passwords are stored as BCrypt hashes:

```sh
HASH=$(htpasswd -bnBC 10 "" 'admin-password' | tr -d ':\n')
docker exec -i student-payments-db mysql -uappuser -pchange-me student_payments \
  -e "INSERT INTO user (user_id, username, password, role) VALUES (UUID(), 'admin', '$HASH', 'ROLE_ADMIN');"
```

Create a student and record a payment:

```sh
curl -u admin:admin-password -H 'Content-Type: application/json' \
  -d '{"firstName":"Ada","lastName":"Lovelace","phoneNumber":"+48 500 100 200","yearOfStudy":2,"groupNumber":101,"fieldOfStudy":"Computer Science"}' \
  http://localhost:8080/api/students

curl -u admin:admin-password -H 'Content-Type: application/json' \
  -d '{"amount":1200.50,"description":"Autumn semester fee"}' \
  http://localhost:8080/api/students/<studentId>/transactions
```

Use the `identifier` from the first response as `<studentId>`.

## API

All endpoints need HTTP Basic authentication.

| Method and path | What it does |
| --- | --- |
| `POST /api/students` | Create a student |
| `GET /api/students?page=0&size=20` | List students, one page at a time |
| `GET /api/students/{studentId}` | Get one student |
| `PUT /api/students/{studentId}` | Update a student |
| `DELETE /api/students/{studentId}` | Delete a student and their transactions |
| `GET /api/students/{studentId}/transactions` | List one student's transactions |
| `POST /api/students/{studentId}/transactions` | Record a payment; the date is set to today |
| `GET /api/transactions?from=&to=&minAmount=&page=&size=` | List transactions, filtered by date range and minimum amount; all parameters are optional |
| `GET /api/transactions/{id}` | Get one transaction |
| `PUT /api/transactions/{id}` | Update a transaction |
| `DELETE /api/transactions/{id}` | Delete a transaction |
| `GET /api/reports/summary?from=&to=` | Total amount and number of transactions for a date range |

Dates are ISO dates, such as `2026-11-01`.

Requests are validated: names are 2–45 characters, phone numbers have 10–15
digits, year of study is 1–5, group number is 1–5999, and payment amounts must
be greater than 0. Invalid requests and unknown IDs return a JSON error body
with a timestamp, message, and details.

## Commands

| Command | What it does |
| --- | --- |
| `./gradlew bootRun` | Start the API on port 8080 |
| `./gradlew test` | Run the tests |
| `./gradlew build` | Build and test, writing the JAR to `build/libs/` |

## When something goes wrong

| You see | It means |
| --- | --- |
| `Failed to configure a DataSource` | `src/main/resources/application.properties` is missing; create it as in Quick start |
| `Communications link failure` on startup | MySQL isn't running on `localhost:3306`; start the container from Quick start |
| `401` on every request | Send `-u username:password`, for a user that exists in the `user` table |
| `400` with a validation message | A field breaks one of the validation rules listed under API |
| `404` with `not found` | No student or transaction has that ID |

## Develop

| Path | What |
| --- | --- |
| `src/main/java/.../controllers/` | Student, transaction, and report endpoints |
| `src/main/java/.../services/` | Business logic, pagination, and the user lookup for sign-in |
| `src/main/java/.../database/models/` | `Student`, `Transaction`, and `User` JPA entities with validation rules |
| `src/main/java/.../database/repository/` | Spring Data JPA repositories |
| `src/main/java/.../exception/` | Exceptions and the global error handler |
| `src/main/java/.../config/SpringSecurityConfig.java` | HTTP Basic authentication and the BCrypt password encoder |
| `src/test/java/.../services/StudentServiceTest.java` | Service unit tests with JUnit 5 and Mockito |

`...` is `com/system/payment/student_payment_system`.
