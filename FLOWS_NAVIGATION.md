# 🔄 FLUJOS DE NAVEGACIÓN Y CREACIÓN DE TAREAS

---

## 📊 DIAGRAMA 1: FLUJO DE CREACIÓN DE TAREA (Task Flow)

```mermaid
flowchart TD
    A["👤 Usuario en Pantalla Principal"] --> B["📝 Ingresa Título en TaskForm"]
    B --> C["✍️ Ingresa Descripción"]
    C --> D{"¿Datos válidos?"}
    D -->|No| E["⚠️ Muestra error:<br/>Campo requerido"]
    E --> C
    D -->|Sí| F["🔒 Botón DISABLED<br/>Spinner inicia"]
    F --> G["📤 Envía a API de IA<br/>POST /analyze"]
    G --> H{"¿API Responde?"}
    H -->|Network Error| I["⚠️ Usa valores DEFAULT<br/>Impact=5, Confidence=5, Ease=5"]
    H -->|Success| J["✅ API retorna ICE scores<br/>Impact, Confidence, Ease"]
    I --> K["🧮 Calcula puntuación final<br/>Score = I×0.4 + C×0.3 + E×0.3"]
    J --> K
    K --> L["💾 Crea objeto Task<br/>con UUID único"]
    L --> M["📍 Añade a Context<br/>(TaskProvider)"]
    M --> N["💿 localStorage sincroniza<br/>automáticamente"]
    N --> O["🎯 TaskList se re-renderiza<br/>Ordena por ICE DESC"]
    O --> P["🧹 TaskForm se limpia<br/>(inputs = '')"]
    P --> Q["✅ Snackbar de éxito<br/>⭐ Tarea: 7.1 (ALTA)"]
    Q --> R["👁️ Usuario ve nueva tarea<br/>en la parte superior"]
    R --> S{"¿Usuario quiere<br/>más acciones?"}
    S -->|Crear otra| B
    S -->|Editar| T["✏️ PANTALLA: Edit Dialog"]
    S -->|Completar| U["☑️ Marca como hecho"]
    S -->|Eliminar| V["🗑️ Pide confirmación"]
    T --> W["🤖 Recalcula ICE con IA"]
    V --> X["❌ Tarea eliminada"]
```

---

## 🗺️ DIAGRAMA 2: FLUJO DE NAVEGACIÓN DEL USUARIO

