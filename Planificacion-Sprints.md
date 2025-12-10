# Planificación de Sprints - MindCare

Planificación completa de los 6 sprints del proyecto MindCare desarrollados entre el 7 de noviembre y el 10 de diciembre de 2024.

## Tabla Resumen de Sprints

| Sprint | Fechas | Duración | Objetivo Principal | Story Points | Horas Reales | Estado |
|--------|--------|----------|-------------------|--------------|--------------|--------|
| [Sprint 1](#sprint-1) | 07-11 al 14-11-2024 | 4 días | Setup y Arquitectura Base | 21 pts | 68h | ✅ Completado |
| [Sprint 2](#sprint-2) | 14-11 al 21-11-2024 | 7 días | Autenticación y Roles | 25 pts | 85h | ✅ Completado |
| [Sprint 3](#sprint-3) | 21-11 al 26-11-2024 | 6 días | Diario Personal y Formularios | 28 pts | 78h | ✅ Completado |
| [Sprint 4](#sprint-4) | 26-11 al 28-11-2024 | 3 días | Seguimiento Diario y Contactos | 30 pts | 62h | ✅ Completado |
| [Sprint 5](#sprint-5) | 03-12 al 05-12-2024 | 3 días | Testing y UI/UX | 26 pts | 68h | ✅ Completado |
| [Sprint 6](#sprint-6) | 08-12 al 10-12-2024 | 3 días | Despliegue y Documentación | 18 pts | 71h | ✅ Completado |
| **TOTAL** | **26 días hábiles** | **5 semanas** | **MVP Completo** | **148 pts** | **432h** | **100%** |

---

## Sprint 1: Setup y Arquitectura Base

### 📅 Información General
- **Fechas:** 07/11/2024 - 14/11/2024
- **Duración:** 4 días intensivos
- **Story Points:** 21
- **Horas Trabajadas:** 68h (Adrián: 24h, Rocío: 25h, José Antonio: 19h)

### 🎯 Objetivo
Establecer la infraestructura del proyecto, documentación inicial y estructura base tanto del frontend como del backend.

### 📦 Entregables Principales

**Documentación:**
- ✅ Análisis del problema (`docs/problema.md`)
- ✅ Viabilidad técnica (`docs/viabilidad-tecnica.md`)
- ✅ Objetivos y alcance (`docs/objetivos-alcance.md`)
- ✅ Recursos necesarios (`docs/recursos.md`)
- ✅ README inicial con estructura del proyecto

**Infraestructura:**
- ✅ Repositorio GitHub configurado con branches (main, develop)
- ✅ Estructura de carpetas backend (`/backend/src/`)
- ✅ Estructura de carpetas frontend (`/frontend/src/`)
- ✅ Configuración de Express (puerto 5000)
- ✅ Configuración de React (Create React App)
- ✅ Archivos `.gitignore` y `.env.example`
- ✅ GitHub Projects configurado con tablero Kanban

**Código Base:**
- ✅ Servidor Express funcionando
- ✅ Conexión a MongoDB Atlas establecida
- ✅ Colecciones iniciales (`usuarios`, `registros`)
- ✅ Componente React de prueba

### 🏆 Logros
- Base técnica sólida establecida
- Documentación completa de planificación
- Todos los miembros con entorno configurado
- Primera conexión frontend-backend verificada

### 📊 Métricas
- Commits: 18
- Pull Requests: 5
- Bugs encontrados: 2 (configuración)
- Velocity: 21 story points

---

## Sprint 2: Autenticación y Roles de Usuario

### 📅 Información General
- **Fechas:** 14/11/2024 - 21/11/2024
- **Duración:** 7 días
- **Story Points:** 25
- **Horas Trabajadas:** 85h (Adrián: 32h, Rocío: 30h, José Antonio: 23h)

### 🎯 Objetivo
Implementar sistema completo de autenticación con JWT, gestión de sesiones y protección de rutas.

### 📦 Entregables Principales

**Backend:**
- ✅ Modelo de Usuario (Mongoose)
- ✅ Endpoint POST `/api/auth/register`
- ✅ Endpoint POST `/api/auth/login`
- ✅ Endpoint GET `/api/auth/me`
- ✅ Middleware de autenticación (`authMiddleware`)
- ✅ Hash de contraseñas con bcrypt
- ✅ Generación y validación de JWT
- ✅ Configuración de CORS

**Frontend:**
- ✅ Páginas de Login y Register
- ✅ Estado global de autenticación (Zustand)
- ✅ Servicio API para auth
- ✅ Protección de rutas con React Router
- ✅ Persistencia de token en localStorage
- ✅ Formularios de registro/login con validación

**Testing:**
- ✅ Colección de Postman para endpoints de auth
- ✅ Tests manuales de flujo completo

### 🏆 Logros
- Sistema de autenticación robusto y seguro
- Gestión de sesiones implementada (7 días)
- Rutas protegidas funcionando
- Primera feature completa end-to-end

### 📊 Métricas
- Commits: 28
- Pull Requests: 9
- Bugs encontrados: 4 (CORS, tokens)
- Velocity: 25 story points

---

## Sprint 3: Diario Personal y Formularios

### 📅 Información General
- **Fechas:** 21/11/2024 - 26/11/2024
- **Duración:** 6 días
- **Story Points:** 28
- **Horas Trabajadas:** 78h (Adrián: 28h, Rocío: 30h, José Antonio: 20h)

### 🎯 Objetivo
Desarrollar funcionalidad completa de diario personal y formulario inicial del usuario.

### 📦 Entregables Principales

**Diario Personal:**
- ✅ Modelo de Diario (Mongoose)
- ✅ CRUD completo de entradas
  - POST `/api/diario` - Crear entrada
  - GET `/api/diario/:userId` - Listar entradas
  - GET `/api/diario/:id` - Ver entrada específica
  - PUT `/api/diario/:id` - Editar entrada
  - DELETE `/api/diario/:id` - Eliminar entrada
- ✅ Interfaz de escritura de diario
- ✅ Lista de entradas con filtros
- ✅ Estados privado/compartido
- ✅ Sistema de etiquetas

**Formulario Inicial:**
- ✅ Modelo de Formulario (Mongoose)
- ✅ Endpoint POST `/api/formulario`
- ✅ Interfaz de formulario multi-step
- ✅ Identificación de factores detonantes
- ✅ Registro de actividades placenteras
- ✅ Validaciones en frontend y backend

### 🏆 Logros
- Primera funcionalidad core completada
- Experiencia de usuario pulida
- Validaciones robustas implementadas
- Modelo de datos refinado

### 📊 Métricas
- Commits: 32
- Pull Requests: 11
- Bugs encontrados: 5 (validaciones, UX)
- Velocity: 28 story points

---

## Sprint 4: Seguimiento Diario y Contactos de Emergencia

### 📅 Información General
- **Fechas:** 26/11/2024 - 28/11/2024
- **Duración:** 3 días (sprint corto intensivo)
- **Story Points:** 30
- **Horas Trabajadas:** 62h (Adrián: 22h, Rocío: 24h, José Antonio: 16h)

### 🎯 Objetivo
Implementar sistema de seguimiento diario (tracker) y gestión de contactos de emergencia.

### 📦 Entregables Principales

**Seguimiento Diario:**
- ✅ Modelo de Registro (Mongoose)
- ✅ CRUD de registros diarios
  - POST `/api/registros` - Crear registro
  - GET `/api/registros/:userId` - Obtener registros
  - PUT `/api/registros/:id` - Actualizar registro
  - DELETE `/api/registros/:id` - Eliminar registro
- ✅ Interfaz de registro de emociones
- ✅ Selector de intensidad (1-10)
- ✅ Registro de sueño (horas, calidad)
- ✅ Selector de actividades realizadas
- ✅ Registro de cogniciones/pensamientos
- ✅ Visualización de estadísticas básicas

**Contactos de Emergencia:**
- ✅ Modelo de ContactoEmergencia (Mongoose)
- ✅ CRUD completo
  - POST `/api/contactos-emergencia`
  - GET `/api/contactos-emergencia/:userId`
  - PUT `/api/contactos-emergencia/:id`
  - DELETE `/api/contactos-emergencia/:id`
- ✅ Interfaz de gestión de contactos
- ✅ Sistema de priorización
- ✅ Botón de emergencia con acceso rápido

### 🏆 Logros
- Todas las funcionalidades core completadas
- Sprint más productivo (30 pts en 3 días)
- Trabajo en equipo optimizado
- MVP funcional al 90%

### 📊 Métricas
- Commits: 35
- Pull Requests: 13
- Bugs encontrados: 3 (menor impacto)
- Velocity: 30 story points (récord)

---

## Sprint 5: Testing, Optimización y UI/UX

### 📅 Información General
- **Fechas:** 03/12/2024 - 05/12/2024
- **Duración:** 3 días
- **Story Points:** 26
- **Horas Trabajadas:** 68h (Adrián: 20h, Rocío: 30h, José Antonio: 18h)

### 🎯 Objetivo
Refactorizar código, optimizar rendimiento, mejorar UI/UX y realizar testing exhaustivo.

### 📦 Entregables Principales

**Refactorización:**
- ✅ Implementación de Atomic Design
  - Componentes Atoms (Button, Input, Card, etc.)
  - Componentes Molecules (EmotionSelector, DiaryEntry, etc.)
  - Componentes Organisms (Navbar, ErrorBoundary, etc.)
- ✅ Eliminación de código duplicado
- ✅ Optimización de re-renders en React
- ✅ Mejora de estructura de carpetas

**UI/UX:**
- ✅ Diseño responsive mejorado
- ✅ Loading states en todas las peticiones
- ✅ Mensajes de error claros y amigables
- ✅ Notificaciones toast (React Hot Toast)
- ✅ Validaciones mejoradas en formularios
- ✅ Accesibilidad básica (labels, alt text)
- ✅ Consistencia visual

**Testing:**
- ✅ Testing manual exhaustivo de todos los flujos
- ✅ Colección de Postman completa y actualizada
- ✅ Documentación de casos de prueba
- ✅ Corrección de bugs encontrados

### 🏆 Logros
- Calidad de código significativamente mejorada
- Experiencia de usuario pulida
- 0 bugs críticos conocidos
- Aplicación lista para usuarios

### 📊 Métricas
- Commits: 42
- Pull Requests: 15
- Bugs encontrados: 12 (todos resueltos)
- Componentes refactorizados: 35
- Velocity: 26 story points

---

## Sprint 6: Despliegue y Documentación Final

### 📅 Información General
- **Fechas:** 08/12/2024 - 10/12/2024
- **Duración:** 3 días
- **Story Points:** 18
- **Horas Trabajadas:** 71h (Adrián: 25h, Rocío: 24h, José Antonio: 22h)

### 🎯 Objetivo
Completar documentación técnica, preparar para despliegue y finalizar entregables del proyecto.

### 📦 Entregables Principales

**Documentación:**
- ✅ Documentación JSDoc completa (60+ archivos)
- ✅ Generación de code-docs con JSDoc
- ✅ README principal completo y profesional
- ✅ Documentación de API (`docs/api-documentation.md`)
- ✅ Configuración de CORS (`docs/cors-configuration.md`)
- ✅ Guía de Postman (`docs/postman-guide.md`)
- ✅ Guía de JSDoc (`docs/jsdoc-guide.md`)
- ✅ Wiki de GitHub completa (11 páginas)
- ✅ Actas de reuniones documentadas

**Preparación para Despliegue:**
- ✅ Variables de entorno documentadas
- ✅ Scripts de inicio y build verificados
- ✅ Instrucciones de despliegue
- ✅ Configuración de producción

**Finalización:**
- ✅ Revisión final de código
- ✅ Testing de integración completo
- ✅ Corrección de últimos bugs
- ✅ Cierre de issues pendientes

### 🏆 Logros
- Proyecto 100% documentado
- MVP completo y funcional
- Calidad profesional alcanzada
- Listo para presentación y entrega

### 📊 Métricas
- Commits: 22
- Pull Requests: 8
- Documentos creados: 20+
- Páginas wiki: 11
- Velocity: 18 story points

---

## Métricas Globales del Proyecto

### Productividad por Sprint

| Sprint | Story Points | Horas | Eficiencia (pts/h) | Commits |
|--------|--------------|-------|-------------------|---------|
| Sprint 1 | 21 | 68 | 0.31 | 18 |
| Sprint 2 | 25 | 85 | 0.29 | 28 |
| Sprint 3 | 28 | 78 | 0.36 | 32 |
| Sprint 4 | 30 | 62 | 0.48 | 35 |
| Sprint 5 | 26 | 68 | 0.38 | 42 |
| Sprint 6 | 18 | 71 | 0.25 | 22 |
| **Promedio** | **24.67** | **72** | **0.35** | **29.5** |

### Evolución del Velocity

```
Story Points por Sprint:
30 ┤      ╭─
28 ┤   ╭──╯
26 ┤   │    ╭─
24 ┤ ──┤    │ 
22 ┤   │    │
20 ┤   │    │  ╭─
18 ┤ ──┼────┼──╯
   └────────────────
    1  2  3  4  5  6
```

### Distribución de Trabajo

**Por Categoría:**
- Desarrollo: 65% (281h)
- Documentación: 20% (86h)
- Investigación: 10% (43h)
- Reuniones: 5% (22h)

**Por Miembro:**
- Adrián Díaz: 151h (35%)
- Rocío Luque: 163h (38%)
- José Antonio Díaz: 118h (27%)

---

## Retrospectiva General del Proyecto

### ✅ Lo que Funcionó Muy Bien

1. **Metodología SCRUM adaptada:** Ceremonias cortas pero efectivas
2. **Comunicación continua:** Daily standups mantuvieron al equipo alineado
3. **Documentación paralela:** Documentar durante desarrollo evitó deuda técnica
4. **GitHub Projects:** Centralización de toda la gestión
5. **Sprints variables:** Flexibilidad según complejidad de tareas
6. **Code reviews:** Mejoraron calidad y compartieron conocimiento

### ⚠️ Áreas de Mejora

1. **Estimaciones iniciales:** Fueron optimistas en Sprint 1-2
2. **Testing automatizado:** Debió implementarse desde el inicio
3. **CI/CD:** Faltó automatización de deploy
4. **Registro de tiempo:** No siempre se hizo en tiempo real
5. **Algunas reuniones se extendieron:** Faltó timeboxing estricto

### 💡 Lecciones Aprendidas

1. **Planning Poker funciona:** Estimaciones mejoraron tras Sprint 2
2. **Atomic Design es escalable:** Facilitó refactorización en Sprint 5
3. **Documentación temprana paga:** Ahorró tiempo al final
4. **Sprints cortos intensivos:** Sprint 4 fue el más productivo
5. **GitHub como single source of truth:** Evitó confusiones

### 🎯 Recomendaciones Futuras

Para proyectos similares:
1. Setup CI/CD desde Sprint 1
2. Tests automatizados desde el principio
3. Usar datos históricos para estimar (velocity real)
4. Establecer DoD más estricta inicialmente
5. Herramienta de time tracking con recordatorios
6. Limitar duración de todas las reuniones

---

## Enlaces Relacionados

- **[Metodología SCRUM](Metodologia)** - Cómo implementamos SCRUM
- **[Actas de Reuniones](Actas-Reuniones)** - Daily Scrums, Reviews y Retrospectivas
- **[Equipo y Roles](Equipo)** - Información del equipo
- **[Roadmap](Roadmap)** - Visión futura del proyecto

---

**Última actualización:** 10 de diciembre de 2024  
**Estado del proyecto:** MVP completado exitosamente ✅  
**Próximo sprint:** V1.1 (Q1 2025)

