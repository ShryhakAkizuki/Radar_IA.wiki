# Caracteristicas de interes por cada detección

Durante la etapa de tabulación de la información contenida en los correos electrónicos de detección, se identificaron una serie de características asociadas a cada evento. Entre estas, destacan dos métricas particularmente relevantes para el análisis de el comportamiento de las embarcaciones:

Duración de la detección: Tiempo durante el cual la embarcación fue detectada dentro del área monitoreada.

Velocidad de la embarcación: Velocidad estimada en el momento de la detección.

Si bien estos atributos aportan información valiosa, resultan insuficientes para entrenar un modelo de inteligencia artificial capaz de distinguir entre detecciones reales (embarcaciones) y falsas alarmas (objetos irrelevantes o vacíos). Por esta razón, se plantea la necesidad de extraer características adicionales directamente desde las imágenes adjuntas a cada detección, con el objetivo de construir un conjunto de datos más robusto y representativo.

Para ello, se propone realizar un análisis manual de las imágenes con la asistencia de una herramienta de inteligencia artificial que facilite la identificación de embarcaciones y la extracción de características relevantes. Este proceso permitirá generar un **dataset** que no solo contenga las métricas mencionadas, sino también atributos visuales que puedan ser utilizados para entrenar modelos de aprendizaje automático.

## Proceso de preclasificación

El proceso se divide en dos grandes fases: clasificación y segmentación, cada una con etapas manuales, de entrenamiento y revisión asistida. A continuación, se detalla el flujo general:
```mermaid
flowchart LR
  %% Fase de Clasificación
  subgraph Clasificación de imágenes
    A[Clasificación manual]
    B[Entrenamiento YoloV11<br>clasificación]
    C[Clasificación asistida]
    D[Revisión de diferencias<br>entre clasificación <br>manual y asistida]
    
    A --> B
    A --> C
    B --> C
    C --> D
  end

  %% Fase de Segmentación
  subgraph Segmentación de embarcaciones
    E[Segmentación manual]
    F[Entrenamiento YoloV11<br>- detección]
    G[Segmentación asistida]
    H[Revisión de diferencias<br>entre segmentaciones]

    D --> E
    E --> F
    E --> G
    F --> G
    G --> H
  end
```
### **Clasificación de embarcaciones**: 

Dado el gran volumen de imágenes, es fundamental filtrar aquellas que efectivamente contienen embarcaciones. Para ello, se realizó inicialmente una clasificación manual del dataset, utilizando dos etiquetas básicas:

- **Embarcación**: Imágenes que contienen una o más embarcaciones.
- **No embarcación**: Imágenes sin embarcaciones o irrelevantes.

Con este conjunto de imágenes etiquetadas, se entrenó un modelo de clasificación basado en YoloV11 (versión nano, `yolo11n-cls.pt`). Este modelo se utilizó para reclasificar manualmente el dataset, descartando imágenes sin embarcaciones o con baja probabilidad de contenerlas según el modelo. Este proceso permite:

- Reducir el volumen de imágenes irrelevantes.
- Detectar posibles errores en la clasificación manual.
- Enfocar el análisis en las imágenes más representativas.

Para entrar en mas detalle sobre el proceso de clasificación, se puede consultar la sección de [Clasificación de embarcaciones](https://github.com/ShryhakAkizuki/Radar_IA/wiki/Pre-clasificacion_Clasificacion).

### **Segmentación de embarcaciones**: 

Una vez filtradas las imágenes con embarcaciones, se procede a su segmentación manual utilizando bounding boxes, a través de una interfaz desarrollada en OpenCV. Las imágenes segmentadas manualmente se usan para entrenar un modelo de detección YoloV11 (versión nano,`yolo11n.pt`).

Con el modelo entrenado, se realiza una revisión asistida sobre todo el conjunto de imágenes, permitiendo:

- Identificar imágenes con embarcaciones que no fueron segmentadas inicialmente.
- Detectar embarcaciones en imágenes clasificadas previamente como “No embarcación”.
- Corregir errores en la segmentación manual.
- Eliminar imágenes sin segmentos válidos según el modelo.

Este proceso mejora significativamente la calidad del dataset final, al enfocarse en imágenes realmente útiles para el entrenamiento de modelos. Para entrar en mas detalle sobre el proceso de segmentación, se puede consultar la sección de [Segmentación de embarcaciones](https://github.com/ShryhakAkizuki/Radar_IA/wiki/Pre-clasificacion_Segmentacion).

<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Tabla_Detecciones_CSV">
    <img src="https://img.shields.io/badge/←%20Ir%20a%20Tabla%20de%20detecciones%20--%20CSV-EE5310?style=for-the-badge" />
  </a>
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Pre-clasificacion_Clasificacion">
    <img src="https://img.shields.io/badge/Ir%20a%20Clasificación%20→-blue?style=for-the-badge" />
  </a>
</p>





