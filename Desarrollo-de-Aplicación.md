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

```
┌─────────────────────────────────────────┐
│              NAVEGADOR (React)           │
│                                         │
│  ┌──────────┐   ┌──────────────────┐    │
│  │ Formulario│──▶│  processImages() │    │
│  │  (form)  │   │  fetch POST      │    │
│  └──────────┘   └────────┬─────────┘    │
│                          │              │
└──────────────────────────┼──────────────┘
                           │ FormData (images + options JSON)
                           ▼
┌─────────────────────────────────────────┐
│           FASTAPI (Python)              │
│                                         │
│  POST /img/compiler                     │
│  ┌──────────────────────────────────┐   │
│  │ 1. Valida imágenes y opciones    │   │
│  │ 2. Guarda BMP en /input/         │   │
│  │ 3. Compila main_threads.c (gcc)  │   │
│  │ 4. Ejecuta binario con args      │   │
│  │ 5. Lee /img/*.bmp generados      │   │
│  │ 6. Retorna JSON con métricas     │   │
│  └──────────────────────────────────┘   │
│                                         │
│  POST /img/download-results             │
│  ┌──────────────────────────────────┐   │
│  │ Lee archivos en /img/            │   │
│  │ Empaqueta en ZIP                 │   │
│  │ Retorna StreamingResponse        │   │
│  └──────────────────────────────────┘   │
│                                         │
│  GET /processed/{filename}  (static)    │
└─────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────┐
│     BINARIO C (main_threads.exe/.out)   │
│                                         │
│  Recibe: n_imgs, flags, kernels,        │
│           threads, input_dir            │
│  Lee:    /input/imagen_N.bmp            │
│  Escribe: /img/imgN_<transform>.bmp     │
│  Imprime: tiempo de ejecución (stdout)  │
└─────────────────────────────────────────┘
```
---

## 3. Frontend — Componentes y elementos gráficos (Fotos)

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

```
Usuario hace clic en dropzone  ─────────────────────────────┐
                                                             │
                                            fileInputRef.current.click()
                                                             │
Usuario selecciona archivos  ◄───────────── Selector nativo del SO
                                                             │
                                     onChange → addFiles(fileList)
                                                             │
                          ┌──────────────────────────────────┤
                          │         addFiles()               │
                          │                                  │
                          │  Filtrar .bmp ──── Error si hay  │
                          │                   no-.bmp        │
                          │  Deduplicar                      │
                          │  Cortar a 10 ── Error si excede  │
                          │  setFiles([...])                 │
                          └──────────────────────────────────┘
```

*También funciona con Drag & Drop directo al área de dropzone.*

---

### 6.2 Flujo de procesamiento (modo simple)

```
Usuario hace clic en "Procesar" (submit del form)
            │
            ▼
      processImages()
            │
            ├─ Validar: ¿files.length > 0?         → Error si no
            ├─ Validar: ¿selectedTransforms > 0?   → Error si no
            │
            ├─ threadList = [threads]   (ej: [12])
            ├─ setStatus("running")
            ├─ setActiveThread(12)
            │
            ▼
      runCompiler(12, selectedLabels)
            │
            ├─ Construye FormData con files + options JSON
            ├─ performance.now() → clientStart
            ├─ fetch POST → /img/compiler
            │
            │          [BACKEND]
            │     Compila + ejecuta C
            │     Retorna JSON con métricas e imágenes
            │
            ├─ Calcula clientSeconds
            ├─ Extrae executionTime del JSON
            └─ Retorna objeto {run}
                        │
                        ▼
              setLastRun(run)
              setHistory([...history, run].slice(-12))
              setStatus("done")
              setActiveThread(null)
```

---

### 6.3 Flujo de procesamiento (modo comparación)

```
threadMode === "compare"
            │
            ▼
      processImages()
            │
            ├─ threadList = [6, 12, 18]
            ├─ setStatus("running")
            │
            ├─ Para threadCount = 6:
            │       setActiveThread(6)
            │       runCompiler(6, ...) → run_6
            │
            ├─ Para threadCount = 12:
            │       setActiveThread(12)
            │       runCompiler(12, ...) → run_12
            │
            ├─ Para threadCount = 18:
            │       setActiveThread(18)
            │       runCompiler(18, ...) → run_18
            │
            ▼
      createComparisonRun([run_6, run_12, run_18])
            │
            ├─ bestRun = run con menor executionTime
            ├─ Retorna objeto combinado:
            │     executionTime → bestRun.executionTime
            │     totalExecutionTime → suma de los 3
            │     bestThread → bestRun.threads
            │     outputImages → last run (run_18)
            │     comparison → [run_6, run_12, run_18]
            │
            ▼
      setLastRun(comparisonRun)
      setHistory([...history, run_6, run_12, run_18].slice(-12))
      setStatus("done")
```

---

### 6.4 Flujo de descarga de resultados

```
Usuario hace clic en botón "ZIP"
            │
            ▼
      downloadResults()
            │
            ├─ Verifica lastRun.outputImages.length > 0
            ├─ setDownloadStatus("running")
            │
            ├─ POST /img/download-results
            │       body: JSON array de filenames
            │
            │          [BACKEND]
            │     Lee cada archivo de /img/
            │     Empaqueta en ZIP con zipfile
            │     StreamingResponse
            │
            ├─ response.blob() → Blob ZIP
            ├─ URL.createObjectURL(blob) → URL temporal
            ├─ Crea <a download="resultados_tlc_{timestamp}.zip">
            ├─ link.click() → descarga en el navegador
            ├─ link.remove() + URL.revokeObjectURL()
            └─ setDownloadStatus("done")
```

---

### 5.5 Flujo de limpieza (Reset)

```
Usuario hace clic en "Limpiar"
            │
            ▼
      resetRun()
            │
            └─ Restaura todos los valores de estado a sus
               valores iniciales (ver tabla de estado global)
               → La UI regresa a su estado inicial completo
```
---

## 6. Backend