## 1. Trazabilidad: elemento gráfico → función C

Esta sección documenta la cadena completa desde que el usuario interactúa con un elemento de la interfaz hasta la función en C que procesa los píxeles.

### 1.1 Mapa completo de trazabilidad

```
ELEMENTO GRÁFICO (React)
        │
        │ onClick / onChange
        ▼
ESTADO React (transforms, kernelColor, threads)
        │
        │ onSubmit → processImages() → runCompiler()
        ▼
FETCH POST /img/compiler
  FormData: { images: [File...], options: JSON }
        │
        ▼
FASTAPI compiler.py  (img_processor)
  ├─ Valida y guarda /input/imagen_NNN.bmp
  ├─ Compila: mpicc -fopenmp main_mpi.c -o main_mpi
  └─ Ejecuta: mpirun [-np N | --hostfile] main_mpi
               argv: n_images grey_h color_v color_h
                     blur_color kernel_color threads input_dir
        │
        ▼
main_mpi.c  (MPI rank × OpenMP task)
  ├─ MPI distribuye tareas: task_id % nprocs == myrank
  ├─ omp_set_num_threads(threads)
  └─ #pragma omp task → llama función C según flag activo
        │
        ├─ grey_h=1    →  inv_img_grey_horizontal()   [inv_img.h]
        ├─ color_v=1   →  inv_img_color_vertical()    [inv_img.h]
        ├─ color_h=1   →  inv_img_color_horizontal()  [inv_img.h]
        └─ blur_color=1 → desenfoque_color(..., kernel_color)  [desenfoque.h]
                │
                ▼
        Escribe /img/imagen_NNN_<transform>.bmp
        Imprime TIME=, TOTAL_PIXELS=, PIXELS_PER_SEC= a stdout
        │
        ▼
FASTAPI  parsea stdout → construye JSON de respuesta
        │
        ▼
React  setLastRun() → renderiza métricas + galería
```

---

### 1.2 Tile "Gris horizontal" → `inv_img_grey_horizontal()`

**Ruta completa:**

```
[Tile "Gris horizontal"]
   onClick → toggleTransform("grey_h")
   → transforms.grey_h = true

[Botón Procesar]
   onSubmit → processImages()
   → options = { grey_h: 1, ... }
   → POST /img/compiler (FormData)

[compiler.py]
   → args = [..., "1" (grey_h), ...]  ← argv[2] del binario
   → mpirun main_mpi argv[2]=1

[main_mpi.c]
   if (grey_h) {
       if (task_id % nprocs == myrank) {
           #pragma omp task
           inv_img_grey_horizontal(out_gh, input);
       }
   }

[inv_img.h — inv_img_grey_horizontal()]
   Lee /input/imagen_NNN.bmp
   Escribe /img/imagen_NNN_gris_horizontal.bmp
```

**Qué hace `inv_img_grey_horizontal()` pixel a pixel:**

```
Para cada píxel (b, g, r) en orden normal:
  1. Convierte a escala de grises:
       gris = 0.21·r + 0.72·g + 0.07·b
  2. Almacena en ptr[] con stride de 1 (no de 3)

Escritura de salida:
  Para i = 0 … alto·ancho − 1:
       índice inverso = (alto·ancho − 1 − i)
       escribe ptr[inv], ptr[inv], ptr[inv]   ← B=G=R=gris
```

El resultado es la imagen en escala de grises con los píxeles recorridos en orden inverso total (de la última fila/columna a la primera), produciendo una **inversión horizontal completa** (volteo de 180° respecto al centro).

**Archivo de salida:** `imagen_NNN_gris_horizontal.bmp`

---

### 1.3 Tile "Color vertical" → `inv_img_color_vertical()`

**Ruta completa:**

```
[Tile "Color vertical"]
   onClick → toggleTransform("color_v")
   → transforms.color_v = true

[compiler.py]
   → args = [..., "1" (color_v), ...]  ← argv[3] del binario

[main_mpi.c]
   if (color_v) { #pragma omp task → inv_img_color_vertical() }

[inv_img.h — inv_img_color_vertical()]
   Lee /input/imagen_NNN.bmp
   Escribe /img/imagen_NNN_color_vertical.bmp
```

