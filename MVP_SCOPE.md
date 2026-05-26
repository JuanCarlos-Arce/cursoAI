# MVP - Gestor de Tareas Inteligente con Modelo ICE

## 📋 Visión General

Aplicación web de una sola página (SPA) construida con React que permite crear, gestionar y priorizar tareas utilizando el modelo ICE (Impact, Confidence, Ease). La priorización se calcula automáticamente mediante inteligencia artificial a partir de la descripción de cada tarea.

---

## 🎯 Alcance Funcional

### ✅ Características Incluidas

#### 1. **Gestión Básica de Tareas**
- Crear nuevas tareas con título y descripción
- Listar todas las tareas creadas
- Marcar tareas como completadas/pendientes
- Eliminar tareas
- Vista clara del estado de cada tarea

#### 2. **Cálculo Automático de Puntuación ICE**
- **Impact**: Impacto de la tarea (escala 1-10)
- **Confidence**: Confianza en ejecutarla (escala 1-10)
- **Ease**: Facilidad/Facilidad de implementación (escala 1-10)
- **Puntuación ICE Final**: Promedio ponderado o simple de los tres valores
- Cálculo disparado automáticamente al guardar/actualizar una tarea

#### 3. **Integración con API de IA Gratuita**
- Enviar descripción de la tarea a una API de IA gratuita (ej: Google Gemini Free, OpenAI GPT-3.5 Turbo, Hugging Face)
- Recibir análisis de la tarea y extracción automática de valores ICE
- Procesamiento en cliente (sin backend)
- Manejo de errores y fallback a valores por defecto

#### 4. **Ordenamiento y Visualización**
- Ordenar tareas por puntuación ICE (descendente por defecto)
- Mostrar valores ICE para cada tarea
- Indicador visual de prioridad (colores o badges)
- Vista general del progreso (tareas completadas vs pendientes)

#### 5. **Interfaz de Usuario Simple**
- Diseño limpio y responsivo
- Formulario intuitivo para crear tareas
- Tarjetas o listado de tareas con información clara
- Botones para acciones rápidas (completar, eliminar, editar)
- Indicadores visuales de estado y prioridad

---

## ❌ Características NO Incluidas

| Característica | Razón |
|---|---|
| **Backend** | Aplicación totalmente en cliente con React |
| **Autenticación** | Única sesión/usuario por navegador |
| **Persistencia Real** | Se utilizará localStorage (datos se pierden al limpiar caché) |
| **Base de Datos** | Todos los datos en memoria del navegador |
| **Paginación** | Tareas visibles en una sola vista/scroll |
| **Multiusuario** | Aplicación personal, un usuario por instancia |
| **Tags/Categorías** | No hay clasificación de tareas |
| **Subtareas** | Tareas simples sin jerarquía |
| **Comentarios** | Sin anotaciones adicionales |
| **Historial/Auditoría** | Sin registro de cambios |
| **Notificaciones** | Sin recordatorios programados |
| **Sincronización Cloud** | Sin sincronización entre dispositivos |

---

## 🏗️ Arquitectura Técnica

### Stack Tecnológico
- **Framework**: React 18+
- **Gestión de Estado**: useState/useReducer o Context API
- **Estilos**: CSS Modules, Tailwind CSS o styled-components
- **API de IA**: Google Gemini API (free), OpenAI (free trial) o Hugging Face Inference
- **Almacenamiento Local**: localStorage del navegador
- **HTTP Client**: fetch API o axios

### Flujo de Datos
```
Usuario crea tarea 
    ↓
React captura descripción + título
    ↓
Envía descripción a API de IA
    ↓
API retorna valores ICE (Impact, Confidence, Ease)
    ↓
React almacena tarea en estado + localStorage
    ↓
Recalcula ordenamiento por puntuación ICE
    ↓
Renderiza lista de tareas ordenadas
```

---

## 📱 Funcionalidades por Pantalla

### Pantalla Principal
- **Header**: Título "Gestor de Tareas ICE" + logo/icono
- **Formulario de Creación**: 
  - Input para título de tarea
  - Textarea para descripción
  - Botón "Crear Tarea" (dispara análisis de IA)
  - Indicador de carga mientras se procesa
- **Estadísticas Rápidas**:
  - Total de tareas
  - Tareas completadas
  - Porcentaje de progreso
- **Lista de Tareas**:
  - Tarjeta por tarea con:
    - Título (clickeable para expandir)
    - Descripción truncada
    - Valores ICE individuales (I, C, E)
    - Puntuación ICE Final
    - Indicador de prioridad (Alto/Medio/Bajo)
    - Checkbox para marcar como completada
    - Botón eliminar
    - Botón editar (regenera ICE)

---

## 🔄 Casos de Uso Principales

### UC1: Crear Nueva Tarea
1. Usuario ingresa título y descripción
2. Hace clic en "Crear Tarea"
3. Aplicación envía descripción a API de IA
4. API retorna valores ICE
5. Tarea se añade a la lista ordenada por ICE
6. Se muestra mensaje de éxito

### UC2: Completar Tarea
1. Usuario hace clic en checkbox de tarea
2. Tarea se marca como completada visualmente
3. Se actualiza el conteo de progreso
4. Tarea permanece visible en la lista

### UC3: Eliminar Tarea
1. Usuario hace clic en botón eliminar
2. Se solicita confirmación (opcional)
3. Tarea se remueve de la lista
4. Se actualiza el contador

### UC4: Editar Tarea y Recalcular ICE
1. Usuario hace clic en botón editar
2. Se abre formulario con datos actuales
3. Modifica descripción
4. Hace clic en guardar
5. Se recalcula ICE con API
6. Tarea se reordena según nueva puntuación

