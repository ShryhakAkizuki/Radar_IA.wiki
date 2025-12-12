# Entrenamiento de los modelos de IA
En esta etapa se dispone de un conjunto de datos **limpio**, **clasificado** y **segmentado**, lo que permite proceder con el **entrenamiento de modelos de inteligencia artificial** enfocados en la detección y clasificación de embarcaciones a partir de imágenes de radar.

A partir de este dataset, se entrenaron varios modelos de IA utilizando los multiples modelos que ofrece la libreria YOLOV11, especificamente se reaizo el entremaniento del siguiente conjunto de modelos:

|   Modelo   | Clasificación        | Detección         |
|------------|----------------------|-------------------|
| **nano**   | 2.8M parámetros      | 2.6M parámetros   |
| **small**  | 6.7M parámetros      | 9.4M parámetros   |
| **medium** | 11.6M parámetros     | 20.1M parámetros  |
| **large**  | 14.1M parámetros     | 25.3M parámetros  |
| **xlarge** | 29.6M parámetros     | 56.9M parámetros  |

Cada uno de los modelos mencionados anteriormente fue entrenado usando diferentes resoluciones de imagen, especificamente se uso el siguiente conjunto de resoluciones [1056px, 832px, 640px, 416px] para evaluar el desempeño de cada modelo en función de la calidad de la imagen de entrada. Lo cual da como resultado el entrenamiento de 40 modelos diferentes (5 modelos x 2 tareas x 4 resoluciones).

# Evaluación de los modelos de IA
Una vez finalizado el entrenamiento, se realizó la evaluación cuantitativa y comparativa de los modelos obtenidos. La evaluación consideró principalmente:

- La precisión y desempeño general de cada modelo sobre el conjunto de validación.
- El tiempo de inferencia promedio en diferentes dispositivos (CPU, GPU y entornos embebidos).
- El análisis de errores (falsos positivos, falsos negativos y detecciones omitidas).

Los resultados consolidados se presentan en las siguientes tablas:

## Resolución de los modelos clasificadores:

* **1056px:**

  |Modelo                  |ExtraLarge  |Large       |Medium      |Small        |    Nano   |
  |------------------------|------------|------------|------------|-------------|-----------|
  |**Embarcación**         |11.43±0.00  |11.52±0.00  |11.63±0.00  |11.70±0.00   |11.61±0.00 |
  |**No Embarcación**      |87.48±0.00  |87.62±0.00  |87.77±0.00  |87.62±0.00   |87.68±0.00 |
  |**Falso Negativo**      |0.60±0.00   |0.52±0.00   |0.40±0.00   |0.33±0.00    |0.43±0.00  |
  |**Falso Positivo **     |0.49±0.00   |0.34±0.00   |0.20±0.00   |0.34±0.00    |0.29±0.00  |
  |**Probabilidad media**  |0.99±0.05   |0.99±0.05   |0.99±0.04   |0.99±0.04    |0.99±0.04  |
  |**Precisión**           |95.91±0.00  |97.13±0.00  |98.32±0.00  |97.18±0.00   |97.57±0.00 |
  |**Recall**              |94.99±0.00  |95.68±0.00  |96.64±0.00  |97.23±0.00   |96.43±0.00 |
  |**F1-Score**            |95.45±0.00  |96.40±0.00  |97.47±0.00  |97.20±0.00   |97.00±0.00 |
  |**mAP**                 |94.79±0.00  |95.57±0.00  |96.60±0.00  |97.12±0.00   |96.31±0.00 |