```mermaid
graph TD
    Start["🚀 USUARIO ACCEDE A LA APP<br/>URL: localhost:3000"]
    
    Start --> Load["⚙️ Cargar App.tsx<br/>└─ React carga todos los hooks<br/>└─ Context API se inicializa<br/>└─ localStorage se restaura"]
    
    Load --> Main["🏠 PANTALLA PRINCIPAL<br/>(MainLayout)"]
    
    Main --> Navbar["📌 NAVBAR/HEADER<br/>├─ Logo 📋<br/>├─ Título<br/>└─ Menu Icon"]
    
    Main --> Scoreboard["📊 SCOREBOARD<br/>├─ Total Tareas: 12<br/>├─ Completadas: 5<br/>├─ Pendientes: 7<br/>└─ Progress Bar: 42%"]
    
    Main --> Form["➕ TASK FORM<br/>├─ Input Título<br/>├─ Input Descripción<br/>└─ Botón CREAR TAREA"]
    
    Main --> List["📋 TASK LIST<br/>├─ TaskItem 1 (Prioridad ALTA)<br/>├─ TaskItem 2 (Prioridad MEDIA)<br/>└─ TaskItem 3 (Prioridad BAJA)"]
    
    Form -->|Click: CREAR TAREA| Loading["⏳ ESTADO: CARGANDO<br/>└─ API IA procesando"]
    
    Loading -->|Success| Success["✅ SNACKBAR<br/>Tarea creada: ⭐ 7.1"]
    Loading -->|Error| ErrorSnack["⚠️ ERROR SNACKBAR<br/>Sin conexión a IA<br/>Valores por defecto"]
    
    Success --> ListUpdate["🔄 TaskList actualiza<br/>└─ Nueva tarea ordenada<br/>└─ Scoreboard +1"]
    ErrorSnack --> ListUpdate
    
    ListUpdate --> Form
    
    List -->|Hover: Mostrar botones| TaskHover["🖱️ TASK ITEM HOVER<br/>├─ Botón ✏️ EDITAR<br/>├─ Botón 🗑️ ELIMINAR<br/>└─ Checkbox ☐ COMPLETAR"]
    
    TaskHover -->|Click: EDITAR| EditDialog["✏️ EDIT DIALOG (Modal)<br/>├─ Título actual<br/>├─ Descripción actual<br/>├─ ⏳ Recalculando ICE...<br/>├─ 🤖 Nuevos valores ICE<br/>└─ Botones: CANCELAR / GUARDAR"]
    
    EditDialog -->|CANCELAR| Main
    EditDialog -->|GUARDAR| UpdateTask["💾 Tarea actualizada<br/>└─ localStorage sync<br/>└─ TaskList re-renderiza"]
    UpdateTask --> Main
    
    TaskHover -->|Click: ELIMINAR| ConfirmDelete["⚠️ CONFIRMACIÓN<br/>¿Eliminar tarea?<br/>├─ Botón CANCELAR<br/>└─ Botón ELIMINAR"]
    
    ConfirmDelete -->|CANCELAR| Main
    ConfirmDelete -->|ELIMINAR| DeletedTask["🗑️ Tarea eliminada<br/>└─ localStorage update<br/>└─ Scoreboard -1"]
    DeletedTask --> Main
    
    TaskHover -->|Click: CHECKBOX| CompleteTask["☑️ Tarea completada<br/>├─ Visual: tachada<br/>├─ localStorage update<br/>└─ Scoreboard refresh"]
    CompleteTask --> Main
    
    Main -->|Cerrar/Refresh| Persist["💾 PERSISTENCIA<br/>├─ Datos en localStorage<br/>├─ Próximo acceso: restaura<br/>└─ Historial se mantiene"]
```

---

## 🎯 DIAGRAMA 3: FLUJO DE COMPONENTES (Component Hierarchy)

```mermaid
graph TD
    App["🔴 App.tsx<br/>(Raíz)"]
    
    App --> Provider["🟠 TaskProvider<br/>(Context: tasks, addTask, etc.)"]
    App --> ThemeProvider["🟠 ThemeProvider<br/>(Material UI theme)"]
    
    Provider --> MainLayout["🟡 MainLayout.tsx<br/>(Grid layout)"]
    ThemeProvider --> MainLayout
    
    MainLayout --> Header["🟢 Header.tsx<br/>├─ AppBar MUI<br/>└─ Toolbar"]
    
    MainLayout --> Scoreboard["🟢 ScoreBoard.tsx<br/>├─ MetricCard (Total)<br/>├─ MetricCard (Completadas)<br/>└─ MetricCard (% Progress)"]
    
    MainLayout --> Form["🟢 TaskForm.tsx<br/>├─ TextField (Título)<br/>├─ TextField (Descripción)<br/>├─ Button (Crear)<br/>├─ LoadingSpinner<br/>└─ Alert (Errores)"]
    
    MainLayout --> List["🟢 TaskList.tsx<br/>└─ TaskItem[] (map)"]
    
    List --> TaskItem["🔵 TaskItem.tsx<br/>├─ Checkbox<br/>├─ Card Content<br/>├─ ICE Badges (Chips)<br/>├─ FinalScore (Chip)<br/>├─ Edit Button<br/>└─ Delete Button"]
    
    TaskItem --> EditDialog["🔵 EditTaskDialog.tsx<br/>├─ Dialog Modal<br/>├─ TextField inputs<br/>├─ LoadingSpinner<br/>└─ DialogActions"]
    
    Form -->|trigger| EditDialog
    TaskItem -->|trigger| EditDialog
    
    Form --> Alert["🔵 SuccessSnackbar.tsx<br/>├─ Snackbar MUI<br/>├─ Alert content<br/>└─ Close button"]
    
    EditDialog --> Alert
    
    Form --> useHook1["🟣 useTasks() Hook<br/>└─ Context access"]
    Form --> useHook2["🟣 useAIAnalysis() Hook<br/>└─ API calls"]
    
    List --> useHook1
    EditDialog --> useHook1
    EditDialog --> useHook2
    
    useHook2 --> Service1["🔷 AIService.ts<br/>├─ analyzeTask()<br/>└─ Error handling"]
    useHook1 --> Service2["🔷 TaskService.ts<br/>├─ calculateICEFinal()<br/>├─ sortTasksByPriority()<br/>└─ calculateProgress()"]
    
    Service1 --> API["🔶 Google Gemini API<br/>(External)"]
    Service2 --> Storage["🔶 localStorage<br/>(Browser API)"]
    Service1 --> Storage
```

