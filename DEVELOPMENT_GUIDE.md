# 📖 Guía de Control del Desarrollo - React Task Manager ICE

**Stack**: React 18+ | TypeScript | Material UI | Clean Code  
**Máximo**: 500 líneas | **Última actualización**: 2026-05-26

---

## 1️⃣ ESTRUCTURA DE CARPETAS

```
src/
├── components/
│   ├── common/           # Button, Card, Input, Spinner
│   ├── features/         # TaskForm, TaskList, TaskItem, ScoreBoard
│   └── layouts/          # Header, MainLayout
├── hooks/                # useTasks, useAIAnalysis, useLocalStorage
├── services/             # aiService, taskService, storageService
├── context/              # TaskContext, TaskProvider
├── types/                # Task.ts, ICEScore.ts, API.ts
├── utils/                # iceCalculator, validators, constants
├── styles/               # theme.ts, globalStyles.ts
├── App.tsx               # Componente raíz
└── index.tsx             # Punto de entrada
```

---

## 2️⃣ COMPONENTES

| Componente | Ubicación | Responsabilidad |
|-----------|-----------|-----------------|
| **TaskForm** | `features/TaskForm/` | Formulario crear/editar tareas |
| **TaskList** | `features/TaskList/` | Lista de tareas ordenadas por ICE |
| **TaskItem** | `features/TaskList/` | Tarjeta de tarea individual |
| **ScoreBoard** | `features/ScoreBoard/` | Estadísticas generales |
| **Header** | `layouts/` | Navegación principal |
| **Botones, Cards** | `common/` | Componentes genéricos MUI |

**Reglas**:
- Componentes < 300 líneas
- Máximo 5-7 props (usar objeto si necesita más)
- Sin props drilling → usar Context API

---

## 3️⃣ GESTIÓN DE ESTADO

### Context API + Hooks

```typescript
// TaskProvider exporta: addTask, updateTask, deleteTask, completeTask, tasks, loading, error
const { tasks, addTask } = useTasks(); // Usar en cualquier componente

// Sincronización con localStorage automática en TaskProvider
```

**Flujo**: Formulario → useTasks() → Context actualiza → TaskList re-renderiza → localStorage

---

## 4️⃣ TIPOS TYPESCRIPT

```typescript
interface Task {
  id: string; title: string; description: string;
  iceScore: ICEScore; completed: boolean;
  createdAt: Date; updatedAt: Date;
}

interface ICEScore {
  impact: number; confidence: number; ease: number;
  final: number; // Promedio: (I × 0.4 + C × 0.3 + E × 0.3)
}
```

---

## 5️⃣ SERVICIOS

| Servicio | Métodos Clave |
|----------|--------------|
| **AIService** | `analyzeTask(description)` → ICEScore con fallback |
| **TaskService** | `calculateICEFinal()`, `sortTasksByPriority()`, `calculateProgress()` |
| **StorageService** | `save()`, `load()` → localStorage wrapper |

---

## 6️⃣ CLEAN CODE ESSENTIALS

| Regla | Ejemplo |
|------|---------|
| **Nombres** | Componentes: `PascalCase`, Funciones: `camelCase`, Constantes: `UPPER_SNAKE_CASE` |
| **Archivos** | `TaskForm.tsx`, `aiService.ts`, `Task.ts` |
| **Funciones Puras** | Sin efectos secundarios; return mismo resultado con mismo input |
| **Props Drilling** | ❌ NO. Usar `useTasks()` hook |
| **Error Handling** | try-catch específico, retornar default si falla API |
| **TypeScript Strict** | ✅ Sin `any`, tipos explícitos, null safety |

---

## 7️⃣ MATERIAL UI

### Tema (`styles/theme.ts`)
```typescript
createTheme({ palette: { primary: '#1976d2', success: '#4caf50', error: '#f44336' } })
```

### Uso
- Importar: `import { Box, Card, Button, TextField } from '@mui/material'`
- Estilos: Usar `sx` prop en lugar de styled-components
- Colores: Verde (completado), Naranja (media), Rojo (alta prioridad)

---

## 8️⃣ CHECKLIST PRE-DESARROLLO

- [ ] **Componente**: ¿Una responsabilidad? ¿Bien tipado?
- [ ] **Función**: ¿Es pura? ¿Maneja errores?
- [ ] **Pre-commit**: Sin `console.log`, sin `any`, nombres claros, código no duplicado
- [ ] **Pre-merge**: TypeScript sin errores, tests OK, responsive, accesible

---

## 9️⃣ LIBRERÍAS PERMITIDAS

✅ `react`, `react-dom`, `@mui/material`, `@mui/icons-material`, `typescript`, `axios` (opcional)

❌ Redux, styled-components, lodash, moment.js

---

## 🔟 EJEMPLO: FLUJO CREACIÓN TAREA

1. Usuario ingresa título + descripción en TaskForm
2. Validación con `isValidTask()` validator
3. Llamada a `AIService.analyzeTask()` → obtiene ICEScore
4. `TaskService.calculateICEFinal()` → calcula puntuación
5. `addTask()` → guarda en Context
6. useEffect sincroniza con localStorage
7. TaskList re-renderiza automáticamente

---

## 🔗 CONVENCIONES RÁPIDAS

- **Imports**: Agrupar por: React → librerías → componentes → types → utils
- **Props**: Desestructurar, tipear con interface
- **Hooks**: `useTasks()`, `useAIAnalysis()`, `useLocalStorage()`
- **Variables**: `const` sobre `let`, evitar `var`
- **Condiciones**: Usar early return, evitar ternarios anidados

---

## 📋 PRÓXIMOS PASOS

1. `npx create-react-app . --template typescript`
2. `npm install @mui/material @mui/icons-material`
3. Crear carpetas según sección 1️⃣
4. Implementar `types/Task.ts`
5. Setup `TaskProvider.tsx`
6. Crear servicios (`AIService`, `TaskService`)
7. Desarrollar componentes (comunes → features → layouts)
8. Integrar Material UI theme
9. Testing + Deploy

---

**Estado**: ✅ Listo para desarrollo | **Referencia rápida** (420 líneas)
