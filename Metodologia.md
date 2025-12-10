# Metodología - MindCare

Proceso de desarrollo ágil utilizado en el proyecto.

## Metodología Ágil: SCRUM

MindCare se ha desarrollado siguiendo la metodología SCRUM adaptada a un equipo pequeño de 3 personas y un plazo ajustado de 5 semanas.

## Roles del Equipo

### Roles SCRUM Aplicados

En MindCare hemos aplicado los roles fundamentales de SCRUM adaptados a un equipo de 3 personas:

| Rol | Persona | Responsabilidades |
|-----|---------|-------------------|
| **Product Owner** | Adrián Díaz / José Antonio Díaz (rotativo) | Definir visión, priorizar backlog, tomar decisiones de producto, validar incrementos |
| **Scrum Master** | Rocío Luque (principal) | Facilitar ceremonias, remover impedimentos, mantener tablero y documentación |
| **Development Team** | Todo el equipo | Desarrollo, testing, documentación, estimación |

### Tabla de Roles Rotativos por Sprint

Para garantizar el aprendizaje de todos los miembros y evitar dependencias, algunos roles rotaron entre sprints:

| Sprint | Período | Scrum Master | Product Owner | Backend Lead | Frontend Lead | Database/Docs |
|--------|---------|--------------|---------------|--------------|---------------|---------------|
| **Sprint 1** | 07-11 al 14-11 | Rocío Luque | José Antonio Díaz | Adrián Díaz | Rocío Luque | José Antonio Díaz |
| **Sprint 2** | 14-11 al 21-11 | Rocío Luque | José Antonio Díaz | Adrián Díaz | Rocío Luque | José Antonio Díaz |
| **Sprint 3** | 21-11 al 26-11 | Rocío Luque | Adrián Díaz | Adrián Díaz | Rocío Luque | José Antonio Díaz |
| **Sprint 4** | 26-11 al 28-11 | Rocío Luque | Adrián Díaz | Adrián Díaz | Rocío Luque | José Antonio Díaz |
| **Sprint 5** | 03-12 al 05-12 | Rocío Luque | Adrián Díaz | Adrián Díaz | Rocío Luque | José Antonio Díaz |
| **Sprint 6** | 08-12 al 10-12 | Rocío Luque | Adrián Díaz | Adrián Díaz | Rocío Luque | José Antonio Díaz |

**Nota:** Aunque Rocío mantuvo el rol de Scrum Master durante todo el proyecto por su liderazgo en gestión, el rol de Product Owner rotó entre Adrián y José Antonio según las necesidades de cada sprint.

## Sprints

### Configuración
- **Duración:** Variable (3-7 días según complejidad)
- **Total de sprints:** 6
- **Período:** 7 noviembre - 10 diciembre 2024

### Sprint 1: Setup y Arquitectura Base
**Duración:** 4 días (14-18 nov)  
**Objetivos:**
- Configurar repositorio y estructura
- Setup backend (Express + MongoDB)
- Setup frontend (React)
- Primera conexión

**Resultado:** Base técnica establecida ✅

### Sprint 2: Autenticación
**Duración:** 4 días (18-22 nov)  
**Objetivos:**
- Sistema de registro y login
- JWT implementado
- Middleware de autenticación
- Páginas de auth en frontend

**Resultado:** Sistema de autenticación completo ✅

### Sprint 3: Diario Personal
**Duración:** 5 días (22-27 nov)  
**Objetivos:**
- CRUD de entradas de diario
- Interfaz de escritura
- Listado de entradas
- Formulario inicial de usuario

**Resultado:** Diario funcional ✅

### Sprint 4: Seguimiento Diario
**Duración:** 6 días (27 nov - 3 dic)  
**Objetivos:**
- Sistema de tracking (emociones, sueño, actividades)
- Contactos de emergencia
- Visualización de registros

**Resultado:** Tracking implementado ✅

### Sprint 5: Optimización y UI/UX
**Duración:** 4 días (3-7 dic)  
**Objetivos:**
- Refactorización con Atomic Design
- Mejoras de UX
- Validaciones
- Manejo de errores mejorado

