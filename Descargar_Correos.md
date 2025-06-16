# Extracción de datos - Descargar Correos

Los datos que requerimos se encuentran alojados dentro de múltiples correos en una cuenta de Gmail, ya que nuestro sistema de monitoreo remoto envía la información a través del protocolo SMTP. Por lo tanto, es fundamental extraer estos datos del correo.


Originalmente se propuso el uso del protocolo IMAP para conectarse al correo. Sin embargo, Google ha anunciado que, a partir de marzo de 2025, las cuentas de Google Workspace ya no admitirán aplicaciones menos seguras:  
[https://support.google.com/a/answer/12103?hl=es](https://support.google.com/a/answer/12103?hl=es). Esto implica la necesidad de generar claves de autenticación que, en este caso específico, no es posible configurar por restricciones organizativas. Por ello, se buscó una alternativa para extraer los correos de la cuenta de Gmail.

## Solución Propuesta: Google Cloud + Gmail API

La solución consiste en utilizar [Google Cloud](https://console.cloud.google.com/welcome/new). Para ello, se configuró un nuevo proyecto usando la cuenta desde la cual se extraerán los correos. Este proyecto utiliza la [Gmail API](https://developers.google.com/workspace/gmail/api/reference/rest?hl=es-419).


Una vez habilitada la Gmail API, se deben crear credenciales de autenticación, específicamente del tipo **OAuth 2.0**. Esto se hace desde la sección "Credenciales" dentro del panel de "APIs y servicios habilitados".  
El tipo de cliente OAuth debe ser una **Aplicación de escritorio**, lo que generará un archivo `auth.json` que se utilizará para autenticarse.

## ¿Dónde descargar el archivo `auth.json`?

Para obtener el archivo credentials.json necesario para autenticarse con la Gmail API, dirígete a la siguiente dirección oficial de Google Cloud Console:

🔗 https://console.cloud.google.com/apis/credentials

Allí debes:

1. Seleccionar o crear tu proyecto.

2. Hacer clic en “Crear credenciales” → “ID de cliente de OAuth”.

3. Elegir el tipo de aplicación: Aplicación de escritorio.

4. Descargar el archivo .json generado al finalizar.

![Descargar archivo autentificacion](./Images/ObtenerCredenciales.png)

Guarda este archivo en la misma carpeta donde tienes almacenado el repositorio, y renómbralo como `AuthCredentials.json` si deseas mantener coherencia con el código.

![Descargar archivo autentificacion](./Images/OrdenArchivos.png)



## Implementación en Python

Las librerias que se van a implementar para esta aplicacion son las siguientes

- **`os`**: permite guardar y acceder a información en rutas del sistema.
- **`datetime`**: para el manejo y formato de fechas.
- **`pickle`**: se utiliza para almacenar las credenciales de autenticación.
- **`google_auth_oauthlib` y `googleapiclient`**: necesarias para autenticarse y acceder al contenido de Gmail.
- **`base64`**: se usa para decodificar los correos.

### **Función de autenticación**
Una vez se han cargado las librerías necesarias para la ejecución del código, se definen las funciones, siendo la primera de ellas la función de autenticación y acceso al servicio de correo de Gmail mediante la **GMAIL API**.

La función inicia verificando si existe un archivo `token.pickle` que contenga las credenciales de autenticación. Si el archivo no existe o las credenciales no son válidas, se procede a iniciar el proceso de autenticación mediante un navegador web. Una vez autenticado correctamente, se genera y guarda el archivo `token.pickle` para reutilizarlo en futuras ejecuciones, evitando así repetir el proceso de autenticación. 

Con las credenciales válidas, se construye un objeto de servicio para Gmail, el cual permite interactuar con la API de correos electrónicos. Este servicio es retornado por la función. A continuación, se muestra el esquema que representa esta función:

```mermaid
flowchart LR
    A[Python] --> B([¿Existe
      🗒️ Token.pickle?])
    B -- Sí --> C[(📧 Gmail API)]
    C -- Gmail Service--> A
    B -- No --> D((🌐 Abrir navegador para autenticación))
    D -- Auth.JSON--> C
    D -- Guarda credenciales --> B
```

### **Función para Obtener la Lista de IDs de Correos - Filtrado de Búsqueda**

Antes de obtener el contenido de los correos, es necesario localizarlos mediante una búsqueda. Esta función tiene como objetivo recuperar una lista de identificadores (IDs) de correos que cumplan con un criterio específico, en este caso, aquellos enviados en una fecha determinada.

La búsqueda se formula usando el formato requerido por la API de Gmail, indicando que se quieren los correos enviados después del día objetivo y antes del siguiente día especificado. La sintaxis de la consulta es:
`after:YYYY/MM/DD before:YYYY/MM/DD`.

Una vez definida la consulta, se ejecuta la siguiente instrucción para obtener los resultados desde la API de Gmail:

``` python
mail.users().messages().list(
  userId='me', 
  q=search_query
).execute()
```

Esta llamada retorna un diccionario con los siguientes parámetros:


* `messages`: Lista de mensajes que cumplen con el criterio de búsqueda.
* `nextPageToken`: Token para acceder a la siguiente página de resultados, si los hubiera.
* `resultSizeEstimate`: Estimación del número total de mensajes encontrados.

Inicialmente, se almacenan los primeros 100 resultados del campo `messages`. Luego, mediante un ciclo while, se verifica si existe una clave `nextPageToken`, lo cual indica que hay más resultados. En cada iteración, se realiza una nueva llamada a la API incluyendo dicho token:

``` python
mail.users().messages().list(
  userId='me', 
  q=search_query, 
  pageToken=page_token
).execute()
```

Para almacenar los correos de cada iteración se utiliza el método `extend()` para añadir los nuevos IDs a la lista principal de mensajes. Al finalizar el ciclo, se obtiene una lista completa con los IDs de todos los mensajes que coinciden con el filtro de búsqueda.

A continuación, se muestra el diagrama que representa esta función:

```mermaid
flowchart LR
    A[Construcción de search_query after:YYYY/MM/DD before:YYYY/MM/DD] --> B[(📧 Gmail API)]
    B --> C[Obtener primeros mensajes y nextPageToken ]
    C --> D[🗃️ Agregar mensajes a la lista]
    D --> E{¿nextPageToken existe?}
    E -- No --> F[✅ Retornar lista final de IDs]
    E -- Sí --> G[Siguiente pagina de mensajes]
    G --> H[Obtener mensajes adicionales]
    H --> D
```

### **Función para obtener el contenido de los correos**

Una vez que se dispone de los IDs de los correos electrónicos, es posible acceder a su contenido detallado. El objetivo de esta función es extraer la información clave de cada mensaje: el asunto, el cuerpo en formato HTML, y las imágenes adjuntas en formato JPEG.

Para esto se realiza una solicitud a la API de Gmail utilizando el método `get()` de `users().messages()`, el cual permite obtener el contenido completo del mensaje especificado por su ID. A diferencia del método `list()` (que se usa para recuperar listas de IDs), `get()` permite acceder a todo el contenido del correo. Específicamente, se solicita la información en el formato `full`, ya que este permite acceder al mensaje decodificado sin requerir procesamiento adicional.

``` python
msg=mail.users().messages().get(    
  userId='me', 
  id=msg_id['id'], 
  format='full'
).execute() 
```
El resultado es un diccionario que contiene todo el contenido del mensaje. La parte relevante se encuentra en la clave `payload`, donde se incluyen los encabezados, el cuerpo y los adjuntos del correo. Dentro del `payload`, se destacan las siguientes claves:

* `headers`: Lista con los encabezados del mensaje, donde se encuentran campos como el asunto, remitente y fecha.
* `body`: Contiene el cuerpo de la parte del mensaje.
* `parts`: Si el correo tiene múltiples partes (por ejemplo, texto y HTML), esta sección contiene cada una de esas partes.
* `partsId`: Identificador de cada parte del mensaje, si corresponde.
* `mimeType`: Tipo MIME del contenido, que indica el formato del mensaje (texto, HTML, etc.).
* `filename`: Nombre del archivo adjunto, si existe.

#### Asunto del correo
El asunto se encuentra dentro de la lista headers. Para localizarlo, se recorre esta lista buscando la entrada cuyo campo name sea igual a 'Subject' (sin distinguir mayúsculas de minúsculas). Una vez encontrado, se extrae su valor:

``` python
for header in msg['payload']['headers']:
    if header['name'].lower() == 'subject':
        subject = header['value']
        break
```

#### Estructura del correo

Los correos electrónicos pueden tener diferentes estructuras internas según su contenido. Esta estructura se define mediante el estándar MIME (Multipurpose Internet Mail Extensions), que permite combinar varios tipos de contenido en un solo mensaje: texto, HTML, imágenes, documentos, etc. A través de las siguientes etiquetas:

- `text/plain`: Texto sin formato.
- `text/html`: Texto en formato HTML.
- `multipart/alternative`: Contiene diferentes versiones del mismo contenido (por ejemplo, texto y HTML).
- `image/jpeg`: Imagen en formato JPEG.

Para procesar correctamente el mensaje, es necesario interpretar cómo se organiza la información dentro de la clave `payload`. Los dos escenarios más comunes son:

1. **Correo con múltiples partes (`parts`):** 
    Este tipo de estructura aparece cuando el mensaje contiene varios elementos, como texto en distintos formatos (HTML, texto plano) y archivos adjuntos (por ejemplo, imágenes JPEG).

    La clave `parts` dentro del `payload` es una lista que contiene cada sección del mensaje, además se ha de tener en cuenta que la parte del tipo `multipart/alternative` contiene a su vez subpartes (Este tipo de parte aparece cuando el cuerpo del mensaje es del tipo HTML y es un correo con múltiples partes), por lo cual la estructura jerárquica a recorrer de las partes del mensaje para esta aplicación específica es el siguiente:

    ``` powershell
    (payload)
    └── parts:
          ├── mimeType: multipart/alternative
          |       └── parts:
          |             ├── mimeType: text/plain  (opcional)
          |             └── mimeType: text/html 
          ├── mimeType: image/jpeg
          ├── mimeType: image/jpeg 
          |         .
          |         .
          |         .  
          └── mimeType: image/jpeg
    ```
2. **Correo con una sola parte (sin `parts`):** 
Cuando el mensaje no contiene adjuntos, toda la información está directamente en el payload. En este caso no existe una lista de parts, y el contenido se encuentra de forma directa como se observa en la siguiente estructura.

``` powershell
(payload)
└── mimeType: text/html
```

#### Cuerpo del correo - (text/html)

Cuando se detecta una parte del mensaje con `mimeType = 'text/html'`, se accede al contenido codificado en base64 ubicado en las llaves `['body']['data']`. Este se decodifica utilizando la función urlsafe_b64decode como se observa a continuación:

``` python
if subpart['mimeType'] == 'text/html':      
  body = subpart['body'].get('data',"")   
  if body: 
    body = urlsafe_b64decode(body).decode('utf-8', errors='ignore') 
```

#### Adjuntos/Imagenes del correo - (image/jpeg)
Cuando una parte del mensaje es de tipo `'image/jpeg'`, se trata de un archivo adjunto. Su nombre se extrae a traves del valor almacenado en la llave `['filename']` de la parte. Para obtener el archivo adjunto, primero se ha de obtener el identificador de archivo adjunto (`attachmentId`) a través de la clave `['body']['attachmentId']`. Luego para descargar el contenido adjunto (la imagen), se realiza otra llamada a la API de Gmail especificando el ID del archivo adjunto en el mensaje como se observa en el siguiente codigo:

``` python
attachment = mail.users().messages().attachments().get(
  userId='me', 
  messageId=msg_id['id'], 
  id=attachment_id
).execute()
```
El resultado contiene el archivo codificado en base64. El cual se decodifica de forma similar al cuerpo HTML y se almacena en una lista.

 Con esto los archivos adjuntos se retornan en dos listas, una con los nombres de los archivos y otra con el contenido de los mismos.

### **Función para guardar el contenido de los correos**

Consultar constantemente la API de Gmail puede ser lento en términos de tiempo. Para optimizar este proceso, se implementó una función que guarda localmente el contenido de los correos que deben procesarse.

 La función toma los datos extraídos de cada correo (asunto, cuerpo, adjuntos y fecha) y los guarda en una estructura de carpetas organizada por fecha (año/mes/día) y por asunto del correo. Dentro de cada carpeta correspondiente al asunto, se guarda el cuerpo del correo en formato HTML bajo el nombre `body.html`, y los adjuntos de tipo imagen se guardan en una subcarpeta llamada `images`.

Sin embargo, dado que el sistema SMTP utilizado puede enviar múltiples correos relacionados con un mismo evento o detección (lo que genera mensajes con el mismo asunto), se implementó un sistema de numeración incremental para evitar la sobreescritura de archivos. Así, cada correo adicional con el mismo asunto se guarda como `body_#.html` (donde # es el número incremental) y sus imágenes se almacenan en subcarpetas llamadas `images_#`. Esto garantiza que cada correo, aunque tenga el mismo asunto, mantenga sus propios archivos separados.

Las imágenes se nombran siguiendo el formato `fecha_filename.jpg`, donde fecha corresponde a la fecha de recepción del correo y filename es el nombre original del archivo adjunto.

La estructura final en el sistema de archivos luce así:

``` powershell
├── Año_1
|     ├── mes_1:
|     |     ├── dia_1: 
|     |     |     ├── Asunto_#1:
|     |     |     |     ├── body_1.html
|     |     |     |     ├── body_2.html
|     |     |     |     |       :
|     |     |     |     |       :
|     |     |     |     ├── body_n.html
|     |     |     |     ├── images_1:
|     |     |     |     |       ├── fecha_filename.jpg
|     |     |     |     |       :
|     |     |     |     |       :
|     |     |     |     |       └── fecha_filename.jpg
|     |     |     |     ├── images_2:
|     |     |     |     |       ├── fecha_filename.jpg
|     |     |     |     |       :
|     |     |     |     |       :
|     |     |     |     |       └── fecha_filename.jpg
|     |     |     |     |       :
|     |     |     |     |       :
|     |     |     |     └── images_n:
|     |     |     |             ├── fecha_filename.jpg
|     |     |     |             :
|     |     |     |             :
|     |     |     |             └── fecha_filename.jpg
|     |     |     :
|     |     |     :
|     |     |     └── Asunto_#n:
|     |     |           :
|     |     |           : 
|     |     :
|     |     :
|     |     └── dia_n:
|     |           :
|     |           :
|     :
|     :
|     └── mes_n:
|           :
|           :
:
:
└── Año_n:
      :
      :
```

### **Estructura principal del codigo**

Una vez definidas las funciones necesarias para la autenticación, extracción y guardado de correos, se implementa la estructura principal del código bajo el bloque if \_\_name\_\_ == "\_\_main\_\_", que permite ejecutar el script directamente desde la terminal, adicionalmente se realizo un pequeño filtro antes de guardar el correo donde se analiza si el cuerpo contine informacion y si el Asunto del correo corresponde al asunto esperado para filtrar otro tipo de correos. El diagrama que ilustra esta estructura es el siguiente:

![Estructura - Extraer correos](./Images/Extraer_Correos.png)


<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/prerequisitos">
    <img src="https://img.shields.io/badge/←%20Ir%20a%20pre--requisitos-EE5310?style=for-the-badge" />
  </a>
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Tabla_Detecciones_CSV">
    <img src="https://img.shields.io/badge/Ir%20a%20Tabla%20de%20detecciones%20--%20CSV%20→-blue?style=for-the-badge" />
  </a>
</p>