# Arquitectura del Sistema MindCare

Esta página describe la arquitectura técnica de MindCare, incluyendo el diseño del sistema, patrones utilizados y estructura del proyecto.

## Visión General

MindCare utiliza una **arquitectura de tres capas** (frontend-backend-database) con separación clara de responsabilidades.

```
┌─────────────────────────────────────────────────────┐
│               FRONTEND (React)                       │
│  - Interfaz de usuario                              │
│  - Estado global (Zustand)                          │
│  - Componentes con Atomic Design                    │
└─────────────────────────────────────────────────────┘
                        ↕ HTTP/REST (Axios)
┌─────────────────────────────────────────────────────┐
│             BACKEND (Node.js/Express)                │
│  - API REST                                         │
│  - Autenticación JWT                                │
│  - Lógica de negocio                                │
│  - Middleware de validación                         │
└─────────────────────────────────────────────────────┘
                        ↕ Mongoose ODM
┌─────────────────────────────────────────────────────┐
│              DATABASE (MongoDB)                      │
│  - Almacenamiento de datos                          │
│  - Colecciones: usuarios, diarios, registros, etc.  │
└─────────────────────────────────────────────────────┘
```

## Arquitectura del Frontend

### Stack Tecnológico
- **React 18.2.0** - Librería UI
- **React Router DOM 6.20.0** - Enrutamiento SPA
- **Zustand 5.0.8** - Estado global ligero
- **Axios 1.6.2** - Cliente HTTP
- **React Hot Toast** - Notificaciones

### Patrón de Diseño: Atomic Design

La estructura de componentes sigue la metodología Atomic Design:

```
src/components/
├── atoms/              # Componentes básicos (Button, Input, Card, etc.)
├── molecules/          # Combinación de atoms (EmotionSelector, DiaryEntry)
├── organisms/          # Secciones completas (Navbar, ErrorBoundary)
└── layout/             # Layouts (MainLayout, AuthLayout)
```

**Ventajas:**
- ✅ Componentes reutilizables
- ✅ Fácil mantenimiento
- ✅ Escalabilidad
- ✅ Consistencia visual

### Estructura del Frontend

```
frontend/src/
├── components/         # Componentes React (Atomic Design)
│   ├── atoms/
│   ├── molecules/
│   ├── organisms/
│   └── layout/
├── pages/             # Páginas/vistas
│   ├── Home.jsx
│   ├── Login.js
│   ├── Register.js
│   ├── Diario.jsx
│   └── Seguimiento.jsx
├── services/          # Llamadas a la API
│   └── diario.service.js
├── store/             # Estado global (Zustand)
│   └── authStore.js
├── hooks/             # Custom hooks
│   └── useToast.js
├── utils/             # Funciones auxiliares
│   └── formatters.js
├── config/            # Configuración
│   └── api.js
├── styles/            # Estilos CSS
└── App.js             # Componente raíz
```

### Flujo de Datos

```
Usuario interactúa
    ↓
Componente React
    ↓
Dispatch action / Llamada API (service)
    ↓
Zustand actualiza estado / Backend procesa
    ↓
Re-render del componente
    ↓
UI actualizada
```

## Arquitectura del Backend

### Stack Tecnológico
- **Node.js** - Runtime JavaScript
- **Express 4.16.1** - Framework web
- **MongoDB + Mongoose 8.0.3** - Base de datos
- **JWT** - Autenticación
- **bcryptjs** - Encriptación de contraseñas
- **CORS + Helmet** - Seguridad

### Patrón: MVC (Model-View-Controller)

Adaptado para API REST:

```
src/
├── models/            # Model - Schemas Mongoose
├── controllers/       # Controller - Lógica de negocio
├── routes/            # Rutas - Definición de endpoints
├── middleware/        # Middleware - Validación, auth
├── app.js            # Configuración Express
└── server.js         # Punto de entrada
```

### Flujo de una Petición

```
Cliente (Frontend)
    ↓
HTTP Request → Router (routes/)
    ↓
Middleware (authMiddleware, validaciones)
    ↓
Controller (controllers/) - Lógica de negocio
    ↓
Model (models/) - Operaciones BD
    ↓
Response → Cliente
```

### Ejemplo: Flujo de Login

```
POST /api/auth/login
    ↓
auth.routes.js → Define la ruta
    ↓
(opcional) Middleware de validación
    ↓
auth.controller.js → loginUser()
    ├─ Valida credenciales
    ├─ Busca usuario en BD (User model)
    ├─ Compara contraseña (bcrypt)
    ├─ Genera JWT
    └─ Envía token + datos usuario
    ↓
Response 200 { token, user }
```

## Sistema de Autenticación

### Flujo de Autenticación JWT

```
1. REGISTRO
Usuario → POST /api/auth/register
    ↓
Backend valida datos
    ↓
Hashea contraseña (bcrypt)
    ↓
Guarda en MongoDB
    ↓
Genera JWT
    ↓
← Response { token, user }

2. LOGIN
Usuario → POST /api/auth/login
    ↓
Backend valida credenciales
    ↓
Compara contraseña hasheada
    ↓
Genera JWT firmado
    ↓
← Response { token, user }

3. PETICIONES PROTEGIDAS
Usuario → GET /api/diario/:userId
Header: Authorization: Bearer <token>
    ↓
authMiddleware verifica JWT
    ↓
Si válido: req.user = decoded
    ↓
Controller procesa petición
    ↓
← Response con datos
```

### Tokens JWT