**Qué hace `inv_img_color_vertical()` pixel a pixel:**

```
Lectura:
  Para cada píxel (b, g, r) almacena ptr[cuenta..cuenta+2] = (b, g, r)

Escritura de salida:
  Para row = 0 … alto−1:
    Para col = 0 … ancho−1:
      src_col = ancho − 1 − col   ← columna espejada
      idx = (row · ancho + src_col) · 3
      escribe ptr[idx], ptr[idx+1], ptr[idx+2]   ← B, G, R
```

El resultado es la imagen en color con **espejo horizontal** (flip sobre el eje vertical): cada fila se escribe de derecha a izquierda.

**Archivo de salida:** `imagen_NNN_color_vertical.bmp`

---

### 1.4 Tile "Color horizontal" → `inv_img_color_horizontal()`

**Ruta completa:**

```
[Tile "Color horizontal"]
   onClick → toggleTransform("color_h")
   → transforms.color_h = true

[compiler.py]
   → args = [..., "1" (color_h), ...]  ← argv[4] del binario

[main_mpi.c]
   if (color_h) { #pragma omp task → inv_img_color_horizontal() }

[inv_img.h — inv_img_color_horizontal()]
   Lee /input/imagen_NNN.bmp
   Escribe /img/imagen_NNN_color_horizontal.bmp
```

**Qué hace `inv_img_color_horizontal()` pixel a pixel:**

```
Lectura:
  Para cada píxel i (b, g, r):
    ptr[i·3] = b,  ptr[i·3+1] = g,  ptr[i·3+2] = r

Escritura de salida:
  Para i = 0 … alto·ancho − 1:
    índice inverso = (alto·ancho − 1 − i)
    escribe ptr[inv·3], ptr[inv·3+1], ptr[inv·3+2]   ← B, G, R
```

El resultado es la imagen en color con los píxeles recorridos en orden inverso total, produciendo una **rotación de 180°** (equivalente a flip horizontal + flip vertical simultáneos).

**Archivo de salida:** `imagen_NNN_color_horizontal.bmp`

---

### 1.5 Tile "Desenfoque color" → `desenfoque_color()`

**Ruta completa:**

```
[Tile "Desenfoque color"]
   onClick → toggleTransform("blur_color")
   → transforms.blur_color = true
   → Habilita el input "Kernel color"

[Input "Kernel color"]
   onChange → setKernelColor(value)
   onBlur   → normalizeKernel(value, 55)  (impar, 55–155)

[compiler.py]
   → args = [..., "1" (blur_color), str(kernel_color), ...]
              argv[5]=1  argv[6]=kernel_color

[main_mpi.c]
   if (blur_color) {
       #pragma omp task
       desenfoque_color(input, out_dc, kernel_color);
   }

[desenfoque.h — desenfoque_color()]
   Lee /input/imagen_NNN.bmp
   Escribe /img/imagen_NNN_desenfoque_color.bmp
```

**Qué hace `desenfoque_color()` pixel a pixel:**

El algoritmo implementa un **filtro de media separable en dos pasadas** (equivalente a un box blur):

```
Paso 1 — Desenfoque HORIZONTAL (imagen → temp):
  k = kernel_size / 2
  Para cada fila y:
    Para cada columna x:
      Ventana: nx ∈ [x−k, x+k], recortada a bordes
      sumB += input[y][nx·3+0]
      sumG += input[y][nx·3+1]
      sumR += input[y][nx·3+2]
      count = cantidad de píxeles en ventana
      temp[y][x] = (sumB/count, sumG/count, sumR/count)

Paso 2 — Desenfoque VERTICAL (temp → output):
  Para cada columna x:
    Para cada fila y:
      Ventana: ny ∈ [y−k, y+k], recortada a bordes
      sumB += temp[ny][x·3+0]
      ...
      output[y][x] = (sumB/count, sumG/count, sumR/count)

Memoria:
  input_rows[]  — filas originales (row_padded bytes c/u)
  temp_rows[]   — resultado intermedio del paso horizontal
  output_rows[] — resultado final; se escribe al archivo
```

