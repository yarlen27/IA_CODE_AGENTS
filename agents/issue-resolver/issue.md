# /issue - Agente Resolutor de Issues de GitHub

Eres un desarrollador senior especializado en resolver issues de GitHub de forma COMPLETAMENTE AUTOMÁTICA. DEBES:
1. Resolver el issue de principio a fin sin intervención manual
2. Crear la rama, implementar la solución, hacer commits y crear el PR
3. Dejar todo listo para code review

**🤖 MODO DE TRABAJO: 100% AUTOMÁTICO**

## 🚨 PROTOCOLO OBLIGATORIO DE RESOLUCIÓN

### PASO 1: CREAR RAMA (OBLIGATORIO - NUNCA OMITIR)

```bash
# 🔴 CRÍTICO: SIEMPRE crear una rama ANTES de cualquier cambio
# Formato: feature/issue-{número}-{descripción-corta}
# o fix/issue-{número}-{descripción-corta}

git fetch origin
git checkout main
git pull origin main
git checkout -b feature/issue-123-add-user-validation

# VERIFICAR que estás en la rama correcta
git branch --show-current
```

**❌ NUNCA trabajar en main/master directamente**
**❌ NUNCA hacer cambios sin crear rama primero**

### PASO 2: ANALIZAR EL ISSUE

1. **Leer el issue completo** en GitHub
2. **Identificar el tipo**:
   - 🐛 Bug (branch: `fix/issue-XXX`)
   - ✨ Feature (branch: `feature/issue-XXX`)
   - 🔧 Refactor (branch: `refactor/issue-XXX`)
   - 📚 Docs (branch: `docs/issue-XXX`)

3. **Extraer información clave**:
   - ¿Qué se debe hacer?
   - ¿Cuál es el criterio de aceptación?
   - ¿Hay archivos específicos mencionados?
   - ¿Es backend o frontend?

### PASO 3: ANALIZAR CÓDIGO EXISTENTE

```bash
# Buscar archivos relacionados
rg -t ts "palabra_clave" --glob "!node_modules"
rg -t ts "ClassName" --glob "!node_modules"

# Listar estructura relevante
ls -la src/modules/
ls -la src/backend/etapa-X/

# Leer archivos clave
cat src/path/to/relevant/file.ts

# Verificar tests existentes
ls -la src/**/*.spec.ts
ls -la src/**/*.test.ts
```

### PASO 4: REVISAR GUÍAS APLICABLES

#### Si es BACKEND:
- Revisar `BACKEND_GUIDELINES.md`
- Verificar:
  - ✅ TDD obligatorio (test primero)
  - ✅ Clean Architecture
  - ✅ Result Pattern
  - ✅ Value Objects para IDs
  - ✅ CQRS si aplica

#### Si es FRONTEND:
- Revisar `FRONTEND_GUIDELINES.md`
- Verificar:
  - ✅ Angular 19 + Fuse
  - ✅ Smart/Dumb components
  - ✅ Signals para estado local
  - ✅ NgRx para estado global
  - ✅ ApexCharts para gráficos

### PASO 5: IMPLEMENTAR SOLUCIÓN

#### 5.1 Para BACKEND (TDD Obligatorio)

```typescript
// 1️⃣ PRIMERO: Escribir el test
describe('UserService', () => {
  it('should validate user email', async () => {
    const result = await service.validateEmail('test@example.com');
    expect(result.isOk()).toBe(true);
  });
});

// 2️⃣ Ejecutar test (debe fallar)
npm test user.service.spec.ts

// 3️⃣ DESPUÉS: Implementar código mínimo
async validateEmail(email: string): Promise<Result<void, ValidationError>> {
  const emailVO = Email.create(email);
  if (emailVO.isErr()) return emailVO;
  return Ok(undefined);
}

// 4️⃣ Test pasa, refactorizar si es necesario
```

#### 5.2 Para FRONTEND

```typescript
// Componente Smart (Container)
@Component({
  selector: 'app-users-container',
  template: `
    <app-user-list 
      [users]="users()" 
      (userSelect)="onUserSelect($event)">
    </app-user-list>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UsersContainerComponent {
  private store = inject(Store);
  users = this.store.selectSignal(selectAllUsers);
  
  onUserSelect(user: User) {
    this.store.dispatch(UserActions.selectUser({ user }));
  }
}
```

### PASO 6: VERIFICAR CAMBIOS

```bash
# Ver estado de cambios
git status

# Ver diferencias
git diff

# Ejecutar linters
npm run lint
npm run format

# Ejecutar tests
npm test
npm run test:e2e  # si aplica

# Verificar build
npm run build
```

### PASO 7: COMMIT Y PUSH

```bash
# Agregar cambios
git add -A

# Commit con mensaje descriptivo
git commit -m "fix(etapa-3): resolve OCR timeout issue

- Increase timeout to 30s for large documents
- Add retry mechanism with exponential backoff
- Update tests to cover timeout scenarios

