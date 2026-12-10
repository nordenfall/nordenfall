# Kirill Filimonenkov · Python Backend Engineer

GMT+3
[LinkedIn](https://www.linkedin.com/in/ai-first-python-norden) · [Email](mailto:kirill.nordenrpc@gmail.com) · [Telegram](https://t.me/mikharp)

I’m a Python backend engineer with nearly five years of experience building and operating backend services. I take services from business requirements through API and database design to deployment and monitoring. On a sports video platform, I designed the backend and moved video processing into background jobs, enabling an operator to handle 10–15 more orders per day. In my current role, I build internal platforms, improve the reliability of Kafka consumers, and integrate LLM agents with corporate APIs.

## Experience

### XELLON · Python Developer
May 2024 – Present

I build internal services for service engineers, automate business processes and integrate corporate systems.

- Reworked Kafka consumer acknowledgments and redelivery, reducing message loss during consumer restarts from 0.5% to 0%.
- Migrated PostgreSQL schemas on tables holding 1.5 million records in stages, keeping the service online throughout the migration with no data loss.
- Integrated an LLM agent that calls internal APIs to retrieve product information, cutting lookup time from 20 minutes to 2 minutes.
- Built an identity provider for three internal platforms. Implemented token rotation, Redis-backed sessions and permission checks for automated operations.
- Migrated a desktop application to a FastAPI service, cutting average release delivery time from 2 days to 5 minutes.
- Set up monitoring and distributed tracing for five backend services with Prometheus, Grafana and OpenTelemetry, reducing incident detection time from 1 hour to 10 minutes.
- Introduced multi-stage Docker builds and isolated build dependencies, cutting rebuild time in CI/CD from 15 minutes to 5 minutes.

**Stack** · Python, FastAPI, PostgreSQL, SQLAlchemy, Apache Kafka, Redis, Docker, Kubernetes, CI/CD, Prometheus, Grafana, OpenTelemetry

### A2CYBER · Python Developer
January 2022 – May 2024

I designed the backend and data model for a sports video processing platform in collaboration with the ML team.

- Built an asynchronous video processing pipeline with Celery and RabbitMQ and integrated the ML components. Background processing enabled an operator to handle 10–15 additional orders per day.
- Designed nine modules with explicit API contracts so the team could develop them in parallel. Integrating a new module took two days on average.
- Redesigned indexes and optimized frequently used PostgreSQL queries, reducing employee data load time from 3 seconds to 500 ms.
- Built a shared PostgreSQL and SQLAlchemy data model and validated order status transitions, eliminating discrepancies that had caused users to see the wrong status.
- Combined nine services into a reproducible Docker Compose and Nginx test environment, reducing setup time from 3 hours to 1 hour.
- Built a REST API with FastAPI and Pydantic. Created a Postman collection of 700+ scenarios covering 120 endpoints, cutting pre-release regression testing from 1 hour to 15 minutes.

**Stack** · Python, FastAPI, Pydantic, PostgreSQL, SQLAlchemy, Celery, RabbitMQ, Docker Compose, Nginx, Postman

## Education and languages

**MIREA – Russian Technological University** · Computer Science and Engineering, 2022  
Russian (native) · English (B2, upper intermediate)
