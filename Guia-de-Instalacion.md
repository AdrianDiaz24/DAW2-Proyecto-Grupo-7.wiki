# Guía de Instalación de MindCare

Esta guía te ayudará a instalar y configurar MindCare en tu entorno local para desarrollo o testing.

## Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

### Software Necesario

| Software | Versión Mínima | Propósito |
|----------|----------------|-----------|
| **Node.js** | 16.x o superior | Runtime para JavaScript |
| **npm** | 8.x o superior | Gestor de paquetes |
| **MongoDB** | 5.x o superior | Base de datos |
| **Git** | Cualquiera | Control de versiones |

### Verificar Instalaciones

```bash
node --version    # Debe mostrar v16.x o superior
npm --version     # Debe mostrar 8.x o superior
mongod --version  # Debe mostrar 5.x o superior
git --version     # Cualquier versión
```

### Alternativa: MongoDB Atlas

Si no quieres instalar MongoDB localmente, puedes usar [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (gratis hasta 512MB).

## Instalación Paso a Paso

### 1. Clonar el Repositorio

```bash
git clone https://github.com/AdrianDiaz24/DAW2-Proyecto-Grupo-7.git
cd DAW2-Proyecto-Grupo-7
```

### 2. Configurar el Backend

#### 2.1 Instalar Dependencias

```bash
cd backend
npm install
```

#### 2.2 Crear Archivo de Variables de Entorno

Crea un archivo `.env` en la carpeta `backend/` con el siguiente contenido:

```env
# Puerto del servidor
PORT=5000

# Base de datos MongoDB
MONGODB_URI=mongodb://localhost:27017/mindcare

# JWT (autenticación)
JWT_SECRET=tu_clave_secreta_muy_segura_cambiame
JWT_EXPIRES_IN=7d

# Entorno
NODE_ENV=development

# URL del frontend (para CORS)
FRONTEND_URL=http://localhost:3000

# Email (opcional - para notificaciones)
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_USER=tu_email@example.com
EMAIL_PASS=tu_password
```

**Importante:**
- Cambia `JWT_SECRET` por una clave aleatoria y segura
- Si usas MongoDB Atlas, reemplaza `MONGODB_URI` con tu connection string
- `FRONTEND_URL` debe coincidir con el puerto donde corra tu frontend

#### 2.3 Iniciar MongoDB Local (si no usas Atlas)

```bash
# Windows
net start MongoDB

# macOS/Linux
sudo systemctl start mongod
# o
mongod
```

#### 2.4 Iniciar el Servidor Backend

```bash
# Modo desarrollo (con hot-reload)
npm run dev

# Modo producción
npm start
```

**Salida esperada:**
```
Server running on port 5000
MongoDB connected successfully
```

El backend estará disponible en: `http://localhost:5000`

### 3. Configurar el Frontend

Abre una **nueva terminal** (mantén el backend corriendo):

#### 3.1 Navegar a la Carpeta Frontend

```bash
cd frontend
```

#### 3.2 Instalar Dependencias

```bash
npm install
```

#### 3.3 Crear Archivo de Variables de Entorno

Crea un archivo `.env` en la carpeta `frontend/` con:

```env
# URL de la API backend
REACT_APP_API_URL=http://localhost:5000/api
```

**Nota:** La variable DEBE empezar con `REACT_APP_` para que React la reconozca.

#### 3.4 Iniciar el Servidor de Desarrollo

```bash
npm start
```

**Salida esperada:**
```
Compiled successfully!

You can now view frontend in the browser.

  Local:            http://localhost:3000
  On Your Network:  http://192.168.x.x:3000
```

El navegador se abrirá automáticamente en `http://localhost:3000`

### 4. Verificar la Instalación

#### 4.1 Probar el Backend

Abre `http://localhost:5000` en tu navegador. Deberías ver:
```
Funciona
```

#### 4.2 Probar el Frontend

Abre `http://localhost:3000` en tu navegador. Deberías ver la página de landing de MindCare.

#### 4.3 Probar la Conexión Backend-Frontend

1. Intenta registrarte como nuevo usuario
2. Si funciona, la conexión backend-frontend está correcta

## Solución de Problemas Comunes

### Error: "Cannot connect to MongoDB"

**Causa:** MongoDB no está corriendo o la URL es incorrecta

**Solución:**
```bash
# Verificar que MongoDB esté corriendo
# Windows
net start MongoDB

# macOS/Linux
sudo systemctl status mongod

# Verificar que MONGODB_URI en .env sea correcta
```

### Error: "Port 5000 is already in use"

**Causa:** Otro proceso está usando el puerto 5000

**Solución:**
```bash
# Cambiar PORT en backend/.env a otro puerto (ej: 5001)
PORT=5001

# O encontrar y matar el proceso:
# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# macOS/Linux
lsof -ti:5000 | xargs kill -9
```

### Error: "CORS policy blocking request"

**Causa:** `FRONTEND_URL` en backend/.env no coincide con tu puerto frontend

**Solución:**
```env
# En backend/.env, asegúrate que coincide:
FRONTEND_URL=http://localhost:3000
```

Reinicia el backend después de cambiar `.env`

### Error: "Module not found"

**Causa:** Dependencias no instaladas correctamente

**Solución:**
```bash
# Eliminar node_modules y reinstalar
rm -rf node_modules package-lock.json
npm install
```

### Frontend no se conecta con Backend

**Verificar:**
1. Backend está corriendo en puerto 5000
2. `REACT_APP_API_URL` en frontend/.env apunta a `http://localhost:5000/api`
3. CORS está correctamente configurado en backend

**Test rápido:**
```bash
# Probar endpoint desde terminal
curl http://localhost:5000/api/auth/test
```

## Scripts Disponibles

### Backend

```bash
npm start          # Iniciar servidor en modo producción
npm run dev        # Iniciar con nodemon (hot-reload)
npm run test:auth  # Probar autenticación
npm run test:cors  # Probar configuración CORS
```

### Frontend

```bash
npm start          # Iniciar servidor de desarrollo
npm run build      # Construir para producción
npm test           # Ejecutar tests
```

## Estructura de Directorios

```
DAW2-Proyecto-Grupo-7/
├── backend/
│   ├── src/
│   │   ├── controllers/    # Lógica de negocio
│   │   ├── models/         # Modelos Mongoose
│   │   ├── routes/         # Rutas Express
│   │   ├── middleware/     # Middleware personalizado
│   │   ├── app.js          # Configuración Express
│   │   └── server.js       # Punto de entrada
│   ├── .env               # Variables de entorno (crear)
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/     # Componentes React
│   │   ├── pages/         # Páginas
│   │   ├── services/      # Llamadas API
│   │   ├── store/         # Estado global (Zustand)
│   │   └── App.js         # Componente raíz
│   ├── .env               # Variables de entorno (crear)
│   └── package.json
│
└── docs/                  # Documentación del proyecto
```

## Datos de Prueba

Para probar la aplicación, puedes crear un usuario de prueba:

**Credenciales de ejemplo:**
- Email: `test@mindcare.com`
- Password: `Test1234!`
- Nombre: `Usuario de Prueba`

## Siguientes Pasos

Una vez instalado:

1. **Explora la aplicación** - Prueba todas las funcionalidades
2. **Lee la [Arquitectura](Arquitectura)** - Entiende cómo funciona
3. **Consulta [API Reference](API-Reference)** - Endpoints disponibles
4. **Revisa [Estándares de Código](Estandares-de-Codigo)** - Si vas a contribuir

## Desinstalar

Para eliminar MindCare de tu sistema:

```bash
# Detener servidores (Ctrl+C en las terminales)

# Eliminar la carpeta del proyecto
rm -rf DAW2-Proyecto-Grupo-7

# (Opcional) Eliminar la base de datos MongoDB
mongo
> use mindcare
> db.dropDatabase()
> exit
```

## Ayuda Adicional

Si tienes problemas con la instalación:

1. Revisa esta guía completa
2. Consulta los [Issues del repositorio](https://github.com/AdrianDiaz24/DAW2-Proyecto-Grupo-7/issues)
3. Abre un nuevo Issue describiendo el problema
4. Contacta con el equipo

---

**¡Instalación completada!** Ahora puedes empezar a explorar y contribuir a MindCare 🎉

