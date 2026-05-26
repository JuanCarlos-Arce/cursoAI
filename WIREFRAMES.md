# 🎨 WIREFRAMES - VISTAS DE PANTALLAS CON MATERIAL UI

**Nota**: Este archivo describe visualmente cómo se verán las pantallas. Para renderizar como PNG, ver al final.

---

## 📱 WIREFRAME 1: PANTALLA PRINCIPAL (HOME) - DESKTOP

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐ │
│  │  📋 Logo       Gestor de Tareas ICE              ☰ Menu      │ │
│  │  ─────────────────────────────────────────────────────────── │ │
│  └───────────────────────────────────────────────────────────────┘ │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 📊 ESTADÍSTICAS RÁPIDAS                                    │   │
│  │ ┌─────────────┬──────────────┬──────────────────────────┐  │   │
│  │ │📌 Total     │✅ Completadas│ ⏳ Pendientes           │  │   │
│  │ │ 12 Tareas   │ 5 Tareas     │ 7 Tareas              │  │   │
│  │ └─────────────┴──────────────┴──────────────────────────┘  │   │
│  │ ┌──────────────────────────────────────────────────────┐   │   │
│  │ │ Progreso: [████████████░░░░░░░░░░] 42% Completado   │   │   │
│  │ └──────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ ➕ CREAR NUEVA TAREA                                       │   │
│  │ ┌───────────────────────────────────────────────────────┐  │   │
│  │ │ Título de la Tarea                                  │  │   │
│  │ │ [_______________________________________]           │  │   │
│  │ │                                                       │  │   │
│  │ │ Descripción (¿Qué quieres lograr?)                 │  │   │
│  │ │ [_______________________________________]           │  │   │
│  │ │ [_______________________________________]           │  │   │
│  │ │ [_______________________________________]           │  │   │
│  │ │                                                       │  │   │
│  │ │                      [🚀 CREAR TAREA]                │  │   │
│  │ └───────────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 📋 MIS TAREAS                                              │   │
│  │ ┌───────────────────────────────────────────────────────┐  │   │
│  │ │ ☑ Diseñar UI/UX del Gestor de Tareas              │  │   │
│  │ │   Crear wireframes y prototipos interactivos...    │  │   │
│  │ │                                                       │  │   │
│  │ │   🔴 Impact: 9/10  │ 🟡 Confidence: 8/10           │  │   │
│  │ │   🟢 Ease: 7/10    │ ⭐ Score: 8.0 (ALTA)         │  │   │
│  │ │                              [✏️ EDITAR] [🗑️ ELIMINAR]│  │   │
│  │ └───────────────────────────────────────────────────────┘  │   │
│  │                                                             │   │
│  │ ┌───────────────────────────────────────────────────────┐  │   │
│  │ │ ☐ Implementar API de IA para análisis automático    │  │   │
│  │ │   Integrar Google Gemini API con fallback...        │  │   │
│  │ │                                                       │  │   │
│  │ │   🟡 Impact: 7/10  │ 🟡 Confidence: 7/10           │  │   │
│  │ │   🟡 Ease: 6/10    │ ⭐ Score: 6.7 (MEDIA)         │  │   │
│  │ │                              [✏️ EDITAR] [🗑️ ELIMINAR]│  │   │
│  │ └───────────────────────────────────────────────────────┘  │   │
│  │                                                             │   │
│  │ ┌───────────────────────────────────────────────────────┐  │   │
│  │ │ ☑ Configurar localStorage para persistencia         │  │   │
│  │ │   Sistema de guardado automático en navegador...    │  │   │
│  │ │                                                       │  │   │
│  │ │   🟡 Impact: 6/10  │ 🟡 Confidence: 5/10           │  │   │
│  │ │   🟢 Ease: 8/10    │ ⭐ Score: 6.3 (MEDIA)         │  │   │
│  │ │                              [✏️ EDITAR] [🗑️ ELIMINAR]│  │   │
│  │ └───────────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Componentes MUI utilizados:
- `AppBar` + `Toolbar` - Header
- `Container` - Contenedor ancho máximo
- `Grid` 3 columnas - Scorecard
- `Card` + `CardContent` - Tarjetas
- `TextField` - Inputs
- `Button` variant="contained" - Botón crear
- `Chip` - Badges ICE
- `LinearProgress` - Barra progreso
- `Checkbox` - Completar tarea
- `IconButton` - Editar/Eliminar

