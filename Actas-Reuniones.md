# Actas de Reuniones - MindCare

Registro completo de todas las reuniones del proyecto organizadas según las ceremonias SCRUM.

## Índice

- [Daily Scrums](#daily-scrums)
- [Sprint Reviews](#sprint-reviews)
- [Sprint Retrospectives](#sprint-retrospectives)

---

## Daily Scrums

Los Daily Scrums se realizaron diariamente durante 15 minutos. Aquí se registran únicamente los **impedimentos significativos** identificados y su resolución.

### Formato de Daily Standup

Cada miembro respondía:
1. ¿Qué hice ayer?
2. ¿Qué haré hoy?
3. ¿Tengo impedimentos?

---

### Sprint 1: Impedimentos Significativos

#### Impedimento 1: Estructura de Carpetas (09/11/2024)
**Reportado por:** Rocío Luque  
**Descripción:** Confusión sobre estructura correcta (backend separado vs monorepo)  
**Impacto:** 2 personas bloqueadas  
**Solución:** Reunión técnica - decisión de usar carpetas separadas (`backend/` y `frontend/`)  
**Tiempo de resolución:** 4 horas  
**Estado:** ✅ Resuelto

#### Impedimento 2: Variables de Entorno (10/11/2024)
**Reportado por:** José Antonio Díaz  
**Descripción:** Variables .env no compartidas correctamente entre miembros  
**Impacto:** Todo el equipo bloqueado  
**Solución:** Creación de `.env.example` con template  
**Tiempo de resolución:** 1 hora  
**Estado:** ✅ Resuelto

#### Impedimento 3: MongoDB Atlas (11/11/2024)
**Reportado por:** Adrián Díaz  
**Descripción:** Requería organización e IP whitelist antes de conectar  
**Impacto:** Backend bloqueado  
**Solución:** Adrián gestionó credenciales, Rocío distribuyó de forma segura  
**Tiempo de resolución:** 2 horas  
**Estado:** ✅ Resuelto

---

### Sprint 2: Impedimentos Significativos

#### Impedimento 1: Conexión Frontend-Backend (15/11/2024)
**Reportado por:** Rocío Luque  
**Descripción:** Dudas sobre URL y puertos entre React y Express  
**Impacto:** Frontend bloqueado  
**Solución:** Unificar configuración en variables de entorno, documentar en `.env.example`  
**Tiempo de resolución:** 2 horas  
**Estado:** ✅ Resuelto

#### Impedimento 2: Diseño Esquema MongoDB (16/11/2024)
**Reportado por:** José Antonio Díaz  
**Descripción:** Modelo inicial mezclaba usuario, diario y artículos en una colección  
**Impacto:** Backend y Database bloqueados  
**Solución:** Definir esquemas separados (Usuario, Registro, DiarioLibre, Artículos)  
**Tiempo de resolución:** 6 horas  
**Estado:** ✅ Resuelto

#### Impedimento 3: Métricas Clínicas (18/11/2024)
**Reportado por:** José Antonio Díaz  
**Descripción:** No claro qué hábitos y métricas incluir en registro diario  
**Impacto:** Frontend y documentación bloqueados  
**Solución:** Investigación de guías clínicas (DSM-5, NICE), definir set inicial  
**Tiempo de resolución:** 5 horas  
**Estado:** ✅ Resuelto

---

### Sprint 3: Impedimentos Significativos

#### Impedimento 1: Integración API Frontend-Backend (22/11/2024)
**Reportado por:** Rocío Luque  
**Descripción:** Peticiones desde frontend fallaban sistemáticamente  
**Impacto:** 2 personas bloqueadas  
**Solución:** Revisar configuración CORS y endpoints, añadir logs de debug  
**Tiempo de resolución:** 3 horas  
**Estado:** ✅ Resuelto

#### Impedimento 2: Validaciones de Formularios (24/11/2024)
**Reportado por:** Rocío Luque  
**Descripción:** Validaciones inconsistentes entre frontend y backend  
**Impacto:** Testing bloqueado  
**Solución:** Definir esquema de validación único, implementar en ambos lados  
**Tiempo de resolución:** 4 horas  
**Estado:** ✅ Resuelto

---

### Sprint 4: Impedimentos Significativos

#### Impedimento 1: Complejidad del Tracker (27/11/2024)
**Reportado por:** Rocío Luque  
**Descripción:** Interfaz de seguimiento diario demasiado compleja para implementar en tiempo  
**Impacto:** Frontend bloqueado  
**Solución:** Dividir en componentes más pequeños, priorizar features MVP  
**Tiempo de resolución:** 3 horas (decisión), implementación en paralelo  
**Estado:** ✅ Resuelto

---

### Sprint 5: Impedimentos Significativos

#### Impedimento 1: Componentes Duplicados (04/12/2024)
**Reportado por:** Rocío Luque  
**Descripción:** Código duplicado en componentes React ralentizaba desarrollo  
**Impacto:** Frontend afectado  
**Solución:** Refactorizar con Atomic Design completo  
**Tiempo de resolución:** 8 horas  
**Estado:** ✅ Resuelto

#### Impedimento 2: Bugs en Testing (05/12/2024)
**Reportado por:** Todo el equipo  
**Descripción:** Múltiples bugs encontrados durante testing exhaustivo  
**Impacto:** Todo el equipo  
**Solución:** Priorizar bugs críticos, corregir en paralelo  
**Tiempo de resolución:** 12 horas distribuidas  
**Estado:** ✅ 12 bugs resueltos

---

### Sprint 6: Impedimentos Significativos

#### No se reportaron impedimentos significativos

El Sprint 6 se enfocó en documentación y no tuvo bloqueos técnicos mayores.

---

## Sprint Reviews

Resumen de lo completado en cada sprint, presentado al Product Owner y stakeholders.

### Sprint 1 Review (14/11/2024)

**Asistentes:** Adrián Díaz, Rocío Luque, José Antonio Díaz  
**Duración:** 45 minutos

#### Incremento de Producto Presentado

1. **Entorno Configurado**
   - Proyecto Node.js/Express conectado a MongoDB Atlas
   - Funcionando localmente en todas las máquinas

2. **Base de Datos**
   - Clúster MongoDB Atlas (`DAW2_Grupo7`) creado
   - Colecciones `usuarios` y `registros` inicializadas
   - Esquemas básicos definidos

3. **Frontend Base**
   - Componente de prueba funcional
   - React ejecutándose correctamente
   - Primera conexión con backend verificada

4. **Documentación Visual**
   - Guía de estilos creada
   - Wireframes de 4 pantallas principales (Inicio, Registro, Diario, Recursos)
   - Componentes base definidos en Figma

#### Feedback del Product Owner

✅ **Aprobado:** Infraestructura sólida establecida  
✅ **Aprobado:** Documentación completa y organizada  
⚠️ **Observación:** Mockup principal debe completarse en Sprint 2

#### Decisiones

- Continuar con estructura de carpetas separadas
- Priorizar autenticación en Sprint 2
- Empezar registro formal de horas con Toggl Track

---

### Sprint 2 Review (21/11/2024)

**Asistentes:** Adrián Díaz, Rocío Luque, José Antonio Díaz  
**Duración:** 1 hora

#### Incremento de Producto Presentado

1. **Backend Operativo**
   - Servidor Express respondiendo en `/api/health`
   - Esquema Mongoose completo (Usuario, Registro, DiarioLibre, Artículos)
   - Script de seeding preparado

2. **Sistema de Autenticación**
   - Registro de usuarios funcional
   - Login con JWT implementado
   - Tokens con expiración de 7 días
   - Middleware de protección de rutas

3. **Frontend con Rutas**
   - Páginas Login y Register funcionales
   - Store Zustand para gestión de usuario y token
   - Rutas protegidas implementadas
   - Persistencia en localStorage

4. **Documentación**
   - Sprint documentado en Wiki
   - Colección de Postman actualizada

#### Demostración en Vivo

✅ Registro de nuevo usuario  
✅ Login y obtención de token  
✅ Acceso a ruta protegida  
✅ Logout y verificación de protección

#### Feedback del Product Owner

✅ **Aprobado:** Sistema de autenticación robusto  
✅ **Aprobado:** Primera feature end-to-end completa  
⚠️ **Observación:** Mejorar mensajes de error de usuario

#### Métricas Presentadas

- Story Points completados: 25/25 (100%)
- Velocity: 25 pts (vs 21 en Sprint 1)
- Bugs encontrados y resueltos: 4
- Horas trabajadas: 85h

---

### Sprint 3 Review (26/11/2024)

**Asistentes:** Adrián Díaz, Rocío Luque, José Antonio Díaz  
**Duración:** 1 hora

#### Incremento de Producto Presentado

1. **Diario Personal Completo**
   - CRUD funcional (crear, leer, actualizar, eliminar)
   - Interfaz de escritura intuitiva
   - Lista de entradas con filtros
   - Estados privado/compartido
   - Sistema de etiquetas

2. **Formulario Inicial**
   - Multi-step funcional
   - Identificación de factores detonantes
   - Registro de actividades placenteras
   - Validaciones robustas

3. **Mejoras de UX**
   - Notificaciones toast implementadas
   - Loading states
   - Manejo de errores mejorado

#### Demostración en Vivo

✅ Crear entrada de diario con título y contenido  
✅ Añadir etiquetas  
✅ Editar entrada existente  
✅ Filtrar por fecha y etiquetas  
✅ Completar formulario inicial multi-step

#### Feedback del Product Owner

✅ **Aprobado:** Funcionalidad core principal completada  
✅ **Aprobado:** Experiencia de usuario fluida  
✅ **Aprobado:** Validaciones funcionando correctamente

#### Métricas Presentadas

- Story Points completados: 28/28 (100%)
- Velocity: 28 pts (mejora continua)
- Bugs encontrados: 5, resueltos: 5
- Horas trabajadas: 78h

---

### Sprint 4 Review (28/11/2024)

**Asistentes:** Adrián Díaz, Rocío Luque, José Antonio Díaz  
**Duración:** 50 minutos

#### Incremento de Producto Presentado

1. **Seguimiento Diario (Tracker)**
   - Registro de múltiples emociones con intensidad
   - Registro de sueño (horas, calidad)
   - Selector de actividades realizadas
   - Registro de cogniciones
   - Visualización de estadísticas básicas

2. **Contactos de Emergencia**
   - CRUD completo
   - Sistema de priorización
   - Botón de emergencia con acceso rápido
   - Interfaz de gestión intuitiva

#### Demostración en Vivo

✅ Registrar día completo (emociones, sueño, actividades)  
✅ Ver historial de registros  
✅ Visualizar estadísticas  
✅ Añadir contacto de emergencia  
✅ Probar botón de emergencia

#### Feedback del Product Owner

✅ **Aprobado:** Todas las funcionalidades MVP completadas  
✅ **Aprobado:** Sprint más productivo del proyecto  
✅ **Excelente:** Trabajo en equipo optimizado

#### Métricas Presentadas

- Story Points completados: 30/30 (100%)
- Velocity: 30 pts (récord del proyecto)
- Bugs encontrados: 3 (impacto menor)
- Horas trabajadas: 62h en solo 3 días
- MVP funcional: 90%

---

### Sprint 5 Review (05/12/2024)

**Asistentes:** Adrián Díaz, Rocío Luque, José Antonio Díaz  
**Duración:** 1 hora 15 minutos

#### Incremento de Producto Presentado

1. **Refactorización Completa**
   - Atomic Design implementado (35 componentes)
   - Código duplicado eliminado
   - Estructura de carpetas mejorada

2. **Mejoras de UI/UX**
   - Diseño responsive completo
   - Accesibilidad mejorada
   - Consistencia visual

3. **Testing Exhaustivo**
   - Testing manual de todos los flujos
   - 12 bugs encontrados y resueltos
   - Colección de Postman completa

#### Demostración en Vivo

✅ Flujo completo de usuario (registro → uso → estadísticas)  
✅ Responsive en móvil, tablet, desktop  
✅ Manejo de errores mejorado  
✅ Performance optimizado

#### Feedback del Product Owner

✅ **Aprobado:** Calidad de código profesional  
✅ **Aprobado:** UX pulida y lista para usuarios  
✅ **Aprobado:** 0 bugs críticos conocidos

#### Métricas Presentadas

- Story Points completados: 26/26 (100%)
- Componentes refactorizados: 35
- Bugs resueltos: 12/12
- Horas trabajadas: 68h
- MVP: 100% funcional

---

### Sprint 6 Review (10/12/2024)

**Asistentes:** Adrián Díaz, Rocío Luque, José Antonio Díaz  
**Duración:** 1 hora

#### Incremento de Producto Presentado

1. **Documentación Completa**
   - JSDoc: 60+ archivos documentados
   - Wiki: 11 páginas creadas
   - README profesional
   - API documentation
   - Guías técnicas

2. **Preparación para Despliegue**
   - Variables de entorno documentadas
   - Scripts verificados
   - Instrucciones completas

3. **Cierre del Proyecto**
   - Todos los issues cerrados
   - Testing final aprobado
   - Proyecto entregable

#### Feedback del Product Owner

✅ **Aprobado:** Proyecto 100% documentado  
✅ **Aprobado:** Calidad profesional alcanzada  
✅ **Aprobado:** Listo para presentación

#### Métricas Finales del Proyecto

- Story Points totales: 148 pts
- Horas totales: 432h
- Commits totales: 177
- Documentos creados: 20+
- Bugs resueltos: 30+
- MVP: ✅ Completado

---

## Sprint Retrospectives

Lecciones aprendidas al final de cada sprint.

### Sprint 1 Retrospective (14/11/2024)

#### ✅ Lo que Funcionó Bien

1. **Reparto de tareas claro** - Cada miembro conocía sus responsabilidades desde el inicio
2. **Documentación de configuración** - El `.env.example` evitó problemas de inconsistencia
3. **GitHub Projects desde el principio** - Facilitó seguimiento de tareas
4. **Comunicación efectiva** - Daily standups mantuvieron al equipo sincronizado

#### ⚠️ Lo que Debe Mejorar

1. **Tiempo de aprendizaje subestimado** - Stack MERN tomó más horas de las previstas
2. **Mockup principal incompleto** - Debió dividirse en tareas más pequeñas
3. **Registro de horas** - No se registraron correctamente en Toggl desde el inicio

#### 🎯 Acciones para Sprint 2

- [ ] Finalizar mockup y guía de estilos en Figma
- [ ] Implementar autenticación (registro/login)
- [ ] Usar Toggl Track sistemáticamente
- [ ] Refinar estimaciones basándose en lo aprendido

---

### Sprint 2 Retrospective (21/11/2024)

#### ✅ Lo que Funcionó Bien

1. **Coordinación frontend-backend** - Endpoint real probado rápidamente
2. **Definir esquema de BD temprano** - Redujo deuda técnica futura
3. **Planning Poker** - Estimaciones más precisas
4. **Code reviews** - Mejoraron calidad del código

#### ⚠️ Lo que Debe Mejorar

1. **Tareas de investigación** - Hábitos clínicos consumieron más tiempo estimado
2. **Documentación de Toggl** - Debe actualizarse diariamente, no al final
3. **Algunas reuniones se alargaron** - Faltó timeboxing

#### 🎯 Acciones para Sprint 3

- [ ] Dividir investigaciones en tareas más pequeñas
- [ ] Actualizar Toggl al final de cada día
- [ ] Limitar reuniones a tiempo asignado
- [ ] Mantener Wiki actualizada junto al desarrollo

---

### Sprint 3 Retrospective (26/11/2024)

#### ✅ Lo que Funcionó Bien

1. **Atomic Design inicial** - Componentes más organizados
2. **Validaciones frontend-backend** - Consistencia mejorada
3. **Testing manual durante desarrollo** - Bugs encontrados temprano
4. **Notificaciones toast** - Mejoraron UX significativamente

#### ⚠️ Lo que Debe Mejorar

1. **Formularios complejos** - Necesitan más tiempo de lo estimado
2. **Testing automatizado** - Sigue faltando
3. **Documentación de API** - Debe actualizarse con cada endpoint

#### 🎯 Acciones para Sprint 4

- [ ] Simplificar componentes de formularios
- [ ] Explorar setup de tests automatizados
- [ ] Actualizar colección Postman en paralelo
- [ ] Pair programming para features complejas

---

### Sprint 4 Retrospective (28/11/2024)

#### ✅ Lo que Funcionó Bien

1. **Sprint corto e intensivo** - Mayor productividad (30 pts en 3 días)
2. **Trabajo en paralelo** - Backend y frontend sin bloqueos
3. **División de tareas clara** - Mínimas dependencias
4. **Comunicación asíncrona** - Discord muy efectivo

#### ⚠️ Lo que Debe Mejorar

1. **Fatiga del equipo** - Sprint muy intenso
2. **Testing superficial** - Por prisa de completar features
3. **Documentación atrasada** - Se pospuso para Sprint 6

#### 🎯 Acciones para Sprint 5

- [ ] Sprint más relajado para recuperar energía
- [ ] Enfoque en calidad sobre cantidad
- [ ] Testing exhaustivo de todo lo desarrollado
- [ ] Refactorización de código duplicado

---

### Sprint 5 Retrospective (05/12/2024)

#### ✅ Lo que Funcionó Bien

1. **Refactorización profunda** - Atomic Design completo mejoró mantenibilidad
2. **Testing exhaustivo** - Todos los bugs encontrados y resueltos
3. **Pair programming** - Efectivo para código complejo
4. **Foco en UX** - App mucho más pulida

#### ⚠️ Lo que Debe Mejorar

1. **Refactorización tomó más tiempo** - 8 horas en componentes
2. **Algunos tests manuales repetitivos** - Necesitan automatización
3. **Code reviews lentos** - Cuello de botella en algunos momentos

#### 🎯 Acciones para Sprint 6

- [ ] Enfoque total en documentación
- [ ] Cerrar todos los issues pendientes
- [ ] Preparar demo final
- [ ] Completar Wiki del proyecto

---

### Sprint 6 Retrospective (10/12/2024)

#### ✅ Lo que Funcionó Bien

1. **Documentación exhaustiva** - JSDoc y Wiki completas
2. **Organización final** - Todo ordenado y entregable
3. **Cierre de proyecto** - Todos los issues cerrados
4. **Trabajo en equipo** - Coordinación excelente hasta el final

#### ⚠️ Lo que Debe Mejorar

1. **Documentación intensiva** - Algo tedioso al final
2. **CI/CD** - No se implementó (para futuro)
3. **Tests automatizados** - Quedaron pendientes

#### 💡 Lecciones Finales del Proyecto

1. **SCRUM funciona en equipos pequeños** - Con adaptaciones
2. **Documentar durante desarrollo** - No al final
3. **Planning Poker mejora estimaciones** - Con el tiempo
4. **GitHub Projects suficiente** - No necesitamos Jira
5. **MVP bien definido** - Clave para completar a tiempo

---

## Formato de las Reuniones

### Daily Standup (15 minutos)
**Hora:** 10:00 AM (Discord)  
**Formato:** Pie, cada miembro 3-5 minutos  
**Registro:** Solo impedimentos significativos

### Sprint Planning (1-2 horas)
**Momento:** Inicio de sprint  
**Actividades:**
1. Review del backlog
2. Selección de user stories
3. Planning Poker
4. Definición de objetivos
5. Asignación de tareas

### Sprint Review (45-75 minutos)
**Momento:** Final de sprint  
**Actividades:**
1. Demo del incremento
2. Feedback del PO
3. Actualizar backlog
4. Métricas del sprint

### Sprint Retrospective (30-45 minutos)
**Momento:** Después del Review  
**Formato:** Start-Stop-Continue  
**Actividades:**
1. ¿Qué funcionó bien?
2. ¿Qué mejorar?
3. Acciones para siguiente sprint

---

## Recursos Relacionados

- **[Metodología SCRUM](Metodologia)** - Cómo implementamos SCRUM
- **[Planificación de Sprints](Planificacion-Sprints)** - Tabla completa de sprints
- **[Equipo y Roles](Equipo)** - Información del equipo

---

**Última actualización:** 10 de diciembre de 2024  
**Total de reuniones registradas:** 40+ (6 Planning, 26 Daily Standups, 6 Reviews, 6 Retrospectives)

