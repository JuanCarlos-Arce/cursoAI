# 📸 MOCKUPS VISUALES - GESTOR DE TAREAS ICE

**Estructura visual completa del proyecto con Material UI**

---

## 🎨 LAYOUT GENERAL - DESKTOP

```
╔═══════════════════════════════════════════════════════════════════════╗
║                                                                       ║
║  ┌─────────────────────────────────────────────────────────────────┐ ║
║  │ 📋 [LOGO]  Gestor de Tareas ICE                    ☰ MENU       │ ║
║  │ ─────────────────────────────────────────────────────────────── │ ║
║  └─────────────────────────────────────────────────────────────────┘ ║
║                                                                       ║
║  ┌─────────────────────────────────────────────────────────────────┐ ║
║  │ 📊 ESTADÍSTICAS RÁPIDAS                                        │ ║
║  │ ┌──────────────┬──────────────┬────────────────────────────┐   │ ║
║  │ │ 📌 Total     │ ✅ Completadas│ ⏳ Pendientes         │   │ ║
║  │ │ 12 Tareas    │ 5 Tareas      │ 7 Tareas              │   │ ║
║  │ └──────────────┴──────────────┴────────────────────────────┘   │ ║
║  │                                                                │   │ ║
║  │ Progreso: [████████████░░░░░░░░░░░░░░░░░░] 42%              │   │ ║
║  └─────────────────────────────────────────────────────────────────┘ ║
║                                                                       ║
║  ┌─────────────────────────────────────────────────────────────────┐ ║
║  │ ➕ CREAR NUEVA TAREA (TaskForm)                               │ ║
║  │ ┌─────────────────────────────────────────────────────────────┐ │ ║
║  │ │ Título de la Tarea                                         │ │ ║
║  │ │ [__________________________________]                      │ │ ║
║  │ │                                                           │ │ ║
║  │ │ Descripción (¿Qué quieres lograr?)                       │ │ ║
║  │ │ [__________________________________]                      │ │ ║
║  │ │ [__________________________________]                      │ │ ║
║  │ │ [__________________________________]                      │ │ ║
║  │ │                                                           │ │ ║
║  │ │                  [🚀 CREAR TAREA]                         │ │ ║
║  │ └─────────────────────────────────────────────────────────────┘ │ ║
║  └─────────────────────────────────────────────────────────────────┘ ║
║                                                                       ║
║  ┌─────────────────────────────────────────────────────────────────┐ ║
║  │ 📋 MIS TAREAS (TaskList)                                       │ ║
║  │                                                                │ ║
║  │ ┌─────────────────────────────────────────────────────────────┐ │ ║
║  │ │ [☑] Diseñar UI/UX del Gestor de Tareas                   │ │ ║
║  │ │     Crear wireframes y prototipos interactivos...        │ │ ║
║  │ │                                                           │ │ ║
║  │ │     🔴 Impact: 9/10  🟡 Confidence: 8/10  🟢 Ease: 7/10 │ │ ║
║  │ │     ⭐ Score Final: 8.0 │ Priority: 🔴 ALTA              │ │ ║
║  │ │                                  [✏️ EDITAR] [🗑️ DELETE] │ │ ║
║  │ └─────────────────────────────────────────────────────────────┘ │ ║
║  │                                                                │ ║
║  │ ┌─────────────────────────────────────────────────────────────┐ │ ║
║  │ │ [☐] Implementar API de IA para análisis automático        │ │ ║
║  │ │     Integrar Google Gemini API con fallback...            │ │ ║
║  │ │                                                           │ │ ║
║  │ │     🟡 Impact: 7/10  🟡 Confidence: 7/10  🟡 Ease: 6/10 │ │ ║
║  │ │     ⭐ Score Final: 6.7 │ Priority: 🟡 MEDIA             │ │ ║
║  │ │                                  [✏️ EDITAR] [🗑️ DELETE] │ │ ║
║  │ └─────────────────────────────────────────────────────────────┘ │ ║
║  │                                                                │ ║
║  │ ┌─────────────────────────────────────────────────────────────┐ │ ║
║  │ │ [☑] Configurar localStorage para persistencia             │ │ ║
║  │ │     Sistema de guardado automático en navegador...        │ │ ║
║  │ │                                                           │ │ ║
║  │ │     🟡 Impact: 6/10  🟡 Confidence: 5/10  🟢 Ease: 8/10 │ │ ║
║  │ │     ⭐ Score Final: 6.3 │ Priority: 🟡 MEDIA             │ │ ║
║  │ │                                  [✏️ EDITAR] [🗑️ DELETE] │ │ ║
║  │ └─────────────────────────────────────────────────────────────┘ │ ║
║  │                                                                │ ║
║  │ ┌─────────────────────────────────────────────────────────────┐ │ ║
║  │ │ [☐] Testing y QA                                          │ │ ║
║  │ │     Pruebas unitarias y de integración...                 │ │ ║
║  │ │                                                           │ │ ║
║  │ │     🟢 Impact: 4/10  🟢 Confidence: 4/10  🟢 Ease: 7/10 │ │ ║
║  │ │     ⭐ Score Final: 5.0 │ Priority: 🟢 BAJA              │ │ ║
║  │ │                                  [✏️ EDITAR] [🗑️ DELETE] │ │ ║
║  │ └─────────────────────────────────────────────────────────────┘ │ ║
║  │                                                                │ ║
║  └─────────────────────────────────────────────────────────────────┘ ║
║                                                                       ║
╚═══════════════════════════════════════════════════════════════════════╝
```