---

## 📱 WIREFRAME 2: PANTALLA PRINCIPAL (TABLET)

```
┌──────────────────────────────────────────────┐
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │ 📋 Gestor de Tareas    ☰             │   │
│  └──────────────────────────────────────┘   │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │ 📊 ESTADÍSTICAS                      │   │
│  │ ┌─────────────┬──────────────────┐   │   │
│  │ │ Total: 12   │ Completadas: 5   │   │   │
│  │ │ Pendientes: 7│ Progreso: 42%   │   │   │
│  │ └─────────────┴──────────────────┘   │   │
│  │ [████░░░░░░░░░░░░]                  │   │
│  └──────────────────────────────────────┘   │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │ ➕ CREAR TAREA                       │   │
│  │ Título: [___________________]        │   │
│  │ Desc:   [___________________]        │   │
│  │         [___________________]        │   │
│  │         [🚀 CREAR]                   │   │
│  └──────────────────────────────────────┘   │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │ 📋 TAREAS                            │   │
│  │ ┌──────────────────────────────────┐ │   │
│  │ │ ☑ Diseñar UI/UX                 │ │   │
│  │ │ ICE: 8.0 | [✏️] [🗑️]            │ │   │
│  │ └──────────────────────────────────┘ │   │
│  │ ┌──────────────────────────────────┐ │   │
│  │ │ ☐ Implementar API IA            │ │   │
│  │ │ ICE: 6.7 | [✏️] [🗑️]            │ │   │
│  │ └──────────────────────────────────┘ │   │
│  │ ┌──────────────────────────────────┐ │   │
│  │ │ ☑ Configurar localStorage       │ │   │
│  │ │ ICE: 6.3 | [✏️] [🗑️]            │ │   │
│  │ └──────────────────────────────────┘ │   │
│  └──────────────────────────────────────┘   │
│                                              │
└──────────────────────────────────────────────┘
```

---

## 📱 WIREFRAME 3: PANTALLA MÓVIL (< 768px)

```
┌──────────────────────────┐
│                          │
│ ┌────────────────────┐   │
│ │ ☰ Gestor Tareas    │   │
│ └────────────────────┘   │
│                          │
│ ┌────────────────────┐   │
│ │ 📊 Stats           │   │
│ │ Total: 12          │   │
│ │ Completadas: 5     │   │
│ │ [████░░░░░] 42%    │   │
│ └────────────────────┘   │
│                          │
│ ┌────────────────────┐   │
│ │ ➕ NUEVA TAREA     │   │
│ │ Título:            │   │
│ │ [________________]  │   │
│ │                    │   │
│ │ Descripción:       │   │
│ │ [________________]  │   │
│ │ [________________]  │   │
│ │                    │   │
│ │ [🚀 CREAR]         │   │
│ └────────────────────┘   │
│                          │
│ ┌────────────────────┐   │
│ │ TAREA 1            │   │
│ │ ☑ Diseñar UI/UX    │   │
│ │ Crear wireframes.. │   │
│ │                    │   │
│ │ 🔴I:9 🟡C:8 🟢E:7 │   │
│ │ ⭐ 8.0 (ALTA)      │   │
│ │ [✏️] [🗑️]          │   │
│ └────────────────────┘   │
│                          │
│ ┌────────────────────┐   │
│ │ TAREA 2            │   │
│ │ ☐ Impl. API IA     │   │
│ │ Integrar Gemini... │   │
│ │                    │   │
│ │ 🟡I:7 🟡C:7 🟡E:6 │   │
│ │ ⭐ 6.7 (MEDIA)     │   │
│ │ [✏️] [🗑️]          │   │
│ └────────────────────┘   │
│                          │
│ ⬇️ SCROLL...             │
│                          │
└──────────────────────────┘
```

