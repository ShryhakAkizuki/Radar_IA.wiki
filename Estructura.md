# Estructura/Arquitectura

El objetivo principal de este repositorio es facilitar la clasificación y análisis de información contenida en correos electrónicos, particularmente imágenes capturadas por radar sobre el río Amazonas, con el fin de identificar la presencia de embarcaciones.

Dado el gran volumen de datos y la limitada capacidad de procesamiento en tiempo real mediante la API de Gmail, se propone una arquitectura dividida en cuatro etapas principales:

## 1. Extracción de datos
La primera etapa consiste en la **extracción automática de información desde los correos electrónicos**. Esta incluye tanto las **imágenes adjuntas** como los **parámetros de detección** contenidos en el cuerpo del correo. Para optimizar el procesamiento, los datos se almacenan localmente en una estructura de carpetas organizada por fecha y remitente.

Además, se genera un **archivo CSV** que consolida la información de cada correo, incluyendo las rutas de las imágenes adjuntas y los parámetros asociados a las detecciones. Este archivo servirá como base para las etapas posteriores de clasificación y segmentación.

## 2. Preclasificación y segmentación asistida

En esta etapa se busca **identificar la presencia o ausencia de embarcaciones** en las imágenes. Dado que no existen modelos preentrenados adaptados al contexto fluvial del Amazonas, se realiza inicialmente una **clasificación manual** de las imágenes en dos categorías: "Embarcación" y "No embarcación".

Con base en esta clasificación inicial, se entrena un modelo de IA que permite realizar la **clasificación asistida** del resto del dataset. Posteriormente, se auditan los cambios para corregir errores y consolidar un conjunto confiable de imágenes etiquetadas.

De manera paralela, se implementa un proceso de **segmentación manual** donde el usuario puede dibujar rectángulos sobre las embarcaciones detectadas. Estos datos se transforman al formato requerido por modelos de detección como YOLO. Nuevamente, se entrena un modelo para realizar la **segmentación asistida**, que ayuda a:

- Detectar posibles embarcaciones omitidas.
- Corregir falsos positivos.
- Refinar la calidad general del dataset.

El resultado de esta etapa es una base de datos robusta con las rutas de las imágenes, su clasificación binaria y las coordenadas de segmentación de posibles embarcaciones.

## 3. Extracción de características

Con el dataset curado, se procede a la extracción de características adicionales a partir de las imágenes. Esta etapa no se basa en los metadatos de los correos, sino en el contenido visual, e incluye métricas como:

 <h1>Por definir.</h1>

## 4. Entrenamiento y evaluación de modelos

Finalmente, se entrena una serie de **modelos de inteligencia artificial** utilizando la información extraída en las etapas anteriores. Estos modelos se evalúan según su:

- Precisión y recall en la detección de embarcaciones.
- Rendimiento computacional.

Esto permitirá identificar el modelo más adecuado para su implementación en un entorno de producción, optimizando así la clasificación y análisis de las imágenes capturadas por radar.

## Esquema general

```mermaid
graph LR;
    A(Extracción de datos) ---> B(Preclasificación y<br> segmentación asistida);
    B --> C(Extracción de Características);
    C --> D(Entrenamiento y evaluación de modelos);
```


<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki">
    <img src="https://img.shields.io/badge/←%20Ir%20a%20home-EE5310?style=for-the-badge" />
  </a>
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/prerequisitos">
    <img src="https://img.shields.io/badge/Ir%20a%20pre--requisitos%20→-blue?style=for-the-badge" />
  </a>
</p>