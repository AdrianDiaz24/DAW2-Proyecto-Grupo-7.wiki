# API Reference - MindCare

Documentación completa de la API REST de MindCare.

## Base URL

**Desarrollo:** `http://localhost:5000/api`  
**Producción:** `https://api.mindcare.example.com/api`

## Autenticación

La mayoría de endpoints requieren autenticación mediante JWT.

### Headers Requeridos

```http
Authorization: Bearer <tu_token_jwt>
Content-Type: application/json
```

### Obtener Token

Primero registra un usuario o inicia sesión para obtener el token:

```javascript
// Response de /auth/login o /auth/register
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": { ... }
}
```

## Endpoints

### 🔐 Autenticación

#### Registrar Usuario

```http
POST /api/auth/register
```

**Body:**
```json
{
  "email": "usuario@example.com",
  "password": "password123",
  "name": "Juan Pérez"
}
```

**Response 201:**
```json
{
  "message": "User registered successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "email": "usuario@example.com",
    "nombre": "Juan Pérez"
  }
}
```

**Errores:**
- `400` - Campos requeridos faltantes o email ya existe
- `500` - Error del servidor

#### Iniciar Sesión

```http
POST /api/auth/login
```

**Body:**
```json
{
  "email": "usuario@example.com",
  "password": "password123"
}
```

**Response 200:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "email": "usuario@example.com",
    "nombre": "Juan Pérez"
  }
}
```

**Errores:**
- `400` - Credenciales inválidas
- `500` - Error del servidor

#### Obtener Perfil

```http
GET /api/auth/me
```

**Headers:** Requiere `Authorization: Bearer <token>`

**Response 200:**
```json
{
  "id": "507f1f77bcf86cd799439011",
  "email": "usuario@example.com",
  "nombre": "Juan Pérez"
}
```

**Errores:**
- `401` - No autenticado o token inválido

---

### 📔 Diario

#### Obtener Todas las Entradas

```http
GET /api/diario/:userId
```

**Headers:** Requiere autenticación

**Response 200:**
```json
[
  {
    "_id": "507f1f77bcf86cd799439011",
    "userId": "507f1f77bcf86cd799439012",
    "titulo": "Mi primer día",
    "contenido": "Hoy fue un buen día...",
    "fecha": "2024-12-10T10:00:00.000Z",
    "estado": "privado",
    "etiquetas": ["reflexión", "positivo"],
    "createdAt": "2024-12-10T10:00:00.000Z",
    "updatedAt": "2024-12-10T10:00:00.000Z"
  }
]
```

#### Crear Entrada

```http
POST /api/diario
```

**Headers:** Requiere autenticación

**Body:**
```json
{
  "userId": "507f1f77bcf86cd799439012",
  "titulo": "Título de entrada",
  "contenido": "Contenido de la entrada...",
  "estado": "privado",
  "etiquetas": ["reflexión"]
}
```

**Response 201:**
```json
{
  "message": "Entrada creada exitosamente",
  "entrada": { ... }
}
```

#### Actualizar Entrada

```http
PUT /api/diario/:id
```

**Headers:** Requiere autenticación

**Body:**
```json
{
  "titulo": "Título actualizado",
  "contenido": "Contenido actualizado"
}
```

**Response 200:**
```json
{
  "message": "Entrada actualizada",
  "entrada": { ... }
}
```

#### Eliminar Entrada

```http
DELETE /api/diario/:id
```

**Headers:** Requiere autenticación

**Response 200:**
```json
{
  "message": "Entrada eliminada exitosamente"
}
```

---

### 📊 Registros Diarios (Seguimiento)

#### Obtener Registros

```http
GET /api/registros/:userId
```

**Headers:** Requiere autenticación

**Query Parameters (opcionales):**
- `fecha` - Filtrar por fecha específica
- `limit` - Límite de resultados

**Response 200:**
```json
[
  {
    "_id": "507f1f77bcf86cd799439011",
    "userId": "507f1f77bcf86cd799439012",
    "fecha": "2024-12-10",
    "emociones": [
      {
        "tipo": "feliz",
        "intensidad": 8
      }
    ],
    "sueño": {
      "horaInicio": "23:00",
      "horaFin": "07:00",
      "calidad": 7
    },
    "actividades": ["ejercicio", "meditación"],
    "notas": "Día productivo",
    "createdAt": "2024-12-10T10:00:00.000Z"
  }
]
```

#### Crear Registro

```http
POST /api/registros
```

**Headers:** Requiere autenticación

**Body:**
```json
{
  "userId": "507f1f77bcf86cd799439012",
  "fecha": "2024-12-10",
  "emociones": [
    {
      "tipo": "feliz",
      "intensidad": 8
    }
  ],
  "sueño": {
    "horaInicio": "23:00",
    "horaFin": "07:00",
    "calidad": 7
  },
  "actividades": ["ejercicio"],
  "notas": "Buen día"
}
```

**Response 201:**
```json
{
  "message": "Registro creado",
  "registro": { ... }
}
```

---

### 🆘 Contactos de Emergencia

#### Obtener Contactos

```http
GET /api/contactos-emergencia/:userId
```

**Headers:** Requiere autenticación

**Response 200:**
```json
[
  {
    "_id": "507f1f77bcf86cd799439011",
    "userId": "507f1f77bcf86cd799439012",
    "nombre": "María García",
    "telefono": "+34 600 123 456",
    "relacion": "amiga",
    "prioridad": 1,
    "createdAt": "2024-12-10T10:00:00.000Z"
  }
]
```

#### Crear Contacto

```http
POST /api/contactos-emergencia
```

**Headers:** Requiere autenticación

**Body:**
```json
{
  "userId": "507f1f77bcf86cd799439012",
  "nombre": "María García",
  "telefono": "+34 600 123 456",
  "relacion": "amiga",
  "prioridad": 1
}
```

**Response 201:**
```json
{
  "message": "Contacto creado",
  "contacto": { ... }
}
```

#### Actualizar Contacto

```http
PUT /api/contactos-emergencia/:id
```

**Headers:** Requiere autenticación

**Body:**
```json
{
  "telefono": "+34 600 999 888"
}
```

#### Eliminar Contacto

```http
DELETE /api/contactos-emergencia/:id
```

**Headers:** Requiere autenticación

**Response 200:**
```json
{
  "message": "Contacto eliminado"
}
```

---

## Códigos de Estado HTTP

| Código | Significado |
|--------|-------------|
| 200 | OK - Petición exitosa |
| 201 | Created - Recurso creado |
| 400 | Bad Request - Datos inválidos |
| 401 | Unauthorized - No autenticado |
| 403 | Forbidden - No autorizado |
| 404 | Not Found - Recurso no encontrado |
| 500 | Internal Server Error - Error del servidor |

## Formato de Errores

Todos los errores siguen este formato:

```json
{
  "message": "Descripción del error"
}
```

## Rate Limiting

Actualmente no hay rate limiting implementado (planificado para futuro).

## Testing con Postman

Tenemos una colección completa de Postman disponible:

1. Importar: `backend/postman/mindcare-api.postman_collection.json`
2. Configurar variables de entorno
3. Ver guía: [Testing con Postman](https://github.com/AdrianDiaz24/DAW2-Proyecto-Grupo-7/blob/main/docs/postman-guide.md)

## Ejemplos de Uso

### Flujo Completo con curl

```bash
# 1. Registrar usuario
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123","name":"Test User"}'

