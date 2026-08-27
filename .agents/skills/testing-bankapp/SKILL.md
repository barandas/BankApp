---
name: testing-bankapp
description: How to build, run and end-to-end test the BankApp Spring Boot API (H2 console, springdoc Swagger UI, customer/account/transfer golden path).
---

# Testing BankApp (Spring Boot / H2)

## Build & run
- JDK 21 lives at `/usr/lib/jvm/java-21-openjdk-amd64`. Always export it, the default JDK may be older:
  - `JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ./mvnw clean verify`
  - `JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ./mvnw spring-boot:run > /tmp/app.log 2>&1 &`
- App listens on port `8989` with context path `/bank-api` (see `src/main/resources/application.yml`).
- Basic auth credentials come from `application.yml` (default user `bankapp` / `changeit`). Everything except static
  Swagger assets may require it — authenticate in the browser once and the Swagger UI "Try it out" calls reuse the session.

## Key URLs
- H2 console: `http://localhost:8989/bank-api/h2-console`
- Swagger UI: `http://localhost:8989/bank-api/swagger-ui/index.html`
- OpenAPI JSON: `http://localhost:8989/bank-api/v3/api-docs`

## H2 console
- The in-memory DB name is random per run. Grab the JDBC URL from the log:
  `grep -o "jdbc:h2:mem:[a-z0-9-]*" /tmp/app.log | tail -1`
- Paste it into the JDBC URL field, user `sa`, empty password. Expected tables: `CUSTOMER`, `ACCOUNT`,
  `TRANSACTION`, `CUSTOMER_ACCOUNTXREF`, `ADDRESS`, `BANK_INFO`, `CONTACT`.
- The console is served in frames; if it renders blank/403, check `SecurityConfig` still permits `/h2-console/**`
  and disables `frameOptions`.

## Golden path via Swagger UI
1. `POST /customers/add` — expect 201 `New Customer created successfully.`
2. `GET /customers/all` — the new customer must appear.
3. `POST /accounts/add/{customerNumber}` twice (e.g. balances 1000 and 100) — expect 201 each.
   The account payload needs a full `bankInformation` block (branchName, branchCode, branchAddress, routingNumber).
4. `PUT /accounts/transfer/{customerNumber}` with `fromAccountNumber` / `toAccountNumber` / `transferAmount` — expect 200.
5. `GET /accounts/{accountNumber}` — **returns HTTP 302** on success (`HttpStatus.FOUND` in
   `BankingServiceImpl.findByAccountNumber`), so Swagger labels it "Undocumented". This is pre-existing behaviour,
   not a bug introduced by a change; the body still carries the JSON. Verify balances there.
6. `GET /accounts/transactions/{accountNumber}` — expect the DEBIT row.
- Cross-check persistence directly in the H2 console:
  `SELECT ACCOUNT_NUMBER, ACCOUNT_BALANCE FROM ACCOUNT;` and `SELECT ACCOUNT_NUMBER, TX_TYPE, TX_AMOUNT FROM TRANSACTION;`

## Known benign log noise
- `OptionalValidatorFactoryBean: Failed to set up a Bean Validation provider ... NoProviderFoundException`
  (no Hibernate Validator on the classpath) — logged at INFO, harmless.
- `spring.jpa.open-in-view is enabled by default` warning.
- Mockito/Byte Buddy self-attach warning on JDK 21 during tests.

## Devin Secrets Needed
- None; credentials are committed in `application.yml` for the local H2 profile.
