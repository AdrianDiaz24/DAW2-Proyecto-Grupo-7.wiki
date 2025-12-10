# Testing - MindCare

Guía de testing y aseguramiento de calidad del proyecto.

## Estado Actual del Testing

**Versión:** 1.0.0 (MVP)  
**Tipo de testing implementado:** Testing manual exhaustivo  
**Testing automatizado:** Pendiente para V1.1

## Testing Manual

### Metodología

Durante el desarrollo del MVP, hemos realizado testing manual riguroso de todas las funcionalidades.

#### Cobertura de Testing Manual

| Módulo | Cobertura | Estado |
|--------|-----------|--------|
| Autenticación | 100% | ✅ Completo |
| Diario Personal | 100% | ✅ Completo |
| Seguimiento Diario | 100% | ✅ Completo |
| Contactos Emergencia | 100% | ✅ Completo |
| Formulario Inicial | 100% | ✅ Completo |

### Checklist de Testing Manual

#### ✅ Autenticación

- [x] Registro de usuario nuevo
- [x] Registro con email duplicado (error esperado)
- [x] Registro con contraseña débil (error esperado)
- [x] Login con credenciales válidas
- [x] Login con credenciales inválidas (error esperado)
- [x] Persistencia de sesión (7 días)
- [x] Logout correcto
- [x] Protección de rutas sin autenticación
- [x] Token JWT válido y firmado

#### ✅ Diario Personal

- [x] Crear entrada con título y contenido
- [x] Crear entrada sin título (error esperado)
- [x] Ver lista de entradas propias
- [x] Ver detalle de una entrada
- [x] Editar entrada existente
- [x] Eliminar entrada
- [x] Filtrar por etiquetas
- [x] Estados privado/compartido
- [x] No ver entradas de otros usuarios

#### ✅ Seguimiento Diario

- [x] Crear registro completo
- [x] Registrar múltiples emociones con intensidad
- [x] Registrar horas de sueño
- [x] Seleccionar actividades realizadas
- [x] Añadir cogniciones/pensamientos
- [x] Ver historial de registros
- [x] Editar registro existente
- [x] Eliminar registro
- [x] Visualizar estadísticas básicas

#### ✅ Contactos de Emergencia

- [x] Añadir contacto nuevo
- [x] Ver lista de contactos
- [x] Editar contacto existente
- [x] Eliminar contacto
- [x] Ordenar por prioridad
- [x] Acceso rápido desde botón emergencia

#### ✅ Interfaz de Usuario

- [x] Navegación entre páginas
- [x] Responsive design (móvil, tablet, desktop)
- [x] Mensajes de error claros
- [x] Notificaciones toast funcionales
- [x] Loading states en peticiones
- [x] Formularios con validación
- [x] Accesibilidad básica (alt text, labels)

#### ✅ Seguridad

- [x] Contraseñas hasheadas en BD
- [x] Tokens JWT con expiración
- [x] CORS configurado correctamente
- [x] Headers de seguridad (Helmet)
- [x] Validación de inputs en backend
- [x] No exposición de información sensible en errores

#### ✅ API

- [x] Todos los endpoints responden
- [x] Códigos de estado HTTP correctos
- [x] Formato JSON consistente
- [x] Manejo de errores apropiado
- [x] Autenticación en rutas protegidas
- [x] Validación de datos de entrada

### Bugs Encontrados y Resueltos

Durante el testing manual se identificaron y resolvieron:

1. **Bug:** Error al guardar diario con contenido vacío  
   **Estado:** ✅ Resuelto - Validación añadida

2. **Bug:** Token no se renovaba automáticamente  
   **Estado:** ✅ Resuelto - Implementada expiración de 7 días

3. **Bug:** CORS bloqueaba peticiones desde frontend  
   **Estado:** ✅ Resuelto - Configuración de CORS corregida

4. **Bug:** Registros de fechas futuras permitidos  
   **Estado:** ✅ Resuelto - Validación de fecha máxima

5. **Bug:** Intensidad de emociones fuera de rango 1-10  
   **Estado:** ✅ Resuelto - Validación añadida

**Bugs conocidos actuales:** Ninguno crítico

---

## Testing con Postman

### Colección Disponible

Tenemos una colección completa de Postman con todos los endpoints:

**Ubicación:** `backend/postman/mindcare-api.postman_collection.json`

