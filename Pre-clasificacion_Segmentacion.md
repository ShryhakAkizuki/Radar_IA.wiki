# Segmentación de embarcaciones

En esta etapa del proceso, ya se dispone de un conjunto considerable de datos **clasificados manual** y **asistidamente**, lo que permite avanzar hacia un nivel más detallado de análisis: la **segmentación**.

Las herramientas de inteligencia artificial de **Ultralytics** (particularmente las basadas en YOLO) no solo permiten clasificar imágenes, sino también **segmentar objetos** mediante la delimitación de cajas o máscaras que indican la ubicación exacta de los elementos detectados. Además, existen otras arquitecturas de segmentación que podrían emplearse en etapas posteriores del proyecto.

El objetivo de esta fase es realizar una **segmentación básica de embarcaciones** para disponer de anotaciones espaciales que sirvan en el **entrenamiento futuro** de un modelo de detección o segmentación más preciso. Para ello, se adopta el formato de anotación YOLO en su representación XYWH, cuya estructura se define de la siguiente manera:

``` powershell
[class_id, x_center, y_center, width, height]
```

Donde:

- **`class_id`** indica la clase del objeto (en este caso, embarcación).
- **`x_center`** y **`y_center`** representan las coordenadas del centro de la caja delimitadora.
- **`width`** y **`height`** corresponden al ancho y alto de dicha caja, respectivamente.

Dado que el modelo busca especializarse en un contexto muy particular (imágenes radar con embarcaciones), el primer paso consiste en **realizar una segmentación manual** de las áreas que contienen embarcaciones. Este proceso proporcionará las etiquetas base necesarias para futuros **entrenamientos** supervisados y para la **validación de modelos de segmentación automática**.

## Segmentación manual

Tras finalizar la etapa de clasificación, se implementó un proceso de **segmentación manual** con el propósito de identificar de forma precisa la posición de las embarcaciones dentro de las imágenes clasificadas como positivas. Este procedimiento se realizó mediante un script en **Python**, utilizando las siguientes librerías:

- **`csv`**: facilita la lectura y escritura de archivos CSV, permitiendo gestionar los registros asociados a las imágenes.
- **`cv2`(OpenCV)**: proporciona las herramientas necesarias para la visualización, manejo y captura de eventos en imágenes.
- **`typing`**: utilizada para la definición de tipos y anotaciones en las funciones y clases, mejorando la legibilidad del código.

### Clase `BoxDrawer`

Dado que la segmentación requiere una interacción gráfica más avanzada con las imágenes, se diseñó la clase `BoxDrawer`, encargada de gestionar la interfaz de dibujo, los eventos del mouse y teclado, y el almacenamiento de los segmentos generados.

#### Inicialización de la clase (`__init__`)
El constructor recibe como argumentos la ruta de la imagen y su etiqueta correspondiente. Durante la inicialización:

- Carga la imagen en memoria mediante OpenCV y almacena sus dimensiones.
- Crea una **copia de respaldo** para restaurar la imagen en caso de reinicio.
- Define variables internas para controlar el estado del dibujo y almacenar los **segmentos** (**bounding boxes**).
- Crea una ventana emergente de OpenCV e inicia el **callback de eventos del mouse**, que permite capturar las coordenadas de los clics.

#### Función de callback (`Draw_Rectangle`)
Esta función se activa automáticamente al producirse eventos del mouse dentro de la ventana de OpenCV. Su funcionamiento es el siguiente:

1. Cuando se **presiona el clic izquierdo**, guarda las coordenadas iniciales del rectángulo y activa el modo de dibujo.

2. Cuando se **suelta el clic izquierdo**, calcula las coordenadas finales y genera un rectángulo a partir de los puntos (x₁, y₁) y (x₂, y₂).

3. El rectángulo se dibuja en la imagen y sus coordenadas se almacenan en una lista interna como una tupla `(x1, y1, x2, y2)`.

De esta forma, el usuario puede dibujar múltiples regiones de interés correspondientes a embarcaciones detectadas.

#### Función de conversión (`Yolo_Format`)

Una vez finalizada la segmentación, esta función convierte las coordenadas almacenadas en formato `(x1, y1, x2, y2)` al formato normalizado de YOLO: `(x_center, y_center, width, height)`.

Cada conjunto de coordenadas se transforma considerando las dimensiones originales de la imagen y se guarda en una lista con el siguiente formato textual:

``` python
f"{self.class_id} {x_center:.6f} {y_center:.6f} {width:.6f} {height:.6f}"
```

Finalmente, retorna una lista de cadenas de texto que representan todos los segmentos dibujados en el formato requerido por YOLO.

