# 🎨 UX DESIGN - Gestor de Tareas ICE

**Rol**: UX Designer Expert | **Framework**: React 18+ + Material UI  
**Fecha**: 2026-05-26

---

## 1️⃣ VISIÓN GENERAL DEL FLUJO DE USUARIO

### 🔄 User Journey - Del Acceso a Confirmación de Tarea

```
┌─────────────────────────────────────────────────────────────────┐
│ USUARIO ACCEDE A LA APP                                         │
│ ↓                                                               │
│ 🏠 PANTALLA PRINCIPAL (Home)                                    │
│   └─ Navbar + Header                                            │
│   └─ ScoreBoard (Estadísticas)                                  │
│   └─ TaskForm (Crear Nueva Tarea)                               │
│   └─ TaskList (Tareas existentes)                               │
│                                                                  │
│ ↓                                                               │
│ 👤 USUARIO INGRESA DATOS                                        │
│   └─ Título en Input                                            │
│   └─ Descripción en TextArea                                    │
│                                                                 │
│ ↓                                                               │
│ 🚀 USUARIO HACE CLIC EN "CREAR TAREA"                           │
│   └─ Loading Spinner aparece                                    │
│   └─ API IA analiza descripción                                 │
│   └─ Recibe valores ICE (Impact, Confidence, Ease)              │
│                                                                 │
│ ↓                                                               │
│ ✅ CONFIRMACIÓN DE TAREA                                        │
│   └─ Snackbar/Alert de éxito                                    │
│   └─ TaskForm se limpia                                         │
│   └─ Nueva tarea aparece en TaskList (ordenada por ICE)         │
│   └─ ScoreBoard se actualiza                                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2️⃣ JERARQUÍA DE PANTALLAS Y COMPONENTES

### 📐 Estructura de Componentes (Tree)

```
App
├── Header/Navbar
│   ├── Logo + Título
│   ├── Menu Hamburguesa (opcional)
│   └── Breadcrumb (opcional)
│
├── MainLayout
│   ├── ScoreBoard
│   │   ├── MetricCard (Total Tareas)
│   │   ├── MetricCard (Completadas)
│   │   ├── MetricCard (Pendientes)
│   │   └── ProgressBar
│   │
│   ├── TaskForm (Create/Edit)
│   │   ├── TextField (Título)
│   │   ├── TextField (Descripción - multiline)
│   │   ├── Button (Crear)
│   │   ├── LoadingSpinner (mientras procesa IA)
│   │   └── Alert (Errores)
│   │
│   └── TaskList
│       └── TaskItem (x n)
│           ├── Checkbox (Completar)
│           ├── TaskContent
│           │   ├── Title
│           │   ├── Description (truncada)
│           │   └── ICEBadges
│           │       ├── Impact Badge (rojo/naranja)
│           │       ├── Confidence Badge (naranja/amarillo)
│           │       └── Ease Badge (amarillo/verde)
│           ├── FinalScore Chip
│           ├── PriorityIndicator (Alto/Medio/Bajo)
│           ├── Button (Edit)
│           └── Button (Delete)
│
└── Footer (opcional)
    └── Información / Links
