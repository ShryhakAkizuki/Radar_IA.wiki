# Segmentación de embarcaciones

Una vez clasificadas las imágenes en dos grandes grupos (Embarcación y No embarcación), se procede a la segmentación de las embarcaciones. Este proceso es crucial para entrenar modelos de detección de objetos, ya que permite identificar y delimitar las zonas donde se encuentran las embarcaciones dentro de cada imagen.

## Segmentación manual

La segmentación manual se realizó mediante un script en Python que recorre el archivo CSV generado previamente. Este script solo considera las detecciones clasificadas como `"1"` (Embarcación).

Las imágenes son mostradas al usuario a través de una interfaz de OpenCV que permite dibujar múltiples rectángulos con el mouse, delimitando las embarcaciones presentes. Durante la edición:

- Se puede presionar la tecla `"r"` para borrar la segmentación y volver a empezar.
- Se puede presionar la tecla `"s"` para guardar la segmentación actual.

Cada rectángulo se almacena como una tupla de coordenadas (x1, y1, x2, y2), representando esquinas opuestas. Sin embargo, para entrenar un modelo de detección con YOLO, es necesario convertir estos datos al formato estándar de etiquetas:

``` powershell
[class_id, x_center, y_center, width, height]
```
Para ello, se implementó una función de conversión de coordenadas.

Una vez obtenidas las segmentaciones, se almacenan en un archivo CSV junto con la ruta de la imagen correspondiente. Si una imagen no contiene ninguna segmentación, se considera que no hay embarcación, y se actualiza su etiqueta a `"0"` (No embarcación).

El proceso se resume en el siguiente diagrama:

```mermaid
flowchart LR
    A[CSV de clasificacion] --> B[Recorrer CSV]
    B --> C[Visualizar imagen]
    C --> D{¿Embarcación?}
    D -- "Sí" --> E[Segmentar embarcación]
    D -- "No" --> F[lista vacía <br> Guardar como 0]
    E --> G[Transformar al formato <br> YOLO]
    G --> H[Guardar segmentación]
    F --> H
    H --> B
```

## Entrenamiento del modelo de deteccion de YoloV11

Con el archivo CSV que contiene las segmentaciones, se entrena un modelo de detección de objetos utilizando **YOLOv11**.

A diferencia del entrenamiento en la etapa de clasificación, aquí se utilizan las segmentaciones en lugar de etiquetas de clase. Se construye una jerarquía de carpetas compatible con el formato que requiere YOLOv11, como se muestra a continuación:

``` powershell
dataset/
├── images/
│   ├── train/
│   │   ├── img_train_0_0.jpg
│   │   ├── img_train_0_1.jpg
│   │   ├── img_train_1_0.jpg
│   │   ├── img_train_1_1.jpg
│   │   └── ...
│   └── val/
│   │   ├── img_val_0_0.jpg
│   │   ├── img_val_0_1.jpg
│   │   ├── img_val_1_0.jpg
│   │   ├── img_val_1_1.jpg
│       └── ...
└── label/
    ├── train/
    │   ├── img_train_0_0.txt
    │   ├── img_train_0_1.txt
    │   ├── img_train_1_0.txt
    │   ├── img_train_1_1.txt
    │   └── ...
    └── val/
        ├── img_val_0_0.txt
        ├── img_val_0_1.txt
        ├── img_val_1_0.txt
        ├── img_val_1_1.txt
        └── ...
```

Cada imagen debe tener un archivo `.txt` con el mismo nombre, que contiene las etiquetas YOLO de las embarcaciones segmentadas. Además, se requiere un archivo `database.yaml`, que define:

- Las rutas de las imágenes y etiquetas
- El número de clases
- Los nombres de las clases

Una vez configurado, se inicia el entrenamiento utilizando el modelo `yolo11n.pt` (YOLOv11 nano).

## Segmentación asistida

Después de entrenar el modelo de detección, se implementó un script para realizar una **segmentación asistida**.

Este script recorre todas las imágenes del archivo CSV más reciente y utiliza el modelo entrenado para detectar embarcaciones. Si el modelo:

- **Detecta embarcaciones**, o
- **Existe una segmentación previa**

La imagen es visualizada, y el usuario puede revisar, modificar o corregir las segmentaciones. Durante esta etapa:

- `"s"` guarda la segmentación actual
- `"r"` borra las segmentaciones y reinicia el proceso en esa imagen

Esto permite:

- Corregir errores de segmentación manual
- Verificar resultados del modelo
- Incluir imágenes omitidas previamente
- Mejorar la calidad general del dataset

El proceso se resume en el siguiente diagrama:

```mermaid
flowchart LR
    A[CSV de detecciones] --> B[Recorrer CSV]
    B --> C[Prediccion del modelo]
    C --> D{¿Existe una segmentacion previa? <br> o <br> ¿Hay detecciones del modelo?}
    D --  "Sí" --> E[Visualizar imagen <br> y dibujar segmentaciones]
    E --> H{¿Embarcacion?}
    H -- "Sí" --> J[Segmentar embarcación]
    H -- "No" --> K[lista vacía <br> Guardar como 0]
    J --> L[Transformar al formato <br>YOLO]
    L --> M[Guardar segmentación]
    K --> M
    M --> B
    D -- "No" --> K
```

## Verificacion de cambios

Tal como en el proceso de clasificación, es probable cometer errores durante la segmentación asistida. Para solucionarlo, se implementó un script de **verificación de cambios**, que compara:

- El archivo CSV original
- El archivo CSV generado por la segmentación asistida

Este script recorre ambos archivos, y si detecta cambios en las etiquetas o coordenadas, muestra la imagen correspondiente y permite al usuario ajustar los segmentos. Así se asegura que el dataset final sea lo más preciso posible.

<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Pre-clasificacion_Clasificacion">
    <img src="https://img.shields.io/badge/←%20Ir%20a%20Clasificación-EE5310?style=for-the-badge" />
  </a>
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Extraccion-Caracteristicas">
    <img src="https://img.shields.io/badge/Ir%20a%20Extracción%20de%20Características%20→-blue?style=for-the-badge" />
  </a>
</p>