* **832px:**

  |Modelo                  |ExtraLarge  |Large       |Medium      |Small        |    Nano   |
  |------------------------|------------|------------|------------|-------------|-----------|
  |**Embarcación**         |11.39±0.00  |11.80±0.00  |11.81±0.00  |11.69±0.00   |11.72±0.00 |
  |**No Embarcación**      |87.62±0.00  |87.75±0.00  |87.78±0.00  |87.71±0.00   |87.78±0.00 |
  |**Falso Negativo**      |0.64±0.00   |0.24±0.00   |0.23±0.00   |0.35±0.00    |0.31±0.00  |
  |**Falso Positivo**      |0.34±0.00   |0.21±0.00   |0.18±0.00   |0.26±0.00    |0.19±0.00  |
  |**Probabilidad media**  |0.99±0.05   |0.99±0.03   |0.99±0.04   |0.99±0.04    |0.99±0.04  |
  |**Precisión**           |97.10±0.00  |98.24±0.00  |98.50±0.00  |97.85±0.00   |98.44±0.00 |
  |**Recall**              |94.67±0.00  |98.03±0.00  |98.08±0.00  |97.12±0.00   |97.39±0.00 |
  |**F1-Score **           |95.87±0.00  |98.13±0.00  |98.29±0.00  |97.49±0.00   |97.91±0.00 |
  |**mAP**                 |94.56±0.00  |97.96±0.00  |98.05±0.00  |97.02±0.00   |97.30±0.00 |

* **640px:**

  |Modelo                  |ExtraLarge  |Large       |Medium      |Small        |    Nano   |
  |------------------------|------------|------------|------------|-------------|-----------|  
  |**Embarcación**         |11.76±0.00  |11.84±0.00  |11.81±0.00  |11.82±0.00  |11.75±0.00  |
  |**No Embarcación**      |87.68±0.00  |87.78±0.00  |87.82±0.00  |87.78±0.00  |87.76±0.00  |
  |**Falso Negativo**      |0.28±0.00   |0.20±0.00   |0.23±0.00   |0.22±0.00   |0.28±0.00   |
  |**Falso Positivo**      |0.28±0.00   |0.18±0.00   |0.15±0.00   |0.18±0.00   |0.20±0.00   |
  |**Probabilidad media**  |0.99±0.03   |1.00±0.03   |1.00±0.03   |1.00±0.03   |1.00±0.03   |
  |**Precisión**           |97.66±0.00  |98.51±0.00  |98.77±0.00  |98.50±0.00  |98.30±0.00  | 
  |**Recall**              |97.71±0.00  |98.35±0.00  |98.08±0.00  |98.19±0.00  |97.66±0.00  |
  |**F1-Score**            |97.68±0.00  |98.43±0.00  |98.42±0.00  |98.35±0.00  |97.98±0.00  |
  |**mAP**                 |97.59±0.00  |98.29±0.00  |98.04±0.00  |98.14±0.00  |97.60±0.00  |

* **416px:**
  
  |Modelo                  |ExtraLarge  |Large       |Medium      |Small        |    Nano   |
  |------------------------|------------|------------|------------|-------------|-----------|  
  |**Embarcación**         |11.86±0.00  |11.77±0.00  |11.49±0.00  |11.44±0.00   |11.70±0.00
  |**No Embarcación**      |87.85±0.00  |87.77±0.00  |87.67±0.00  |87.72±0.00   |87.74±0.00 
  |**Falso Negativo**      |0.18±0.00   |0.27±0.00   |0.55±0.00   |0.60±0.00    |0.34±0.00
  |**Falso Positivo**      |0.12±0.00   |0.19±0.00   |0.29±0.00   |0.24±0.00    |0.22±0.00
  |**Probabilidad media**  |1.00±0.02   |1.00±0.03   |0.99±0.04   |0.99±0.05    |0.99±0.03
  |**Precisión**           |99.04±0.00  |98.39±0.00  |97.50±0.00  |97.91±0.00   |98.12±0.00
  |**Recall**              |98.51±0.00  |97.76±0.00  |95.47±0.00  |95.05±0.00   |97.18±0.00
  |**F1-Score**            |98.77±0.00  |98.08±0.00  |96.47±0.00  |96.46±0.00   |97.64±0.00
  |**mAP**                 |98.46±0.00  |97.66±0.00  |95.32±0.00  |94.95±0.00   |97.09±0.00  

          

## Resolución de los modelos detectores:

* **1056px:**

  |Modelo                  |ExtraLarge  |Large       |Medium      |Small        |    Nano   |
  |------------------------|------------|------------|------------|-------------|-----------|
  |**Embarcación**         |13.40±0.00  |13.29±0.00  |13.53±0.00  |13.50±0.01   |13.14±0.00 |
  |**No Embarcación**      |79.04±0.00  |79.05±0.00  |79.00±0.00  |78.94±0.00   |78.88±0.01 |
  |**Falso Negativo**      |0.10±0.00   |0.14±0.00   |0.13±0.00   |0.09±0.00    |0.12±0.00  |
  |**Falso Positivo**      |7.42±0.01   |7.44±0.00   |7.65±0.00   |7.55±0.01    |7.23±0.01  |
  |**Probabilidad media**  |0.94±0.14   |0.94±0.14   |0.94±0.14   |0.95±0.13    |0.95±0.13  |
  |**IoU media**           |0.52±0.37   |0.52±0.37   |0.52±0.37   |0.52±0.37    |0.52±0.37  |
  |**Precisión**           |64.38±0.00  |64.11±0.00  |63.90±0.00  |64.12±0.00   |64.50±0.00 |
  |**Recall**              |99.23±0.00  |98.97±0.00  |99.03±0.00  |99.36±0.00   |99.13±0.00 |
  |**F1-Score**            |78.09±0.00  |77.82±0.00  |77.67±0.00  |77.94±0.00   |78.15±0.00 |
  |**mAP**                 |75.29±0.00  |75.76±0.00  |76.24±0.00  |73.76±0.00   |75.36±0.00 |

* **832px:**

  |Modelo                  |ExtraLarge  |Large       |Medium      |Small        |    Nano   |
  |------------------------|------------|------------|------------|-------------|-----------|
  |**Embarcación**         |13.21±0.00  |13.02±0.00  |13.27±0.00  |13.54±0.00   |13.28±0.00 |
  |**No Embarcación**      |78.99±0.00  |78.97±0.00  |79.05±0.00  |78.98±0.00   |78.89±0.00 |
  |**Falso Negativo**      |0.11±0.00   |0.12±0.00   |0.14±0.00   |0.09±0.00    |0.15±0.00  |
  |**Falso Positivo**      |7.27±0.00   |7.03±0.00   |7.27±0.00   |7.38±0.00    |7.40±0.00  |
  |**Probabilidad media**  |0.95±0.13   |0.95±0.13   |0.94±0.14   |0.94±0.14    |0.94±0.14  |
  |**IoU media**           |0.52±0.37   |0.53±0.37   |0.52±0.37   |0.52±0.37    |0.52±0.37  |
  |**Precisión**           |64.50±0.00  |64.92±0.00  |64.61±0.00  |64.73±0.00   |64.22±0.00 |
  |**Recall**              |99.18±0.00  |99.12±0.00  |98.97±0.00  |99.32±0.00   |98.88±0.00 |
  |**F1-Score**            |78.16±0.00  |78.46±0.00  |78.18±0.00  |78.38±0.00   |77.87±0.00 |
  |**mAP**                 |74.35±0.00  |76.45±0.00  |77.41±0.00  |75.61±0.00   |75.70±0.00 |

* **640px:**

  |Modelo                  |ExtraLarge  |Large       |Medium      |Small        |    Nano   |
  |------------------------|------------|------------|------------|-------------|-----------|
  |**Embarcación**         |13.49±0.00  |13.06±0.00  |12.93±0.00  |13.05±0.00   |12.91±0.00 |
  |**No Embarcación**      |78.90±0.00  |78.88±0.00  |78.94±0.00  |78.85±0.00   |78.82±0.00 |
  |**Falso Negativo**      |0.18±0.00   |0.08±0.00   |0.12±0.00   |0.10±0.00    |0.12±0.00  |
  |**Falso Positivo**      |7.73±0.00   |6.96±0.00   |6.89±0.00   |7.12±0.00    |7.04±0.00  |
  |**Probabilidad media**  |0.94±0.14   |0.95±0.12   |0.95±0.12   |0.95±0.12    |0.95±0.13  |
  |**IoU media**           |0.51±0.36   |0.54±0.38   |0.53±0.38   |0.53±0.38    |0.53±0.37  |
  |**Precisión**           |63.58±0.00  |65.23±0.00  |65.26±0.00  |64.70±0.00   |64.70±0.00 |
  |**Recall**              |98.65±0.00  |99.39±0.00  |99.07±0.00  |99.21±0.00   |99.07±0.00 |
  |**F1-Score**            |77.32±0.00  |78.77±0.00  |78.68±0.00  |78.32±0.00   |78.28±0.00 |
  |**mAP**                 |74.39±0.00  |77.15±0.00  |77.53±0.00  |77.11±0.00   |77.13±0.00 |