#### Función principal (`Manual_Segmentation`)
Esta función gestiona el ciclo de ejecución de la aplicación y mantiene la ventana activa para la interacción del usuario. Durante la ejecución:

- Muestra continuamente la imagen y espera la entrada del teclado.
- Si el usuario presiona la tecla `r`, se restauran la imagen y la lista de segmentos a su estado original (borrando todos los rectángulos).
- Si el usuario presiona la tecla `s`, se cierra la ventana y se devuelve la lista de segmentos en formato YOLO.

#### Método de clase (`ejecutar`)
Para simplificar la utilización de la clase, se define un `@classmethod` denominado `ejecutar`, que combina la creación del objeto y la ejecución del proceso de segmentación en una sola línea:

```python
results = BoxDrawer.ejecutar(Ruta_Image, Label)
```
De esta forma, se optimiza la llamada y se evita instanciar manualmente la clase en cada iteración.

### Estructura principal del script

En el bloque principal `if __name__ == "__main__":`, el script ejecuta las siguientes operaciones:

1. **Apertura de archivos CSV:**
    - Se abre el archivo `Registros_Clasificados_Asistido_Auditados.csv` (entrada), que contiene la información de clasificación asistida.
    - Se crea el archivo `Registros_Segmentados.csv` (salida), donde se almacenarán los segmentos generados.

2. **Inicialización de la interfaz:** Se imprime una guía en consola con las instrucciones de uso:
    - Dibuja con el mouse.
    - Presiona `"s"` para guardar y salir.
    - Presiona `"r"` para reiniciar los segmentos dibujados.

3. **Procesamiento de registros:**
    - Se recorren todas las filas del archivo CSV.
    - Si una imagen existe (`Image_Name ≠ "N/A"`) y está etiquetada como presencia de embarcación (`Main_Label = 1`), se abre la imagen en la interfaz de segmentación.
    - Los segmentos generados se almacenan en una nueva columna `"Segment"`.
    - Si no se dibujan rectángulos, se cambia la etiqueta a **0** (**ausencia de embarcaciones**) y se asigna `"N/A"` en la columna de segmentos.

4. **Escritura del nuevo CSV:** Finalmente, se escriben todas las filas procesadas en el nuevo archivo `Registros_Segmentados.csv`.

El diagrama que resume el flujo del script es el siguiente:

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

A continuación, se presenta un ejemplo del funcionamiento de la interfaz gráfica utilizada para la segmentación manual de embarcaciones:

![Dibujado de segmentos rectangulares](./Images/Pintar_Segmentos.png)

## Entrenamiento del modelo de detección con YOLOv11

Una vez completada la segmentación manual del dataset, se procedió a entrenar un modelo de detección basado en **YOLOv11** (**versión yolo11n**), con el objetivo de **identificar embarcaciones que pudieran haber sido omitidas o mal segmentadas** durante la fase anterior. De esta forma, el modelo sirve como herramienta de auditoría y mejora continua de la calidad del dataset.

El proceso de entrenamiento se implementó en Python utilizando las siguientes librerías:

- **`csv`**: lectura y escritura de archivos CSV, empleada para procesar los registros de imágenes y etiquetas.
- **`os`**: gestión de rutas y directorios del sistema operativo.
- **`random`**: generación de secuencias aleatorias, utilizada para mezclar el dataset y garantizar una distribución equilibrada entre entrenamiento y validación.
- **`shutil`**: operaciones de copiado y movimiento de archivos entre carpetas.
- **`yaml`**: creación del archivo de configuración YAML requerido por YOLO para identificar la estructura del dataset.
- **`ultralytics`**: implementación oficial de los modelos YOLO, incluyendo las variantes de clasificación, detección y segmentación.

### Función de copia de imágenes

Dado que el proceso de preparación del dataset es similar al utilizado en el entrenamiento del modelo clasificador, se **reutilizó la función de copiado** y se adaptó para incluir los **archivos de segmentación** (**bounding boxes**).

Primero, se generan las rutas de destino que contendrán las imágenes y las etiquetas, siguiendo la estructura esperada por YOLO. Por cada imagen registrada, se obtiene su ruta y los segmentos asociados. Si la imagen no contiene segmentos, se asume la etiqueta **0** (**sin embarcación**); en caso contrario, **1** (**con embarcación**).

A partir de estos datos se genera un nombre estándar en el formato:

``` powershell
img_{subset}_{label}_{i}
```
donde:
- `subset` indica el subconjunto (`train` o `val`),
- `label` representa la clase (0 o 1),
- `i` es el índice de iteración.