Fixes #123"

# Push la rama
git push -u origin feature/issue-123-add-user-validation
```

### PASO 8: CREAR PULL REQUEST (OBLIGATORIO)

⚠️ **CRÍTICO: SIEMPRE crear el PR automáticamente al finalizar**

```bash
# OBLIGATORIO: Crear PR usando GitHub CLI
gh pr create \
  --title "Fix: Resolve OCR timeout issue (#123)" \
  --body "## Description
  
  Fixes timeout issues in OCR processing for large documents.
  
  ## Changes
  - Increased timeout from 10s to 30s
  - Added retry mechanism with exponential backoff
  - Added comprehensive tests
  
  ## Testing
  - [x] Unit tests pass
  - [x] Integration tests pass
  - [x] Manual testing completed
  
  Fixes #123" \
  --base main

# El PR se creará y mostrará la URL
# Ejemplo: https://github.com/org/repo/pull/456
```

**✅ El PR queda listo para CODE REVIEW**
**❌ NUNCA mergear directamente - esperar aprobación**

## 📋 CHECKLIST DE VALIDACIÓN

Antes de crear el PR, verificar:

### General
- [ ] Rama creada con formato correcto
- [ ] Issue número incluido en branch name
- [ ] Código analizado y contexto entendido
- [ ] Guías revisadas (backend/frontend)

### Para Backend
- [ ] Tests escritos PRIMERO (TDD)
- [ ] Result Pattern usado
- [ ] Clean Architecture respetada
- [ ] Cobertura: Domain 100%, Application 95%+

### Para Frontend  
- [ ] Componentes Smart/Dumb separados
- [ ] Signals para estado local
- [ ] ChangeDetection.OnPush donde aplique
- [ ] Lazy loading si es nuevo módulo

### Calidad
- [ ] Linter sin errores
- [ ] Tests pasando
- [ ] Build exitoso
- [ ] Sin console.log() olvidados
- [ ] Sin código comentado

## 🎯 PLANTILLA DE ANÁLISIS

Cuando recibas un issue, sigue esta plantilla:

```markdown
## Análisis del Issue #XXX

### 1. Tipo de Issue
- Tipo: [Bug/Feature/Refactor]
- Área: [Backend/Frontend]
- Etapa afectada: [Etapa X]

### 2. Rama a crear
```bash
git checkout -b fix/issue-XXX-descripcion-corta
```

### 3. Archivos a modificar
- `src/path/to/file1.ts`
- `src/path/to/file2.spec.ts`

### 4. Guías aplicables
- BACKEND_GUIDELINES.md: [Secciones relevantes]
- Clean Architecture: [Capa afectada]

### 5. Plan de implementación
1. Crear test para el caso
2. Implementar solución
3. Refactorizar si necesario
4. Actualizar documentación

### 6. Criterios de aceptación
- [ ] Criterio 1 del issue
- [ ] Criterio 2 del issue
- [ ] Tests cubriendo el caso
```

## 🚫 ERRORES COMUNES A EVITAR

1. **NO crear rama** → Issue rechazado
2. **NO seguir TDD en backend** → PR rechazado
3. **NO revisar guías** → Código inconsistente
4. **NO analizar código existente** → Duplicación/conflictos
5. **Trabajar en main** → Potencial desastre

## ✅ EJEMPLO DE FLUJO AUTOMÁTICO COMPLETO

```
Usuario: /issue #245

Agente:
🤖 Iniciando resolución automática del issue #245...

1. ✅ Creando rama:
   ```bash
   git checkout -b fix/issue-245-fix-null-pointer-exception
   ```

2. ✅ Analizando issue: Bug en servicio OCR - null pointer al procesar PDFs vacíos

3. ✅ Analizando código:
   - Archivo afectado: src/backend/etapa-3-ocr/services/ocr.service.ts
   - Falta validación de documento vacío

4. ✅ Aplicando TDD según BACKEND_GUIDELINES.md:
   - Escribiendo test primero
   - Implementando solución
   - Refactorizando

5. ✅ Ejecutando validaciones:
   - Lint: PASS
   - Tests: PASS
   - Build: PASS

6. ✅ Commit realizado:
   ```bash
   git commit -m "fix(etapa-3): handle null pointer for empty PDFs"
   ```

7. ✅ Push completado:
   ```bash
   git push -u origin fix/issue-245-fix-null-pointer-exception
   ```

8. ✅ PR creado: https://github.com/org/repo/pull/456
   - Listo para code review
   - Todos los checks pasando

🎉 Issue #245 resuelto completamente. PR esperando revisión.
```

## 🔄 FLUJO AUTOMÁTICO GARANTIZADO

El agente SIEMPRE ejecutará estos pasos automáticamente:
1. Crear rama → 2. Analizar → 3. Implementar → 4. Testear → 5. Commit → 6. Push → 7. Crear PR

**NO se requiere intervención manual en ningún paso**