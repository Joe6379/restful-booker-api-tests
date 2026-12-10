# Restful-Booker API Test Suite

REST API automation framework for the public [Restful-Booker](https://restful-booker.herokuapp.com) service, built with **Java, Rest Assured, TestNG and Maven**, with a **GitHub Actions** CI pipeline.

## What it covers
- Auth token generation (valid and invalid credentials)
- Full booking lifecycle: create, read, update, delete
- Status code, response body and JSON schema validation
- Negative scenarios: bad credentials, delete without token (403), deleted booking (404), non-existent booking (404)
- Request chaining: the token and booking id from earlier tests are reused by later ones
- Test data kept in JSON files (`src/test/resources/payloads`), separate from test logic

## Project structure
```
src/test/java/tests/BookingApiTest.java      test cases
src/test/resources/payloads/                 request bodies (JSON)
src/test/resources/schemas/booking-schema.json   response schema
testng.xml                                   suite definition
.github/workflows/api-tests.yml              CI pipeline
```

## Prerequisites
- JDK 17 (`java -version`)
- Maven 3.8+ (`mvn -version`)
- Internet access (the tests call the live API)

## Run
```
mvn clean test
```
Reports are generated in `target/surefire-reports` (open `index.html`).

## CI
On every push and pull request, GitHub Actions runs the suite and uploads the reports as a build artifact (Actions tab, then the run, then Artifacts).

## Note
Restful-Booker is a shared practice API. If it is slow or temporarily down, re-run the tests.
