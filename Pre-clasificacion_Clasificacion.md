# Clasificación manual de imágenes de embarcaciones

Debido al gran volumen de imágenes extraídas de los correos provenientes del radar, es necesario filtrar aquellas que realmente contienen embarcaciones.
Por esta razón, se realiza un proceso de clasificación manual para dividir el dataset en tres categorías principales:

- **Embarcación (1)**: imágenes que presentan una o más embarcaciones.
- **No embarcación (0)**: Imágenes sin embarcaciones.

Dado que no existen modelos de clasificación preentrenados específicos para este tipo de imágenes radar, se optó por desarrollar un script en Python que permita realizar la clasificación de manera manual y asistida.

## Clasificación manual

El proceso de clasificación se implementó mediante un script en Python, utilizando las siguientes librerías:

- **`csv`**: permite la lectura y escritura de archivos CSV, facilitando el manejo de los registros asociados a las imágenes.
- **`cv2`(OpenCV)**: proporciona las herramientas necesarias para la visualización y manipulación de imágenes.

### Función de clasificación manual
La función `Manual_Clasification(path: str) -> int` se encarga de abrir una ventana con la imagen indicada por la ruta `path` y esperar la interacción del usuario, su funcionamiento es el siguiente:

- Muestra la imagen en una ventana emergente titulada “Detecciones Radar”.
- Espera a que el usuario presione una tecla:
  - Si se presiona la tecla `"y"`, la imagen se clasifica con el valor **1** (presencia de embarcación).
  - Si se presiona cualquier otra tecla, se clasifica con el valor **0** (ausencia de embarcación).
- Devuelve el valor correspondiente para su registro en el archivo CSV.

Esta función facilita una rápida inspección visual y registro binario de cada imagen.

### Estructura principal del script

En el bloque principal if __name__ == "__main__":, el script realiza las siguientes operaciones:

- **Lectura del archivo CSV fuente** (`Registros.csv`), que contiene la información base de las imágenes extraídas del correo.
- **Creación del archivo CSV de salida** (`Registros_Clasificados.csv`), donde se almacenan los resultados de la clasificación agregando una nueva columna denominada `Main_Label`.
- **Recorrido de los registros:**
  - Para cada fila, si la imagen existe (`Image_Name ≠ "N/A"`), se construye su ruta y se pasa a la función `Manual_Clasification`.
  - El resultado (1 o 0) se guarda en la nueva columna `Main_Label`.
  - Si la imagen no está disponible, se asigna un valor por defecto de `-1`.
- **Escritura de los resultados** en el nuevo archivo CSV.

Este procedimiento se aplicó a aproximadamente 15 500 imágenes, permitiendo obtener un dataset limpio y organizado para fases posteriores de entrenamiento y validación de modelos de detección automática. El diagrama que resume el flujo del script es el siguiente:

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

Una vez completada la clasificación manual del dataset, se decidió entrenar un modelo de clasificación basado en **YOLOv11** (`yolo11n-cls`) con el objetivo de utilizarlo como **filtro automático**, reduciendo así la cantidad de imágenes que deben verificarse manualmente en futuras iteraciones del proceso.

El proceso de entrenamiento se implementó en Python utilizando las siguientes librerías:

- **`csv`**: lectura y escritura de archivos CSV, útil para procesar los registros de imágenes y etiquetas.
- **`os`**: manejo de rutas y directorios del sistema operativo.
- **`random`**: generación de números aleatorios, empleada para desordenar el dataset y mejorar la distribución del entrenamiento.
- **`shutil`**: operaciones de copiado y movimiento de archivos entre directorios.
- **`cv2`(OpenCV)**: visualización y manipulación de imágenes (usada en etapas previas).
- **`ultralytics`**: contiene las implementaciones de los modelos YOLO, incluyendo las variantes de clasificación, detección y segmentación.

### Función de copia de imágenes

Para entrenar YOLOv11, las imágenes deben organizarse en una estructura de directorios específica.
Con este fin, se implementó la función `copiar(path, imagenes, subset)`, la cual recibe como parámetros:

- **`path`**: ruta base donde se encuentra o creará la carpeta Dataset.
- **`imagenes`**: lista de tuplas con la forma (ruta_imagen, etiqueta).
- **`subset`**: indica si las imágenes pertenecen al conjunto de entrenamiento (train) o validación (val).

Por cada imagen de la lista:
1. Se obtiene su extensión (por ejemplo `.jpg`, `.jpeg`, `.png`).

2. Se genera un nuevo nombre con el formato: `img_{subset}_{label}_{i}.{ext}` donde `subset` indica el conjunto, `label` es la etiqueta (0 o 1) y `i` el índice del archivo.

3. Se copia la imagen a la carpeta correspondiente dentro de la jerarquía del dataset.

### Función de entrenamiento

La función `YOLO_Training(path, results_name)` ejecuta el entrenamiento del modelo YOLO de clasificación.
Los parámetros principales del proceso son:

- **`data`**: ruta al dataset que contiene las carpetas `train/` y `val/`.
- **`epochs`**: número de iteraciones completas del entrenamiento (50 por defecto).
- **`imgsz`**: tamaño al que se redimensionan las imágenes (640 px recomendado).
- **`batch`**: cantidad de imágenes procesadas simultáneamente por iteración.
- **`project`**: carpeta donde se almacenan los resultados (`runs`).
- **`name`**: nombre del experimento o del modelo resultante.

La función carga el modelo base `yolo11n-cls.pt` y ejecuta el entrenamiento sobre las imágenes previamente organizadas.

### Estructura principal del script
Dentro del bloque `if __name__ == "__main__"`:, se define el flujo principal de ejecución del script:

1. **Definición de parámetros iniciales:**
    - Ruta del archivo CSV con las clasificaciones manuales.
    - Ruta de salida donde se construirá el dataset y se almacenarán los resultados.
    - Porcentaje de partición para entrenamiento y validación (por defecto 80% / 20%).

2. **Creación de la estructura del dataset:** Si la carpeta Dataset no existe, se generan las subcarpetas requeridas para los conjuntos train y val, cada una con las categorías 0 y 1, obteniendose la siguiente estructura:

      ``` powershell
      dataset/
      ├── train/
      │   ├── 0/
      │   └── 1/
      └── val/
          ├── 0/
          └── 1/
      ```
3. **Lectura del archivo CSV:** Se recorren las filas del archivo, recopilando en una lista las imágenes válidas con sus rutas y etiquetas (`Main_Label` = 0 o 1).

4. **Aleatorización y división:** La lista se mezcla aleatoriamente con `random.shuffle()` y se divide en los conjuntos de entrenamiento y validación según la proporción definida.

5. **Copia de las imágenes:** Se invoca la función `copiar()` para almacenar las imágenes en sus respectivas carpetas de `train` y `val`, obteniendo la siguiente estructura de dataset:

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

6. **Entrenamiento del modelo:** Finalmente, se llama a `YOLO_Training()` para iniciar el proceso de entrenamiento con el modelo `yolo11n-cls.pt`.

El diagrama que resume el flujo del script es el siguiente:

```mermaid
  flowchart LR
    A[CSV Clasificado] --> B[Lectura del CSV]
    B --> C[Aleatorizar lista de imágenes]
    C --> D[Separar en train y val]
    D --> E[Copiar imágenes a Dataset/]
    E --> F[Entrenamiento del modelo]
    F --> G[Resultados en runs/Modelo_Entrenado]

```

## Clasificación asistida

Tras el entrenamiento del modelo de **clasificación YOLOv11**, se cuenta con una red capaz de identificar imágenes que contienen embarcaciones. Sin embargo, dado que el modelo fue entrenado con un primer dataset etiquetado manualmente, es probable que presente **errores de clasificación** (falsos positivos o negativos) producto de imprecisiones humanas.

Por esta razón, este modelo no se considera definitivo, sino que se emplea como un **filtro de asistencia** para reducir la carga manual, descartando automáticamente las imágenes irrelevantes y priorizando aquellas que podrían contener información útil.

