# Identificación de áreas de interés

Se plantea el uso de YOLO para un analisis rápido de las imagenes, poder identificar rapidamente si se encuentra alguna embarcación de interés y donde se encuentra, debido a que este no se encuentra diseñado para llevar a cabo un análisis fino o una segmentación precisa de la embarcación detectada.

Para el entenamiento de modelos de detección de objetos con el algoritmo YOLO, cada imagen utilizada debe estar acompañada por un documento .txt que posea el mismo nombre de la imagen, este documento posee una serie de etiquetas que describen la localización y la clase de cada objeto que se encuentre presente en dicha imagen.

Cada línea de este documento de texto representa un objeto identificado en la imagen, ademas de que contiene cinco valores numéricos separados por espacios:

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


