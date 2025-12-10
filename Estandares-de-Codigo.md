# Estándares de Código - MindCare

Convenciones y mejores prácticas para mantener la calidad y consistencia del código.

## JavaScript/React

### Nomenclatura

**Variables y funciones:** camelCase
```javascript
const userName = "Juan";
function getUserData() { }
```

**Componentes React:** PascalCase
```javascript
const ButtonPrimary = () => { };
```

**Constantes:** UPPER_SNAKE_CASE
```javascript
const API_BASE_URL = "http://localhost:5000";
```

**Archivos:** kebab-case o PascalCase según tipo
- Componentes: `Button.jsx`, `UserProfile.jsx`
- Utilidades: `format-date.js`, `api-client.js`

### Estructura de Archivos

**Componente React:**
```javascript
/**
 * @file Descripción del componente
 * @description Qué hace este componente
 */
import React from 'react';
import PropTypes from 'prop-types';
import './styles.css';

/**
 * @function ComponentName
 * @description Descripción detallada
 * @param {object} props - Props del componente
 * @returns {JSX.Element}
 */
const ComponentName = ({ prop1, prop2 }) => {
  // Estado
  const [state, setState] = useState(initial);
  
  // Efectos
  useEffect(() => {
    // ...
  }, [dependencies]);
  
  // Handlers
  const handleClick = () => {
    // ...
  };
  
  // Render
  return (
    <div>
      {/* JSX */}
    </div>
  );
};

ComponentName.propTypes = {
  prop1: PropTypes.string.isRequired,
  prop2: PropTypes.number
};

export default ComponentName;
```

### ESLint Rules

El proyecto usa las reglas de `react-app`:
- No variables no usadas
- Imports al inicio
- Semicolons obligatorios
- Comillas simples preferidas

### Buenas Prácticas

**✅ Hacer:**
- Componentes pequeños y reutilizables
- Nombres descriptivos
- Comentarios JSDoc en funciones importantes
- PropTypes en componentes
- Destructuring de props
- Early returns para simplificar lógica

**❌ Evitar:**
- Componentes > 300 líneas
- Lógica compleja en JSX
- Mutación directa de estado
- Console.logs en producción
- Importar todo el lodash

## CSS

### Convenciones

**Clases:** BEM (Block Element Modifier)
```css
/* Block */
.button { }

/* Element */
.button__icon { }

/* Modifier */
.button--primary { }
.button--disabled { }
```

**Variables CSS:**
```css
:root {
  --color-primary: #3498db;
  --spacing-unit: 8px;
}
```

## Backend (Node.js)

### Estructura de Controladores

```javascript
/**
 * @function controllerFunction
 * @description Qué hace
 * @param {object} req - Express request
 * @param {object} res - Express response
 * @returns {Promise<void>}
 */
const controllerFunction = async (req, res) => {
  try {
    // Validación
    const { field1, field2 } = req.body;
    if (!field1) {
      return res.status(400).json({ 
        message: "field1 is required" 
      });
    }
    
    // Lógica
    const result = await Model.find({ field1 });
    
    // Response
    res.status(200).json(result);
  } catch (error) {
    console.error(error);
    res.status(500).json({ 
      message: "Internal server error" 
    });
  }
};
```

### Manejo de Errores

**Siempre usar try-catch en funciones async:**
```javascript
try {
  // código
} catch (error) {
  console.error('Error en función X:', error);
  res.status(500).json({ message: error.message });
}
```

### Modelos Mongoose

```javascript
const schema = new mongoose.Schema({
  field: {
    type: String,
    required: true,
    unique: false,
    trim: true
  }
}, {
  timestamps: true  // createdAt, updatedAt
});

// Métodos de instancia
schema.methods.methodName = function() {
  // usar function, no arrow
  return this.field;
};

module.exports = mongoose.model('ModelName', schema);
```

## Git

### Branching Strategy

```
main (producción)
  ↓
develop (desarrollo)
  ↓
feature/nombre-feature
fix/nombre-bug
chore/nombre-tarea
```

### Commits

**Formato:**
```
tipo(scope): descripción

Detalles opcionales

Fixes #issue_number
```

**Ejemplos:**
```
feat(auth): añadir login con Google
fix(diario): corregir formato de fecha
docs(readme): actualizar instrucciones
refactor(api): simplificar controlador de auth
```

## Testing

### Nombres de Tests

```javascript
describe('ComponentName', () => {
  it('should render correctly', () => {
    // ...
  });
  
  it('should call onClick when button is clicked', () => {
    // ...
  });
});
```

### Cobertura

Objetivo: >80% de cobertura en código crítico

## Documentación

### JSDoc Obligatorio en:
- Funciones públicas/exportadas
- Componentes React
- Controllers del backend
- Modelos
- Servicios/utilidades

### README por Módulo

Cada carpeta importante debe tener un README.md explicando su propósito.

## Seguridad

**Nunca commitear:**
- `.env` con credenciales reales
- API keys
- Passwords
- Tokens

**Siempre:**
- Validar inputs del usuario
- Sanitizar datos antes de guardar en BD
- Usar prepared statements (Mongoose lo hace)
- Verificar permisos antes de operaciones sensibles

## Performance

**Frontend:**
- Lazy loading de rutas
- Memoización con `useMemo`/`useCallback` cuando sea necesario
- Optimizar re-renders
- Code splitting

**Backend:**
- Indexar campos frecuentemente consultados
- Limitar resultados de queries
- Caché para datos estáticos

## Code Review Checklist

Antes de hacer PR, verifica:
- [ ] El código sigue estos estándares
- [ ] Todos los tests pasan
- [ ] No hay console.logs
- [ ] Documentación JSDoc añadida
- [ ] Sin warnings de linter
- [ ] README actualizado si aplica
- [ ] .env.example actualizado si añadiste variables

## Herramientas

**Recomendadas:**
- ESLint (ya configurado)
- Prettier (opcional pero recomendado)
- VSCode con extensiones:
  - ESLint
  - Prettier
  - JSDoc
  - GitLens

## Recursos

- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- [React Best Practices](https://react.dev/)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

---

Mantener estos estándares ayuda a que el código sea legible, mantenible y escalable.

