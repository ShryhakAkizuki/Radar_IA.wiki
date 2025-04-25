# Extracción de datos

Los datos que requerimos se encuentran alojados dentro de múltiples correos en una cuenta de Gmail, ya que nuestro sistema de monitoreo remoto envía la información a través del protocolo SMTP. Por lo tanto, es fundamental extraer estos datos del correo.


Originalmente se propuso el uso del protocolo IMAP para conectarse al correo. Sin embargo, Google ha anunciado que, a partir de marzo de 2025, las cuentas de Google Workspace ya no admitirán aplicaciones menos seguras:  
[https://support.google.com/a/answer/12103?hl=es](https://support.google.com/a/answer/12103?hl=es). Esto implica la necesidad de generar claves de autenticación que, en este caso específico, no es posible configurar por restricciones organizativas. Por ello, se buscó una alternativa para extraer los correos de la cuenta de Gmail.

## Solución Propuesta: Google Cloud + Gmail API

La solución consiste en utilizar [Google Cloud](https://console.cloud.google.com/welcome/new). Para ello, se configuró un nuevo proyecto usando la cuenta desde la cual se extraerán los correos. Este proyecto utiliza la [Gmail API](https://developers.google.com/workspace/gmail/api/reference/rest?hl=es-419).


Una vez habilitada la Gmail API, se deben crear credenciales de autenticación, específicamente del tipo **OAuth 2.0**. Esto se hace desde la sección "Credenciales" dentro del panel de "APIs y servicios habilitados".  
El tipo de cliente OAuth debe ser una **Aplicación de escritorio**, lo que generará un archivo `auth.json` que se utilizará para autenticarse.

## Implementación en Python

Las librerias que se van a implementar para esta aplicacion son las siguientes

- **`os`**: permite guardar y acceder a información en rutas del sistema.
- **`datetime`**: para el manejo y formato de fechas.
- **`pickle`**: se utiliza para almacenar las credenciales de autenticación.
- **`google_auth_oauthlib` y `googleapiclient`**: necesarias para autenticarse y acceder al contenido de Gmail.
- **`base64`**: se usa para decodificar los correos.
- **`email`**: permite crear un objeto de correo desde el cual se puede extraer su contenido.

### **Función de autenticación**
Una vez se han cargado las librerías necesarias para la ejecución del código, se definen las funciones, siendo la primera de ellas la función de autenticación y acceso al servicio de correo de Gmail mediante la **GMAIL API**.

La función inicia verificando si existe un archivo `token.pickle` que contenga las credenciales de autenticación. Si el archivo no existe o las credenciales no son válidas, se procede a iniciar el proceso de autenticación mediante un navegador web. Una vez autenticado correctamente, se genera y guarda el archivo `token.pickle` para reutilizarlo en futuras ejecuciones, evitando así repetir el proceso de autenticación. 

Con las credenciales válidas, se construye un objeto de servicio para Gmail, el cual permite interactuar con la API de correos electrónicos. Este servicio es retornado por la función. A continuación, se muestra el esquema que representa esta función:

```mermaid
flowchart LR
    A[Python] --> B([🗒️ Token.pickle])
    B -- Sí --> C[(📧 Gmail API)]
    C -- Gmail Service--> A
    B -- No --> D((🌐 Internet))
    D -- Auth.JSON--> C
    D -- Credenciales --> B
```

### **Función para Obtener la Lista de IDs de Correos - Filtrado de Búsqueda**

Antes de obtener el contenido de los correos, es necesario localizarlos mediante una búsqueda. Esta función tiene como objetivo recuperar una lista de identificadores (IDs) de correos que cumplan con un criterio específico, en este caso, aquellos enviados en una fecha determinada.

La búsqueda se formula usando el formato requerido por la API de Gmail, indicando que se quieren los correos enviados después del día anterior y antes del siguiente día especificado. La sintaxis de la consulta es:
`(after:YYYY/MM/DD) before(YYYY/MM/DD)`.

Una vez definida la consulta, se ejecuta la siguiente instrucción para obtener los resultados desde la API de Gmail:

``` python
mail.users().messages().list(userId='me', q=search_query).execute()
```

Esta llamada retorna un diccionario con los siguientes parámetros:


* `messages`: Lista de mensajes que cumplen con el criterio de búsqueda.
* `nextPageToken`: Token para acceder a la siguiente página de resultados, si los hubiera.
* `resultSizeEstimate`: Estimación del número total de mensajes encontrados.

Inicialmente, se almacenan los primeros 100 resultados del campo `messages`.. Luego, mediante un ciclo while, se verifica si existe una clave `nextPageToken`, lo cual indica que hay más resultados. En cada iteración, se realiza una nueva llamada a la API incluyendo dicho token:

``` python
mail.users().messages().list(userId='me', q=search_query, pageToken=page_token).execute()
```

Se utiliza el método `extend()` para añadir los nuevos IDs a la lista principal de mensajes. Al finalizar el ciclo, se obtiene una lista completa con los IDs de todos los mensajes que coinciden con el filtro de búsqueda.

A continuación, se muestra el diagrama que representa esta función:

```mermaid
flowchart LR
    A[Construcción del search_query<br>con la fecha proporcionada]
    A --> B[(📧 Gmail API)]
    B --> C[Guardar mensajes en la lista]
    C --> D{¿Existe nextPageToken?}
    D -- No --> E[Retornar lista de mensajes]
    D -- Sí --> F[Siguiente pagina de mensajes]
    F --> G[Añadir mensajes a la lista]
    G --> D
```

### **Función para el contenido de los correos**








<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/prerequisitos">
    <img src="https://img.shields.io/badge/←%20Ir%20a%20pre--requisitos-EE5310?style=for-the-badge" />
  </a>
  <a href="">
    <img src="https://img.shields.io/badge/Siguiente%20página%20→-blue?style=for-the-badge" />
  </a>
</p>