**Resultado:** UX pulida ✅

### Sprint 6: Despliegue y Documentación
**Duración:** 3 días (7-10 dic)  
**Objetivos:**
- Testing exhaustivo
- Documentación completa (JSDoc, wikis, API)
- Colección de Postman
- Preparación para despliegue

**Resultado:** Proyecto documentado y listo ✅

## Ceremonias SCRUM

### Planning (Planificación del Sprint)
**Cuándo:** Inicio de cada sprint  
**Duración:** 1-2 horas  
**Participantes:** Todo el equipo

**Agenda:**
1. Review del backlog
2. Selección de user stories
3. Estimación con Planning Poker
4. Definir objetivos del sprint
5. Asignar tareas

### Daily Standup (Reunión Diaria)
**Cuándo:** Diariamente  
**Duración:** 15 minutos  
**Formato:** Presencial o Discord

**Preguntas:**
1. ¿Qué hice ayer?
2. ¿Qué haré hoy?
3. ¿Tengo impedimentos?

### Sprint Review (Revisión)
**Cuándo:** Final de cada sprint  
**Duración:** 1 hora  
**Participantes:** Todo el equipo

**Agenda:**
1. Demo de funcionalidades completadas
2. Feedback del Product Owner
3. Actualizar product backlog

### Sprint Retrospective (Retrospectiva)
**Cuándo:** Después del Sprint Review  
**Duración:** 30-45 minutos  
**Participantes:** Development Team

**Formato: Start-Stop-Continue**
- **Start:** ¿Qué deberíamos empezar a hacer?
- **Stop:** ¿Qué deberíamos dejar de hacer?
- **Continue:** ¿Qué funciona bien y debemos mantener?

## Gestión del Backlog

### Product Backlog
Lista priorizada de todas las funcionalidades deseadas.

**Formato de User Stories:**
```
Como [rol]
Quiero [funcionalidad]
Para [beneficio]

Criterios de aceptación:
- [ ] Criterio 1
- [ ] Criterio 2
```

**Ejemplo:**
```
Como usuario registrado
Quiero crear entradas en mi diario
Para registrar mis pensamientos y emociones

Criterios de aceptación:
- [ ] Puedo escribir título y contenido
- [ ] La entrada se guarda en mi cuenta
- [ ] Puedo ver mis entradas anteriores
```

### Sprint Backlog
Tareas seleccionadas para el sprint actual.

**Priorización:** MoSCoW
- **Must have:** Imprescindible
- **Should have:** Importante
- **Could have:** Deseable
- **Won't have:** Fuera del scope

## Estimación

### Planning Poker
Usamos la secuencia de Fibonacci para estimar complejidad:

| Puntos | Complejidad | Tiempo estimado |
|--------|-------------|-----------------|
| 1 | Muy simple | 1-2 horas |
| 2 | Simple | 2-4 horas |
| 3 | Moderado | 4-8 horas |
| 5 | Complejo | 1-2 días |
| 8 | Muy complejo | 2-3 días |
| 13 | Épico | 3-5 días (dividir) |

**Proceso:**
1. Product Owner lee la user story
2. Cada miembro elige una carta (sin mostrar)
3. Todos revelan simultáneamente
4. Si hay desacuerdo, discutir y re-estimar
5. Llegar a consenso

## Herramientas Utilizadas

### Gestión de Proyecto
- **GitHub Projects:** Tablero Kanban
- **GitHub Issues:** User stories y bugs
- **GitHub Milestones:** Sprints

### Comunicación
- **Discord:** Daily standups y comunicación async
- **WhatsApp:** Urgencias
- **Google Meet:** Sprint planning y reviews

### Desarrollo
- **Git/GitHub:** Control de versiones
- **VSCode:** IDE principal
- **Postman:** Testing de API
- **MongoDB Compass:** Visualización de BD

### Documentación
- **JSDoc:** Documentación de código
- **GitHub Wiki:** Documentación de proyecto
- **Google Docs:** Documentos de planificación