Este nombre se usa tanto para el archivo de imagen (con extensión `.jpg`, `.jpeg` o `.png`) como para el archivo de etiquetas (extensión `.txt`).
Durante el proceso, la imagen se copia utilizando `shutil.copy2`, y el archivo de etiquetas se crea con los segmentos correspondientes en formato YOLO (una línea por objeto). Si la etiqueta es 0, el archivo se deja vacío.

### Función generadora del archivo YAML

El modelo de detección YOLO requiere un archivo de configuración en formato `YAML`, que describe la estructura del dataset, las rutas de entrenamiento y validación, y las clases definidas.

La función `Generador_Yaml` recibe como argumentos:

- la ruta raíz del dataset
- un diccionario de etiquetas con el formato `{índice: clase}`,
- el nombre del archivo YAML a generar.

El archivo resultante contiene la siguiente estructura general:

``` yaml
path: /ruta/completa/Dataset
train: images/train
val: images/val
names:
  0: sin_embarcacion
  1: embarcacion
```
Este archivo permite que YOLO identifique correctamente la ubicación de las imágenes y etiquetas, así como el significado de cada clase.

### Función de entrenamiento

La función `YOLO_Training` ejecuta el proceso de entrenamiento del modelo YOLO utilizando la implementación oficial de **Ultralytics**. Los parámetros principales del entrenamiento son:

- **`data`**: ruta al archivo YAML generado.
- **`epochs`**: número de iteraciones completas sobre el dataset (por defecto, 50).
- **`imgsz`**: tamaño al que se redimensionan las imágenes (recomendado: 640 px).
- **`batch`**: número de imágenes procesadas simultáneamente por iteración.
- **`project`**: carpeta de salida donde se almacenan los resultados (`runs/`).
- **`name`**: nombre del experimento o modelo resultante.
- **`device`**: especifica el hardware de entrenamiento (`cpu` o `cuda`).
- **`workers`**: número de subprocesos utilizados para la carga de datos.

El modelo base `yolo11n.pt` se carga como punto de partida, y el entrenamiento se realiza sobre las imágenes y etiquetas organizadas en las carpetas correspondientes.

### Estructura principal del script
En el bloque `if __name__ == "__main__":`, se define el flujo de ejecución principal del script:

1. **Definición de variables de entrada:** Se especifican la ruta del archivo CSV (`Registros_Segmentados.csv`), la carpeta de salida del dataset y la proporción de división entre entrenamiento y validación (80%-20%).

2. **Creación de la estructura del dataset:** Si no existe la carpeta `Dataset`, se crea con la siguiente organización:
    ``` powershell
    dataset/
    ├── images/
    │   ├── train/
    │   └── val/
    └── label/
        ├── train/
        └── val/
    ```

3. **Lectura del archivo CSV:** Se leen las rutas de las imágenes y sus segmentos, cuando una imagen contiene información de bounding boxes, se transforma el texto en una lista de cadenas con el formato YOLO (`x_center y_center width height`).

4. **Distribución y copia de archivos:** Se mezclan aleatoriamente todas las imágenes para evitar sesgos en la muestra y se dividen según la proporción establecida. A continuación, se copian las imágenes y etiquetas a sus respectivas carpetas utilizando la función `copiar`, de modo que se obtiene la siguiente estructura del dataset:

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

5. **Generación del archivo YAML:** Se crea un archivo `dataset.yaml` con la estructura necesaria para el entrenamiento.

6. **Entrenamiento del modelo:** Finalmente, se llama a la función `YOLO_Training`, que ejecuta el proceso completo y almacena los resultados en la carpeta `runs/`.

El diagrama que resume el flujo del script es el siguiente:

```mermaid
  flowchart LR
    A[CSV segmentado] --> B[Lectura del CSV]
    B --> C[Conversión de texto a lista de bounding boxes]
    C --> D[Aleatorizar lista de imágenes]
    D --> E[Separar en train y val]
    E --> F[Copia de imágenes y etiquetas]
    F --> G[Generación del archivo dataset.yaml]
    G --> H[Entrenamiento del modelo YOLOv11]
    H --> I[Resultados guardados en runs/]
```

## Segmentación asistida

Una vez finalizado el entrenamiento del modelo de detección **YOLOv11**, se dispone de una red capaz de identificar embarcaciones y sus ubicaciones dentro de las imágenes. Sin embargo, debido a posibles errores humanos cometidos durante la segmentación manual (como omitir embarcaciones o marcar áreas vacías) se implementa una **etapa de segmentación asistida**, en la cual el modelo entrenado apoya al usuario sugiriendo detecciones preliminares.

El objetivo de este proceso es **corregir y refinar las etiquetas manuales** aprovechando la capacidad del modelo para predecir regiones de interés (bounding boxes) con un nivel de confianza asociado.

El proceso de segmentación asistida se implementó en Python utilizando las siguientes librerías principales:

