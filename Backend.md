## Backend — FastAPI

Este backend combina FastAPI con C y OpenMP para obtener un flujo de procesamiento eficiente. FastAPI se encarga de la recepción, validación y entrega de resultados, mientras que el código en C realiza el trabajo pesado sobre las imágenes. La arquitectura está pensada para procesar lotes de imágenes BMP aplicando desenfoque, transformaciones de color y variantes en gris usando ejecución paralela.

## Requisitos para el Backend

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


## Instalación de dependencias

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

### 1.1 `main.py`

| Configuración | Detalle |
|---|---|
| **CORS** | Permite `localhost:5173` y `127.0.0.1:5173` |
| **Router** | Incluye `app/api/router.py` bajo el prefijo `/img` |
| **Static files** | Monta `/img/` como `/processed/` para servir imágenes generadas |
| **Healthcheck** | `GET /` → `{"Hello": "World"}` |

`main.py` crea la instancia principal de FastAPI, configura CORS para aceptar peticiones desde `http://localhost:5173` y `http://127.0.0.1:5173`, registra los routers de la API y expone la carpeta `img` como archivos estáticos en la ruta `/processed`. Además, el endpoint raíz `/` responde con un mensaje simple de prueba. El título actual de la aplicación es `"Sentiment Analysis API"`, aunque el proyecto realmente está orientado al procesamiento de imágenes. 

### Responsabilidades de `main.py`

* Inicializar la aplicación.
* Habilitar comunicación con el frontend durante desarrollo.
* Servir los resultados procesados como archivos accesibles por URL.
* Conectar la lógica de rutas con el núcleo del backend.
---

### 1.2 `router.py`

Agrupador de routers. Incluye el router de `compiler.py` sin prefijo adicional (el prefijo `/img` ya se asigna en `main.py`).

Este archivo funciona como punto central de registro de rutas. Su tarea es importar el router del módulo `compiler` e incluirlo dentro del router principal de la API. En la práctica, esto permite que todas las rutas definidas en `compiler.py` queden disponibles dentro de la aplicación. 

---

### 1.3 `compiler.py` — Endpoints

También se definen las rutas de salida, los nombres esperados para los archivos generados y las transformaciones soportadas. El backend valida las entradas, guarda temporalmente las imágenes, compila el programa en C, ejecuta el binario y devuelve la información de salida. 

#### `POST /img/compiler`

**Parámetros (multipart/form-data):**

| Campo | Tipo | Descripción |
|---|---|---|
| `images` | `list[UploadFile]` | Hasta 250 archivos `.bmp` |
| `options` | `str` (JSON) | Flags de transformación, threads y kernel |

**JSON `options` esperado:**

```json
{
  "grey_h":     true,
  "color_v":    false,
  "color_h":    true,
  "blur_color": true,
  "threads":    12,
  "kernel_color": 75
}
```

**Proceso interno:**

```
1. Parsea y valida opciones (threads ∈ {6,12,18}; kernel impar 55-155)
2. Guarda imágenes en /input/imagen_NNN.bmp (con cero-padding a 3 dígitos)
3. Compila: mpicc -fopenmp main_mpi.c -o main_mpi
4. Construye mpirun:
   - Con HOSTFILE: mpirun --hostfile my_host -npernode 1 main_mpi [args]
   - Sin HOSTFILE:  mpirun -np 1 main_mpi [args]          (local)
5. Ejecuta mpirun; captura stdout
6. Parsea stdout con regex: TIME=, TOTAL_PIXELS=, PIXELS_PER_SEC=
7. Verifica archivos de salida en /img/
8. Limpia /input/ en bloque finally
9. Retorna JSON con métricas e imágenes
```

**Respuesta exitosa:**

```json
{
  "message": "Images were uploaded successfully",
  "output": {
    "execution_time": "0.003421",
    "execution_time_seconds": 0.003421,
    "path": "/ruta/absoluta/img",
    "images": [
      {
        "filename": "imagen_001_gris_horizontal.bmp",
        "image_index": 1,
        "transformation": "grey_h",
        "label": "Escala de grises horizontal",
        "url": "/processed/imagen_001_gris_horizontal.bmp",
        "size": 230454
      }
    ]
  },
  "metrics": {
    "images": 3,
    "threads": 12,
    "transformations": ["Escala de grises horizontal", "Desenfoque a color"],
    "kernel_color": 75,
    "execution_time_seconds": 0.003421,
    "total_pixels": 15728640,
    "pixels_per_second": "4.598e+09"
  }
}
```

---

#### `POST /img/download-results`

**Body:** Array JSON de nombres de archivo.

**Validaciones:** lista no vacía; sin rutas (solo nombre de archivo); extensión `.bmp`; archivo existente en `/img/`.

**Respuesta:** `StreamingResponse` con `Content-Type: application/zip`.

---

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