---

## 📱 LAYOUT TABLET (900px - 1200px)

```
╔═══════════════════════════════════════════════════════════════════╗
║                                                                   ║
║  ┌───────────────────────────────────────────────────────────┐  ║
║  │ 📋 Gestor de Tareas ICE                      ☰ MENU      │  ║
║  │ ─────────────────────────────────────────────────────── │  ║
║  └───────────────────────────────────────────────────────────┘  ║
║                                                                   ║
║  ┌───────────────────────────────────────────────────────────┐  ║
║  │ 📊 ESTADÍSTICAS                                           │  ║
║  │ ┌──────────────┬────────────────────────────────────────┐ │  ║
║  │ │ Total: 12    │ Completadas: 5 │ Pendientes: 7        │ │  ║
║  │ │              │ [████░░░░░░░░░] 42%                   │ │  ║
║  │ └──────────────┴────────────────────────────────────────┘ │  ║
║  └───────────────────────────────────────────────────────────┘  ║
║                                                                   ║
║  ┌───────────────────────────────────────────────────────────┐  ║
║  │ ➕ CREAR TAREA (TaskForm)                               │  ║
║  │ ┌─────────────────────────────────────────────────────┐ │  ║
║  │ │ Título: [__________________________]               │ │  ║
║  │ │ Descripción:                                       │ │  ║
║  │ │ [__________________________]                        │ │  ║
║  │ │ [__________________________]                        │ │  ║
║  │ │        [🚀 CREAR TAREA]                            │ │  ║
║  │ └─────────────────────────────────────────────────────┘ │  ║
║  └───────────────────────────────────────────────────────────┘  ║
║                                                                   ║
║  ┌───────────────────────────────────────────────────────────┐  ║
║  │ 📋 TAREAS (TaskList)                                     │  ║
║  │ ┌──────────────────────────────────────────────────────┐ │  ║
║  │ │ ☑ Diseñar UI/UX                                    │ │  ║
║  │ │   ICE: 8.0 │ [✏️] [🗑️]                              │ │  ║
║  │ └──────────────────────────────────────────────────────┘ │  ║
║  │ ┌──────────────────────────────────────────────────────┐ │  ║
║  │ │ ☐ Implementar API IA                               │ │  ║
║  │ │   ICE: 6.7 │ [✏️] [🗑️]                              │ │  ║
║  │ └──────────────────────────────────────────────────────┘ │  ║
║  │ ┌──────────────────────────────────────────────────────┐ │  ║
║  │ │ ☑ Configurar localStorage                          │ │  ║
║  │ │   ICE: 6.3 │ [✏️] [🗑️]                              │ │  ║
║  │ └──────────────────────────────────────────────────────┘ │  ║
║  │ ┌──────────────────────────────────────────────────────┐ │  ║
║  │ │ ☐ Testing y QA                                     │ │  ║
║  │ │   ICE: 5.0 │ [✏️] [🗑️]                              │ │  ║
║  │ └──────────────────────────────────────────────────────┘ │  ║
║  └───────────────────────────────────────────────────────────┘  ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## 📱 LAYOUT MÓVIL (< 900px)

```
╔═══════════════════════════════╗
║                               ║
║ ┌─────────────────────────┐  ║
║ │ ☰ Gestor de Tareas     │  ║
║ └─────────────────────────┘  ║
║                               ║
║ ┌─────────────────────────┐  ║
║ │ 📊 Stats                │  ║
║ │ Total: 12               │  ║
║ │ Completadas: 5 (42%)    │  ║
║ │ [████░░░░░░]            │  ║
║ └─────────────────────────┘  ║
║                               ║
║ ┌─────────────────────────┐  ║
║ │ ➕ NUEVA TAREA          │  ║
║ │ Título:                 │  ║
║ │ [________________]       │  ║
║ │                         │  ║
║ │ Descripción:            │  ║
║ │ [________________]       │  ║
║ │ [________________]       │  ║
║ │                         │  ║
║ │ [🚀 CREAR]              │  ║
║ └─────────────────────────┘  ║
║                               ║
║ ┌─────────────────────────┐  ║
║ │ TAREA 1                 │  ║
║ │ ☑ Diseñar UI/UX         │  ║
║ │ Crear wireframes...     │  ║
║ │                         │  ║
║ │ 🔴I:9 🟡C:8 🟢E:7      │  ║
║ │ ⭐ 8.0 (ALTA)          │  ║
║ │ [✏️] [🗑️]              │  ║
║ └─────────────────────────┘  ║
║                               ║
║ ┌─────────────────────────┐  ║
║ │ TAREA 2                 │  ║
║ │ ☐ Implementar API IA    │  ║
║ │ Integrar Gemini...      │  ║
║ │                         │  ║
║ │ 🟡I:7 🟡C:7 🟡E:6      │  ║
║ │ ⭐ 6.7 (MEDIA)         │  ║
║ │ [✏️] [🗑️]              │  ║
║ └─────────────────────────┘  ║
║                               ║
║ ⬇️ SCROLL...                  ║
║                               ║
╚═══════════════════════════════╝
```

---

## 🖼️ MODAL - EDITAR TAREA

```
                ╔═══════════════════════════════════╗
                ║ ✏️ EDITAR TAREA                   ║
        ╔───────╫───────────────────────────────────╫───────┐
        │       ║ Título:                          ║       │
        │       ║ [____________________________]    ║       │
        │       ║                                  ║       │
        │       ║ Descripción:                     ║       │
        │ D     ║ [____________________________]    ║ D     │
        │ I     ║ [____________________________]    ║ I     │
        │ M     ║ [____________________________]    ║ M     │
        │ M     ║                                  ║ M     │
        │ E     ║ ⏳ Analizando con IA...          ║ E     │
        │ D     ║ [████░░░░░░░░░░░░░░░░░░░]      ║ D     │
        │       ║                                  ║       │
        │ B     ║ 🤖 VALORES SUGERIDOS POR IA:    ║ B     │
        │ A     ║ ┌───────────────────────────┐   ║ A     │
        │ C     ║ │ 🔴 Impact:   7/10        │   ║ C     │
        │ K     ║ │ 🟡 Confidence: 8/10     │   ║ K     │
        │ G     ║ │ 🟢 Ease:     6/10        │   ║ G     │
        │ R     ║ │                          │   ║ R     │
        │ O     ║ │ ⭐ Score: 7.1 (ALTA)    │   ║ O     │
        │ U     ║ └───────────────────────────┘   ║ U     │
        │ N     ║                                  ║ N     │
        │ D     ║ [CANCELAR]  [💾 GUARDAR]        ║ D     │
        │       ║                                  ║       │
        └───────╫──────────────────────────────────╫───────┘
                ║                                  ║
                ╚═══════════════════════════════════╝
