# Guía de Contribución - MindCare

¡Gracias por tu interés en contribuir a MindCare! Esta guía te ayudará a empezar.

## Código de Conducta

- Sé respetuoso con todos los colaboradores
- Acepta críticas constructivas
- Enfócate en lo mejor para el proyecto y la comunidad
- Reporta comportamiento inapropiado a los maintainers

## ¿Cómo Puedo Contribuir?

### Reportar Bugs

1. Revisa si el bug ya fue reportado en [Issues](https://github.com/AdrianDiaz24/DAW2-Proyecto-Grupo-7/issues)
2. Si no existe, abre un nuevo issue con:
   - Título claro y descriptivo
   - Pasos para reproducir el bug
   - Comportamiento esperado vs actual
   - Screenshots si aplica
   - Versión del navegador/sistema operativo

### Sugerir Features

1. Abre un issue con el tag `enhancement`
2. Describe claramente la funcionalidad propuesta
3. Explica por qué sería útil
4. Incluye mockups si es posible

### Pull Requests

#### Antes de Empezar

1. Fork el repositorio
2. Clona tu fork localmente
3. Crea una rama para tu feature: `git checkout -b feature/mi-feature`

#### Durante el Desarrollo

1. Sigue los [Estándares de Código](Estandares-de-Codigo)
2. Escribe tests si añades funcionalidad
3. Actualiza la documentación si es necesario
4. Haz commits descriptivos (ver más abajo)

#### Enviar el Pull Request

1. Push a tu fork: `git push origin feature/mi-feature`
2. Abre un Pull Request en GitHub
3. Describe los cambios realizados
4. Enlaza el issue relacionado si existe
5. Espera review del equipo

### Convención de Commits

Usamos commits semánticos:

```
tipo(scope): descripción breve

Descripción más detallada si es necesario

Fixes #123
```

**Tipos:**
- `feat`: Nueva funcionalidad
- `fix`: Corrección de bug
- `docs`: Cambios en documentación
- `style`: Cambios de formato (sin afectar lógica)
- `refactor`: Refactorización de código
- `test`: Añadir o modificar tests
- `chore`: Tareas de mantenimiento

**Ejemplos:**
```
feat(auth): añadir recuperación de contraseña
fix(diario): corregir error al guardar entrada
docs(wiki): actualizar guía de instalación
```

## Configuración del Entorno

1. Sigue la [Guía de Instalación](Guia-de-Instalacion)
2. Instala las dependencias de desarrollo
3. Verifica que todos los tests pasen: `npm test`

## Áreas de Contribución

### Frontend
- Componentes React nuevos
- Mejoras de UI/UX
- Accesibilidad
- Optimización de rendimiento

### Backend
- Nuevos endpoints API
- Optimizaciones de BD
- Seguridad
- Logging y monitoring

### Documentación
- Mejorar wikis
- Añadir ejemplos
- Traducción
- Tutoriales

### Testing
- Tests unitarios
- Tests de integración
- Tests E2E
- Documentación de testing

## Proceso de Review

1. Un maintainer revisará tu PR
2. Puede solicitar cambios
3. Una vez aprobado, se hará merge
4. Tu contribución aparecerá en el changelog

## Preguntas

Si tienes dudas:
- Abre un issue con el tag `question`
- Contacta con los maintainers
- Revisa la documentación existente

## Reconocimiento

Todos los contribuidores serán mencionados en:
- README.md del proyecto
- Releases notes
- Página de contribuidores

¡Gracias por contribuir a MindCare! 💙

