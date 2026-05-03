# Prompts Iniciales - Aldrin Leal (AL)

## Contexto del ejercicio

Ejercicio de modelado de base de datos para el sistema LTI (Talent Tracking System).
El objetivo fue expandir el esquema Prisma existente para soportar el flujo completo
de aplicaciones a posiciones, incluyendo entrevistas y flujos de entrevista.

---

## Prompt 1 — Análisis del ERD y planificación del esquema

**Herramienta**: Claude Code (claude-sonnet-4-6)

**Prompt**:
```
Tengo un proyecto LTI con un schema Prisma existente que incluye Candidate, Education,
WorkExperience y Resume. Necesito expandirlo con las siguientes entidades del ERD:

- COMPANY, EMPLOYEE, POSITION, INTERVIEW_FLOW, INTERVIEW_STEP, INTERVIEW_TYPE,
  APPLICATION, INTERVIEW

El ERD en formato Mermaid es:
[ERD proporcionado en el enunciado del ejercicio]

Por favor:
1. Analiza el schema.prisma actual
2. Añade los nuevos modelos respetando el ERD
3. Aplica buenas prácticas: índices en claves foráneas y columnas de búsqueda frecuente,
   tipos de datos correctos (Decimal para salarios, Date para fechas, Text para campos
   largos)
4. Mantén la relación entre Candidate y Application
5. Genera la migración con Prisma
```

**Resultado**: Se actualizó `backend/prisma/schema.prisma` con los 8 nuevos modelos
y se ejecutó `npx prisma migrate dev --name add_lti_entities`.

---

## Prompt 2 — Corrección de imagen Docker para podman

**Herramienta**: Claude Code

**Prompt** (implícito, como feedback durante ejecución):
```
El docker-compose.yml usa la imagen "postgres" sin calificar, lo que falla en podman
por la política de short-name resolution. Cambia la imagen a
docker.io/library/postgres:16 para que funcione con podman-compose.
```

**Resultado**: Se actualizó `docker-compose.yml` para usar `docker.io/library/postgres:16`.

---

## Decisiones de diseño tomadas

### Índices añadidos (más allá del ERD original)

| Tabla | Columna(s) indexadas | Justificación |
|-------|---------------------|---------------|
| Candidate | email | Búsqueda frecuente en login/deduplicación |
| Education, WorkExperience, Resume | candidateId | FK — carga de relaciones del candidato |
| Company | name | Búsqueda por nombre de empresa |
| Employee | companyId, email | FK y búsqueda por email |
| InterviewStep | interviewFlowId, interviewTypeId | FK — carga de pasos del flujo |
| Position | companyId, interviewFlowId, status | FK + filtrado por estado |
| Application | positionId, candidateId, status | FK + filtrado por estado de aplicación |
| Interview | applicationId, interviewStepId, employeeId | FK — joins frecuentes |

### Tipos de datos

- `salaryMin` / `salaryMax`: `Decimal(10,2)` en lugar de `numeric` genérico — precisión financiera
- `applicationDeadline` / `applicationDate` / `interviewDate`: `Date` (no `DateTime`) — solo se necesita fecha
- Campos largos (`description`, `requirements`, `responsibilities`, etc.): `Text` sin límite explícito
- Campos de estado (`status`, `result`, `employmentType`): `VarChar(50)` — valores cortos y predecibles

### Normalización aplicada

- `InterviewType` separado de `InterviewStep`: permite reutilizar tipos en múltiples flujos
- `InterviewFlow` como entidad independiente: un mismo flujo puede asignarse a múltiples posiciones
- `Company` centraliza datos de empresa: evita duplicación entre Employee y Position