---

## 🖼️ WIREFRAME 4: MODAL - EDITAR TAREA

```
                    ┌─────────────────────────┐
                    │                         │
        ┌───────────┤ ✏️ EDITAR TAREA        │───────────┐
        │           │                         │           │
        │           │ Título:                 │           │
        │           │ [___________________]   │           │
        │           │                         │           │
        │           │ Descripción:            │           │
        │           │ [___________________]   │           │
        │           │ [___________________]   │           │
        │           │ [___________________]   │           │
        │           │                         │           │
        │ OVERLAY   │ ⏳ Analizando con IA... │  CONTENT  │
        │ (Dimmed)  │ [████░░░░░░░░░░]      │           │
        │           │                         │           │
        │           │ 🤖 Valores IA:          │           │
        │           │ 🔴 Impact:  7/10        │           │
        │           │ 🟡 Confid.: 8/10        │           │
        │           │ 🟢 Ease:    6/10        │           │
        │           │                         │           │
        │           │ ⭐ Score Final: 7.1     │           │
        │           │    (PRIORIDAD: ALTA)    │           │
        │           │                         │           │
        │           │ [CANCELAR]  [💾 GUARDAR]│           │
        │           │                         │           │
        └───────────┤                         │───────────┘
                    └─────────────────────────┘
```

### Componentes MUI:
- `Dialog` - Modal container
- `DialogTitle` - Título
- `DialogContent` - Contenido
- `DialogActions` - Botones
- `CircularProgress` - Loading spinner
- `Chip` - Valores ICE
- `Button` - Acciones

---

## 🖼️ WIREFRAME 5: CONFIRMACIÓN DE ELIMINAR

```
                ┌──────────────────────────┐
                │ ⚠️ CONFIRMAR ELIMINAR    │
                ├──────────────────────────┤
                │                          │
                │ ¿Eliminar esta tarea?   │
                │                          │
                │ 📝 Diseñar UI/UX         │
                │ Crear wireframes y...    │
                │                          │
                │ Esta acción no se        │
                │ puede deshacer.          │
                │                          │
                │ [CANCELAR] [🗑️ ELIMINAR]│
                │                          │
                └──────────────────────────┘
```

---

## 📢 WIREFRAME 6: NOTIFICACIONES (SNACKBARS)

### ✅ ÉXITO
```
┌────────────────────────────────────────────────┐
│ ✅ Tarea creada exitosamente                   │
│ 🎉 Puntuación ICE: ⭐ 7.1 (PRIORIDAD: ALTA)    │
│                                          [×]   │
└────────────────────────────────────────────────┘
```

### ⚠️ ADVERTENCIA
```
┌────────────────────────────────────────────────┐
│ ⚠️ No se pudo conectar a la API de IA          │
│ Se asignaron valores por defecto (5.0)         │
│                                          [×]   │
└────────────────────────────────────────────────┘
```

### ❌ ERROR
```
┌────────────────────────────────────────────────┐
│ ❌ Error al crear la tarea                      │
│ Por favor, intenta nuevamente                  │
│                                          [×]   │
└────────────────────────────────────────────────┘
```

### ℹ️ INFORMACIÓN
```
┌────────────────────────────────────────────────┐
│ ℹ️ Tarea actualizada correctamente              │
│ Los cambios se guardaron automáticamente        │
│                                          [×]   │
└────────────────────────────────────────────────┘
```

---

## 🎯 ESTADOS VISUALES DE COMPONENTES

### 1. TaskItem - Normal
```
┌─────────────────────────────────────────┐
│ ☐ Implementar API de IA                │
│   Integrar Google Gemini API...        │
│                                         │
│   🔴I:7 🟡C:7 🟡E:6 │ ⭐ 6.7 (MEDIA)  │
│ [✏️ EDITAR] [🗑️ ELIMINAR]              │
└─────────────────────────────────────────┘
```