---

## 🤖 Integración con API de IA

### Opción Recomendada: Google Gemini API (Free)
```
Request: 
{
  "contents": [{
    "parts": [{
      "text": "Analiza esta tarea: [DESCRIPCIÓN]. 
               Proporciona valores en JSON: 
               {impact: 1-10, confidence: 1-10, ease: 1-10}"
    }]
  }]
}

Response:
{
  "candidates": [{
    "content": {
      "parts": [{
        "text": "{\"impact\": 8, \"confidence\": 7, \"ease\": 5}"
      }]
    }
  }]
}
```

### Fallback en Caso de Error
- Valores por defecto: Impact=5, Confidence=5, Ease=5
- Mensaje al usuario: "No se pudo calcular ICE automáticamente"
- Opción para ingresar valores manualmente (nice-to-have)

---

## 📊 Modelo de Datos

### Estructura de Tarea
```javascript
{
  id: string,                    // UUID generado
  title: string,                 // Título de la tarea
  description: string,           // Descripción completa
  impact: number,               // 1-10
  confidence: number,           // 1-10
  ease: number,                 // 1-10
  iceScore: number,             // (impact + confidence + ease) / 3
  completed: boolean,           // Estado de completitud
  createdAt: timestamp,         // Fecha de creación
  updatedAt: timestamp          // Última actualización
}
```

---

## 🎨 Indicadores Visuales de Prioridad

| Rango ICE | Prioridad | Color | Símbolo |
|---|---|---|---|
| 8.0 - 10.0 | 🔴 CRÍTICA | Rojo | ⬆️ |
| 6.0 - 7.9 | 🟠 ALTA | Naranja | ↑ |
| 4.0 - 5.9 | 🟡 MEDIA | Amarillo | → |
| 1.0 - 3.9 | 🟢 BAJA | Verde | ↓ |

---

## 🧪 Requisitos No Funcionales

### Usabilidad
- Interfaz intuitiva sin necesidad de tutorial
- Tiempo de carga < 3 segundos
- Respuesta de IA < 5 segundos (con indicador de carga)

### Performance
- Máximo 100 tareas en memoria sin lag significativo
- Re-renders optimizados con React.memo si es necesario

### Compatibilidad
- Navegadores modernos (Chrome, Firefox, Safari, Edge)
- Responsive design para desktop y tablet

### Accesibilidad Básica
- Textos legibles
- Contraste adecuado
- Navegación con teclado (bonus)

---

## 📝 Historias de Usuario (Simplificadas)

### HU-1: Como usuario, quiero crear una tarea rápidamente
```
DADO que estoy en la aplicación
CUANDO ingreso un título y descripción y hago clic en "Crear"
ENTONCES la tarea se agrega a mi lista con valores ICE calculados automáticamente
Y la lista se reordena por prioridad ICE
```

### HU-2: Como usuario, quiero ver mis tareas ordenadas por prioridad
```
DADO que tengo múltiples tareas
CUANDO cargo la página
ENTONCES veo mis tareas ordenadas de mayor a menor puntuación ICE
```

### HU-3: Como usuario, quiero marcar tareas como completadas
```
DADO que tengo una tarea pendiente
CUANDO hago clic en el checkbox
ENTONCES la tarea se marca como completada visualmente
Y se actualiza el progreso general
```

---

## 🚀 Plan de Implementación (Sugerido)

### Fase 1: Estructura Base (1-2 sesiones)
- [ ] Setup proyecto React
- [ ] Componentes básicos (Header, Form, TaskList, TaskCard)
- [ ] Gestión de estado con useState

### Fase 2: Lógica de Tareas (1-2 sesiones)
- [ ] CRUD de tareas en memory
- [ ] localStorage para persistencia básica
- [ ] Ordenamiento por ICE

### Fase 3: Integración de IA (1-2 sesiones)
- [ ] Integración con API de IA
- [ ] Parsing de respuestas
- [ ] Manejo de errores y fallbacks

### Fase 4: UI/UX Pulida (1 sesión)
- [ ] Estilos finales
- [ ] Indicadores visuales
- [ ] Animaciones simples

---

## ✨ Nice-to-Haves (Fuera del MVP)

- [ ] Edición manual de valores ICE
- [ ] Temas claro/oscuro
- [ ] Exportación de tareas a CSV
- [ ] Importación de tareas desde archivo
- [ ] Gráfico de distribución de prioridades
- [ ] Búsqueda/filtrado de tareas
- [ ] Estimación de tiempo por tarea
- [ ] Historial simple de cambios

---

## 📚 Recursos Recomendados

### APIs de IA Gratuitas
- **Google Gemini API**: https://ai.google.dev/ (50 RPM gratis)
- **Hugging Face**: https://huggingface.co/inference-api (free tier)
- **OpenAI**: Free trial con créditos

### Librerías React Útiles
- `uuid`: Generación de IDs únicos
- `date-fns`: Manejo de fechas
- `react-icons`: Iconos simples

---

## 📞 Criterios de Aceptación MVP

✅ El MVP está listo cuando:
1. Usuario puede crear tareas con título y descripción
2. Sistema calcula automáticamente valores ICE mediante IA
3. Tareas se ordenan por puntuación ICE
4. Usuario puede marcar tareas como completadas
5. Usuario puede eliminar tareas
6. Los datos persisten en localStorage durante la sesión
7. La interfaz es clara, responsiva e intuitiva
8. El código es simple y entendible para estudiantes de React

---

**Fecha de Creación**: 25 de mayo de 2026  
**Versión**: 1.0  
**Estado**: Listo para desarrollo
