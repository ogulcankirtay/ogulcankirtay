# Hi, I'm Oğulcan Kırtay

**Software Engineer based in Konya, Türkiye.** I mainly build backend services with **Java and Spring Boot**, and I also work with **.NET**, **React** and mobile (**Kotlin**, **Flutter**).

Lately I've been working on business integrations in Spring Boot: messaging platforms (WhatsApp, Instagram, Messenger), ad lead attribution, calendar sync and data imports.

[![Portfolio](https://img.shields.io/badge/Portfolio-ogulcankirtay.github.io-111111?style=flat&logo=githubpages&logoColor=white)](https://ogulcankirtay.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Oğulcan_Kırtay-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/o%C4%9Fulcan-k%C4%B1rtay/)
[![Email](https://img.shields.io/badge/Email-ogulcankirtay8%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:ogulcankirtay8@gmail.com)

## Latest work

### [Vigil](https://github.com/ogulcankirtay/vigil): uptime monitoring and public status pages
Checks HTTP, TCP and heartbeat (cron job) monitors, opens and resolves incidents, sends alerts by e-mail and webhook, and publishes a status page. It is a self-hosted alternative to tools like UptimeRobot.
- Runs safely on several instances: the scheduler claims due checks with `FOR UPDATE SKIP LOCKED` and leases.
- Alerts are never lost or sent twice: a transactional outbox with retries and exponential backoff.
- Live dashboard over Server-Sent Events. Checks run on virtual threads. An SSRF guard blocks private addresses.

`Spring Boot 4` `Java 25` `PostgreSQL` `Flyway` `React` `Testcontainers` `Docker` `GitHub Actions`

### [Slotly](https://github.com/ogulcankirtay/slotly): online appointment booking for small businesses
Hair salons, clinics and studios share a booking link. Customers pick a service, staff member and time, and can cancel or reschedule from the link in their confirmation e-mail. The owner gets a staff calendar, reminders and insights.
- No double booking, even under concurrent requests: a PostgreSQL exclusion constraint (`tstzrange` + GiST).
- Availability engine written as a pure function: working hours, breaks, time off, buffers and DST changes.
- Idempotent booking API, rate limiting, iCal feeds per staff member, and reminders sent through an outbox.

`Spring Boot 4` `Java 25` `PostgreSQL` `React` `Tailwind` `Testcontainers` `Docker` `GitHub Actions`

## Other projects

| Project | What it is | Stack |
|---|---|---|
| [**Galerist**](https://github.com/ogulcankirtay/Galerist) | REST API for a car dealership: dealers, cars, customers and car sales with live USD/TRY conversion | Spring Boot · Spring Security (JWT + refresh tokens) · PostgreSQL · Swagger |
| [**Event Management System**](https://github.com/ogulcankirtay/event-manegment-system) | REST API for creating and listing events | Spring Boot · MongoDB · MapStruct · Docker Compose |
| [**TaskManager**](https://github.com/ogulcankirtay/TaskManager) | Full-stack task tracker with a layered API and a SPA frontend | ASP.NET Core (.NET 10) · EF Core · PostgreSQL · React · TypeScript |
| [**Lane Tracking Simulation**](https://github.com/ogulcankirtay/Lane-Tracking-Simulation) | A Unity car steered by a Python script that detects lane lines from screen captures | Unity · C# · Python · OpenCV · NumPy |
| [**Car Tracking System**](https://github.com/ogulcankirtay/Car-Tracking-System) | Shows each user's vehicles and their recent GPS positions on a map | ASP.NET · Redis · RabbitMQ · SQL Server |
| [**Academician Search System**](https://github.com/ogulcankirtay/Academician-Search-System) | Graph of academics and publications with live search | Node.js · Express · Neo4j |

**Mobile:** [NewsApp](https://github.com/ogulcankirtay/NewsApp) (multi-module Kotlin, Clean Architecture) · [Biletim](https://github.com/ogulcankirtay/Biletim) (Flutter) · [meals_app](https://github.com/ogulcankirtay/meals_app) (Flutter, Riverpod) · [MovieApp](https://github.com/ogulcankirtay/MovieApp) (Kotlin, MVVM, Room)

## Tech stack

**Backend**
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat&logo=dotnet&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)

**Data and messaging**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat&logo=neo4j&logoColor=white)

**Frontend and mobile**
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)

**Tools**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-291A3F?style=flat&logo=testcontainers&logoColor=white)