### Tracking
- **Toggl Track:** Registro de horas trabajadas
- **GitHub Insights:** Métricas de commits y actividad

## Métricas del Proyecto

### Velocidad del Equipo
**Story Points por sprint:**
- Sprint 1: 21 puntos
- Sprint 2: 25 puntos
- Sprint 3: 28 puntos
- Sprint 4: 30 puntos
- Sprint 5: 26 puntos
- Sprint 6: 18 puntos

**Promedio:** 24.67 puntos/sprint

### Burndown Chart
Seguimiento del progreso del sprint (tracking visual de tareas completadas vs tiempo).

### Horas Trabajadas
**Total:** 432 horas en 5 semanas

**Distribución por rol:**
- Backend (Adrián): ~35%
- Frontend (Rocío): ~40%
- Database/Integration (José Antonio): ~25%

## Definition of Done (DoD)

Una tarea se considera "Done" cuando:

- [x] Código escrito y funcional
- [x] Tests (manuales mínimo)
- [x] Code review aprobado
- [x] Documentación JSDoc añadida
- [x] Integrado en develop sin conflictos
- [x] Product Owner ha validado
- [x] Sin bugs conocidos

## Adaptaciones al Contexto

### Equipo Pequeño
- Roles flexibles (todos desarrollan)
- Ceremonias más cortas
- Comunicación directa y frecuente

### Plazo Corto
- Sprints variables según urgencia
- MVP bien definido desde el inicio
- Priorización estricta
- Reuniones eficientes

### Contexto Académico
- Documentación exhaustiva requerida
- Fases de planificación detalladas
- Presupuesto teórico calculado
- Presentaciones periódicas

## Lecciones Aprendidas

### Qué Funcionó Bien ✅
- Daily standups mantuvieron al equipo alineado
- Planning Poker ayudó a estimar realísticamente
- Git branches por feature evitó conflictos
- Documentación continua (no al final)
- Comunicación abierta y directa

### Áreas de Mejora ⚠️
- Tests automatizados desde el inicio
- Más tiempo en diseño UX previo
- CI/CD desde el principio
- Estimaciones fueron optimistas inicialmente
- Code reviews más rigurosos

## Próximos Pasos

Para futuros sprints:
- Implementar CI/CD (GitHub Actions)
- Automatizar tests
- Métricas de calidad de código (SonarQube)
- Retrospectivas más estructuradas
- Documentation-driven development

## Gestión de Recursos y Tiempos

### Asignación de Tareas

#### Criterios de Asignación
Las tareas se asignaron siguiendo estos criterios:

1. **Especialización:** Cada miembro se enfocó en su área de expertise (Backend, Frontend, Database)
2. **Carga de trabajo equilibrada:** Se monitorizó que ningún miembro tuviera sobrecarga
3. **Aprendizaje cruzado:** Ocasionalmente se asignaron tareas fuera de la especialización
4. **Dependencias:** Tareas críticas del camino se priorizaron

#### Proceso de Asignación

```
Sprint Planning
    ↓
User Stories seleccionadas
    ↓
Descomposición en tareas técnicas
    ↓
Estimación con Planning Poker
    ↓
Asignación según especialización y carga
    ↓
Tablero GitHub Projects actualizado
```

### Gestión del Tiempo

#### Registro de Horas

**Herramienta:** Toggl Track

**Metodología:**
- Cada miembro registra tiempo por tarea
- Categorías: Development, Research, Docs, Meetings
- Revisión semanal en Sprint Review

**Distribución real por categoría:**
- Desarrollo: 65%
- Documentación: 20%
- Investigación: 10%
- Reuniones: 5%

#### Horas Trabajadas por Sprint

| Sprint | Horas Totales | Por Miembro (promedio) | Días Hábiles |
|--------|---------------|------------------------|--------------|
| Sprint 1 | 68h | 22.7h | 4 días |
| Sprint 2 | 85h | 28.3h | 7 días |
| Sprint 3 | 78h | 26h | 6 días |
| Sprint 4 | 62h | 20.7h | 3 días |
| Sprint 5 | 68h | 22.7h | 3 días |
| Sprint 6 | 71h | 23.7h | 3 días |
| **TOTAL** | **432h** | **144h/persona** | **26 días** |

