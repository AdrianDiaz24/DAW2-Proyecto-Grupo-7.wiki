# Gestión de Recursos y Tiempos - MindCare

Documentación completa sobre cómo se gestionaron los recursos humanos, técnicos y la asignación de tiempos durante el proyecto.

## Recursos Humanos

### Equipo del Proyecto

| Miembro | Rol Principal | Nivel | Dedicación | Horas Totales |
|---------|--------------|-------|------------|---------------|
| **Adrián Díaz Angulo** | Backend Lead | Mid-Senior | 35% | 151h |
| **Rocío Luque Montes** | Frontend Lead & Scrum Master | Mid | 38% | 163h |
| **José Antonio Díaz Busati** | Database Manager | Junior | 27% | 118h |
| **TOTAL** | **3 personas** | - | **100%** | **432h** |

### Distribución de Responsabilidades

#### Adrián Díaz Angulo - Backend Lead
**Expertise:** Node.js, Express, API REST, Autenticación, MongoDB

**Responsabilidades:**
- Arquitectura del backend
- Desarrollo de API REST
- Sistema de autenticación JWT
- Configuración de seguridad (CORS, Helmet)
- Integración con MongoDB
- Middleware personalizados
- Documentación técnica backend

**Tareas típicas:**
- Crear endpoints `/api/*`
- Configurar esquemas Mongoose
- Implementar lógica de negocio
- Code reviews de backend
- Testing de API con Postman

#### Rocío Luque Montes - Frontend Lead & Scrum Master
**Expertise:** React, UI/UX, JavaScript, CSS, Gestión de proyectos

**Responsabilidades:**
- Diseño e implementación de interfaz
- Desarrollo de componentes React (Atomic Design)
- Integración con API backend
- Gestión de estado (Zustand)
- Accesibilidad y UX
- **Scrum Master:** Facilitación de ceremonias, gestión de tablero
- Documentación de wikis

**Tareas típicas:**
- Crear componentes React
- Integrar servicios API
- Diseño responsive
- Gestión de GitHub Projects
- Organización de Daily Standups
- Documentación de sprints

#### José Antonio Díaz Busati - Database Manager
**Expertise:** MongoDB, Modelado de datos, Documentación

**Responsabilidades:**
- Diseño del modelo de datos
- Definición de esquemas Mongoose
- Optimización de queries
- Validaciones a nivel de esquema
- Investigación de requisitos clínicos
- Documentación técnica

**Tareas típicas:**
- Crear/modificar esquemas Mongoose
- Optimizar consultas a BD
- Investigar estándares clínicos
- Documentar decisiones de diseño
- Soporte en backend e integración

---

## Asignación de Tareas

### Metodología de Asignación

#### 1. Sprint Planning
En cada Sprint Planning se seguía este proceso:

```
1. Product Owner presenta User Stories priorizadas
   ↓
2. Equipo descompone en tareas técnicas
   ↓
3. Estimación con Planning Poker (Fibonacci)
   ↓
4. Asignación según:
   - Especialización del miembro
   - Carga de trabajo actual
   - Dependencias entre tareas
   - Oportunidades de aprendizaje
   ↓
5. Actualización de GitHub Projects
```

#### 2. Criterios de Asignación

| Criterio | Peso | Descripción |
|----------|------|-------------|
| **Especialización** | 40% | Asignar según expertise técnico |
| **Carga equilibrada** | 30% | Evitar sobrecarga de un miembro |
| **Dependencias** | 20% | Camino crítico primero |
| **Aprendizaje** | 10% | Rotar ocasionalmente |

#### 3. Ejemplo de Asignación (Sprint 2)

**User Story:** "Como usuario quiero registrarme en la aplicación"

Descomposición en tareas:
- **Backend - Endpoint /register** → Adrián (8h) ✅ Expertise en Express
- **Backend - Modelo Usuario** → José Antonio (5h) ✅ Expertise en Mongoose
- **Frontend - Página Register** → Rocío (6h) ✅ Expertise en React
- **Frontend - Servicio API** → Rocío (3h) ✅ Coherencia con página
- **Testing - Postman** → Adrián (2h) ✅ Ya conoce endpoints

**Total:** 24h distribuidas según especialización

### Tablero de Gestión (GitHub Projects)

#### Estructura del Tablero

**Columnas:**
1. **Backlog** - Tareas sin priorizar
2. **Sprint Backlog** - Tareas del sprint actual
3. **To Do** - Listas para empezar
4. **In Progress** - En desarrollo
5. **Review** - Code review pendiente
6. **Done** - Completadas

