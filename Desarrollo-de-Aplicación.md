## Video demostración
El siguiente video es una demostración funcional del programa desarrollado, mostrando todas sus características:

[Video Demo - Transformación de imágenes](https://youtu.be/4E_8bAnhY8A) 

A continuación, se encuentra la instalación y su documentación de todas las partes del codigo junto a su flujo dentro del programa.

## Ejecución del proyecto

Sigue estos pasos para correr el proyecto de manera local:

### Frontend

1. Abre una terminal.
2. Navega al directorio `frontend`.
```bash
cd frontend
```
3. Ejecuta el siguiente comando:

```bash
npm run dev
```

### Backend

1. Abre otra terminal.
2. Navega al directorio `backend`:

```bash
cd backend
```
3. Ejecuta el servidor con:

```bash
./venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

## Instalación de dependencias

En caso de no tener las dependencias instaladas, ejecuta lo siguiente dentro del directorio `backend`:

```bash
pip install -r requirements.txt
```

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
### 3.5 Kernels de desenfoque

<img width="888" height="141" alt="image" src="https://github.com/user-attachments/assets/5c2bd186-46cc-4776-bc2d-8fd19c868960" />

| Input | Habilitado cuando | Estado vinculado | Eventos |
|---|---|---|---|
| **Kernel gris** | `transforms.blur_grey === true` | `kernelGrey` | `onChange`: actualiza `kernelGrey`; `onBlur`: normaliza el valor |
| **Kernel color** | `transforms.blur_color === true` | `kernelColor` | `onChange`: actualiza `kernelColor`; `onBlur`: normaliza el valor |

**Función `normalizeKernel(value, fallback)`:**
- Si el valor no es un número finito o es menor que 1 → devuelve el `fallback` (3 para gris, 5 para color).
- Si el valor es par → lo incrementa en 1 (los kernels de convolución deben ser impares).
- Si es impar y válido → lo devuelve tal cual.

Cuando las transformaciones de desenfoque están deshabilitadas, los inputs muestran la clase `.disabled` y no pueden ser editados.

---
## 3.6 Botones de Acción

<img width="358" height="80" alt="image" src="https://github.com/user-attachments/assets/dfda3269-a6ce-4556-956a-1a22198f60a6" />

#### Botón "Limpiar" (`.secondary-button`)

| Evento | Handler | Estado afectado |
|---|---|---|
| `onClick` | `resetRun()` | Reinicia **todo** el estado de la aplicación a valores iniciales |

**`resetRun()` restablece:**

```
files          → []
transforms     → { grey_v: false, grey_h: false, ... }
threads        → 6
threadMode     → "single"
kernelGrey     → 3
kernelColor    → 5
error          → ""
activeThread   → null
downloadStatus → "idle"
lastRun        → null
status         → "idle"
```

#### Botón "Procesar" / "Comparar" (`.primary-button`)

| Estado | Texto | Ícono | `disabled` |
|---|---|---|---|
| `status === "idle"` o `"done"` | **Procesar** (o **Comparar** en modo compare) | `<Play>` | `false` |
| `status === "running"` | **Procesando** | `<Loader2 spin>` | `true` |

**Evento:** `onSubmit` del `<form>` → llama `processImages(event)`.
---
## 3.7 Panel de Métricas

<img width="584" height="428" alt="image" src="https://github.com/user-attachments/assets/35efb194-2ec2-4af2-a59e-27a4e2f8d044" />

**Comportamiento según modo:**

| Condición | Métricas mostradas |
|---|---|
| `lastRun === null` | Estado vacío con ícono `<Clock3>` y texto "Sin corridas" |
| Modo `single` | Tiempo C, Total request, Imágenes, Hilos |
| Modo `compare` | Mejor C (tiempo mínimo), Total C (suma), Imágenes, Mejor hilos |

Todos los tiempos se muestran con `toFixed(6)` segundos (precisión de microsegundo).

---
### 3.8 Gráfica de tiempo por corrida

<img width="580" height="256" alt="image" src="https://github.com/user-attachments/assets/7677bda4-b213-495f-b63d-3527ee55ccdb" />

**Comportamiento:**

| Condición | Vista |
|---|---|
| `history.length === 0` | Estado vacío con ícono `<BarChart3>` y texto "Sin datos" |
| Con datos | Barras proporcionales al tiempo máximo del historial |

**Lógica de las barras:**
- El ancho de cada barra = `(run.executionTime / max) * 100` (porcentaje).
- Mínimo del 4% para que siempre sea visible.
- El historial acumula hasta las últimas **12 corridas** (`.slice(-12)`).
- En modo `compare`, las 3 corridas (6, 12 y 18 hilos) se agregan al historial individualmente.

---
### 3.9 Ruta de Salida

<img width="576" height="171" alt="image" src="https://github.com/user-attachments/assets/eea8c27a-9c0c-4136-bf28-0de3fc3f92a5" />

Se muestra cuando `lastRun?.outputPath` existe. Muestra la ruta absoluta del directorio `/img/` en el servidor donde fueron escritos los archivos procesados.

---
### 3.10 Galería de imágenes producidas

<img width="577" height="871" alt="image" src="https://github.com/user-attachments/assets/8ea8018d-7771-4721-80d7-248a9df57435" />

Se muestra cuando `lastRun?.outputImages?.length > 0`.

#### Botón de descarga ZIP (`.mini-button.download-action`)

| Estado | Ícono | `disabled` | `onClick` |
|---|---|---|---|
| `downloadStatus === "idle"` o `"done"` | `<Download>` | `false` | `downloadResults()` |
| `downloadStatus === "running"` | `<Loader2 spin>` | `true` | — |

**Proceso `downloadResults()`:**
```
1. Verifica que lastRun.outputImages exista
2. setDownloadStatus("running")
3. POST /img/download-results con array de filenames
4. Recibe Blob ZIP
5. Crea URL temporal con URL.createObjectURL()
6. Crea <a> invisible, setea .download y hace .click()
7. Revoca la URL temporal
8. setDownloadStatus("done")
```

**Imágenes individuales (`.output-image-card`):**
- Cada imagen se muestra en una tarjeta `<figure>`.
- La URL incluye un parámetro `?v={cacheKey}` para forzar recarga y evitar caché del navegador.
- El `alt` es descriptivo: `"{label} imagen {image_index}"`.
- El fondo a cuadros (checkerboard) indica transparencia (compatible con BMP sin canal alfa).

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

## 6. Requisitos para el Backend

Antes de ejecutar el backend, es necesario contar con las siguientes dependencias de Python. Estas librerías permiten el funcionamiento del servidor con FastAPI, manejo de peticiones HTTP, validación de datos y ejecución del entorno.

### Tabla de dependencias


| Librería                | Versión     |
|------------------------|------------|
| annotated-doc          | 0.0.4      |
| annotated-types        | 0.7.0      |
| anyio                  | 4.13.0     |
| certifi                | 2026.4.22  |
| click                  | 8.3.3      |
| colorama               | 0.4.6      |
| dnspython              | 2.8.0      |
| email-validator        | 2.3.0      |
| fastapi                | 0.136.1    |
| fastapi-cli            | 0.0.24     |
| fastapi-cloud-cli      | 0.17.0     |
| fastar                 | 0.11.0     |
| h11                    | 0.16.0     |
| httpcore               | 1.0.9      |
| httptools              | 0.7.1      |
| httpx                  | 0.28.1     |
| idna                   | 3.13       |
| Jinja2                 | 3.1.6      |
| MarkupSafe             | 3.0.3      |
| markdown-it-py         | 4.0.0      |
| mdurl                  | 0.1.2      |
| pydantic               | 2.13.3     |
| pydantic-extra-types   | 2.11.1     |
| pydantic-settings      | 2.14.0     |
| pydantic_core          | 2.46.3     |
| Pygments               | 2.20.0     |
| python-dotenv          | 1.2.2      |
| python-multipart       | 0.0.26     |
| PyYAML                 | 6.0.3      |
| rich                   | 15.0.0     |
| rich-toolkit           | 0.19.7     |
| rignore                | 0.7.6      |
| sentry-sdk             | 2.58.0     |
| shellingham            | 1.5.4      |
| starlette              | 1.0.0      |
| typer                  | 0.24.2     |
| typing-inspection      | 0.4.2      |
| typing_extensions      | 4.15.0     |
| urllib3                | 2.6.3      |
| uvicorn                | 0.46.0     |
| watchfiles             | 1.1.1      |
| websockets             | 16.0       |


## 7. Instalación de dependencias

1. Crear un entorno virtual:

```bash
python -m venv venv
```

2. Activar el entorno virtual:

* En Windows:

```bash
venv\Scripts\activate
```

* En Linux / macOS:

```bash
source venv/bin/activate
```

3. Instalar dependencias:

```bash
pip install -r requirements.txt
```

## 8. Backend wiki

## Descripción general

Este backend está desarrollado con FastAPI y su función principal es recibir imágenes en formato BMP, procesarlas mediante un motor en C con OpenMP y devolver los resultados generados junto con métricas de ejecución. La aplicación define configuración de CORS para desarrollo local, monta una carpeta de imágenes procesadas como contenido estático e incluye las rutas del módulo API bajo el prefijo `/img`.

## Estructura general del proyecto

La parte de backend se organiza en tres capas principales:

* `main.py`: punto de entrada de la aplicación FastAPI.
* `app/api/`: contiene el enrutamiento y la lógica HTTP.
* `c_compiler/`: contiene el programa en C que realiza el procesamiento real de las imágenes.

Esta separación permite que FastAPI actúe como intermediario entre el frontend y el procesamiento de bajo nivel en C.

## Archivo `main.py`

`main.py` crea la instancia principal de FastAPI, configura CORS para aceptar peticiones desde `http://localhost:5173` y `http://127.0.0.1:5173`, registra los routers de la API y expone la carpeta `img` como archivos estáticos en la ruta `/processed`. Además, el endpoint raíz `/` responde con un mensaje simple de prueba. El título actual de la aplicación es `"Sentiment Analysis API"`, aunque el proyecto realmente está orientado al procesamiento de imágenes. 

### Responsabilidades de `main.py`

* Inicializar la aplicación.
* Habilitar comunicación con el frontend durante desarrollo.
* Servir los resultados procesados como archivos accesibles por URL.
* Conectar la lógica de rutas con el núcleo del backend. 

## Archivo `app/api/router.py`

Este archivo funciona como punto central de registro de rutas. Su tarea es importar el router del módulo `compiler` e incluirlo dentro del router principal de la API. En la práctica, esto permite que todas las rutas definidas en `compiler.py` queden disponibles dentro de la aplicación. 

## Archivo `app/api/compiler.py`

Este módulo concentra la lógica principal del backend. Aquí se encuentran dos endpoints:

* `POST /img/compiler`
* `POST /img/download-results`

También se definen las rutas de salida, los nombres esperados para los archivos generados y las transformaciones soportadas. El backend valida las entradas, guarda temporalmente las imágenes, compila el programa en C, ejecuta el binario y devuelve la información de salida. 

### Configuración interna

El módulo define:

* `C_COMPILER_DIR`: carpeta donde está el código en C.
* `IMG_DIR`: carpeta donde se guardan los resultados.
* `BINARY_NAME`: nombre del binario compilado.
* `ALLOWED_THREADS`: hilos permitidos por el backend.
* `TRANSFORMATION_LABELS`: nombres legibles de cada transformación.
* `OUTPUT_PATTERNS`: patrón de nombres para los archivos generados. 

### Hilos permitidos

En el código actual, el backend acepta únicamente `6`, `12` y `18` hilos. Si el objetivo del documento menciona otro conjunto, conviene dejarlo alineado con esta validación para evitar inconsistencias entre la documentación y la implementación real. 

## Endpoint `POST /img/compiler`

Este endpoint recibe:

* una lista de imágenes BMP,
* y una cadena `options` con los parámetros de procesamiento en formato JSON.

### Validaciones

Antes de procesar, el backend verifica:

* que no se superen 10 imágenes,
* que todos los archivos terminen en `.bmp`,
* que la cantidad de hilos esté dentro de los valores permitidos. 

### Flujo de ejecución

1. Las imágenes se guardan temporalmente en la carpeta `input`.
2. Se compila el programa en C ubicado en `c_compiler/main_threads.c`.
3. Se construyen los argumentos que el binario recibirá.
4. Se ejecuta el binario con `subprocess`.
5. Se leen las imágenes generadas en `img`.
6. Se elimina la carpeta temporal `input`.
7. Se devuelve un objeto JSON con resultados y métricas. 

### Respuesta del endpoint

La respuesta incluye:

* mensaje general,
* tiempo de ejecución,
* ruta donde se guardaron los resultados,
* lista de imágenes generadas,
* métricas como número de imágenes, hilos usados, transformaciones activas y kernels utilizados. 

## Endpoint `POST /img/download-results`

Este endpoint permite descargar en un archivo ZIP los resultados previamente generados. Recibe una lista de nombres de archivo, valida que:

* no esté vacía,
* los nombres sean seguros,
* los archivos existan,
* y que terminen en `.bmp`.

Después construye un ZIP en memoria y lo devuelve como descarga con el nombre `resultados_tlc.zip`. 

## Capa de procesamiento en `c_compiler`

La lógica pesada del proyecto se resuelve en C usando OpenMP. El archivo `main_threads.c` actúa como coordinador del procesamiento paralelo. Recibe por argumentos la cantidad de imágenes, las transformaciones activas, los kernels, el número de hilos y la ruta de entrada. Luego crea la carpeta de salida, mide el tiempo total de ejecución, configura OpenMP y lanza tareas para procesar cada imagen. El tiempo total se imprime al final por salida estándar.

### Qué hace `main_threads.c`

* Lee parámetros desde la línea de comandos.
* Crea el directorio de salida `../img`.
* Activa el número de hilos solicitado.
* Usa una región paralela con tareas para ejecutar transformaciones.
* Procesa cada imagen según las opciones activadas.
* Imprime el tiempo total de procesamiento.

### Transformaciones soportadas

El programa trabaja con seis transformaciones:

* escala de grises vertical,
* escala de grises horizontal,
* color vertical,
* color horizontal,
* desenfoque en escala de grises,
* desenfoque en color.

Las funciones de desenfoque se invocan desde `desenfoque.h`, mientras que las funciones de inversión y reordenamiento de píxeles se implementan en `inv_img.c`.

## Archivo `inv_img.c`

Este archivo implementa cuatro funciones de transformación sobre imágenes BMP:

* `inv_img_grey_vertical`
* `inv_img_grey_horizontal`
* `inv_img_color_vertical`
* `inv_img_color_horizontal`

Todas siguen una estructura parecida:

1. Abren la imagen original.
2. Copian la cabecera BMP.
3. Calculan ancho y alto desde la cabecera.
4. Reservan memoria para trabajar con los píxeles.
5. Procesan la imagen según la transformación.
6. Guardan el resultado dentro de `../img`.
7. Liberan memoria y cierran archivos.

En las versiones en gris, cada píxel se convierte usando una fórmula de luminancia. En las versiones a color, se conservan los canales B, G y R. Las variantes vertical y horizontal cambian el orden de escritura para producir el efecto deseado.

## Flujo completo del sistema

El funcionamiento general del backend es el siguiente:

1. El frontend envía las imágenes y opciones.
2. FastAPI valida la información.
3. Las imágenes se guardan temporalmente.
4. Se compila el código en C.
5. OpenMP distribuye el trabajo entre varios hilos.
6. Se generan los resultados en la carpeta `img`.
7. El frontend recibe URLs para visualizar o descargar las imágenes procesadas.

## Resumen

Este backend combina FastAPI con C y OpenMP para obtener un flujo de procesamiento eficiente. FastAPI se encarga de la recepción, validación y entrega de resultados, mientras que el código en C realiza el trabajo pesado sobre las imágenes. La arquitectura está pensada para procesar lotes de imágenes BMP aplicando desenfoque, transformaciones de color y variantes en gris usando ejecución paralela.
