# 1. Project requirements

> **Scope**: List the functional requirements from Deliverable 1, mark which ones were developed, and indicate the sprint. Add any new requirements defined during development.

### 1.1 Functional requirements

| ID | Requirement description | Developed | Sprint |
|---:|-------------------------|:---------:|:-----:|
| FR-01 | <User can sign up using email and password> | [x] | S1 |
| FR-02 | <Recruiter can post a job> | [x] | S2 |
| FR-03 | <Candidate can apply to a job> | [ ] | — |
| FR-04 | <AI assistant suggests improvements to the resume> | [x] | S3 |
| FR-05 | <…> | [ ] | — |

> **Format tip**: Write requirements as capabilities, en voz activa, medibles.  
> **Example**: “The system **sends** a confirmation email after successful registration.”

---

# 2. System design

## 2.1 Deployment view

<Brief description of the runtime topology and environments.>

- **Client**: <Flutter mobile app / React web>
- **API**: <Django REST / Express>
- **DB**: <PostgreSQL / MySQL / MongoDB> (version)
- **Auth**: <JWT / OAuth2>
- **Infra**: <Docker / Kubernetes / Render / AWS / Vercel> (regions, versions if relevant)
![Imagen de WhatsApp 2025-10-16 a las 18 32 22_65dd0d6f](https://github.com/user-attachments/assets/b399d3a1-651c-4be2-b8e4-f740247a2802)

**Diagram**  
_Add a PNG/SVG of your UML deployment diagram here:_

![Deployment diagram](./images/deployment.png)

> **Note**: Respect UML notation (nodes, artifacts, execution environments, communication paths, stereotypes).

## 2.2 Implementation view (Component diagram)

<Describe módulos y dependencias principales. Asegúrate de cubrir todos los requerimientos desarrollados.>

- **Modules**: `auth`, `jobs`, `applications`, `ai-assistant`, `notifications`
- **Dependencies**: `auth` → `users`, `ai-assistant` → external LLM API, etc.

**Diagram**  
![Component diagram](./images/components.png)

> **Checklist UML**  
> - [x] Interfaces y puertos  
> - [x] Dependencias dirigidas  
> - [x] Estereotipos (e.g., «service», «repository») cuando apliquen

## 2.3 Data model

_Brief rationale of the schema (normalization, claves foráneas, índices)._

- **Entities**: `User`, `Recruiter`, `Job`, `Application`, `Message`, `Resume`
- **Keys**: PK autoincrement, FKs con `ON DELETE RESTRICT` (o el que aplique)
- **Indices**: `jobs(title)`, `applications(job_id, user_id)`

**Diagram**  
![ER diagram](./images/data-model.png)

> **Tip**: Si es relacional, muestra **cardinalidades** 1–N / N–M con tabla puente; si es NoSQL, explica colecciones y referencias.

---

# 3. Repository

> The repository includes commits from every team member. Each commit message references the requirement ID (e.g., `feat(auth): FR-01 user signup with email/password`).

- **Main branches**: `main`, `develop`  
- **Feature branches**: `feature/ai-assistant`, `feature/jobs-crud`, …
- **Conventional commits** (recomendado): `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

**Links**
- Repo: <https://github.com/<org>/<repo>>
- Project board: <https://github.com/<org>/<repo>/projects/1>

<details>
  <summary><strong>Commit message template</strong></summary>

#4 Video 
- Link: 