El padding BMP (bytes de relleno al final de cada fila para alinear a 4 bytes) se copia sin modificar en ambas pasadas.

**Parámetro `kernel_size`** controla directamente el radio `k = kernel_size / 2`: a mayor kernel, mayor difuminado. Los valores válidos van de 55 a 155 (impares).

**Archivo de salida:** `imagen_NNN_desenfoque_color.bmp`

---

### 1.6 Input "Kernel color" → parámetro `kernel_size` de `desenfoque_color()`

```
[Input numérico "Kernel color"]  (habilitado solo si blur_color=true)
   │
   onChange → setKernelColor(value)         ← actualiza estado React
   onBlur  → normalizeKernel(value, 55)     ← garantiza impar y en rango
   │
   ▼
createOptions() → options.kernel_color = kernelColor
   │
   ▼
POST /img/compiler  →  options JSON: { "kernel_color": 75, ... }
   │
   ▼
compiler.py valida: impar, 55 ≤ valor ≤ 155
   │
   ▼
args[6] = str(kernel_color)  →  argv[6] en main_mpi.c
   │
   ▼
main_mpi.c: int kernel_color = atoi(argv[6]);
   │
   ▼
desenfoque_color(input_path, name_output, kernel_color)
                                           ^^^^^^^^^^^
   │                                 kernel_size en desenfoque.h
   ▼
k = kernel_size / 2   ← radio de la ventana de promediado
```

---

### 1.7 Control de hilos → `omp_set_num_threads()` y distribución MPI

```
[Modo "Un valor" + segmentado 6/12/18]
   onClick → setThreads(N)   → estado threads = N
   │
   [Modo "Comparar 6/12/18"]
   → threadList = [6, 12, 18]   (3 corridas independientes)

[onSubmit → processImages()]
   Para cada threadCount en threadList:
     runCompiler(threadCount, ...)
       → options.threads = threadCount
       → POST /img/compiler
   │
   ▼
compiler.py
   threads = int(opts.get("threads", 6))
   args[7] = str(threads)   →   argv[7] en main_mpi.c

[main_mpi.c]
   int threads = atoi(argv[7]);
   omp_set_num_threads(threads);      ← hilos por rank MPI

   #pragma omp parallel
   { #pragma omp single
     { #pragma omp task → función C } }
```

**Distribución de tareas entre ranks MPI:**

```
task_id global = 0
Para cada imagen i (1..n_images):
  Para cada flag activo (grey_h, color_v, color_h, blur_color):
    Si task_id % nprocs == myrank:
        → Este rank procesa esta tarea con sus hilos OpenMP
    task_id++
```

Cada rank MPI recibe aproximadamente `n_tareas / nprocs` tareas. Dentro de cada rank, las tareas se ejecutan en paralelo con `#pragma omp task` usando `threads` hilos. Al finalizar, `MPI_Reduce(MPI_MAX)` recoge el tiempo del rank más lento como tiempo total.

---

## 2. Funciones C

### 2.1 `inv_img_grey_horizontal()` — `inv_img.h`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `name` | `char*` | Nombre del archivo de salida (sin ruta) |
| `path` | `char*` | Ruta completa del archivo de entrada |

**Algoritmo resumido:**
1. Lee cabecera BMP de 54 bytes; extrae `ancho` y `alto`.
2. Reserva `ptr[alto·ancho]` de bytes (1 byte por píxel, escala de grises).
3. Convierte cada píxel a gris: `0.21·r + 0.72·g + 0.07·b`.
4. Escribe los píxeles en orden **totalmente inverso** (último píxel primero), replicando el valor de gris en los tres canales B=G=R.

**Salida:** `/img/imagen_NNN_gris_horizontal.bmp`

---

### 2.2 `inv_img_color_vertical()` — `inv_img.h`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `name` | `char*` | Nombre del archivo de salida |
| `path` | `char*` | Ruta del archivo de entrada |

**Algoritmo resumido:**
1. Lee cabecera BMP; extrae `ancho` y `alto`.
2. Reserva `ptr[alto·ancho·3]` (tres bytes por píxel B, G, R).
3. Carga todos los píxeles manteniendo el color original.
4. Escribe fila por fila, pero recorriendo las columnas de **derecha a izquierda** (`src_col = ancho − 1 − col`).