- **`csv`**: para la lectura y escritura de archivos CSV, que contienen los registros de las imágenes y sus etiquetas.
- **`cv2`(OpenCV)**: permite la visualización y manipulación de las imágenes, así como la creación de la interfaz interactiva de segmentación.
- **`typing`**: empleada para definir anotaciones de tipo en funciones y clases, mejorando la legibilidad y mantenibilidad del código.
- **`ultralytics`**: proporciona las implementaciones de los modelos YOLO, incluida la versión utilizada (`YOLOv11n`) para realizar inferencias sobre las imágenes.

### Clase `BoxDrawer`
El proceso asistido reutiliza la clase `BoxDrawer`, previamente diseñada para la **segmentación manual**, con modificaciones enfocadas en integrar el modelo de detección.

El **constructor** de la clase (`__init__`) inicializa las variables principales y amplía su funcionalidad de la siguiente forma:

1. **Carga de segmentos previos:** Se recibe el campo de segmentos (obtenido del CSV) y, si contiene datos válidos, estos se transforman del formato YOLO normalizado (`x_center, y_center, width, height`) al formato absoluto (`x1, y1, x2, y2`) mediante la función `Cords_Transform`. Estos segmentos representan las anotaciones previas y se almacenan internamente en la lista de segmentos de la clase.

2. **Inicialización del modelo YOLO:** Se carga el modelo de detección previamente entrenado y se ejecuta una predicción sobre la imagen actual. Las detecciones obtenidas (si las hay) se transforman también al formato absoluto y se almacenan temporalmente junto a sus probabilidades.

3. **Visualización combinada:** Si la imagen posee segmentos previos o detecciones del modelo, se abre una ventana interactiva en OpenCV.

    - Los segmentos sugeridos por YOLO se dibujan en color beige claro, junto con su porcentaje de confianza.
    - Los segmentos manuales previos se muestran en color anaranjado, diferenciando así las anotaciones antiguas.

    Además, se guarda una copia de seguridad de la imagen para permitir el restablecimiento unicamente de los segmentos generados por YOLO con la tecla `‘r’`.

El resto del flujo de la clase se mantiene igual que en la versión manual: el usuario puede dibujar nuevos segmentos con el mouse, guardar los resultados con la tecla `‘s’`, o reiniciar el proceso si es necesario.
La función `Yolo_Format()` convierte nuevamente los segmentos al formato YOLO antes de exportarlos al archivo de salida.

### Estructura principal del script

En el bloque principal `if __name__ == "__main__":`, el script gestiona la interacción entre los archivos de entrada y salida del proceso:

1. **Lectura de datos:** Se abre el archivo `Registros_Segmentados.csv`, que contiene las anotaciones manuales iniciales.
2. **Escritura de resultados:** Se crea un nuevo archivo `Registros_Segmentados_Asistidos.csv`, donde se almacenarán las etiquetas corregidas o confirmadas por el proceso asistido.

3. **Interfaz de usuario:** Antes de iniciar, se muestran instrucciones de uso:
    - Dibujar con el mouse.
    - Presionar `‘s’` para guardar y pasar a la siguiente imagen.
    - Presionar `‘r’` para borrar los segmentos actuales.

4. **Procesamiento iterativo:** Para cada fila del archivo:
    - Si la entrada contiene una imagen válida, se invoca `BoxDrawer.ejecutar()`, que abre la interfaz asistida y devuelve los nuevos segmentos.
    - Si no se dibujaron cajas, el campo `Main_Label` se establece en **“0”** y el segmento en **“N/A”**.
    - Si existen nuevos segmentos, se actualiza el campo `Main_Label` a **“1”** y se registran las coordenadas obtenidas.

5. **Escritura final:** Los resultados de cada imagen se guardan secuencialmente en el nuevo CSV, completando así la etapa de segmentación asistida.

El diagrama que resume el flujo del script es el siguiente:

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
A continuación se presentan algunos ejemplos de imágenes evaluadas durante el proceso de segmentación asistida. En ellas se pueden observar:

- Las **segmentaciones previas,** generadas manualmente en la etapa anterior.
- Las **detecciones automáticas** producidas por el modelo YOLOv11 entrenado.
- Las **nuevas segmentaciones** añadidas o ajustadas manualmente por el usuario durante la validación asistida.

![Deteccion antigua](./Images/Detected_No_Yolo.png)
![Deteccion antigua y con YOLO](./Images/Detected_Yolo.png)
![Deteccion antigua pero incompleta predicho por YOLO](./Images/Detected_No_Human.png)
![Deteccion antigua pero incompleta predicha por YOLO y verificada manualmente](./Images/Detected_No_Human_Verification.png)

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
