## 1. Descripción general

**TLC Image Lab** es una aplicación web de procesamiento de imágenes BMP en paralelo usando OpenMP. La aplicación permite:

- Cargar hasta **10 imágenes BMP** por corrida.
- Seleccionar una o más **transformaciones de imagen** (escala de grises, color, desenfoque).
- Configurar el número de **hilos OpenMP** (6, 12 o 18).
- Ejecutar en modo **simple** (un valor de hilos) o **comparación** (los 3 valores simultáneamente).
- Visualizar **métricas de rendimiento** y una **gráfica histórica** de tiempos.
- Descargar los resultados procesados como un archivo **ZIP**.

**Stack tecnológico:**

| Capa | Tecnología |
|---|---|
| Frontend | React 18 + Vite |
| Estilos | CSS custom (variables CSS) |
| Íconos | Lucide React |
| Backend | FastAPI (Python) |
| Procesamiento | C con OpenMP (`gcc -fopenmp`) |
| Comunicación | REST API / FormData / JSON |

---

## 2. Arquitectura del sistema

<img width="443" height="950" alt="estructura" src="https://github.com/user-attachments/assets/4d77e8cb-ec30-4761-8435-1b8c3aa5d642" />

---

## 3. Frontend — Componentes y elementos gráficos

### 3.1 Header / Topbar
<img width="1482" height="91" alt="image" src="https://github.com/user-attachments/assets/ff086760-9186-49f4-8be7-26ccf93cf9b5" />

| Sub-elemento | Clase CSS | Acción / Propósito |
|---|---|---|
| Logo `<img>` | `.tec-logo` | Imagen estática, sin interacción |
| Título `<h1>` | — | Título de la aplicación, solo visual |
| Subtítulo `<p>` | — | Descripción, solo visual |
| Tarjetas de equipo | `.team-member` | Muestra nombre e ID de cada integrante. Solo visual |

**Estado afectado:** Ninguno. Es puramente presentacional.
---
### 3.2 Imágenes BMP (Dropzone)

<img width="875" height="713" alt="image" src="https://github.com/user-attachments/assets/5e7b5640-f941-4624-963d-db766075cc83" />

#### Dropzone (botón de carga)

| Evento | Handler | Proceso desencadenado |
|---|---|---|
| `onClick` | `() => fileInputRef.current?.click()` | Abre el selector de archivos nativo del sistema operativo |
| `onDragOver` | `event.preventDefault()` | Permite que el área acepte archivos arrastrados (evita el comportamiento por defecto del navegador) |
| `onDrop` | `addFiles(event.dataTransfer.files)` | Recibe los archivos arrastrados y los pasa a la función `addFiles()` |

#### `<input type="file">` (oculto)

| Evento | Handler | Proceso desencadenado |
|---|---|---|
| `onChange` | `addFiles(event.target.files)` | Recibe los archivos del selector nativo y los procesa con `addFiles()` |

#### Función `addFiles(fileList)`

```
fileList
   │
   ├─ Filtra solo archivos .bmp
   │    └─ Si hay no-BMP → setError("Solo se aceptan archivos .bmp")
   │
   ├─ Deduplica por nombre+tamaño+fecha
   │
   ├─ Limita a MAX_FILES (10)
   │    └─ Si excede → setError("Máximo 10 imágenes BMP por corrida")
   │
   └─ setFiles([...existentes, ...nuevosÚnicos].slice(0,10))
```

**Estado afectado:** `files`, `error`

#### Tarjetas de archivo (`.file-card`)

Aparecen dinámicamente cuando `files.length > 0`. Cada tarjeta muestra:
- Ícono de imagen
- Nombre del archivo (truncado con ellipsis si es largo)
- Tamaño formateado (función `formatBytes()`)
- Botón `✕` (`.icon-button`) → `onClick`: llama `removeFile(index)` → elimina el archivo en esa posición del array `files`

**Contador** (`.counter`): Muestra `{files.length}/{MAX_FILES}` en tiempo real.
**Tamaño total** (`.dropzone small`): Calculado con `useMemo` sobre `files`.

---
### 3.3 Hilos (Thread Control)

<img width="875" height="234" alt="image" src="https://github.com/user-attachments/assets/6c07c40b-5848-4e7c-b48a-e1693b79f8af" />

#### Control de modo (`.mode-control`)

| Botón | Clase activa | `onClick` | Estado afectado |
|---|---|---|---|
| **Un valor** | `.active` si `threadMode === "single"` | `setThreadMode("single")` | `threadMode` |
| **Comparar 6/12/18** | `.active` si `threadMode === "compare"` | `setThreadMode("compare")` | `threadMode` |

Cuando se activa **Comparar**, el control segmentado inferior se deshabilita visualmente (clase `.disabled`) y todos sus botones se marcan como `active` simultáneamente para indicar que se usarán todos.

#### Control segmentado de hilos (`.segmented-control`)