```

---

## 3️⃣ PANTALLAS PRINCIPALES

### 🏠 PANTALLA 1: HOME (Principal)

**Nombre del componente**: `MainLayout.tsx`

**Estructura**:

```
┌──────────────────────────────────────────────┐
│  📱 HEADER / NAVBAR                          │
│  ┌────────────────────────────────────────┐  │
│  │ 📋 Logo  │  Gestor de Tareas ICE      │  │
│  └────────────────────────────────────────┘  │
│                                              │
├──────────────────────────────────────────────┤
│  📊 SCOREBOARD (Estadísticas)                │
│  ┌──────────────┬──────────────┬────────┐   │
│  │ 📌 Total     │ ✅ Completadas│ ⏳ % │   │
│  │  12 Tareas   │  5 Tareas    │  42%   │   │
│  └──────────────┴──────────────┴────────┘   │
│  ─────────────────────────────────────────   │
│  [████████░░░░░░░░░░░░░░░░░░] Progreso 42%   │
├──────────────────────────────────────────────┤
│  ➕ CREAR NUEVA TAREA (TaskForm)             │
│  ┌──────────────────────────────────────┐   │
│  │ Título: [__________________]         │   │
│  │                                      │   │
│  │ Descripción:                         │   │
│  │ [_____________________________]       │   │
│  │ [_____________________________]       │   │
│  │ [_____________________________]       │   │
│  │                                      │   │
│  │ [🚀 CREAR TAREA]                     │   │
│  └──────────────────────────────────────┘   │
├──────────────────────────────────────────────┤
│  📋 LISTA DE TAREAS (TaskList)               │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │ ☑ Diseñar UI/UX del Gestor            │   │
│  │    Crear wireframes y prototipos...   │   │
│  │                                      │   │
│  │ ICE:  🔴9 🟡8 🟢7 │ ⭐ 8.0 (ALTO)   │   │
│  │ [✏️ EDITAR] [🗑️ ELIMINAR]            │   │
│  └──────────────────────────────────────┘   │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │ ☐ Implementar API de IA               │   │
│  │    Integrar Google Gemini API...      │   │
│  │                                      │   │
│  │ ICE:  🟡7 🟡7 🟡6 │ ⭐ 6.7 (MEDIO)   │   │
│  │ [✏️ EDITAR] [🗑️ ELIMINAR]            │   │
│  └──────────────────────────────────────┘   │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │ ☑ Configurar localStorage            │   │
│  │    Persistencia de datos locales...   │   │
│  │                                      │   │
│  │ ICE:  🟡6 🟡5 🟢8 │ ⭐ 6.3 (MEDIO)   │   │
│  │ [✏️ EDITAR] [🗑️ ELIMINAR]            │   │
│  └──────────────────────────────────────┘   │
│                                              │
└──────────────────────────────────────────────┘
```

**Componentes MUI utilizados**:
- `AppBar` / `Toolbar` - Header
- `Container` - Contenedor principal
- `Box` - Secciones
- `Grid` - Layout grid
- `Card` / `CardContent` - TaskItem
- `TextField` - Inputs
- `Button` - Acciones
- `Chip` - Badges ICE
- `LinearProgress` - Barra progreso
- `Checkbox` - Completar tarea

---

### 📝 PANTALLA 2: EDITAR TAREA (Modal/Dialog)

**Nombre del componente**: `EditTaskDialog.tsx`

**Trigger**: Hacer clic en botón "EDITAR" en TaskItem

```
┌──────────────────────────────────────────┐
│  ✏️ EDITAR TAREA                         │
├──────────────────────────────────────────┤
│                                          │
│  Título: [Implementar API de IA]         │
│                                          │
│  Descripción:                            │
│  [Integrar Google Gemini API para      ]│
│  [análisis automático de tareas ICE   ]│
│  [con fallback a valores por defecto]  │
│                                          │
│  ⏳ Procesando análisis de IA...        │
│  [████░░░░░░░░░░░░░░░░░░░░░░░░░░]      │
│                                          │
│ ┌────────────────────────────────────┐  │
│ │ 🤖 VALORES SUGERIDOS POR IA:      │  │
│ ├────────────────────────────────────┤  │
│ │ Impact:     🔴 7/10               │  │
│ │ Confidence: 🟡 8/10               │  │
│ │ Ease:       🟢 6/10               │  │
│ │                                  │  │
│ │ Puntuación Final: ⭐ 7.1 (ALTO)  │  │
│ └────────────────────────────────────┘  │
│                                          │
│ [CANCELAR]  [💾 GUARDAR CAMBIOS]        │
│                                          │
└──────────────────────────────────────────┘
```

**Componentes MUI**:
- `Dialog` - Modal container
- `DialogTitle` - Título
- `DialogContent` - Contenido
- `DialogActions` - Botones
- `TextField` - Inputs
- `CircularProgress` - Loading
- `Chip` - Valores ICE
- `Button` - Acciones

---

### ✅ PANTALLA 3: CONFIRMACIÓN DE CREACIÓN

**Nombre del componente**: `SuccessSnackbar.tsx`

**Trigger**: Después de crear tarea exitosamente

```
┌────────────────────────────────────────┐
│ ✅ Tarea creada exitosamente           │
│ Puntuación ICE: ⭐ 8.0 (ALTA)          │
│                                        │
│ Presiona para deshacer o cierra → [×]  │
└────────────────────────────────────────┘
```

**Componentes MUI**:
- `Snackbar` - Notificación
- `Alert` - Contenido de alerta
- `Button` - Acciones

---

## 4️⃣ ELEMENTOS VISUALES (MATERIAL UI)

### 🎨 Color Scheme (Material UI Palette)

| Elemento | Color MUI | Hex | Uso |
|----------|-----------|-----|-----|
| **Primary** | `primary.main` | `#1976d2` | Botones principales, acciones |
| **Success** | `success.main` | `#4caf50` | Tareas completadas, Ease alto |
| **Warning** | `warning.main` | `#ff9800` | Prioridad media, Confidence |
| **Error** | `error.main` | `#f44336` | Prioridad alta, Impact |
| **Info** | `info.main` | `#2196f3` | Información general |
| **Background** | `background.default` | `#fafafa` | Fondo app |
| **Paper** | `background.paper` | `#ffffff` | Cards, Panels |