**Estructura del payload:**
```javascript
{
  id: "user_id",
  email: "user@example.com",
  name: "Usuario",
  iat: 1234567890,  // issued at
  exp: 1234567890   // expiration (7 días)
}
```

**Firma:** `HMAC SHA256(header + payload, JWT_SECRET)`

## Modelo de Datos (MongoDB)

### Colecciones Principales

#### 1. usuarios
```javascript
{
  _id: ObjectId,
  email: String (unique),
  password: String (hashed),
  nombre: String,
  createdAt: Date,
  updatedAt: Date
}
```

#### 2. diarios
```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref: usuarios),
  titulo: String,
  contenido: String,
  fecha: Date,
  estado: String (privado/compartido),
  etiquetas: [String],
  createdAt: Date,
  updatedAt: Date
}
```

#### 3. registros (seguimiento diario)
```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref: usuarios),
  fecha: Date,
  emociones: [{
    tipo: String,
    intensidad: Number (1-10)
  }],
  sueño: {
    horaInicio: Date,
    horaFin: Date,
    calidad: Number
  },
  actividades: [String],
  notas: String,
  createdAt: Date
}
```

#### 4. contactosEmergencia
```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref: usuarios),
  nombre: String,
  telefono: String,
  relacion: String,
  prioridad: Number,
  createdAt: Date
}
```

### Relaciones

```
usuarios (1) ──────── (N) diarios
    │
    └──────────────── (N) registros
    │
    └──────────────── (N) contactosEmergencia
```

## Seguridad

### Medidas Implementadas

1. **Autenticación JWT**
   - Tokens firmados y con expiración
   - Verificación en cada petición protegida

2. **Encriptación de Contraseñas**
   - bcrypt con salt rounds
   - No se almacenan contraseñas en texto plano

3. **CORS Configurado**
   - Solo permite peticiones desde el frontend autorizado
   - Credenciales habilitadas

4. **Helmet.js**
   - Headers de seguridad HTTP
   - Protección contra ataques comunes

5. **Validación de Datos**
   - Validación en backend antes de procesar
   - Sanitización de inputs

6. **Variables de Entorno**
   - Secretos en `.env` (no en Git)
   - Diferentes configs por entorno

### Buenas Prácticas Aplicadas

- ✅ Principio de mínimo privilegio
- ✅ Validación en cliente y servidor
- ✅ Manejo de errores sin exponer información sensible
- ✅ Rate limiting (futuro)
- ✅ Logging de acciones críticas

## API REST

### Convenciones

- **Autenticación:** JWT en header `Authorization: Bearer <token>`
- **Formato:** JSON para requests y responses
- **Códigos HTTP:** Estándar (200, 201, 400, 401, 404, 500)
- **Errores:** `{ message: "descripción del error" }`

### Endpoints Principales

```
AUTH
POST   /api/auth/register      - Registrar usuario
POST   /api/auth/login         - Iniciar sesión
GET    /api/auth/me            - Obtener perfil (protegido)

DIARIO
GET    /api/diario/:userId     - Obtener entradas (protegido)
POST   /api/diario             - Crear entrada (protegido)
PUT    /api/diario/:id         - Actualizar entrada (protegido)
DELETE /api/diario/:id         - Eliminar entrada (protegido)

SEGUIMIENTO
GET    /api/registros/:userId  - Obtener registros (protegido)
POST   /api/registros          - Crear registro (protegido)

CONTACTOS EMERGENCIA
GET    /api/contactos-emergencia/:userId  (protegido)
POST   /api/contactos-emergencia           (protegido)
```

Ver [API Reference](API-Reference) para documentación completa.

## Despliegue

### Arquitectura en Producción (Propuesta)

```
[Cliente Navegador]
    ↓ HTTPS
[Frontend en Vercel/Netlify]
    ↓ HTTPS/API
[Backend en Render/Heroku]
    ↓ MongoDB Protocol
[MongoDB Atlas]
```

### Variables de Entorno por Entorno

**Desarrollo:**
- `NODE_ENV=development`
- `MONGODB_URI=localhost:27017`
- `FRONTEND_URL=http://localhost:3000`

**Producción:**
- `NODE_ENV=production`
- `MONGODB_URI=mongodb+srv://...` (Atlas)
- `FRONTEND_URL=https://mindcare.com`

## Escalabilidad

### Consideraciones Futuras

1. **Caché** - Redis para sesiones y datos frecuentes
2. **CDN** - Para assets estáticos del frontend
3. **Load Balancer** - Múltiples instancias del backend
4. **Microservicios** - Separar módulos (auth, diario, notificaciones)
5. **Queue System** - Para tareas asíncronas (emails, notificaciones)

## Diagramas Técnicos Adicionales

Para diagramas más detallados del sistema de autenticación y middleware, consulta:
- [Arquitectura de Autenticación](https://github.com/AdrianDiaz24/DAW2-Proyecto-Grupo-7/blob/main/backend/docs/arquitectura-auth.md)
- [Guía del Middleware](https://github.com/AdrianDiaz24/DAW2-Proyecto-Grupo-7/blob/main/backend/docs/auth-middleware-guide.md)

## Recursos Adicionales

- **[API Reference](API-Reference)** - Documentación detallada de endpoints
- **[Estándares de Código](Estandares-de-Codigo)** - Convenciones del proyecto
- **[Testing](Testing)** - Estrategias de testing
- **[Guía de Contribución](Contribuir)** - Cómo contribuir al proyecto

---

Esta arquitectura garantiza un sistema robusto, escalable y mantenible para MindCare.

