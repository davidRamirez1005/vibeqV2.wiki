# Welcome to the vibeqV2 wiki!

# Guía de Nomenclatura de Ramas y Commits


## Nomenclatura de Ramas:

El uso de una nomenclatura consistente para las ramas es crucial para mantener un flujo de trabajo claro y organizado. A continuación, se describen las convenciones recomendadas para nombrar ramas según el tipo de trabajo que se esté realizando.

### 1. Ramas de Funcionalidades (feature)
Estas ramas se utilizan para desarrollar nuevas funcionalidades o características.

Formato: feature/nombre-rama
Ejemplos:
* feature/implement-login
* feature/add-user-profile
* feature/update-api-endpoints

2. Ramas de Corrección de Errores (fix)
Se utilizan para solucionar errores o bugs identificados en la aplicación.

Formato: fix/nombre-rama
Ejemplos:
1. fix/fix-login-error
1. fix/correct-user-profile-display
1. fix/update-api-response

### 3. Ramas de Corrección Urgente (hotfix)
Estas ramas se crean para solucionar errores críticos que requieren una corrección inmediata, generalmente en la rama de producción.

Formato: hotfix/nombre-rama
Ejemplos:
* hotfix/critical-login-issue
* hotfix/security-patch
* hotfix/restore-service

### 4. Ramas de Estilo (style)
Se utilizan para aplicar cambios que no afectan la lógica del código, sino su formato o estilo, como ajustes de indentación, eliminación de espacios en blanco, o corrección de errores tipográficos.

Formato: style/nombre-rama
Ejemplos:
1. style/format-code
1. style/fix-indentation
1. style/remove-unused-imports

### 5. Ramas de Documentación (docs)
Estas ramas se utilizan para realizar cambios en la documentación del proyecto.

Formato: docs/nombre-rama
Ejemplos:
* docs/update-readme
* docs/add-api-documentation
* docs/improve-contributing-guide

## Nomenclatura de Commits:

Al igual que con las ramas, el uso de una nomenclatura clara para los commits es fundamental para mantener un historial de cambios legible y coherente.

### 1. Commits de Funcionalidades (feature)
Formato: feature: breve descripción
Ejemplos:
* feature: implement user login
* feature: add profile picture upload
* feature: update API to v2

### 2. Commits de Corrección de Errores (fix)
Formato: fix: breve descripción
Ejemplos:
* fix: resolve login issue
* fix: correct user profile rendering
* fix: adjust API response format

### 3. Commits de Corrección Urgente (hotfix)
Formato: hotfix: breve descripción
Ejemplos:
* hotfix: fix critical login bug
* hotfix: patch security vulnerability
* hotfix: restore service after crash

### 4. Commits de Estilo (style)
Formato: style: breve descripción
Ejemplos:
* style: format code to match guidelines
* style: fix indentation issues
* style: remove extra whitespace

### 5. Commits de Documentación (docs)
Formato: docs: breve descripción
Ejemplos:
* docs: update README with new instructions
* docs: add documentation for API endpoints
* docs: improve contributing guide

_Esta convención ayuda a que el historial del proyecto sea más fácil de seguir y colaborar con otros desarrolladores, ya que las ramas y commits estarán claramente identificados según su propósito._