**Documentación:** [Guía de Postman](https://github.com/AdrianDiaz24/DAW2-Proyecto-Grupo-7/blob/main/docs/postman-guide.md)

### Cómo Usar

1. Importar colección en Postman
2. Configurar variables de entorno:
   - `base_url`: http://localhost:5000/api
   - `jwt_token`: (se genera automáticamente al login)
3. Ejecutar tests en orden:
   - Register → Login → Endpoints protegidos

### Tests Incluidos en Postman

Cada request incluye tests automáticos:

```javascript
// Ejemplo de test en Postman
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response has token", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.token).to.exist;
});
```

### Ejecución de Colección Completa

```bash
# Instalar Newman (Postman CLI)
npm install -g newman

# Ejecutar colección
newman run backend/postman/mindcare-api.postman_collection.json
```

---

## Testing Automatizado (Futuro - V1.1)

### Plan de Implementación

#### Frontend Tests (React Testing Library + Jest)

**Tests Unitarios:**
```javascript
// Ejemplo de test unitario
describe('Button Component', () => {
  it('renders with correct text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });
  
  it('calls onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click</Button>);
    fireEvent.click(screen.getByText('Click'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

**Tests de Integración:**
```javascript
// Ejemplo de test de integración
describe('Login Flow', () => {
  it('logs in user and redirects to dashboard', async () => {
    render(<App />);
    
    // Fill login form
    fireEvent.change(screen.getByLabelText('Email'), {
      target: { value: 'test@example.com' }
    });
    fireEvent.change(screen.getByLabelText('Password'), {
      target: { value: 'password123' }
    });
    
    // Submit
    fireEvent.click(screen.getByText('Login'));
    
    // Wait for redirect
    await waitFor(() => {
      expect(screen.getByText('Dashboard')).toBeInTheDocument();
    });
  });
});
```

#### Backend Tests (Jest + Supertest)

**Tests de Controllers:**
```javascript
// Ejemplo de test de controller
describe('Auth Controller', () => {
  describe('POST /register', () => {
    it('should register new user', async () => {
      const res = await request(app)
        .post('/api/auth/register')
        .send({
          email: 'test@example.com',
          password: 'password123',
          name: 'Test User'
        });
      
      expect(res.status).toBe(201);
      expect(res.body).toHaveProperty('token');
      expect(res.body.user.email).toBe('test@example.com');
    });
    
    it('should reject duplicate email', async () => {
      // Primer registro
      await request(app)
        .post('/api/auth/register')
        .send({ email: 'test@example.com', ... });
      
      // Segundo registro (debe fallar)
      const res = await request(app)
        .post('/api/auth/register')
        .send({ email: 'test@example.com', ... });
      
      expect(res.status).toBe(400);
    });
  });
});
```

**Tests de Modelos:**
```javascript
// Ejemplo de test de modelo
describe('User Model', () => {
  it('should hash password before saving', async () => {
    const user = new User({
      email: 'test@example.com',
      password: 'plaintext',
      nombre: 'Test'
    });
    
    await user.save();
    
    expect(user.password).not.toBe('plaintext');
    expect(user.password.length).toBeGreaterThan(20); // Hash length
  });
});
```

#### Tests E2E (Cypress o Playwright)

```javascript
// Ejemplo de test E2E con Cypress
describe('Complete User Journey', () => {
  it('user can register, login, and create diary entry', () => {
    // Visit app
    cy.visit('http://localhost:3000');
    
    // Register
    cy.get('[data-testid="register-link"]').click();
    cy.get('[data-testid="email-input"]').type('test@example.com');
    cy.get('[data-testid="password-input"]').type('password123');
    cy.get('[data-testid="name-input"]').type('Test User');
    cy.get('[data-testid="register-button"]').click();
    
    // Should be logged in and redirected
    cy.url().should('include', '/dashboard');
    
    // Create diary entry
    cy.get('[data-testid="new-entry-button"]').click();
    cy.get('[data-testid="title-input"]').type('My first entry');
    cy.get('[data-testid="content-input"]').type('This is my first diary entry');
    cy.get('[data-testid="save-button"]').click();
    
    // Verify entry was created
    cy.contains('My first entry').should('be.visible');
  });
});
```

### Configuración de Testing

#### package.json Scripts

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:e2e": "cypress run",
    "test:e2e:open": "cypress open"
  }
}
```

#### Jest Configuration

```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'node',
  coveragePathIgnorePatterns: ['/node_modules/'],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  }
};
```

---

## Continuous Integration (Futuro)

### GitHub Actions Workflow

```yaml
# .github/workflows/tests.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '16'
      
      - name: Install Backend Dependencies
        run: cd backend && npm install
      
      - name: Run Backend Tests
        run: cd backend && npm test
      
      - name: Install Frontend Dependencies
        run: cd frontend && npm install
      
      - name: Run Frontend Tests
        run: cd frontend && npm test
      
      - name: Upload Coverage
        uses: codecov/codecov-action@v2
```

---

## Métricas de Calidad

### Objetivos para V1.1

| Métrica | Objetivo | Actual |
|---------|----------|--------|
| Test Coverage | >80% | 0% (MVP manual) |
| Bugs Críticos | 0 | 0 ✅ |
| Response Time API | <100ms | ~50ms ✅ |
| Uptime | >99% | N/A (no deployed) |
| Lighthouse Score | >90 | TBD |

### Code Quality Tools (Futuro)

- **ESLint:** Ya configurado ✅
- **Prettier:** Por implementar
- **SonarQube:** Por implementar
- **Husky (Git Hooks):** Por implementar

---

## Cómo Contribuir al Testing

### Para Developers

1. **Escribe tests para nuevo código**
   - Tests unitarios para funciones
   - Tests de integración para flujos

2. **Ejecuta tests antes de PR**
   ```bash
   npm test
   ```

3. **Mantén coverage alto**
   - Verifica con `npm run test:coverage`

### Para Testers

1. **Testing manual**
   - Sigue el checklist de testing manual
   - Reporta bugs encontrados

2. **Testing exploratorio**
   - Prueba escenarios no documentados
   - Intenta "romper" la app

3. **Reportar bugs**
   - Usa el template de issues
   - Incluye pasos para reproducir

---

## Recursos

- [Jest Documentation](https://jestjs.io/)
- [React Testing Library](https://testing-library.com/react)
- [Cypress](https://www.cypress.io/)
- [Testing Best Practices](https://github.com/goldbergyoni/javascript-testing-best-practices)

---

## Próximos Pasos

**Sprint inmediato después del MVP:**
1. Setup de Jest en backend y frontend
2. Escribir tests unitarios críticos
3. Configurar CI/CD con GitHub Actions
4. Tests E2E básicos con Cypress

**Objetivo:** 80% de coverage en V1.1

---

**Última actualización:** Diciembre 2024  
**Versión:** 1.0.0 (MVP - Testing Manual)

