# Gabriel Teixeira Bernardes

### AI-Powered Full Stack Developer · Java · Spring Boot · Angular

Full Stack Developer focused on Java back-end, with a B.Sc. in Computer Science (IFSULDEMINAS, 2026). I build systems with Java, Spring Boot and Angular, and I use AI agents (Claude Code, Kiro) to ship faster, with an approved plan, tests and human code review on every change.

- **Now:** Full Stack Developer Intern at Prodemge, modernizing a legacy Java 8 system (JSF/PrimeFaces) into Java 21, Spring Boot 3 and Angular 19, on Oracle
- **Before:** QA Intern at the same company, automating end-to-end tests with Playwright
- **Building in public:** one new project or project update every week on [LinkedIn](https://linkedin.com/in/gabriel-t-bernardes)
- **Looking for:** remote or hybrid Full Stack / Java Back-End roles, in Brazil or abroad. Fluent in English

**Contact:** [LinkedIn](https://linkedin.com/in/gabriel-t-bernardes) · [Email](mailto:gabrielbernardesprf@gmail.com)

---

## Featured projects

### [saga-pedidos](https://github.com/Gabrieltbernardes/saga-pedidos): event-driven order processing
Three Spring Boot microservices (order, inventory and payment) that talk only through Kafka events, using the **Saga pattern with compensation**: if the payment is declined, the reserved stock is released.
- Outbox pattern, idempotent consumers, retry with backoff and Dead Letter Topics
- Integration tests with Testcontainers (real Kafka and PostgreSQL), including one that takes Kafka down mid-test
- One database per service, Flyway, correlationId across services, ADRs and sequence diagrams
- `Java 21` `Spring Boot 3` `Kafka` `PostgreSQL` `Flyway` `Testcontainers` `Docker Compose` `GitHub Actions`

### [fixed-income-api](https://github.com/Gabrieltbernardes/fixed-income-api): fixed-income investment simulator
REST API that simulates Brazilian fixed-income investments (CDB, LCI, LCA) and returns gross amount, regressive income tax and net amount.
- Domain rules in plain Java, `BigDecimal` with rounding only at the edge, so every response adds up to the cent
- Build fails below 80% coverage overall or 100% in the domain (JaCoCo); errors as Problem Details (RFC 9457)
- CI on GitHub Actions publishing a Docker image to GHCR; OpenAPI docs and Actuator health check
- `Java 21` `Spring Boot 3` `Bean Validation` `JUnit 5` `JaCoCo` `Docker` `GitHub Actions`

### [trilha-magica](https://github.com/Gabrieltbernardes/trilha-magica): my capstone project
Web platform where a whole class of children plays three cognitive games (Stroop, Corsi and Wisconsin) and the teacher gets each child's executive-function screening as soon as the session ends. Tested with 30 children in real classrooms.
- Back end in **plain Java, no frameworks**: REST routing on the JDK HTTP server, JDBC with prepared statements, layered architecture
- Data isolated per teacher and custom authentication: salted hashing, expiring sessions, account lockout
- Same schema on SQLite locally and PostgreSQL in production, switched by an environment variable
- `Java` `JDBC` `PostgreSQL` `SQLite` `JavaScript` `Chart.js` `Heroku`

---

## Other projects

| Project | What it is | Stack |
| :--- | :--- | :--- |
| [TranspoLogistics](https://github.com/Gabrieltbernardes/TranspoLogistics) | REST API for a transport company: drivers, customers and deliveries, with JWT authentication | Java, Spring Boot, Spring Security, JPA |
| [MiniMercadoAPP](https://github.com/Gabrieltbernardes/MiniMercadoAPP) | Mobile app to manage a small store: products, categories, stock movements and role-based access | React Native, Expo, TypeScript |
| [SONI](https://github.com/Gabrieltbernardes/Soni-Sistema_Organizacao_Nutricional_Inteligente) | Team project: web app for nutritionists and patients, with a custom auth API | React, TypeScript, PHP, MySQL |
| [ChatBOT](https://github.com/Gabrieltbernardes/ChatBOT) | CLI chatbot connected to DeepSeek R1 through the OpenRouter API | Python, LLM API |
| [CachorrosXGatos](https://github.com/Gabrieltbernardes/CachorrosXGatos) | Image classifier (cats vs. dogs) with transfer learning and fine-tuning on MobileNetV2 | Python, TensorFlow |
| [N-Queens with a genetic algorithm](https://github.com/Gabrieltbernardes/Desafrio-da-Rainha-alg.-genetico) | Solves the N-Queens problem by evolving a population of boards | Python |
| [pyBankApi](https://github.com/Gabrieltbernardes/pyBankApi) | Async banking API: accounts, deposits, withdrawals and statements | Python, FastAPI |
| [Social media engagement analysis](https://github.com/Gabrieltbernardes/Analise_Engajamento_Social) | Brand and campaign analysis written entirely in SQL | SQL |

Computer science coursework (AVL tree, Huffman coding, finite automata emulator and more) is in the other public repositories.

---

## Tech stack

| Back end | Front end | Data | Testing | AI & tools |
| :--- | :--- | :--- | :--- | :--- |
| Java (8, 21) | Angular | Oracle | JUnit 5 | Claude Code |
| Spring Boot 3 | TypeScript | PostgreSQL | Spring Boot Test | Kiro |
| Spring Data JPA / Hibernate | React | MySQL | Testcontainers | Git, GitLab |
| Kafka | React Native | SQLite | ArchUnit | GitHub Actions |
| REST APIs, Maven | HTML, CSS | Flyway | Playwright | Docker |

Also: Python (FastAPI, TensorFlow), PHP.

---

## Teaching

- **ENCOMP 2026:** co-taught "Core Principles of Back-End Development" (6 h): HTTP, REST, SQL and NoSQL, layered architecture, JWT and the OWASP Top 10
- **ENCOMP 2025:** taught introductory courses on cloud computing and deep learning