---

## 🔄 DIAGRAMA 4: ESTADO DEL SISTEMA (State Flow)

```mermaid
stateDiagram-v2
    [*] --> Initial: App carga
    
    Initial --> MainScreen: Datos en localStorage
    Initial --> Empty: Primera visita
    
    Empty --> MainScreen: Usuario listo
    
    MainScreen --> WritingForm: Usuario escribe en form
    WritingForm --> MainScreen: Usuario limpia form
    
    WritingForm --> ValidatingForm: Usuario click CREAR
    ValidatingForm --> FormError: Validación falla
    FormError --> WritingForm
    
    ValidatingForm --> LoadingAI: Datos válidos
    LoadingAI --> AISuccess: API responde ✓
    LoadingAI --> AIError: API falla ✗
    
    AISuccess --> CreatingTask: Parse respuesta
    AIError --> CreatingTask: Usa defaults
    
    CreatingTask --> TaskCreated: Task en Context
    TaskCreated --> UpdatedStorage: localStorage sync
    UpdatedStorage --> MainScreen: TaskList actualiza
    MainScreen --> ShowSnackbar: Mostrar éxito
    ShowSnackbar --> MainScreen: Auto-cierra
    
    MainScreen --> SelectingTask: Usuario hover
    SelectingTask --> EditingTask: Click EDITAR
    EditingTask --> UpdatedTask: Guardar cambios
    UpdatedTask --> MainScreen
    
    SelectingTask --> ConfirmingDelete: Click ELIMINAR
    ConfirmingDelete --> TaskDeleted: Click CONFIRMAR
    TaskDeleted --> MainScreen
    
    SelectingTask --> CheckingTask: Click CHECKBOX
    CheckingTask --> TaskCompleted: Marca como hecho
    TaskCompleted --> MainScreen
```

---

## 📱 DIAGRAMA 5: FLUJO DE PANTALLA MÓVIL (Mobile)