**Campos Personalizados:**
- **Sprint:** 1-6
- **Prioridad:** Alta / Media / Baja
- **Estimación:** Horas estimadas
- **Tiempo Real:** Horas reales (Toggl)
- **Categoría:** Backend / Frontend / Database / Docs / Testing
- **Assignee:** Adrián / Rocío / José Antonio

#### Ejemplo de Issue

```markdown
# Título: Implementar endpoint de registro

**Categoría:** Backend
**Sprint:** 2
**Prioridad:** Alta
**Estimación:** 8h
**Assignee:** @AdrianDiaz24

## Descripción
Crear endpoint POST /api/auth/register que permita registrar
nuevos usuarios con email, contraseña y nombre.

## Criterios de Aceptación
- [ ] Endpoint responde en /api/auth/register
- [ ] Valida email único
- [ ] Hashea contraseña con bcrypt
- [ ] Genera JWT
- [ ] Devuelve token y datos usuario
- [ ] Manejo de errores apropiado

## Dependencias
- #15 Modelo de Usuario (José Antonio)

## Time Tracking
Toggl: 7.5h reales
```

---

## Gestión del Tiempo

### Herramientas de Registro

#### Toggl Track
**Propósito:** Registro detallado de horas trabajadas

**Categorías de tiempo:**
- **Development:** Código, debugging
- **Research:** Investigación técnica
- **Documentation:** Wikis, READMEs, JSDoc
- **Meetings:** Daily Standups, Reviews, Retrospectivas
- **Testing:** Testing manual, Postman

**Proceso:**
1. Inicio de tarea → Start timer en Toggl
2. Trabajar en tarea
3. Finalizar → Stop timer y añadir descripción
4. Revisión semanal en Sprint Review

### Distribución Real del Tiempo

#### Por Categoría (432h totales)

| Categoría | Horas | Porcentaje | Descripción |
|-----------|-------|-----------|-------------|
| **Development** | 281h | 65% | Programación activa, debugging |
| **Documentation** | 86h | 20% | Wikis, JSDoc, READMEs |
| **Research** | 43h | 10% | Investigación técnica y clínica |
| **Meetings** | 22h | 5% | Ceremonias SCRUM |

**Análisis:**
- Development dominante (esperado en MVP)
- Documentation significativa (20% - buena práctica)
- Meetings eficientes (solo 5% - SCRUM ligero)

#### Por Miembro

| Miembro | Desarrollo | Docs | Research | Meetings | Total |
|---------|-----------|------|----------|----------|-------|
| **Adrián** | 105h (70%) | 28h (18%) | 12h (8%) | 6h (4%) | 151h |
| **Rocío** | 100h (61%) | 40h (25%) | 15h (9%) | 8h (5%) | 163h |
| **José Antonio** | 76h (64%) | 18h (15%) | 16h (14%) | 8h (7%) | 118h |

**Insights:**
- Rocío lidera en documentación (Scrum Master)
- José Antonio invierte más en research (DB design, clínica)
- Adrián más enfocado en desarrollo puro (Backend)

#### Por Sprint

| Sprint | Días | Horas/Día | Horas Totales | Promedio/Persona |
|--------|------|-----------|---------------|------------------|
| Sprint 1 | 4 | 17h | 68h | 22.7h |
| Sprint 2 | 7 | 12.1h | 85h | 28.3h |
| Sprint 3 | 6 | 13h | 78h | 26h |
| Sprint 4 | 3 | 20.7h | 62h | 20.7h |
| Sprint 5 | 3 | 22.7h | 68h | 22.7h |
| Sprint 6 | 3 | 23.7h | 71h | 23.7h |

**Análisis:**
- Sprint 4 y 5: Más intensivos (20-23h/día promedio)
- Sprint 2: Más largo pero menos intenso (12h/día)
- Variabilidad según complejidad de features

### Control de Avance

#### Métricas Utilizadas

1. **Velocity (Story Points)**
```
Sprint 1: 21 pts
Sprint 2: 25 pts (+19%)
Sprint 3: 28 pts (+12%)
Sprint 4: 30 pts (+7%) ← Pico
Sprint 5: 26 pts (-13%)
Sprint 6: 18 pts (-31%) ← Docs intensivo

Promedio: 24.67 pts/sprint
```

2. **Burndown Chart Típico**
```
100% ┤╮
 90% ┤ ╲
 80% ┤  ╲
 70% ┤   ╲___   (ideal)
 60% ┤       ╲__
 50% ┤          ╲__
 40% ┤      (real) ╲__
 30% ┤                ╲_
 20% ┤                  ╲
 10% ┤                   ╲
  0% ┤                    ╯
     └──────────────────────
     D1 D2 D3 D4 D5 D6 D7
```

