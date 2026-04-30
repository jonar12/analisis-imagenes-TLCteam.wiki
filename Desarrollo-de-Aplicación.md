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
<img width="443" height="950" alt="estructura" src="https://github.com/user-attachments/assets/4d77e8cb-ec30-4761-8435-1b8c3aa5d642" />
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
<img width="678" height="456" alt="Carga de imagenes" src="https://github.com/user-attachments/assets/94dcf301-f08f-4ae6-9a47-c0d6da3936a2" />
```

*También funciona con Drag & Drop directo al área de dropzone.*

---

### 6.2 Flujo de procesamiento (modo simple)

```
<img width="558" height="263" alt="procesamiento modo simple" src="https://github.com/user-attachments/assets/580ead06-9e14-41c0-8977-eebcb78fae71" />
```

---

### 6.3 Flujo de procesamiento (modo comparación)

```
<img width="413" height="409" alt="procesamiento comparacion" src="https://github.com/user-attachments/assets/d5c57b7a-8acc-4f71-9eed-c11e81a9ffa2" />
```

---

### 6.4 Flujo de descarga de resultados

```
<img width="363" height="589" alt="descarga de resultados" src="https://github.com/user-attachments/assets/95635af7-17ed-433f-9a1c-7f0a20d04e8d" />
```

---

### 5.5 Flujo de limpieza (Reset)

```
<img width="423" height="612" alt="limpieza" src="https://github.com/user-attachments/assets/0867b8b1-f979-47bf-b736-0dc266bf62b2" />
```
---

## 6. Backend