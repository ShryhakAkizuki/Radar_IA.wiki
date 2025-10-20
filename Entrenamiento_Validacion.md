# Entrenamiento de los modelos de IA
En esta etapa se dispone de un conjunto de datos **limpio**, **clasificado** y **segmentado**, lo que permite proceder con el **entrenamiento de modelos de inteligencia artificial** enfocados en la detección y clasificación de embarcaciones a partir de imágenes de radar.

El proceso se divide en varias subetapas, cada una dedicada a un tipo específico de modelo, con sus respectivos scripts, configuraciones y parámetros de entrenamiento.
Cada subtarea está documentada de forma independiente, incluyendo el procedimiento de entrenamiento, los hiperparámetros utilizados, el tamaño del dataset, los criterios de validación y los resultados obtenidos.

A continuación se listan los modelos entrenados, con enlaces directos a sus descripciones técnicas detalladas:

* [**YoloV11 - Clasificación:**](https://github.com/ShryhakAkizuki/Radar_IA/wiki/Entrenamiento_YOLOV11_Clasificacion) modelo entrenado para diferenciar entre imágenes que contienen embarcaciones y aquellas que no.
* [**YoloV11 - Detección:**](https://github.com/ShryhakAkizuki/Radar_IA/wiki/Entrenamiento_YOLOV11_Deteccion) modelo orientado a la localización espacial de embarcaciones dentro de las imágenes mediante bounding boxes.

# Evaluación de los modelos de IA
Una vez finalizado el entrenamiento, se realizó la evaluación cuantitativa y comparativa de los modelos obtenidos. La evaluación consideró principalmente:

- La precisión y desempeño general de cada modelo sobre el conjunto de validación.
- El tiempo de inferencia promedio en diferentes dispositivos (CPU, GPU y entornos embebidos).
- El análisis de errores (falsos positivos, falsos negativos y detecciones omitidas).

Los resultados consolidados se presentan en las tablas siguientes:

La etapa de evaluacion tuvo en cuenta principalmente los resultados de precision de cada modelo de IA y el tiempo de ejecucion que toma ejecutar estos modelos en diferentes dispositivos a traves de los scripts detallados en las secciones de entrenamiento, por ende los resultados globales que se obtuvieron fueron los siguientes:

-- Insertar tabla de resultados YOLO V11 - Clasificacion

-- Insertar tabla de resultados YOLOV11 - Segmentacion

-- Insertar tiempos de ejecucion YOLOV11 - Clasificacion

-- Insertar tiempos de ejecucion YOLOV11 - Segmentacion

<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Extraccion-Caracteristicas">
    <img src="https://img.shields.io/badge/←%20Ir%20a%20Extracción%20de%20Características-EE5310?style=for-the-badge" />
  </a>
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Entrenamiento_YOLOV11_Clasificacion">
    <img src="https://img.shields.io/badge/Ir%20a%20YoloV11%20--%20Clasificación%20→-blue?style=for-the-badge" />
  </a>
</p>
