# Tabla de detecciones
Una vez descargados los correos electrónicos desde el servicio en la nube filtrando aquellos que correspondan a detecciones (es decir, que tengan un asunto con el texto `"Track ID"` y un cuerpo en formato `.html`), no es eficiente analizar cada archivo individualmente. Por esta razón, se propone extraer automáticamente los parámetros clave de cada detección y almacenarlos en una tabla `(.csv)`. Esto permite condensar la información y facilitar un análisis posterior.

## Implementación en Python
Las librerias que se van a implementar para esta aplicacion son las siguientes:

- **`os`**: permite guardar y acceder a información en rutas del sistema.
- **`csv`**: permite leer/escribir archivos csv facilmente.
- **`datetime`**: para el manejo y formato de fechas.
- **`bs4 - BeautifulSoup`**: Permite navergar archivos de tipo .html con facilidad
- **`collections - defaultdict, OrderedDict`**: Para la manipulación eficiente de datos en forma de diccionarios ordenados.

### **Función: Extracción de detecciones desde archivo `.html`**

Esta función tiene como objetivo leer cada archivo `.html`, identificar cada detección incluida en él y extraer sus parámetros clave, organizando todo en forma de diccionarios que luego podrán guardarse en una tabla para su análisis. La función recibe tres elementos clave: la ruta donde se encuentra el archivo, el nombre del archivo .html, y una lista que contiene los componentes del path (año, mes y día) como se observo en la estructura planteada anteriormente, lo cual permite reconstruir la fecha en que se envió el correo original.

Una vez dentro de la función, se abre el archivo HTML y se interpreta usando la librería BeautifulSoup, que facilita la navegación por las etiquetas. Lo primero que se busca es el tiempo registrado por el radar al momento de detectar el objeto. Esta información suele estar entre las cadenas `"System Time:"` y `"NIO"`, y representa una fecha y hora con el formato típico de los correos, por ejemplo: `Thu, 11 Apr 2024 04:32PM UTC`. Sin embargo, como la zona horaria puede aparecer escrita de distintas formas, se normaliza y se convierte en un objeto `datetime` estandarizado, dejando fuera la parte del UTC.

Después de obtener esa marca de tiempo, se comienza el recorrido por todas las detecciones presentes en el archivo. Este tiene una estructura muy clara y repetitiva que facilita su procesamiento automático. Cada detección está encabezada por una etiqueta `<h2>` que contiene el identificador TrackID, y a continuación se listan los parámetros asociados bajo las etiquetas `<label>`. El formato general del HTML luce así:

``` powershel
<h2> TrackID: #### </h2>

<label> Parameter#1: </label> Value
<label> Parameter#2: </label> Value
            :
            :
<label> Parameter#n: </label> Value

-----------------------------------
<h2> TrackID: #### </h2>

<label> Parameter#1: </label> Value
<label> Parameter#2: </label> Value
            :
            :
<label> Parameter#n: </label> Value

-----------------------------------
            :
            :
```
Para cada `<h2>`, se crea un diccionario temporal que representa una detección. Se le agregan datos como la fecha del correo (`Mail_Date`), el `System_Time`, el identificador del `TrackID`, un `Sub_ID` que ayuda a distinguir correos con el mismo asunto, la ruta relativa del archivo y el número de imágenes asociadas (que comienza en cero).

Una vez creados estos campos básicos, se recorren las etiquetas que siguen al `<h2>` usando `find_next_siblings()`, que permite acceder en orden a todas las etiquetas hermanas posteriores. Si se encuentra una etiqueta `<label>`, y el nodo siguiente contiene un valor, se interpreta como un parámetro y se guarda en el diccionario. El proceso se interrumpe si se encuentra otra etiqueta `<h2>`, ya que eso indica el inicio de una nueva detección.

Los parámetros extraídos suelen incluir información como:

- Duration: tiempo de duración del evento detectado.
- Latitude y Longitude: coordenadas geográficas del objetivo.
- Heading: dirección u orientación del objeto en grados.
- Speed: velocidad estimada del objetivo en movimiento.

Cada vez que se finaliza el análisis de una detección, el diccionario resultante se agrega a una lista, y se inicia el análisis del siguiente bloque encabezado por otro `<h2>`. Al terminar el recorrido completo del archivo, se obtiene una lista con tantas detecciones como bloques existan en el documento.

### **Estructura principal del código**
Una vez definida la función encargada de extraer el contenido útil del cuerpo de los correos electrónicos, el siguiente paso consiste en aplicar dicha función a todos los archivos `.html` descargados previamente. Además, se debe organizar la información de forma estructurada para permitir su análisis posterior. Para ello, el script cuenta con una sección principal, implementada bajo el bloque `if __name__ == "__main__":`, lo cual permite que el código se ejecute directamente desde la terminal.

Dentro de esta sección principal, se recorre la carpeta raíz que contiene todos los archivos usando el método `os.walk()`. Este método  permite explorar todos los subdirectorios y archivos de manera recursiva. Dado que la organización de los datos se estructura por año, mes, día y asunto del correo, es posible distinguir fácilmente entre archivos `.html` (el cuerpo del mensaje) e imágenes adjuntas. Por convención, si la ruta contiene exactamente cuatro niveles (`Año/Mes/Día/Asunto`), se asume que se trata del cuerpo del correo. En cambio, si la ruta tiene una estructura más profunda como (`Año/Mes/Día/Asunto/image_#`), se interpreta que corresponde a una imagen adjunta.