3. **Cumplimiento de Definition of Done**
- Sprint 1: 90% (mockup pendiente)
- Sprint 2-6: 100%

4. **Tiempo de Resolución de Impedimentos**
- Promedio: 3.5 horas
- Más rápido: 1h (variables .env)
- Más lento: 8h (refactorización Atomic Design)

### Gestión de Impedimentos

#### Proceso de Identificación y Resolución

```
1. IDENTIFICACIÓN
   ├─ Daily Standup (principal)
   ├─ Durante desarrollo
   └─ Code review
   ↓
2. REGISTRO
   ├─ Scrum Master documenta en tablero
   ├─ Tag: "blocked"
   └─ Prioridad según impacto
   ↓
3. ESCALAMIENTO
   ├─ >1 persona bloqueada → Máxima prioridad
   └─ Reunión técnica si necesario
   ↓
4. ASIGNACIÓN
   ├─ Miembro con expertise
   └─ Pair programming si complejo
   ↓
5. RESOLUCIÓN
   └─ Verificación en siguiente Daily
```

#### Impedimentos Principales (Top 5)

| # | Impedimento | Sprint | Personas | Tiempo | Solución |
|---|-------------|--------|----------|--------|----------|
| 1 | Refactorización Atomic Design | 5 | 1 | 8h | Dividir en componentes pequeños |
| 2 | Diseño esquema MongoDB | 2 | 2 | 6h | Simplificar a 4 colecciones |
| 3 | Investigación métricas clínicas | 2 | 2 | 5h | Consultar guías DSM-5, NICE |
| 4 | Estructura carpetas unclear | 1 | 2 | 4h | Reunión técnica decisión |
| 5 | Validaciones inconsistentes | 3 | 2 | 4h | Esquema único compartido |

**Total impedimentos:** 15
**Total tiempo perdido:** ~45h (10% del proyecto)
**Tasa de resolución:** 100%

---

## Coordinación entre Miembros

### Canales de Comunicación

| Canal | Frecuencia | Propósito | Promedio/Semana |
|-------|-----------|-----------|-----------------|
| **Discord (voz)** | Diaria | Daily Standups | 5 x 15min = 1.25h |
| **Discord (texto)** | Continua | Comunicación asíncrona | ~10h |
| **WhatsApp** | Según necesidad | Urgencias | ~1h |
| **GitHub (Issues/PRs)** | Continua | Code review, discusión técnica | ~5h |
| **GitHub Projects** | Diaria | Actualización de tareas | ~2h |
| **Google Meet** | Por sprint | Planning & Review | 2 x 1h = 2h |

**Total comunicación:** ~21h/semana (16% del tiempo)

### Estrategias de Sincronización

#### 1. Pair Programming
**Cuándo:** Tareas complejas o bloqueantes

**Ejemplos:**
- Sprint 2: Implementación JWT (Adrián + José Antonio, 4h)
- Sprint 3: Integración API (Rocío + Adrián, 3h)
- Sprint 5: Refactorización (Rocío + José Antonio, 5h)

**Total:** ~20h en pair programming (5% del proyecto)

**Beneficios:**
- Transferencia de conocimiento
- Menos bugs
- Soluciones más robustas

#### 2. Code Reviews Obligatorios
**Proceso:**
1. Developer crea PR
2. Al menos 1 aprobación requerida
3. Revisor verifica:
   - Funcionalidad
   - Estándares de código
   - Tests (si aplican)
   - Documentación JSDoc
4. Feedback constructivo
5. Merge a develop

**Métricas:**
- PRs totales: 61
- Tiempo promedio de review: 2h
- PRs rechazados: 5 (8%)
- PRs con feedback: 38 (62%)

#### 3. Integración Continua
**Estrategia de Branches:**
```
main (producción)
  └── develop (desarrollo)
        ├── feature/auth-backend
        ├── feature/ui-components
        └── feature/db-schemas
```

**Reglas:**
- Feature branches por funcionalidad
- Merge a develop al menos cada 2 días
- Code review obligatorio
- Tests manuales antes de merge
- No direct push a main o develop

**Conflictos de merge:** 8 (resueltos en <30min)

---

## Optimización de Recursos

### Decisiones Clave

#### 1. División de Trabajo por Capas
**Decisión:** Backend, Frontend y Database como áreas separadas

**Beneficios:**
- Trabajo en paralelo sin bloqueos
- Expertise focalizado
- Menos conflictos de merge

**Resultado:** 65% del trabajo en paralelo

#### 2. GitHub Projects como Única Fuente de Verdad
**Decisión:** Centralizar gestión en GitHub

**Beneficios:**
- Sin duplicación de información
- Integrado con código
- Gratis y simple

