## 1. Descripción del Proyecto

Este proyecto implementa seis transformaciones de imágenes BMP de gran formato utilizando **OpenMP** para paralelización a nivel de tareas (`#pragma omp task`). El objetivo es evaluar el impacto del número de *threads* (6, 12 y 18) en el tiempo de ejecución sobre tres imágenes de más de 2000×2000 píxeles.

Las transformaciones aplicadas son:

| # | Transformación | Canal |
|---|---|---|
| 1 | Inversión horizontal (flip H) | Escala de grises |
| 2 | Inversión vertical (flip V) | Escala de grises |
| 3 | Desenfoque Box Blur (kernel 5×5) | Escala de grises |
| 4 | Inversión horizontal (flip H) | Color (BGR) |
| 5 | Inversión vertical (flip V) | Color (BGR) |
| 6 | Desenfoque Box Blur (kernel 5×5) | Color (BGR) |

---