### Control de Avance

#### Métricas Utilizadas

1. **Velocity:** Story points completados por sprint
2. **Burndown Chart:** Progreso diario del sprint
3. **Cumplimiento de Definition of Done:** % de tareas que cumplen DoD
4. **Bloqueos identificados:** Número y tiempo de resolución

#### Tablero Kanban (GitHub Projects)

**Columnas:**
- **Backlog:** Tareas pendientes de priorizar
- **To Do:** Sprint backlog actual
- **In Progress:** En desarrollo
- **Review:** Esperando code review
- **Done:** Completado y verificado

**Campos personalizados:**
- Sprint (1-6)
- Prioridad (Alta, Media, Baja)
- Estimación (horas)
- Categoría (Frontend, Backend, Docs, etc.)
- Assignee

### Gestión de Impedimentos

#### Proceso de Resolución

1. **Identificación:** En Daily Standup o cualquier momento
2. **Registro:** Scrum Master documenta en tablero
3. **Escalamiento:** Si bloquea a >1 persona, prioridad máxima
4. **Resolución:** Asignado al miembro con expertise
5. **Verificación:** Confirmación en siguiente Daily

#### Impedimentos Principales Resueltos

| Sprint | Impedimento | Impacto | Solución | Tiempo Resolución |
|--------|-------------|---------|----------|-------------------|
| 1 | Estructura de carpetas unclear | 2 personas bloqueadas | Reunión técnica para decidir | 4 horas |
| 1 | Variables .env no compartidas | Todos bloqueados | Crear .env.example | 1 hora |
| 2 | Diseño esquema BD muy complejo | Backend bloqueado | Simplificar a 4 colecciones | 6 horas |
| 3 | Integración frontend-backend fallando | 2 personas | Revisar CORS y endpoints | 3 horas |
| 5 | Componentes React duplicados | Frontend lento | Refactorizar con Atomic Design | 8 horas |

### Coordinación entre Miembros

#### Canales de Comunicación

| Canal | Propósito | Frecuencia |
|-------|-----------|-----------|
| **Discord (voz)** | Daily Standups | Diaria (15 min) |
| **Discord (texto)** | Comunicación asíncrona | Continua |
| **WhatsApp** | Urgencias | Según necesidad |
| **GitHub (Issues/PRs)** | Revisión de código | Continua |
| **GitHub Projects** | Seguimiento de tareas | Actualización diaria |
| **Google Meet** | Sprint Planning/Review | Inicio/fin de sprint |

#### Sincronización de Trabajo

**Estrategias aplicadas:**
- **Pair Programming:** Para tareas complejas o bloqueantes
- **Code Reviews obligatorios:** Ningún PR se mergea sin revisión
- **Branches por feature:** Evita conflictos de merge
- **Integración frecuente:** Merge a develop al menos cada 2 días

### Lecciones Aprendidas en Gestión

#### Lo que Funcionó Bien ✅
- Planning Poker mejoró precisión de estimaciones
- Toggl Track permitió identificar sobrecarga temprano
- GitHub Projects centralizó toda la información
- Daily Standups de 15 min fueron suficientes
- Documentación continua evitó deuda técnica

#### Áreas de Mejora ⚠️
- Estimaciones iniciales fueron optimistas (Sprint 1-2)
- No siempre se registraron horas en tiempo real
- Algunas reuniones se alargaron innecesariamente
- Faltó automatización de tests desde el inicio

#### Recomendaciones Futuras

Para proyectos similares:
1. Usar estimaciones basadas en datos históricos
2. Configurar CI/CD desde Sprint 1
3. Establecer Definition of Done más estricta
4. Automatizar recordatorios de registro de tiempo
5. Limitar duración máxima de reuniones (timeboxing)

---

**Metodología revisada:** Diciembre 2024  
**Próxima retrospectiva:** Post-deployment

