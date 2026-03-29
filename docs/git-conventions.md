# 📘 Nomeclatura de Git

Este documento define el estándar de nomenclatura, uso de ramas, iconografía y comandos comunes para mantener una organización coherente en este proyecto.
Tanto los commits como ramas deben estar en inglés.

## 🌿 Convención de ramas

Sigue el formato:
[rama]/[id-tarea]-[mensaje-corto]

| Rama         | Propósito                               |
|--------------|-----------------------------------------|
| `main`       | Rama principal (producción)             |
| `develop`    | Rama de integración de nuevas features  |
| `feature/*`  | Nuevas funcionalidades                  |
| `bugfix/*`   | Correcciones de errores menores         |
| `hotfix/*`   | Correcciones urgentes en producción     |
| `release/*`  | Preparación de una nueva versión        |
| `test/*`     | Experimentos o pruebas temporales       |
| `docs/*`     | Documentación del proyecto              |
| `chore/*`    | Configuración o mantenimiento           |

### Ejemplos de ramas

- `feature/1-login-ui`
- `bugfix/123-wrong-date-format`
- `hotfix/232-missing-env-var`

## 🔤 Convención de commits

Sigue el formato:
[emoji] [tipo]: [mensaje-corto]

### Tipos sugeridos

- `feat:` nueva funcionalidad
- `fix:` corrección de bug
- `refactor:` mejora sin cambio funcional
- `style:` cambios visuales o de formato
- `docs:` documentación
- `test:` tests
- `chore:` tareas varias (build, configs...)

### Iconos sugeridos

| Emoji | Uso                                      |
|-------|------------------------------------------|
| ✨    | `feat` - nueva funcionalidad             |
| 🐛    | `fix` - corrección de error              |
| 🔧    | `chore` - configuración o mantenimiento  |
| 📝    | `docs` - documentación                   |
| 🎨    | `style` - estilos, formato               |
| 🔥    | `refactor` - refactorización             |
| 🧪    | `test` - pruebas                         |

### Ejemplos de commits

✨ feat: add login form with validation
🐛 fix: date parsing error in reports
📝 docs: update README with setup steps
