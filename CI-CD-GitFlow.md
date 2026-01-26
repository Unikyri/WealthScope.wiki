# CI/CD y GitFlow

## Estrategia de Branching

WealthScope utiliza un GitFlow simplificado, optimizado para un equipo pequeño en un hackathon de 3 semanas.

### Diagrama de Flujo

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "setup"
    branch feature/auth
    checkout feature/auth
    commit id: "auth-1"
    commit id: "auth-2"
    checkout develop
    merge feature/auth
    branch feature/assets
    checkout feature/assets
    commit id: "assets-1"
    checkout develop
    merge feature/assets
    checkout main
    merge develop tag: "v0.1.0"
    branch hotfix/critical
    commit id: "hotfix"
    checkout main
    merge hotfix/critical tag: "v0.1.1"
    checkout develop
    merge main
```

### Ramas

| Rama | Propósito | Base | Merge a |
|------|-----------|------|---------|
| `main` | Producción, siempre estable | - | - |
| `develop` | Integración de features | main | main (releases) |
| `feature/*` | Nuevas funcionalidades | develop | develop |
| `hotfix/*` | Fixes urgentes en producción | main | main + develop |

### Convenciones de Nombres

```bash
# Features
feature/auth-supabase
feature/asset-crud
feature/dashboard-ui
feature/ocr-integration

# Hotfixes
hotfix/price-calculation
hotfix/auth-token-refresh
```

---

## Conventional Commits

Usamos una versión simplificada de Conventional Commits.

### Formato

```
<type>: <description>

[optional body]
```

### Tipos Permitidos

| Tipo | Uso |
|------|-----|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `docs` | Documentación |
| `style` | Formateo, sin cambios de lógica |
| `refactor` | Refactorización sin cambio funcional |
| `test` | Agregar o modificar tests |
| `chore` | Tareas de mantenimiento, CI, deps |

### Ejemplos

```bash
# Features
feat: add asset creation endpoint
feat: implement portfolio dashboard
feat(frontend): add loading skeleton for assets

# Fixes
fix: resolve price calculation rounding error
fix(auth): handle token expiration correctly

# Others
docs: update API documentation
chore: configure GitHub Actions CI
test: add unit tests for asset service
refactor: extract pricing logic to separate service
```

---

## CI/CD Pipeline

### GitHub Actions Workflow

El pipeline se ejecuta automáticamente según el evento:

| Evento | Acciones |
|--------|----------|
| PR a `develop` | Lint, Tests |
| Push a `develop` | Lint, Tests, Build |
| Push a `main` | Lint, Tests, Build, Deploy |

### Pipeline Visual

```mermaid
flowchart LR
    subgraph pr [Pull Request]
        Lint[Lint] --> Test[Tests]
    end
    
    subgraph develop [Merge to develop]
        Lint2[Lint] --> Test2[Tests] --> Build[Build]
    end
    
    subgraph main [Merge to main]
        Lint3[Lint] --> Test3[Tests] --> Build2[Build] --> Deploy[Deploy]
    end
```

### Jobs por Componente

**Backend (Go):**
- `golangci-lint` - Linting
- `go test ./...` - Tests
- `go build` - Build

**Frontend (Flutter):**
- `flutter analyze` - Linting
- `flutter test` - Tests
- `flutter build` - Build APK/IPA

---

## Flujo de Trabajo Diario

### Para el Desarrollador

```bash
# 1. Actualizar develop local
git checkout develop
git pull origin develop

# 2. Crear feature branch
git checkout -b feature/mi-feature

# 3. Desarrollar con commits frecuentes
git add .
git commit -m "feat: implement X"

# 4. Mantener actualizado con develop
git fetch origin
git rebase origin/develop

# 5. Push y crear PR
git push -u origin feature/mi-feature
# Crear PR en GitHub: feature/mi-feature → develop

# 6. Después del merge, limpiar
git checkout develop
git pull origin develop
git branch -d feature/mi-feature
```

### Para Hotfixes

```bash
# 1. Crear desde main
git checkout main
git pull origin main
git checkout -b hotfix/descripcion

# 2. Fix y commit
git add .
git commit -m "fix: descripcion del fix"

# 3. PR a main (urgente)
git push -u origin hotfix/descripcion
# Crear PR: hotfix/descripcion → main

# 4. Después del merge a main, sincronizar develop
git checkout develop
git pull origin develop
git merge main
git push origin develop
```

---

## Protección de Ramas

### main

- Requiere PR para merge
- Requiere al menos 1 aprobación (cuando hay más de 1 persona)
- Requiere que CI pase
- No permite push directo

### develop

- Requiere PR para merge
- Requiere que CI pase
- No permite push directo

---

## Releases

Para el hackathon, los releases son simples:

```bash
# Merge develop a main cuando esté listo
git checkout main
git merge develop
git tag -a v0.1.0 -m "MVP release"
git push origin main --tags
```

### Versionado

```
v<major>.<minor>.<patch>

v0.1.0 - Primera versión funcional (MVP)
v0.1.1 - Hotfix
v0.2.0 - Nueva feature importante
```

---

## Checklist Pre-PR

Antes de crear un PR, verificar:

- [ ] Código compila sin errores
- [ ] Tests pasan localmente
- [ ] Linter no reporta errores
- [ ] Commits siguen convención
- [ ] Branch actualizado con base (develop o main)
- [ ] Descripción clara del PR