* **416px:**
  
  |Modelo                  |ExtraLarge  |Large       |Medium      |Small        |    Nano   |
  |------------------------|------------|------------|------------|-------------|-----------|
  |**Embarcación**         |12.42±0.00  |12.49±0.00  |12.52±0.00  |12.48±0.00   |12.63±0.00 |
  |**No Embarcación**      |78.90±0.00  |78.83±0.00  |78.78±0.00  |78.80±0.00   |78.72±0.00 |
  |**Falso Negativo**      |0.28±0.00   |0.29±0.00   |0.25±0.00   |0.23±0.00    |0.22±0.00  |
  |**Falso Positivo**      |6.37±0.00   |6.83±0.00   |7.01±0.00   |6.63±0.00    |7.58±0.00  |
  |**Probabilidad media**  |0.95±0.13   |0.95±0.13   |0.95±0.12   |0.95±0.12    |0.95±0.13  |
  |**IoU media**           |0.54±0.37   |0.53±0.37   |0.53±0.37   |0.54±0.37    |0.51±0.37  |
  |**Precisión**           |66.10±0.00  |64.66±0.00  |64.10±0.00  |65.32±0.00   |62.51±0.00 |
  |**Recall**              |97.77±0.00  |97.70±0.00  |98.06±0.00  |98.18±0.00   |98.29±0.00 |
  |**F1-Score**            |78.88±0.00  |77.82±0.00  |77.52±0.00  |78.45±0.00   |76.42±0.00 |
  |**mAP**                 |76.10±0.00  |75.40±0.00  |76.22±0.00  |76.17±0.00   |74.87±0.00 | 

      
## Tiempo de ejecucion de los modelos clasificadores:

* **RTX 4090:** 
  ![Clasificadores_RTX4090](./Images/Tiempos_Clasificacion/Clasificacion-RTX4090.png)
* **RTX A4000:** 
  ![Clasificadores_RTXA4000](./Images/Tiempos_Clasificacion/Clasificacion-RTXA4000.png)
* **Raspberry Pi 4:** 
  ![Clasificadores_RaspberryPi4](./Images/Tiempos_Clasificacion/Clasificacion-RaspberryPi4.png)
* **Raspberry Pi 5:** 
  ![Clasificadores_RaspberryPi5](./Images/Tiempos_Clasificacion/Clasificacion-RaspberryPi5.png)
* **Ryzen 7 9800X3D:** 
  ![Clasificadores_R7900X3D](./Images/Tiempos_Clasificacion/Clasificacion-R79800X3D.png)
* **Intel i7-1186G7:** 
  ![Clasificadores_i7-1186G7](./Images/Tiempos_Clasificacion/Clasificacion-i71186G7.png)
* **Intel i9-11900k:** 
  ![Clasificadores_i9-11900k](./Images/Tiempos_Clasificacion/Clasificacion-i911900k.png)

## Tiempo de ejecucion de los modelos detectores:

* **RTX 4090:** 
  ![Detectores_RTX4090](./Images/Tiempos_Deteccion/Deteccion-RTX4090.png)
* **RTX A4000:** 
  ![Detectores_RTXA4000](./Images/Tiempos_Deteccion/Deteccion-RTXA4000.png)
* **Raspberry Pi 5:** 
  ![Detectores_RaspberryPi5](./Images/Tiempos_Deteccion/Deteccion-RaspberryPi5.png)
* **Ryzen 7 9800X3D:** 
  ![Detectores_R7900X3D](./Images/Tiempos_Deteccion/Deteccion-R79800X3D.png)
* **Intel i7-1186G7:** 
  ![Detectores_1186G7](./Images/Tiempos_Deteccion/Deteccion-i71185G7.png)
* **Intel i9-11900k:** 
  ![Detectores_i9-11900k](./Images/Tiempos_Deteccion/Deteccion-i911900k.png)

<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Extraccion-Caracteristicas">
    <img src="https://img.shields.io/badge/←%20Ir%20a%20Extracción%20de%20Características-EE5310?style=for-the-badge" />
  </a>
</p>
