![Logo of balance payments repository](assets/balance-logo.png)

# Balance Payments: Open-Source Payments Processing application

| | |
| --- | --- |
| Testing | [![Build and test](https://github.com/hhaddougui/balance-payments/actions/workflows/ci.yml/badge.svg)](https://github.com/hhaddougui/balance-payments/actions/workflows/ci.yml) [![CodeQL](https://github.com/hhaddougui/balance-payments/actions/workflows/codeql.yml/badge.svg)](https://github.com/hhaddougui/balance-payments/actions/workflows/codeql.yml) |
| Package | [![Java 21](https://img.shields.io/badge/Java-21-orange.svg)](https://openjdk.org/projects/jdk/21/) [![Spring Boot](https://img.shields.io/maven-central/v/org.springframework.boot/spring-boot-starter-parent.svg?label=Spring%20Boot)](https://central.sonatype.com/artifact/org.springframework.boot/spring-boot-starter-parent) [![Maven](https://img.shields.io/badge/Maven-Wrapper-C71A36.svg?logo=apachemaven&logoColor=white)](https://maven.apache.org/) |
| Meta | [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**balance payments** is an open-source Spring Batch application that reads fixed-width payment history files, transforms transaction records, and persists the processed records to an in-memory H2 database.

![Illustration of the payment transaction processing pipeline](assets/payment-transaction-pipeline.jpg)

> **Implementation note:** The illustration is conceptual. The current job skips the first input line, processes the remaining fixed-width records in chunks, and persists them through Spring Data JPA. It does not yet validate separate header, body, or trailer records.

## Features

- Reads the bundled `src/main/resources/input.csv` file with a fixed-width tokenizer.
- Processes records in Spring Batch chunks of 10.
- Maps input fields, uppercases card types, and formats balances.
- Saves processed records to an in-memory H2 database using Spring Data JPA.
- Starts a batch run through `POST /batch/run` (or `GET /batch/run`).
- Exposes the H2 console at `/h2-console` while the application is running.

## Installation

### Requirements

- Java 21
- Maven, or the included Maven Wrapper

### Build and run

1. Clone the repository:

   ```sh
   git clone https://github.com/hhaddougui/balance-payments.git
   cd balance-payments
   ```

2. Create the local application configuration from the safe example:

   ```sh
   # macOS/Linux
   cp src/main/resources/application.properties.example src/main/resources/application.properties

   # Windows PowerShell
   Copy-Item src/main/resources/application.properties.example src/main/resources/application.properties
   ```

   The local `application.properties.example` and `.env` files are ignored by Git. The example contains only local H2 development settings.

3. Build the application:

   ```sh
   # macOS/Linux
   ./mvnw clean package

   # Windows PowerShell
   .\mvnw.cmd clean package
   ```

4. Start the service:

   ```sh
   # macOS/Linux
   ./mvnw spring-boot:run

   # Windows PowerShell
   .\mvnw.cmd spring-boot:run
   ```

5. In another terminal, launch the batch job:

   ```sh
   curl -X POST http://localhost:8080/batch/run
   ```

The service listens on port `8080`. The batch reader currently loads `input.csv` from the classpath; its path is not configurable through `application.properties.example`. The sample file contains fictional, fixed-width records and its first line is skipped. The in-memory database is reset when the application stops.

## Testing

Run the Spring test suite and build locally:

```sh
# macOS/Linux
./mvnw test

# Windows PowerShell
.\mvnw.cmd test
```

Run the complete Maven lifecycle, including tests and packaging:

```sh
./mvnw clean package
```

The current test suite verifies that the Spring application context loads successfully. Maven Surefire reports are written to `target/surefire-reports/`.

GitHub Actions runs the Maven build on Java 21 for pushes and pull requests to `main`. The repository also runs CodeQL analysis and YAML linting workflows.

## Project metadata

- **Project:** Balance Payments
- **Artifact:** `com.example:balance-batch`
- **Version:** `2.0.1`
- **Runtime:** Java 21
- **Framework:** Spring Boot 4.2.0 with Spring Batch and Spring Data JPA
- **Database:** H2 in-memory database
- **Build:** Maven with Maven Wrapper
- **License:** MIT
- **Package metadata:** Java 21, Spring Boot 4.2.0, Maven artifact `com.example:balance-batch:2.0.1`

## Contributing

PRs welcome 🎉.

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/description`).
3. Commit your changes (`git commit -m 'Add some feature'`).
4. Push to the branch (`git push origin feature/description`).
5. Open a Pull Request.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
