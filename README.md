# StudyHub — Online Course Management System

An academic team project for browsing courses, managing enrollments, and administering learning-related content.

## Features in the source code
- Account registration, login, password reset and email OTP
- Course catalog and category filtering
- Enrollment management and payment integrations (PayOS and VNPay)
- Posts, comments, user and permission management
- Administrative dashboard and Excel processing

## Technology stack
Java 17, Spring Boot 3.4.2, Spring MVC, Spring Data JPA, PostgreSQL, Thymeleaf, Maven, Lombok and Apache POI.

## Architecture
`controller` → `service` → `repository` → PostgreSQL. Models represent persisted entities; DTOs transfer data; templates render server-side HTML.

## Local setup (Windows PowerShell)
1. Install JDK 17 and PostgreSQL. Create an empty database named `studyhub` (use pgAdmin or SQL `CREATE DATABASE studyhub;`).
2. From the project root, configure your own local database credentials:

```powershell
$env:DB_URL = 'jdbc:postgresql://localhost:5432/studyhub'
$env:DB_USERNAME = 'postgres'
$env:DB_PASSWORD = 'YOUR_LOCAL_PASSWORD'
.\mvnw.cmd clean compile
.\mvnw.cmd spring-boot:run
```

3. Open http://localhost:8080/login. On Linux/macOS use `./mvnw spring-boot:run` with exported environment variables.
4. The existing DataSeeder creates local sample data. Example demo account: `student1@gmail.com`, password `1`. Use only a disposable local database.

Optional integrations require your own sandbox credentials: `MAIL_USERNAME`, `MAIL_PASSWORD`, `PAYOS_CLIENT_ID`, `PAYOS_API_KEY`, `PAYOS_CHECKSUM_KEY`, `VNPAY_TMN_CODE`, `VNPAY_HASH_SECRET`, `VNPAY_URL`. Placeholder values do not enable working payments or email. Never commit real credentials.

## Status and limitations
This is a classroom prototype, not production-ready. Existing authentication stores/compares plaintext passwords and seed accounts have weak passwords. Do not expose this application publicly or process real payments. Build and runtime have not been independently verified in the packaging environment. Existing tests are limited to a Spring context smoke test. Database schema management defaults to `update` rather than destructive `create`.

## Credits
Original team repository: https://github.com/minhdang1101/G3-StudyHub

This portfolio snapshot retains the original team source and attribution; it does not claim sole authorship. Original Git history is excluded from this snapshot because it may contain credentials. Obtain permission from the team before publishing. Individual contributions should be described accurately in the CV.
