# Extracción de datos

Los datos que requerimos se encuentran alojados dentro de multiples corrreos en una cuenta de Gmail, esto debido a que nuestro sistema de monitoreo remoto envia la informacion a traves del protocolo SMTP. Por ende es importante extraer estos datos alojados en el correo. 

Originalmente se planteo el uso del protocolo IMAP para realizar la conexion al correo, sin embargo google especifica que a partir de marzo del 2025, las cuentas de google workspace ya no admitiran las aplicaciones menos seguras: https://support.google.com/a/answer/12103?hl=es. Esto implica que se han de generar llaves de autenticacion que no son posibles configurar en este caso especifico debido al manejo de la organizacion. Por ende se busco otra via alternativa para poder extraer los correos de la cuenta de Gmail.

La solucion propuesta consiste en el uso de [Google Cloud](https://console.cloud.google.com/welcome/new), para esto se configuro un nuevo proyecto haciendo uso de la cuenta donde se extraen los correos. Este proyecto hace uso de la API [GMAIL API](https://developers.google.com/workspace/gmail/api/reference/rest?hl=es-419).

Una vez habilitada la GMAIL API, es importante crear credenciales de autenticacion, especificamente credenciales del tipo OAuth 2.0 (Esto se encuentra en la ventana credenciales dentro de APIs y servicios habilitados), el tipo de cliente OAuth corresponde a una App de escritorio el cual una vez creado nos da un archivo Auth.json que utilizaremos para autenticarnos.

Una vez configurada la API de GMAIL es hora de pasar a la implementacion en python, primero se cargan las librerias que se van a implementar, en este caso son las siguientes:

``` python
import os
from datetime import datetime, timedelta

import pickle
from google_auth_oauthlib.flow import InstalledAppFlow
from googleapiclient.discovery import build

from base64 import urlsafe_b64decode
from email import message_from_bytes
```

De estas librerias se ha de destacar el uso de la libreria OS para guardar y obtener cierta informacion en una ruta especificada, el uso de Datetime para el control de fechas y sus formatos, la libreria Pickle para guardar credenciales de autenticacion, las librerias de google para la autenticacion y archivo de correo, ademas de la libreria base64 para codificar 


<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/prerequisitos">
    <img src="https://img.shields.io/badge/←%20Ir%20a%20pre--requisitos-EE5310?style=for-the-badge" />
  </a>
  <a href="">
    <img src="https://img.shields.io/badge/Siguiente%20página%20→-blue?style=for-the-badge" />
  </a>
</p>