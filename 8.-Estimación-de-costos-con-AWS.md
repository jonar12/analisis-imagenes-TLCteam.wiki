# Comparación de costo de operación: granja local vs AWS

## 1. Contexto del reto

El reto final solicita implementar un sistema distribuido heterogéneo capaz de repartir cargas de procesamiento de imágenes entre los equipos conectados a la red. En particular, la práctica pide procesar imágenes de gran formato usando paralelización con OpenMP, calcular el rendimiento del sistema en pixeles por segundo o bytes por segundo y comparar el costo de operación anual del sistema local contra un servicio de AWS bajo un escenario de uso de 8 horas ininterrumpidas de lunes a viernes.

La comparación se realizó con una estimación de **Amazon EC2**, ya que EC2 permite rentar máquinas virtuales con capacidad de cómputo equivalente a computadoras físicas. Esto permite representar la granja local mediante instancias con una cantidad similar de vCPUs y memoria RAM.

---

## 2. Granja local utilizada

La granja local está compuesta por cinco equipos heterogéneos. Cada computadora funciona como un nodo de procesamiento dentro del sistema distribuido.

| Integrante | Equipo | Arquitectura | Procesador | Núcleos / hilos | Frecuencia base / turbo | RAM | Sistema operativo |
|---|---|---|---|---:|---:|---:|---|
| Fernando Maggi | HP Pavilion 15 | x86 | AMD Ryzen 7 5700U | 8 / 16 | 1.8 / 3.5 GHz | 32 GB DDR4 | Windows 11 Home |
| Jonathan | PC de escritorio personalizada | x86 | AMD Ryzen 7 5700G | 8 / 16 | 3.8 / 3.8 GHz | 16 GB DDR4 | Windows 11 |
| Pablo | HP Envy x360 m6 | x86 | Intel Core i7-6500U | 2 / 4 | 2.5 / 2.59 GHz | 16 GB DDR3 | Windows 11 |
| Rusbel | Huawei MateBook 13s | x86 | Intel Core i7-11370H | 4 / 8 | 3.3 / 3.3 GHz | 16 GB DDR4 | Windows 11 Pro |
| Diego | Dell Inspiron | x86 | AMD Ryzen 5 2500U | 4 / 8 | hasta 3.6 GHz | 8 GB DDR4 | Ubuntu 26.04 |

---

## 3. Criterio de equivalencia con AWS

Para que la comparación fuera razonable, no se modeló toda la granja como una sola instancia grande. En cambio, se representaron los equipos locales como un conjunto de instancias EC2, manteniendo la idea de un sistema distribuido con varios nodos independientes.

El criterio principal fue aproximar la cantidad de **hilos lógicos** de cada equipo local con la cantidad de **vCPUs** de AWS. Esta decisión es adecuada porque el sistema distribuye trabajo de procesamiento de imágenes y aprovecha paralelización por CPU.

| Equipo local representado | Características locales | Instancia AWS equivalente | Número de instancias |
|---|---:|---|---:|
| Fernando + Jonathan | 16 hilos por equipo | `c6i.4xlarge` | 2 |
| Rusbel + Diego | 8 hilos por equipo | `c6i.2xlarge` | 2 |
| Pablo | 4 hilos y 16 GB RAM | `m6i.xlarge` | 1 |

Se eligieron instancias de la familia **C6i** para los nodos con mayor carga de CPU, porque son instancias optimizadas para cómputo. Para Pablo se eligió **M6i**, ya que su equipo tiene menos hilos, pero una cantidad de memoria relativamente alta respecto a su número de núcleos.

---

## 4. Configuración usada en AWS Pricing Calculator

La estimación se realizó en una sola simulación de **AWS Pricing Calculator**, agregando tres configuraciones de Amazon EC2 dentro del mismo estimate.

### Parámetros generales

| Parámetro | Valor usado |
|---|---|
| Servicio | Amazon EC2 |
| Región | Mexico (Central) |
| Tenancy | Shared Instances |
| Sistema operativo | Linux |
| Workload | Consistent |
| Opción de pago | On-Demand |
| Uso | 40 horas/semana |
| Monitoreo | Desactivado |
| Transferencia de datos inbound | 0 TB/mes |
| Transferencia de datos outbound | 0 TB/mes |
| Transferencia intra-región | 0 TB/mes |

El uso de **40 horas/semana** corresponde directamente al escenario indicado por el reto:

```text
8 horas/día × 5 días/semana = 40 horas/semana
```

Para un año completo:

```text
40 horas/semana × 52 semanas/año = 2080 horas/año
```

---

## 5. Estimación de costo en AWS

La estimación exportada desde AWS Pricing Calculator reportó un costo mensual total de **407.34 USD** y un costo total de 12 meses de **4,888.08 USD**.

| Instancia AWS | Número de instancias | Uso | Costo mensual |
|---|---:|---:|---:|
| `c6i.4xlarge` | 2 | 40 h/semana | 248.20 USD |
| `c6i.2xlarge` | 2 | 40 h/semana | 124.10 USD |
| `m6i.xlarge` | 1 | 40 h/semana | 35.04 USD |
| **Total** | **5 instancias** | **40 h/semana** | **407.34 USD/mes** |

Costo anual estimado:

```text
407.34 USD/mes × 12 meses = 4,888.08 USD/año
```

Por lo tanto, el costo anual de operar una infraestructura equivalente en AWS sería:

```text
Costo anual AWS = 4.88808 × 10^3 USD/año
```

---

## 6. Interpretación de la comparación

La simulación muestra que utilizar AWS para reemplazar la granja local tendría un costo aproximado de **4,888.08 USD al año**, considerando únicamente el costo de cómputo de EC2 bajo demanda. Este valor no incluye impuestos, costos adicionales por almacenamiento persistente, transferencia de datos, snapshots ni servicios complementarios.