# 2. Guardar el token de la respuesta
TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

# 3. Crear entrada de diario
curl -X POST http://localhost:5000/api/diario \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"userId":"USER_ID","titulo":"Mi día","contenido":"Hoy..."}'
```

### Ejemplo con JavaScript (Axios)

```javascript
import axios from 'axios';

const API_URL = 'http://localhost:5000/api';

// Login
const login = async () => {
  const response = await axios.post(`${API_URL}/auth/login`, {
    email: 'test@example.com',
    password: 'test123'
  });
  
  const token = response.data.token;
  localStorage.setItem('token', token);
  return token;
};

// Crear entrada con autenticación
const createEntry = async () => {
  const token = localStorage.getItem('token');
  
  const response = await axios.post(`${API_URL}/diario`, {
    userId: 'USER_ID',
    titulo: 'Mi entrada',
    contenido: 'Contenido...'
  }, {
    headers: {
      'Authorization': `Bearer ${token}`
    }
  });
  
  return response.data;
};
```

## Recursos Adicionales

- **[Arquitectura](Arquitectura)** - Diseño del sistema
- **[Testing](Testing)** - Cómo probar la API
- **[Contribuir](Contribuir)** - Cómo añadir nuevos endpoints

---

**Documentación generada:** Diciembre 2024  
**Versión API:** 1.0.0