**Salida:** `/img/imagen_NNN_color_vertical.bmp`

---

### 2.3 `inv_img_color_horizontal()` — `inv_img.h`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `name` | `char*` | Nombre del archivo de salida |
| `path` | `char*` | Ruta del archivo de entrada |

**Algoritmo resumido:**
1. Lee cabecera BMP; extrae `ancho` y `alto`.
2. Reserva `ptr[alto·ancho·3]` y carga todos los píxeles en color.
3. Escribe los píxeles en orden **totalmente inverso** preservando los tres canales.

**Salida:** `/img/imagen_NNN_color_horizontal.bmp`

---

### 2.4 `desenfoque_color()` — `desenfoque.h`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `input_path` | `const char*` | Ruta completa del archivo de entrada |
| `name_output` | `const char*` | Nombre del archivo de salida (sin ruta) |
| `kernel_size` | `int` | Tamaño de la ventana de promediado (impar) |

**Algoritmo resumido:**
1. Lee cabecera BMP de 54 bytes; calcula `row_padded = (width·3 + 3) & ~3`.
2. Reserva tres matrices de filas: `input_rows`, `temp_rows`, `output_rows`.
3. **Pasada horizontal**: para cada píxel promedia una ventana de `kernel_size` píxeles en la misma fila → `temp_rows`.
4. **Pasada vertical**: para cada píxel promedia una ventana de `kernel_size` píxeles en la misma columna de `temp_rows` → `output_rows`.
5. Escribe `output_rows` al archivo de salida. Libera memoria.

**Complejidad:** O(alto × ancho × kernel_size) por cada pasada; separar en dos pasadas 1D reduce de O(k²) a O(2k) por píxel.

**Salida:** `/img/imagen_NNN_desenfoque_color.bmp`

---

### 2.5 `main_mpi.c` — Orquestador MPI + OpenMP

**Argumentos `argv` (en orden):**

| Posición | Variable C | Origen en compiler.py | Descripción |
|---|---|---|---|
| `argv[1]` | `n_images` | `len(images)` | Número de imágenes a procesar |
| `argv[2]` | `grey_h` | `opts["grey_h"]` → `0`/`1` | Flag gris horizontal |
| `argv[3]` | `color_v` | `opts["color_v"]` → `0`/`1` | Flag color vertical |
| `argv[4]` | `color_h` | `opts["color_h"]` → `0`/`1` | Flag color horizontal |
| `argv[5]` | `blur_color` | `opts["blur_color"]` → `0`/`1` | Flag desenfoque color |
| `argv[6]` | `kernel_color` | `opts["kernel_color"]` | Tamaño de kernel (int) |
| `argv[7]` | `threads` | `opts["threads"]` | Hilos OpenMP por rank |
| `argv[8]` | `input_dir` | Ruta absoluta de `/input/` | Directorio de imágenes de entrada |

**Salida a stdout (parseada por `_extract()` en `compiler.py`):**

```
TIME=0.003421
TOTAL_PIXELS=15728640
PIXELS_PER_SEC=4.598e+09
```

**Modelo de paralelismo:**

```
mpirun
  ├─ Rank 0 (nodo master)
  │     omp_set_num_threads(threads)
  │     #pragma omp parallel → single → tasks
  │     Procesa tareas donde task_id % nprocs == 0
  │
  ├─ Rank 1 (nodo 2)
  │     Procesa tareas donde task_id % nprocs == 1
  │
  └─ Rank N-1 (nodo N)
        Procesa tareas donde task_id % nprocs == N-1

MPI_Barrier()  ← sincroniza fin de todos los ranks
MPI_Reduce(MAX) ← tiempo total = el del rank más lento
MPI_Reduce(SUM) ← píxeles totales = suma de todos los ranks
Solo Rank 0 imprime al stdout
```

**Función auxiliar `bmp_pixel_count(path)`:** lee solo los 54 bytes de cabecera BMP para obtener `ancho × alto` sin cargar la imagen completa. Usada para contabilizar `local_pixels` por rank.

---