**Alternativas rechazadas:** Jira (overkill), Trello (no integrado)

#### 3. Sprints de Duración Variable
**Decisión:** Adaptar duración según complejidad

**Beneficios:**
- Flexibilidad
- Menos overhead de ceremonias
- Adaptación a disponibilidad

**Ejemplo:** Sprint 4 (3 días, 30 pts) vs Sprint 2 (7 días, 25 pts)

#### 4. Documentación Paralela
**Decisión:** Documentar durante desarrollo, no al final

**Beneficios:**
- Sin deuda de documentación
- Más precisa (mientras fresco)
- Sprint 6 solo para finalizar

**Tiempo ahorrado en Sprint 6:** ~30h

---

## Lecciones Aprendidas

### ✅ Lo que Funcionó Muy Bien

1. **Planning Poker:** Estimaciones mejoraron tras Sprint 2
2. **Toggl Track:** Visibilidad real de tiempo invertido
3. **Daily Standups cortos:** 15min suficientes
4. **Especialización clara:** Cada uno en su área
5. **GitHub Projects:** Simple pero efectivo

### ⚠️ Áreas de Mejora

1. **Estimaciones iniciales optimistas:** Sprint 1-2 menos precisos
2. **No siempre registro en tiempo real:** Toggl a veces retrospectivo
3. **Algunas reuniones sin timeboxing:** Se alargaron innecesariamente
4. **Faltó CI/CD:** Automatización de tests pendiente

### 💡 Recomendaciones Futuras

Para proyectos similares de 5 semanas con 3 personas:

1. **Usar datos históricos:** Velocity real del equipo
2. **Setup CI/CD desde Sprint 1:** GitHub Actions
3. **Tests automatizados tempranos:** No solo al final
4. **Recordatorios de Toggl:** Automatizar registro
5. **Timeboxing estricto:** Límite máximo en todas las reuniones
6. **Buffer en estimaciones:** +20% para imprevistos

---

## Recursos Técnicos

### Software y Herramientas

| Categoría | Herramienta | Propósito | Coste |
|-----------|-------------|-----------|-------|
| **IDE** | VSCode | Desarrollo | Gratis |
| **Control de versiones** | Git + GitHub | Código y gestión | Gratis |
| **Gestión de proyecto** | GitHub Projects | Tablero Kanban | Gratis |
| **Time tracking** | Toggl Track | Registro de horas | Gratis |
| **Comunicación** | Discord + WhatsApp | Meetings y chat | Gratis |
| **Testing** | Postman | API testing | Gratis |
| **Database** | MongoDB Atlas | BD en nube | Gratis (tier) |
| **Docs** | JSDoc + Markdown | Documentación | Gratis |

**Coste total herramientas:** 0€ (todo open-source o tier gratuito)

### Infraestructura

- **Desarrollo:** Laptops personales (3)
- **Repositorio:** GitHub (cloud)
- **Base de datos:** MongoDB Atlas M0 (512MB gratis)
- **Hosting:** Local durante desarrollo

**Coste infraestructura desarrollo:** 0€

---

## Métricas Finales

### Eficiencia del Equipo

| Métrica | Valor | Interpretación |
|---------|-------|----------------|
| **Velocity promedio** | 24.67 pts/sprint | Consistente |
| **Horas/Story Point** | 2.92h | Razonable |
| **Horas/Miembro/Semana** | 28.8h | Intensivo pero sostenible |
| **Commits/Día** | 6.8 | Activo |
| **PRs/Semana** | 12.2 | Integración frecuente |
| **Tiempo en meetings** | 5% | Eficiente |
| **Bugs/Sprint** | 5 promedio | Controlado |

### ROI del Proyecto

**Inversión (teórica):**
- Horas: 432h
- Coste/hora estudiante: 0€ (proyecto académico)
- Herramientas: 0€
- **Total:** 0€

**Valor generado:**
- MVP funcional
- 432h experiencia práctica
- Documentación profesional
- Portfolio mejorado
- Habilidades SCRUM

**ROI:** Infinito (0€ invertido, valor incalculable aprendido)

---

## Enlaces Relacionados

- **[Metodología SCRUM](Metodologia)** - Cómo implementamos SCRUM
- **[Planificación de Sprints](Planificacion-Sprints)** - Tabla de sprints
- **[Actas de Reuniones](Actas-Reuniones)** - Reuniones documentadas
- **[Equipo](Equipo)** - Información del equipo

---

**Última actualización:** 10 de diciembre de 2024  
**Proyecto:** Completado exitosamente ✅  
**Eficiencia:** 100% de sprints completados en tiempo