La ventaja principal de AWS es que permite desplegar capacidad de cómputo de forma rápida, escalable y sin depender del estado físico de los equipos locales. Además, facilita aumentar o reducir la cantidad de instancias según la carga de trabajo.

Sin embargo, para un proyecto académico o una empresa con necesidades moderadas, la granja local puede ser más conveniente si los equipos ya están disponibles. En ese caso, el costo directo de infraestructura es menor, aunque deben considerarse consumo eléctrico, mantenimiento, disponibilidad, fallas de red, heterogeneidad de sistemas operativos y diferencias de rendimiento entre nodos.

---

## 7. Cálculo de rendimiento del sistema distribuido

Para cumplir con la métrica solicitada en el reto, se debe calcular el número total de pixeles procesados por el sistema distribuido. La fórmula base es:

```text
Pixeles procesados por segundo = Pixeles totales procesados / Tiempo total de procesamiento
```

Si todas las imágenes tienen la misma resolución:

```text
Pixeles totales = Número de imágenes × Ancho × Alto × Número de transformaciones
```

Si las imágenes tienen resoluciones diferentes:

```text
Pixeles totales = Σ(Ancho_i × Alto_i × Número de transformaciones)
```

Donde `i` representa cada imagen procesada.

Para reportar bytes por segundo:

```text
Bytes procesados por segundo = Bytes totales procesados / Tiempo total de procesamiento
```

Se recomienda reportar los resultados en notación científica. Por ejemplo:

```text
1.25 × 10^8 pixeles/s
```

---

## 8. Transformaciones consideradas

El procesamiento solicitado incluye entregar la imagen original y generar salidas con distintos tratamientos. Las transformaciones consideradas son:

1. Escala de grises.
2. Espejo respecto a la horizontal a color.
3. Espejo respecto a la vertical a color.
4. Espejo respecto a la horizontal en escala de grises.
5. Espejo respecto a la vertical en escala de grises.
6. Desenfoque con kernel de 55 hasta 155.

Cada imagen de salida debe conservar el nombre original y agregar una terminación específica que permita identificar el procesamiento aplicado.

Ejemplo de nomenclatura:

| Transformación | Sufijo sugerido |
|---|---|
| Escala de grises | `_gray` |
| Espejo horizontal a color | `_mirror_h_color` |
| Espejo vertical a color | `_mirror_v_color` |
| Espejo horizontal en escala de grises | `_mirror_h_gray` |
| Espejo vertical en escala de grises | `_mirror_v_gray` |
| Desenfoque | `_blur_k55`, `_blur_k75`, ..., `_blur_k155` |

---

## 9. Extrapolación a máquinas Lenovo, Lanix y Gamer

El documento del reto indica que, para una comparación justa entre AWS y un sistema distribuido con equipo de cómputo a la medida, se debe tomar como referencia el código desarrollado por el equipo y extrapolarlo a las máquinas propuestas: **Lenovo**, **Lanix** y **Gamer**.

Esto no significa juntar todo el poder de cómputo en una sola computadora. La interpretación más adecuada es que el rendimiento real obtenido con el código del equipo debe usarse como base para estimar cómo se comportaría el sistema si los nodos fueran reemplazados por esas computadoras.

El procedimiento sugerido es:

1. Medir el rendimiento real de la granja actual.
2. Obtener los pixeles por segundo de cada nodo o del sistema completo.
3. Comparar las características de CPU y RAM de las máquinas Lenovo, Lanix y Gamer.
4. Estimar el rendimiento esperado usando una relación proporcional con núcleos, hilos o benchmark.
5. Comparar el costo de adquirir esas máquinas contra el costo anual de AWS.

Tabla sugerida para el reporte:

| Escenario | Número de nodos | Rendimiento estimado | Costo local | Costo AWS equivalente | Conclusión |
|---|---:|---:|---:|---:|---|
| Granja actual | 5 | Pendiente de medición | Equipos ya disponibles | 4,888.08 USD/año | Comparación base |
| Lenovo | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente |
| Lanix | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente |
| Gamer | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente |

---

## 10. Conclusión

La comparación con AWS se realizó mediante Amazon EC2 porque es el servicio que mejor representa una granja de computadoras virtuales dedicadas a procesamiento por CPU. La simulación utilizó tres tipos de instancias para representar la heterogeneidad de los cinco equipos locales, manteniendo el enfoque distribuido del proyecto.

Bajo una modalidad On-Demand, con sistema operativo Linux, región Mexico (Central) y uso de 40 horas por semana, el costo estimado de AWS fue de:

```text
407.34 USD/mes
4,888.08 USD/año
```

Este resultado sirve como referencia para evaluar si conviene usar infraestructura en la nube o aprovechar equipos locales. En este caso, si las computadoras ya están disponibles, la granja local puede ser más conveniente en costo directo. No obstante, AWS ofrece ventajas importantes en escalabilidad, disponibilidad y administración de infraestructura.

---

## 11. Datos pendientes para completar la comparación final

Para cerrar completamente el análisis, todavía se recomienda agregar:

- Tiempo real de procesamiento de la granja local.
- Pixeles totales procesados.
- Pixeles por segundo del sistema completo.
- Bytes por segundo, si se desea reportar también transferencia/procesamiento de datos.
- Consumo eléctrico aproximado de cada equipo local.
- Costo anual estimado de energía eléctrica.
- Especificaciones y costos de las máquinas Lenovo, Lanix y Gamer.
- Comparación final de costo-beneficio entre granja actual, máquinas extrapoladas y AWS.