```mermaid
graph LR
    Mobile1["📱 VISTA MÓVIL 1<br/>HOME<br/>────────────<br/>☰ Header<br/><br/>📊 Stats<br/>I:12 C:5<br/>Progress 42%<br/><br/>➕ Form<br/>Title: [___]<br/>Desc: [___]<br/>[CREAR]<br/><br/>📋 Tasks<br/>Task 1<br/>Task 2"]
    
    Mobile1 -->|Scroll down| Mobile2["📱 VISTA MÓVIL 2<br/>MÁS TAREAS<br/>────────────<br/>Task 3<br/>Task 4<br/>Task 5<br/><br/>..."]
    
    Mobile1 -->|Touch: CREAR| Mobile3["📱 VISTA MÓVIL 3<br/>LOADING<br/>────────────<br/>⏳ Analizando<br/><br/>[████░░░░]<br/><br/>40%"]
    
    Mobile3 -->|2-5 seg| Mobile1
    
    Mobile1 -->|Swipe: Task| Mobile4["📱 VISTA MÓVIL 4<br/>OPCIONES TASK<br/>────────────<br/>Task 1<br/>[✏️] [🗑️]<br/>Editada: 2h<br/><br/>ICE: 7.0<br/>[✏️] [🗑️]"]
    
    Mobile4 -->|Tap: ✏️| Mobile5["📱 VISTA MÓVIL 5<br/>EDIT DIALOG<br/>────────────<br/>✏️ EDITAR<br/><br/>Title: [____]<br/>Desc: [____]<br/><br/>⏳ Analizando<br/><br/>I:7 C:8 E:6<br/>⭐ 7.1<br/><br/>[CANCELAR]<br/>[GUARDAR]"]
    
    Mobile5 -->|GUARDAR| Mobile1
    Mobile5 -->|CANCELAR| Mobile4
    
    Mobile4 -->|Tap: 🗑️| Mobile6["📱 VISTA MÓVIL 6<br/>CONFIRMAR<br/>────────────<br/>⚠️ ¿Eliminar?<br/><br/>Task 1<br/><br/>[CANCELAR]<br/>[ELIMINAR]"]
    
    Mobile6 -->|ELIMINAR| Mobile1
    Mobile6 -->|CANCELAR| Mobile4
```

---

## 🎬 DIAGRAMA 6: SECUENCIA DE EVENTOS (Sequence)

```mermaid
sequenceDiagram
    actor User as 👤 Usuario
    participant App as 🔴 React App
    participant Form as 📝 TaskForm
    participant Provider as 🟠 TaskProvider
    participant API as 🤖 IA API
    participant Storage as 💾 localStorage
    participant List as 📋 TaskList
    
    User->>App: Accede a la app
    App->>Storage: Carga datos
    Storage-->>App: Tareas previas
    App->>List: Renderiza lista
    
    User->>Form: Ingresa título + desc
    User->>Form: Click "CREAR TAREA"
    
    Form->>Form: Validar datos
    Form->>Provider: Llamar addTask()
    Provider->>API: POST análisis
    
    Note over API: Procesando descrip...
    API-->>Provider: { impact: 8, ... }
    
    Provider->>Provider: Calcular final score
    Provider->>Storage: Guardar tarea
    Storage-->>Provider: ✓ Guardado
    
    Provider->>List: notifyDataChange()
    List->>List: Recalcular orden ICE
    List->>App: Renderizar
    App-->>User: ✅ Tarea visible
    
    User->>List: Hover en TaskItem
    List->>List: Mostrar botones
    
    User->>List: Click EDITAR
    List->>Form: Abrir Edit Dialog
    Form->>API: Recalcular ICE
    API-->>Form: Nuevos valores
    
    User->>Form: Click GUARDAR
    Form->>Provider: updateTask()
    Provider->>Storage: Actualizar
    Storage-->>Provider: ✓ Actualizado
    Provider->>List: Re-render
    App-->>User: ✅ Tarea actualizada
```

---

## 🎯 SUMMARY: NAVEGACIÓN RÁPIDA

| Pantalla | Entrada | Salida | Componente |
|----------|---------|--------|-----------|
| **HOME** | App init | MainLayout | MainLayout.tsx |
| **FORM** | Visible siempre | Task creada | TaskForm.tsx |
| **LIST** | HOME | Task editada/eliminada | TaskList.tsx |
| **EDIT DIALOG** | Click edit | Task guardada | EditTaskDialog.tsx |
| **CONFIRM DELETE** | Click delete | Task eliminada | ConfirmDialog.tsx |
| **SUCCESS ALERT** | Task creada | Auto-cierra | SuccessSnackbar.tsx |
| **ERROR ALERT** | API falla | Manual close | ErrorSnackbar.tsx |

---

**Status**: ✅ Flujos de navegación definidos | Ready for next: Wireframes