```

---

## ⚠️ MODAL - CONFIRMAR ELIMINAR

```
                ╔═════════════════════════════════╗
                ║ ⚠️ CONFIRMAR ELIMINACIÓN       ║
        ╔───────╫─────────────────────────────────╫───────┐
        │       ║ ¿Eliminar esta tarea?          ║       │
        │       ║                                ║       │
        │       ║ 📝 Diseñar UI/UX               ║       │
        │ D     ║ Crear wireframes y             ║ D     │
        │ I     ║ prototipos interactivos...     ║ I     │
        │ M     ║                                ║ M     │
        │ M     ║ ⚠️ Esta acción no se           ║ M     │
        │ E     ║    puede deshacer              ║ E     │
        │ D     ║                                ║ D     │
        │       ║ [CANCELAR] [🗑️ ELIMINAR]      ║       │
        │       ║                                ║       │
        └───────╫────────────────────────────────╫───────┘
                ║                                ║
                ╚═════════════════════════════════╝
```

---

## ✅ SNACKBAR - ÉXITO

```
┌────────────────────────────────────────────────────────────┐
│ ✅ Tarea creada exitosamente                              │
│ 🎉 Puntuación ICE: ⭐ 7.1 (PRIORIDAD: ALTA)               │
│                                                  [×]       │
└────────────────────────────────────────────────────────────┘
```

---

## ⚠️ SNACKBAR - ADVERTENCIA

```
┌────────────────────────────────────────────────────────────┐
│ ⚠️ No se pudo conectar a la API de IA                      │
│ Se asignaron valores por defecto (Score: 5.0)            │
│                                                  [×]       │
└────────────────────────────────────────────────────────────┘
```

---

## 🔄 LOADING STATE

```
┌─────────────────────────────────────────────────┐
│ ⏳ Procesando tarea con IA...                  │
│                                               │
│    [████░░░░░░░░░░░░░░░░░░░░░░░]  40%        │
│                                               │
│ Por favor espera mientras analizamos tu tarea│
│                                               │
│              [⏸ CANCELAR]                    │
└─────────────────────────────────────────────────┘
```

---

## 🎨 ESTADOS DE TaskItem

### Estado 1: NORMAL (Reposo)
```
┌──────────────────────────────────────────────┐
│ ☐ Implementar API de IA                      │
│   Integrar Google Gemini API con fallback    │
│                                              │
│   🔴I:7  🟡C:7  🟡E:6  │ ⭐ 6.7 (MEDIA)  │
└──────────────────────────────────────────────┘
```

### Estado 2: HOVER (Mostrar botones)
```
┌──────────────────────────────────────────────┐
│ ☐ Implementar API de IA                      │
│   Integrar Google Gemini API con fallback    │
│                                              │
│   🔴I:7  🟡C:7  🟡E:6  │ ⭐ 6.7 (MEDIA)  │
│                        [✏️ EDITAR] [🗑️]    │
└──────────────────────────────────────────────┘
```

### Estado 3: COMPLETADA (Con tachado)
```
┌──────────────────────────────────────────────┐
│ ☑ ~~Implementar API de IA~~                  │
│   ~~Integrar Google Gemini API...~~        │
│   (Texto grisáceo/atenuado)                 │
│                                              │
│   🔴I:7  🟡C:7  🟡E:6  │ ⭐ 6.7 (MEDIA)  │
│                        [✏️ EDITAR] [🗑️]    │
└──────────────────────────────────────────────┘
```

### Estado 4: CARGANDO
```
┌──────────────────────────────────────────────┐
│ ⏳ Recalculando puntuación con IA...         │
│                                              │
│ [███░░░░░░░░░░░░░░░░░░░░░░░░░░░] 30%       │
│                                              │
└──────────────────────────────────────────────┘
```

---

## 🎯 INDICADORES DE PRIORIDAD

### 🔴 ALTA (ICE >= 7.0)
```
┌─────────────────────────┐
│ 🔴 PRIORIDAD: ALTA      │
│ ⭐⭐⭐             │
│ Score: 8.0 - 10.0       │
│ Color MUI: error.main   │
│ Hex: #f44336            │
└─────────────────────────┘
```

### 🟡 MEDIA (5.0 <= ICE < 7.0)
```
┌─────────────────────────┐
│ 🟡 PRIORIDAD: MEDIA     │
│ ⭐⭐               │
│ Score: 5.0 - 6.9        │
│ Color MUI: warning.main │
│ Hex: #ff9800            │
└─────────────────────────┘
```

### 🟢 BAJA (ICE < 5.0)
```
┌─────────────────────────┐
│ 🟢 PRIORIDAD: BAJA      │
│ ⭐                 │
│ Score: 0.0 - 4.9        │
│ Color MUI: success.main │
│ Hex: #4caf50            │
└─────────────────────────┘
```

---

## 📊 SCORECARD METRICS

### Métrica 1: Total de Tareas
```
┌──────────────────┐
│ 📌 TOTAL TAREAS  │
│                  │
│     12 TAREAS    │
│                  │
└──────────────────┘
Color: primary.main (#1976d2)
```

### Métrica 2: Completadas
```
┌──────────────────┐
│ ✅ COMPLETADAS   │
│                  │
│     5 TAREAS     │
│     (42%)        │
│                  │
└──────────────────┘
Color: success.main (#4caf50)
```

### Métrica 3: Pendientes
```
┌──────────────────┐
│ ⏳ PENDIENTES    │
│                  │
│     7 TAREAS     │
│     (58%)        │
│                  │
└──────────────────┘
Color: warning.main (#ff9800)
```

---

## 🎬 SECUENCIA DE INTERACCIÓN (Happy Path)

```
1. VISTA INICIAL
   └─ TaskForm vacío
   └─ TaskList con tareas existentes (si las hay)

2. USUARIO ESCRIBE
   └─ Input Título recibe focus
   └─ Cursos visible en el campo

3. USUARIO ESCRIBE DESCRIPCIÓN
   └─ TextArea multiline acepta múltiples líneas
   └─ Placeholder text desaparece

4. USUARIO HACE CLIC EN "CREAR TAREA"
   └─ Botón entra en estado DISABLED
   └─ Spinner aparece dentro del botón
   └─ Texto cambia a "Analizando..."

5. API PROCESA (2-5 segundos)
   └─ Loading UI persiste
   └─ Usuario puede ver progreso

6. API RETORNA ÉXITO
   └─ Snackbar aparece con score
   └─ TaskForm se limpia
   └─ Nueva tarea aparece al inicio de TaskList
   └─ ScoreBoard se actualiza (+1)

7. USUARIO VE TAREA NUEVA
   └─ Tarjeta con valores ICE
   └─ Botones de acción visibles en hover

8. USUARIO PUEDE HACER MÁS ACCIONES
   └─ Crear otra tarea
   └─ Editar la tarea (recalcula ICE)
   └─ Marcar como completada
   └─ Eliminar tarea
```

---

## 🔌 COMPONENTES MUI UTILIZADOS

| Componente | MUI Component | Uso |
|-----------|---------------|-----|
| **Navbar** | `AppBar` + `Toolbar` | Barra de navegación superior |
| **Métricas** | `Card` + `Typography` | Tarjetas de estadísticas |
| **Progress** | `LinearProgress` | Barra de progreso |
| **Formulario** | `TextField` | Inputs de título y descripción |
| **Botón Crear** | `Button` variant="contained" | Crear tarea |
| **Taskcard** | `Card` + `CardContent` | Tarjeta de tarea |
| **Badges ICE** | `Chip` | Valores de Impact, Confidence, Ease |
| **Checkbox** | `Checkbox` | Marcar como completada |
| **Botones Acción** | `IconButton` | Editar/Eliminar |
| **Modal Edit** | `Dialog` | Modal para editar |
| **Confirmación** | `Dialog` + `DialogActions` | Confirmar eliminación |
| **Notificaciones** | `Snackbar` + `Alert` | Mensajes de éxito/error |
| **Loading** | `CircularProgress` | Spinner de carga |

---

## 📐 DIMENSIONES Y ESPACIADO

```
Header Height: 64px
Card Padding: 16px
Card Margin Bottom: 16px
Input Height: 40px - 56px (with label)
Button Height: 36px - 40px
Max Container Width: 1200px (lg breakpoint)
Border Radius: 4px (small) / 8px (medium)
Icon Size: 24px
Avatar Size: 40px
```

---

## ✨ ANIMACIONES Y TRANSICIONES

| Elemento | Efecto | Duración |
|----------|--------|----------|
| **Button Hover** | Scale + Color change | 200ms |
| **Card Hover** | Elevation increase | 300ms |
| **Snackbar Enter** | Slide up | 300ms |
| **Modal Open** | Fade + Scale | 300ms |
| **Loading Spinner** | Rotate | Continuo |
| **Progress Bar** | Smooth update | 400ms |

---

**Status**: ✅ MOCKUPS VISUALES COMPLETOS | Ready for: Development Kickoff

**Próximos pasos**:
1. ✅ Estructura UX definida
2. ✅ Flujos navegación mapeados
3. ✅ Wireframes visualizados
4. 🔜 Generar especificación de componentes
5. 🔜 Iniciar desarrollo React + Material UI