| Botón | Habilitado | `onClick` | Estado afectado |
|---|---|---|---|
| **6** | Solo en modo `single` | `setThreads(6)` | `threads` |
| **12** | Solo en modo `single` | `setThreads(12)` | `threads` |
| **18** | Solo en modo `single` | `setThreads(18)` | `threads` |

En modo `compare`, los tres botones están `disabled` y todos muestran `.active`.

---
### 3.4 Transformaciones

<img width="874" height="315" alt="image" src="https://github.com/user-attachments/assets/0fbf7872-a284-448a-8741-8faaefda8f72" />

#### Botón "Todas / Quitar todas" (`.mini-button`)

| Condición | Texto | `onClick` | Acción |
|---|---|---|---|
| No todas seleccionadas | **Todas** | `toggleAllTransforms()` | Marca todas las transformaciones como `true` |
| Todas seleccionadas | **Quitar todas** | `toggleAllTransforms()` | Desmarca todas (`false`) |

#### Tiles de transformación (`.transform-tile`)

Cada tile es un botón con `aria-pressed` para accesibilidad.

| Transformación | Key | Acento visual | `onClick` |
|---|---|---|---|
| Gris vertical | `grey_v` | `.teal` | `toggleTransform("grey_v")` |
| Gris horizontal | `grey_h` | `.teal` | `toggleTransform("grey_h")` |
| Color vertical | `color_v` | `.coral` | `toggleTransform("color_v")` |
| Color horizontal | `color_h` | `.coral` | `toggleTransform("color_h")` |
| Desenfoque gris | `blur_grey` | `.amber` | `toggleTransform("blur_grey")` |
| Desenfoque color | `blur_color` | `.amber` | `toggleTransform("blur_color")` |

**Proceso desencadenado por `toggleTransform(key)`:**
```js
setTransforms(current => ({ ...current, [key]: !current[key] }))
```
Invierte el valor booleano de la transformación seleccionada en el objeto `transforms`.

Cuando un tile tiene `.selected`, muestra un ícono `<Check>` visible y cambia su color de fondo al acento correspondiente (teal / coral / amber).

**Efecto secundario:** Los tiles `blur_grey` y `blur_color` controlan la habilitación de los inputs de kernel en la siguiente sección.

---
## 4. Estado global de la aplicación

Todo el estado vive en el componente `App()` mediante hooks de React:

| Variable | Tipo | Valor inicial | Descripción |
|---|---|---|---|
| `files` | `File[]` | `[]` | Archivos BMP cargados por el usuario |
| `threads` | `number` | `6` | Número de hilos seleccionado en modo simple |
| `threadMode` | `string` | `"single"` | Modo de ejecución: `"single"` o `"compare"` |
| `transforms` | `object` | todos `false` | Estado booleano de cada transformación |
| `kernelGrey` | `number` | `3` | Tamaño del kernel para desenfoque en gris |
| `kernelColor` | `number` | `5` | Tamaño del kernel para desenfoque en color |
| `status` | `string` | `"idle"` | Estado del procesamiento: `"idle"`, `"running"`, `"done"` |
| `activeThread` | `number\|null` | `null` | Hilo actualmente en ejecución (en modo compare) |
| `downloadStatus` | `string` | `"idle"` | Estado de la descarga ZIP: `"idle"`, `"running"`, `"done"` |
| `error` | `string` | `""` | Mensaje de error activo (vacío = sin error) |
| `lastRun` | `object\|null` | `null` | Resultado de la última corrida |
| `history` | `object[]` | `[]` | Historial de corridas (máx. 12) |

**Valores derivados (`useMemo`):**

| Variable | Derivada de | Descripción |
|---|---|---|
| `selectedTransforms` | `transforms` | Array de transformaciones con `value === true` |
| `allTransformsSelected` | `selectedTransforms` | `true` si las 6 transformaciones están activas |
| `totalSize` | `files` | Suma de bytes de todos los archivos cargados |

---
## 5. Flujos de proceso principales

### 5.1 Flujo de carga de imágenes

<img width="678" height="456" alt="Carga de imagenes" src="https://github.com/user-attachments/assets/94dcf301-f08f-4ae6-9a47-c0d6da3936a2" />

---

### 5.2 Flujo de procesamiento (modo simple)

<img width="558" height="263" alt="procesamiento modo simple" src="https://github.com/user-attachments/assets/580ead06-9e14-41c0-8977-eebcb78fae71" />

---

### 5.3 Flujo de procesamiento (modo comparación)

<img width="413" height="409" alt="procesamiento comparacion" src="https://github.com/user-attachments/assets/d5c57b7a-8acc-4f71-9eed-c11e81a9ffa2" />

---

### 5.4 Flujo de descarga de resultados

<img width="363" height="589" alt="descarga de resultados" src="https://github.com/user-attachments/assets/95635af7-17ed-433f-9a1c-7f0a20d04e8d" />

---

### 5.5 Flujo de limpieza (Reset)

<img width="423" height="612" alt="limpieza" src="https://github.com/user-attachments/assets/0867b8b1-f979-47bf-b736-0dc266bf62b2" />

---

## 6. Backend