### 2. TaskItem - Hover (Mostrar botones)
```
┌─────────────────────────────────────────┐
│ ☐ Implementar API de IA                │
│   Integrar Google Gemini API...        │
│                                         │
│   🔴I:7 🟡C:7 🟡E:6 │ ⭐ 6.7 (MEDIA)  │
│   [✏️] [🗑️]                             │
└─────────────────────────────────────────┘
```

### 3. TaskItem - Completada
```
┌─────────────────────────────────────────┐
│ ☑ ~~Implementar API de IA~~            │
│   ~~Integrar Google Gemini API...~~   │
│   (Texto atenuado/grisáceo)            │
│                                         │
│   🔴I:7 🟡C:7 🟡E:6 │ ⭐ 6.7 (MEDIA)  │
│   [✏️] [🗑️]                             │
└─────────────────────────────────────────┘
```

### 4. Button - Estados
```
NORMAL (Enabled)
[🚀 CREAR TAREA]
primary.main = #1976d2 (azul)

HOVER
[🚀 CREAR TAREA]  (azul más oscuro)

ACTIVE/LOADING
[⟳ CREAR TAREA]  (spinner visible)

DISABLED
[⚪ CREAR TAREA]  (gris)
```

---

## 🌈 COLOR MAPPING (Material UI)

| Elemento | MUI Color | Hex | RGB |
|----------|-----------|-----|-----|
| **Botón Principal** | `primary.main` | #1976d2 | rgb(25,118,210) |
| **Botón Hover** | `primary.dark` | #1565c0 | rgb(21,101,192) |
| **Impact Alto (7+)** | `error.main` | #f44336 | rgb(244,67,54) |
| **Confidence Media** | `warning.main` | #ff9800 | rgb(255,152,0) |
| **Ease Alto (7+)** | `success.main` | #4caf50 | rgb(76,175,80) |
| **Fondo** | `background.default` | #fafafa | rgb(250,250,250) |
| **Card** | `background.paper` | #ffffff | rgb(255,255,255) |
| **Texto Principal** | `text.primary` | #212121 | rgb(33,33,33) |
| **Texto Secundario** | `text.secondary` | #757575 | rgb(117,117,117) |

---

## 📐 ESPACIADO Y TAMAÑOS (Material UI Grid = 8px)

```
Padding Cards:      16px (2 grid units)
Margin entre Cards: 16px (2 grid units)
Border Radius:      4px (pequeño) / 8px (medio)
Font H1:            2.5rem (40px)
Font Body:          1rem (16px)
Font Small:         0.875rem (14px)
Icon Size:          24px (estándar)
Button Height:      36px (dense) / 40px (normal)
```

---

## ✨ INTERACCIONES PRINCIPALES

| Interacción | Trigger | Feedback |
|-------------|---------|----------|
| **Crear Tarea** | Click botón | Loading → Success snackbar |
| **Editar Tarea** | Click botón edit | Abre modal → Recalcula IA |
| **Completar** | Click checkbox | Tachado + opacidad |
| **Eliminar** | Click botón delete | Pide confirmación → Elimina |
| **Hover Task** | Mouse over | Muestran botones |
| **Ordenamiento** | Automático | Sort por ICE DESC |

---

## 📱 RESPONSIVE BREAKPOINTS

```
xs: 0px (Mobile phones)
sm: 600px (Tablets landscape / phones landscape)
md: 900px (Tablets)
lg: 1200px (Desktops)
xl: 1536px (Large desktops)

Para nuestra app:
- Mobile: xs - sm (< 900px) → 1 columna
- Tablet: sm - md (600px - 1200px) → 2 columnas
- Desktop: md - xl (> 900px) → 3 columnas
```

---

## 🔍 ZOOM REFERENCE

- **TaskForm Height**: ~300px (desktop), ~250px (mobile)
- **TaskItem Height**: ~120px (sin expand)
- **Header Height**: 64px (AppBar default MUI)
- **Card Width**: 100% (responsive)
- **Max Container Width**: 1200px (lg breakpoint)

---

**Status**: ✅ Wireframes ASCII completos | Ready for: PNG generation with design tool