#### Procesamiento e indexación de las detecciones
Para evitar conflictos entre identificadores de detección obtenidos en distintos correos, se utiliza un diccionario triple.  La primera clave corresponde al `Subject` del correo, que agrupa todas las detecciones asociadas a ese asunto. La segunda clave es el `TrackID`, que identifica de manera única un evento dentro del mensaje. Finalmente, la tercera clave es el `SubID`, utilizado para diferenciar múltiples detecciones con el mismo `TrackID` que provienen de correos con el mismo asunto.

Cuando se identifica un archivo `.html` como el cuerpo de un correo, se aplica la función extractora de detecciones que devuelve una lista de diccionarios, cada uno representando un evento detectado. Luego, por cada una de estas detecciones, el programa evalúa si el identificador principal de la detección (`TrackID`) ya existe en la base de datos en memoria. Si no es así, se crea una nueva entrada.

Posteriormente, se revisa si el subidentificador (SubID) de la detección ya ha sido utilizado dentro de ese mismo TrackID. Si se encuentra una coincidencia, se incrementa el SubID hasta encontrar uno disponible, asegurando así la unicidad del par TrackID-SubID. Una vez verificada esta unicidad, se almacena la detección en un diccionario triple que funciona como base de datos temporal.

#### Asociación e indexación de imágenes
En los casos donde el archivo corresponde a una imagen, se extrae el `SubID` de la ruta y el `TrackID` a partir del nombre del archivo. Si este último no puede deducirse correctamente, la imagen se descarta.

Una vez obtenidos ambos identificadores, el script intenta localizar la detección correspondiente en la base de datos. Si la detección existe y la ruta almacenada coincide con la ruta actual de la imagen, se agrega el nombre de imagen y su path a la lista correspondiente dentro del diccionario.

#### Reestructuración y ordenamiento de la base de datos
Dado que mantener tres claves principales (Subject, TrackID y SubID) puede dificultar el acceso a la base de datos —especialmente cuando una misma detección aparece en diferentes asuntos de correos—, se opta por reestructurar la base de datos.

Para ello, se construye un nuevo diccionario ordenado usando la clase `OrderedDict` de la librería `collections`. Durante esta reestructuración, se itera sobre cada entrada del diccionario triple, y se trasladan las detecciones al nuevo diccionario ordenado, utilizando únicamente `TrackID` y `SubID` como claves. Si se detecta un conflicto en el `SubID`, se incrementa hasta encontrar un valor libre, asegurando así la unicidad de cada entrada.

Una vez completado este proceso, se ordenan los `TrackID` y sus respectivos `SubID` utilizando `sorted()` para facilitar la escritura ascendente de los datos en el archivo `.csv`.


#### Generación del archivo `.csv`
Con la base de datos temporal completamente reestructurada y ordenada, se procede a generar el archivo `.csv` que consolidará toda la información. Primero, se determina el encabezado utilizando las claves del primer diccionario de detección.

A continuación, se crea el archivo `.csv`, al que se le escribe el encabezado seguido de todas las filas correspondientes. Por cada elemento en la lista `Image_Name`, se genera una fila que conserva el mismo par `TrackID-SubID`, junto con el nombre de la imagen asociada. El resultado es una tabla con entradas únicas, identificadas por la tripleta `TrackID-SubID-Image_Name`.

#### Modificaciones en el archivo CSV

Primero necesitaba recuperar el número de la carpeta images_x en el directorio donde ocurría la detección. Esto se debía a que el contador auxiliar presentaba dificultades en caso de que se quisiera recuperar información del Track_ID, especialmente cuando se trataba de los datos contenidos en las subcarpetas labels_x, cuyo número coincidía con el de la carpeta de imágenes.

Después de recuperar la información de esta columna, para cada uno de los Track_ID se revisaba la carpeta Path que lo contenía. Luego, se verificaba la existencia de una subcarpeta labels_x y, dentro de ella, si existía un archivo de etiqueta (label) asociado al Track_ID correspondiente. En caso de existir, se actualizaba la tabla para indicar que dicho Track_ID cuenta con confirmación visual.

```mermaid
flowchart TD
    A[Inicio del script] --> B[Cargar archivo CSV con los registros]
    B --> C[Crear columna 'labels' con valor inicial 0]
    C --> D[Iterar sobre cada fila del DataFrame]

    D --> E[Obtener 'Path', 'New_Sub_ID' y 'Track_ID']
    E --> F[Construir ruta a carpeta labels_New_Sub_ID]
    F --> G{¿Existe la carpeta labels_x?}

    G -- No --> H[Pasar a la siguiente fila]
    G -- Sí --> I[Buscar archivos .txt que contengan el Track_ID]

    I --> J{¿Se encontró algún archivo?}
    J -- No --> H
    J -- Sí --> K[Actualizar columna 'labels' a 1 en esa fila]

    K --> H
    H --> L{¿Hay más filas?}
    L -- Sí --> D
    L -- No --> M[Guardar nuevo archivo CSV]
    M --> N[Fin del script]
```




<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Descargar_Correos">
    <img src="https://img.shields.io/badge/←%20Ir%20a%20Descargar%20los%20Correos-EE5310?style=for-the-badge" />
  </a>
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Pre-clasificacion">
    <img src="https://img.shields.io/badge/Ir%20a%20Pre--Clasificación%20→-blue?style=for-the-badge" />
  </a>
</p>