El proceso de clasificación asistida se implementó en Python utilizando las siguientes librerías:

- **`csv`**: lectura y escritura de archivos CSV, útil para procesar los registros de imágenes y etiquetas.
- **`cv2`(OpenCV)**: visualización y manipulación de imágenes (usada en etapas previas).
- **`ultralytics`**: proporciona las implementaciones del modelo YOLO, incluyendo su variante de clasificación `(YOLOv11n-cls)`.

### Función de clasificación asistida

La función `Asisted_Clasification(path, model_path)` recibe la **ruta de una imagen** y la **ruta del modelo YOLO** entrenado, y realiza los siguientes pasos:


1. **Carga del modelo** YOLOv11 en la CPU.

2. **Predicción** de la clase de la imagen (0: No embarcación, 1: Embarcación).

3. **Aplicación de un filtro condicional**, diseñado para mostrar solo aquellas imágenes con predicciones inciertas o potencialmente relevantes.

    - Se muestran las imágenes clasificadas como **“1” (Embarcación)** con una **confianza > 50%**, o
    - Clasificadas como **“0” (No embarcación)** con una **confianza < 60%**.

    Este filtro permite:

    - Revisar nuevamente las imágenes marcadas como embarcaciones por el modelo (incluso posibles falsos positivos).
    - Identificar imágenes que el modelo considera “no embarcación”, pero con baja confianza (posibles falsos negativos).

    Cuando una imagen cumple el filtro, se muestra con el resultado de la predicción y el nivel de confianza superpuesto sobre la imagen. El usuario puede entonces confirmar manualmente:

    - Presionando la tecla y → 1 (Embarcación)
    - Presionando cualquier otra tecla → 0 (No embarcación)
    
    Si la imagen no **cumple el filtro**, la función devuelve -1, indicando que no requiere revisión manual.

### Estructura principal del script

En el bloque principal `if __name__ == "__main__":`, el script ejecuta el siguiente flujo:

1. **Definición de variables iniciales:** 
    - `csv_path`: ruta del archivo CSV base (`Registros_Clasificados.csv`), que contiene la información de las imágenes y su clasificación manual inicial.
    - `model_path`: ruta del modelo YOLOv11 previamente entrenado (`Asisted_Clasification.pt`).

2. **Lectura y escritura de archivos CSV:** 
    - Se abre el archivo de entrada en modo lectura y se crea un nuevo archivo CSV de salida (`Registros_Clasificados_Asistido.csv`).
    - Se mantienen las mismas columnas del archivo original actualizando el campo Main_Label.

3. **Clasificación asistida:** 
    - Para cada registro del CSV, si la imagen existe (`Image_Name ≠ "N/A"`), se construye su ruta completa.
    - La imagen se pasa a la función `Asisted_Clasification()` junto con el modelo.
    - Si el resultado de la función es distinto de `-1` (es decir, se revisó manualmente), se **sobrescribe el valor** de `Main_Label` con el nuevo resultado (`1` o `0`).
    - Si el resultado es `-1`, se conserva la clasificación original.

4. **Escritura de resultados:** Cada fila procesada se escribe en el nuevo archivo `Registros_Clasificados_Asistido.csv`.

Este procedimiento se aplicó a aproximadamente 15 500 imágenes, de las cuales solo unas 1 800 requirieron revisión manual tras aplicar el filtro del modelo, esto permitió reducir significativamente el tiempo de validación y mejorar la consistencia del dataset final. El diagrama que resume el flujo del script es el siguiente:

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

A continuación se muestran algunos ejemplos de imágenes evaluadas durante la **clasificación asistida**, donde se pueden observar los valores de **predicción** y **confianza** generados por el modelo YOLOv11.

![Verdadero Positivo](./Images/Clasificacion_Asistida_True_Positive.png)

![Verdadero Negativo](./Images/Clasificacion_Asistida_True_Negative.png)

![Falso Positivo](./Images/Clasificacion_Asistida_False_Positive.png)

![Falso Negativo](./Images/Clasificacion_Asistida_False_Negative.png)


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

