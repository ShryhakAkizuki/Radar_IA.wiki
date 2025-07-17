# Identificación de áreas de interés

Se propone el uso del algoritmo YOLO para realizar un análisis rápido de las imágenes, con el fin de identificar de manera eficiente la presencia de embarcaciones de interés y su ubicación dentro de la imagen. Cabe destacar que YOLO no está diseñado para llevar a cabo un análisis detallado ni para realizar una segmentación precisa de los objetos detectados, por lo que su uso se limita a una detección preliminar.

Para el entrenamiento de modelos de detección de objetos utilizando YOLO, cada imagen empleada debe estar acompañada por un archivo de texto (.txt) con el mismo nombre. Este archivo contiene una serie de etiquetas que describen la clase y la localización de cada objeto presente en la imagen.

Cada línea del archivo de texto representa un objeto identificado y está compuesta por cinco valores numéricos separados por espacios, los cuales son:

``` powershell
<class_id> <x_center> <y_center> <width> <height>
```

Todos los valores relacionados con la posición y el tamaño están normalizados respecto a las dimenciones de la imagen (es decir, son proporciones que se encuentran entre 0 y 1)

### Significado de cada campo:

- `class_id`: Número entero que representa la clase del objeto (según el orden en el archivo classes.txt).

- `x_center`: Coordenada horizontal del centro de la caja delimitadora (bounding box), normalizada.

- `y_center`: Coordenada vertical del centro de la caja, normalizada.

- `width`: Ancho de la caja, normalizado respecto al ancho total de la imagen.

- `height`: Alto de la caja, normalizado respecto al alto total de la imagen.

La lista de clases (`class_id`) se define por separado, generalmente en un archivo llamado labels.txt, en el cual cada línea corresponde al nombre de una clase y su posición indica el número de clase (0 para la primera, 1 para la segunda, etc.).

# Tipos de embarcaciones

- Canoa sin motor
- Canoa con motor pequeño
- Bote de carga
- Bote turístico
- Lancha rápida
- Bote militar / oficial
- Embarcación desconocida


![RefEmb - EmbDes](./Images/EmbarcacionDesconocida.png)
![RefEmb - CanMotPeq](./Images/CanoaMotorPequeno.png)
![RefEmb - BotTur01](./Images/BoteTuristico01.png)
![RefEmb - BotTur02](./Images/BoteTuristico02.png)


Para avanzar en el proceso de entrenamiento de una inteligencia artificial, es necesario contar con un conjunto de imágenes que sirvan como base para dicho entrenamiento. Actualmente, disponemos de un código que, a partir de una clasificación preliminar, permite obtener información a partir de algunas detecciones. Pero no es suficiente, necesitamos un dataset mas grande.
