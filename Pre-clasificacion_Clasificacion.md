# Clasificación de embarcaciones

Debido al gran volumen de imágenes extraídas de los correos de radar, es importante filtrar aquellas que efectivamente contienen embarcaciones. Por tanto, se hace necesario clasificar el dataset de imágenes en dos grandes grupos:

- **Embarcación**: Imágenes que contienen una o más embarcaciones.
- **No embarcación**: Imágenes sin embarcaciones o irrelevantes.

Dado que es difícil encontrar modelos de clasificación preentrenados para este tipo de imágenes, se optó por realizar una clasificación manual del dataset.

## Clasificación manual

La clasificación manual se realizó a partir de un script en Python que recorre el archivo CSV generado previamente, el cual contiene las detecciones de embarcaciones. A través de este script, se visualizan todas las imágenes del dataset mediante una ventana de OpenCV. El usuario puede presionar:

- `"y"` para clasificar la imagen como **"1" (Embarcación)**
- Cualquier otra tecla para clasificarla como **"0" (No embarcación)**

Los resultados se almacenan en un nuevo archivo CSV. El siguiente diagrama ilustra este proceso:

```mermaid
flowchart LR
    A[CSV de detecciones] --> B[Recorrer CSV]
    B --> C[Visualizar imagen]
    C --> D{¿Embarcación?}
    D -- "Sí" --> E[Guardar como 1]
    D -- "No" --> F[Guardar como 0]
    E --> G[Guardar en nuevo CSV]
    F --> G
    G --> B
``` 

## Entrenamiento del modelo de clasificación con YOLOv11

Con el CSV ya etiquetado, se cuenta con la información necesaria para entrenar un modelo de clasificación de embarcaciones utilizando YOLOv11. Para ello:

**1.** Se analiza el archivo CSV para extraer la ruta de las imágenes y sus etiquetas.

**2.** Se mezcla la lista de forma aleatoria para evitar sesgos.

**3.** Se divide el dataset en dos partes: entrenamiento y validación, procurando una distribución balanceada entre clases.

Dado que YOLOv11 requiere una estructura específica de carpetas, se organizó el dataset como se muestra a continuación:

``` powershell
dataset/
├── train/
│   ├── 0/
│   │   ├── img_train_0_0.jpg
│   │   ├── img_train_0_1.jpg
│   │   └── ...
│   └── 1/
│       ├── img_train_1_0.jpg
│       ├── img_train_1_1.jpg
│       └── ...
└── val/
    ├── 0/
    │   ├── img_val_0_0.jpg
    │   ├── img_val_0_1.jpg
    │   └── ...
    └── 1/
        ├── img_val_1_0.jpg
        ├── img_val_1_1.jpg
        └── ...
```
Una vez configurado, se entrena el modelo **YOLOv11 nano para clasificación** (`yolo11n-cls.pt`) apuntando al directorio raíz del dataset.

## Clasificación asistida

Con el modelo entrenado, se implementó un script para realizar una clasificación asistida. Este recorre las imágenes del último archivo CSV generado y utiliza el modelo para predecir si la imagen contiene una embarcación.

Si el modelo predice:

- `"1" (Embarcación)` con **confianza > 50%**, o
- `"0" (No embarcación)` con **confianza < 60%**,

entonces la imagen se muestra y se solicita confirmación manual. El usuario puede:

- Presionar `"y"` para confirmar como **"1" (Embarcación)**
- Presionar otra tecla para marcar como **"0" (No embarcación)**

Esta clasificación se guarda en un nuevo archivo CSV. Las detecciones que no requieren intervención se copian directamente del archivo original. De esta forma, el modelo actúa como un asistente que ayuda a:

- Confirmar las detecciones
- Detectar errores
- Encontrar embarcaciones no etiquetadas previamente

El siguiente diagrama resume el proceso:

```mermaid
flowchart LR
    A[CSV de detecciones] --> B[Recorrer CSV]
    B --> C[Prediccion del modelo]
    C --> D{¿Predicción 1 con confianza > 50%? <br> o <br> ¿Predicción 0 con confianza < 60%?}
    D --  "Sí" --> E[Visualizar imagen]
    E --> H{¿Embarcacion?}
    D -- "No " --> G[Copiar detección original]
    H -- "Sí" --> J[Guardar como 1]
    H -- "No" --> K[Guardar como 0]
    J --> L[Guardar en nuevo CSV]
    K --> L
    G --> L
    L --> B
```
## Verificación de cambios

Dado que el proceso sigue involucrando intervención manual y una gran cantidad de datos, es esperable que aún se cometan errores. Por ello, se implementó un script adicional que compara el archivo CSV original con el generado por la clasificación asistida.

Este script:

- Recorre ambos archivos
- Identifica diferencias en las etiquetas
- Muestra la imagen correspondiente al usuario

El usuario puede presionar:

- `"y"` para confirmar como **"1" (Embarcación)**
- Otra tecla para confirmar como **"0" (No embarcación)**

El resultado se guarda en el archivo original, permitiendo corregir errores y asegurar la calidad final del dataset.

<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Pre-clasificacion">
    <img src="https://img.shields.io/badge/←%20Ir%20a%20Pre--Clasificación-EE5310?style=for-the-badge" />
  </a>
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Pre-clasificacion_Segmentacion">
    <img src="https://img.shields.io/badge/Ir%20a%20Segmentación%20→-blue?style=for-the-badge" />
  </a>
</p>