### 📊 Indicadores de Prioridad

```
ALTA (ICE ≥ 7)
┌────────────────┐
│ 🔴 ALTA        │  Rojo (error)
│ ⭐⭐⭐        │  3 estrellas
└────────────────┘

MEDIA (5 ≤ ICE < 7)
┌────────────────┐
│ 🟡 MEDIA       │  Naranja (warning)
│ ⭐⭐          │  2 estrellas
└────────────────┘

BAJA (ICE < 5)
┌────────────────┐
│ 🟢 BAJA        │  Verde (success)
│ ⭐             │  1 estrella
└────────────────┘
```

### 🏷️ ICE Score Badges

Cada valor se muestra como `Chip` de MUI:

```
┌─────────┐  ┌──────────┐  ┌──────┐
│ 🔴 I: 7 │  │ 🟡 C: 8  │  │ 🟢 E:6│
└─────────┘  └──────────┘  └──────┘

Final Score: ⭐ 7.1 (Puntuación ponderada)
```

---

## 5️⃣ ESTADOS DE COMPONENTES

### TaskItem Estados

```
1. NORMAL
   ┌─────────────────┐
   │ ☐ Titulo Tarea  │
   │ Descripción...  │
   │ ICE | ⭐ 7.0    │
   └─────────────────┘

2. HOVER
   ┌─────────────────────────────────┐
   │ ☐ Titulo Tarea                  │
   │ Descripción...                  │
   │ ICE | ⭐ 7.0  [✏️] [🗑️]        │
   └─────────────────────────────────┘
   (Botones de editar/eliminar aparecen)

3. COMPLETADO
   ┌─────────────────────────────────┐
   │ ☑ Titulo Tarea (tachado)        │
   │ Descripción... (opacidad 50%)   │
   │ ICE | ⭐ 7.0  [✏️] [🗑️]        │
   └─────────────────────────────────┘
   (Texto parcialmente decolorado)

4. CARGANDO
   ┌─────────────────────────────────┐
   │ ⏳ Analizando con IA...          │
   │ [████░░░░░░░░░░░░░░░░░░░]      │
   │ 40% completado                  │
   └─────────────────────────────────┘
```

### Button Estados

```
1. ENABLED
   [  CREAR TAREA  ]  (primary color)

2. HOVER
   [ 🟦 CREAR TAREA  ] (darker blue)

3. DISABLED
   [ ⚪ CREAR TAREA  ]  (gray)
   (mientras se procesa)

4. LOADING
   [ ⟳ CREAR TAREA  ]  (spinner)
```

---

## 6️⃣ FLUJO DE INTERACCIÓN DETALLADO

### Escenario 1: Crear Nueva Tarea (Happy Path)

```
1. Usuario ve pantalla principal
   └─ TaskForm vacío
   └─ TaskList con tareas existentes

2. Usuario ingresa título
   └─ "Implementar sistema de notificaciones"

3. Usuario ingresa descripción
   └─ "Crear sistema para notificar al usuario
       cuando se complete una tarea..."

4. Usuario hace clic en "CREAR TAREA"
   └─ Botón entra en estado DISABLED
   └─ LoadingSpinner aparece
   └─ Texto cambia a "Analizando..."

5. Llamada a API de IA (2-5 segundos)
   └─ Envía descripción a Google Gemini API
   └─ IA retorna: { impact: 8, confidence: 7, ease: 6 }

6. Cálculo de puntuación final
   └─ Final = (8 × 0.4) + (7 × 0.3) + (6 × 0.3)
   └─ Final = 3.2 + 2.1 + 1.8 = 7.1

7. TaskForm se limpia
   └─ Inputs se vacían

8. Snackbar de éxito aparece
   └─ "✅ Tarea creada exitosamente"
   └─ "Puntuación ICE: ⭐ 7.1 (ALTA)"

9. Nueva tarea aparece en TaskList
   └─ Se ordena por ICE (arriba porque 7.1 > otras)
   └─ Se muestra con badgesICE
   └─ ScoreBoard se actualiza (+1 tarea)

10. Usuario puede:
    └─ Crear otra tarea
    └─ Editar la tarea (botón ✏️)
    └─ Marcar como completada (checkbox)
    └─ Eliminar (botón 🗑️)
```

### Escenario 2: Error en API de IA

```
1-4. [Igual que Escenario 1 pasos 1-4]

5. Llamada a API de IA FALLA
   └─ Network error o timeout

6. Sistema usa DEFAULT VALUES
   └─ impact: 5, confidence: 5, ease: 5
   └─ final: 5.0

7. Alert/Snackbar de advertencia
   └─ "⚠️ No se pudo conectar a IA"
   └─ "Se asignaron valores por defecto"

8. Tarea se crea igual
   └─ Con valores por defecto (5.0)
   └─ Usuario puede editar después
```

---

## 7️⃣ RESPONSIVE DESIGN

### Desktop (>1200px)

```
┌─────────────────────────────────────────┐
│ NAVBAR                                  │
├─────────────────────────────────────────┤
│                                         │
│  [SCOREBOARD - 3 columnas]              │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │ TASKFORM (ancho completo)        │  │
│  └──────────────────────────────────┘  │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │ TASKLIST (ancho completo)        │  │
│  │ - TaskItem 1 (ancho completo)    │  │
│  │ - TaskItem 2 (ancho completo)    │  │
│  │ - TaskItem 3 (ancho completo)    │  │
│  └──────────────────────────────────┘  │
│                                         │
└─────────────────────────────────────────┘
```

### Tablet (768px - 1200px)

```
┌────────────────────────────┐
│ NAVBAR (hamburguesa)       │
├────────────────────────────┤
│ [SCOREBOARD - 2 columnas]  │
│                            │
│ ┌──────────────────────┐   │
│ │ TASKFORM             │   │
│ └──────────────────────┘   │
│                            │
│ ┌──────────────────────┐   │
│ │ TASKLIST             │   │
│ │ - TaskItem 1         │   │
│ │ - TaskItem 2         │   │
│ └──────────────────────┘   │
│                            │
└────────────────────────────┘
```

### Mobile (<768px)

```
┌──────────────────┐
│☰ NAVBAR          │
├──────────────────┤
│ [SCOREBOARD]     │
│ I:12 C:5 P:42%   │
│ [████░░░░]       │
│                  │
│ [TASKFORM]       │
│ Título: [____]   │
│ Desc: [______]   │
│ [CREAR]          │
│                  │
│ [TASKLIST]       │
│ ┌──────────────┐ │
│ │ Task 1       │ │
│ │ ICE: 7.0     │ │
│ │ [✏️][🗑️]    │ │
│ └──────────────┘ │
│                  │
│ ┌──────────────┐ │
│ │ Task 2       │ │
│ │ ICE: 6.5     │ │
│ │ [✏️][🗑️]    │ │
│ └──────────────┘ │
│                  │
└──────────────────┘
```

---

## 8️⃣ PATRONES DE ACCESIBILIDAD

### ARIA Labels
```
- Botones: aria-label="Crear nueva tarea"
- Inputs: label con htmlFor
- Icons: aria-hidden=true si hay texto
- Progress: role="progressbar"
```

### Keyboard Navigation
```
TAB → Navega entre campos
ENTER → Crear tarea (si está en botón)
ESC → Cierra dialogs/modals
SHIFT+TAB → Navega hacia atrás
```

### Color Accessibility
```
✅ No confiar SOLO en color
   - Usar iconos + colores
   - Rojo = 🔴 + "ALTA"
   - Naranja = 🟡 + "MEDIA"
   - Verde = 🟢 + "BAJA"
```

---

## 📋 COMPONENTES SUMMARY TABLE

| Componente | MUI Base | Props Principales | Responsabilidad |
|-----------|----------|------------------|-----------------|
| **Header** | `AppBar` + `Toolbar` | title, logo | Navegación principal |
| **ScoreBoard** | `Grid` + `Card` | tasks | Mostrar estadísticas |
| **TaskForm** | `Box` + `TextField` | onSubmit, loading | Crear/editar tareas |
| **TaskList** | `Stack` | tasks, onDelete | Listar tareas ordenadas |
| **TaskItem** | `Card` + `CardContent` | task, onEdit, onDelete | Mostrar tarea individual |
| **EditDialog** | `Dialog` | open, task, onSave | Editar tarea con IA |
| **SuccessAlert** | `Snackbar` + `Alert` | open, message | Notificación de éxito |
| **LoadingSpinner** | `CircularProgress` | - | Indicador de carga |

---

## ✨ PRINCIPIOS DE DISEÑO APLICADOS

| Principio | Aplicación |
|-----------|-----------|
| **Clarity** | Clara jerarquía visual: Header → Stats → Form → List |
| **Feedback** | Loading spinners, alerts, snackbars para cada acción |
| **Consistency** | Material UI design system + colores standardizados |
| **Efficiency** | Crear tarea en 3 clicks: input → input → click |
| **Accessibility** | ARIA labels, keyboard nav, color + icons |
| **Responsiveness** | Funciona en desktop, tablet, mobile |
| **Progressive** | Fallback a valores por defecto si falla IA |

---

**Próximo paso**: Crear diagramas visuales (Mermaid) del flujo de navegación y creación de tareas.
