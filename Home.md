# Radar mail validation - IA
[![Contributors](https://img.shields.io/github/contributors/ShryhakAkizuki/Radar_IA?color=602172)](https://github.com/ShryhakAkizuki/Radar_IA/graphs/contributors)
[![License](https://img.shields.io/badge/License-AGPL%203.0-3C9c07)](https://github.com/ShryhakAkizuki/Radar_IA/graphs/contributors)
![GitHub language count](https://img.shields.io/github/languages/count/ShryhakAkizuki/Radar_IA?color=EE5310)
[![GitHub last commit](https://img.shields.io/github/last-commit/ShryhakAkizuki/Radar_IA?color=144fcd)](https://github.com/ShryhakAkizuki/Radar_IA/graphs/commit-activity)

Este repositorio tiene como objetivo desarrollar un sistema de clasificación de correos electrónicos que contienen información generada por un radar. Mediante el uso de inteligencia artificial, se busca determinar si la imagen adjunta en cada correo corresponde al objetivo previsto, con el fin de evaluar tanto los parámetros de configuración del sistema radar como la efectividad del entrenamiento de la IA utilizada para la clasificación.

## Lenguajes

* ![Python](https://img.shields.io/badge/Python%203.13.3-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

## Librerías y utilidades

- `google-api-python-client==2.167.0`  
- `google-auth-httplib2==0.2.0`  
- `google-auth-oauthlib==1.2.2`  
- `beautifulsoup4==4.13.4`
- `numpy~=2.2.0`
- `matplotlib~=3.10.0`
- `pandas~=2.3.0`
- `geopandas~=1.1.0`
- `contextily~=1.6.0`
- `opencv-python==4.12.0.88`
- `ultralytics==8.3.169`  
- (Opcional) `CUDA Toolkit == 12.9.1` (Para acelerar el entrenamiento de modelos con GPU Nvidia)
- (Opcional) `pytorch==2.8 con soporte CUDA` (Para acelerar el entrenamiento de modelos con GPU Nvidia)
- (Opcional) `jupyterlab==4.4.9` (Para ejecutar notebooks de Jupyter)

## Tabla de contenido

  * [Estructura/Arquitectura](https://github.com/ShryhakAkizuki/Radar_IA/wiki/Estructura)
  * [Pre-requisitos](https://github.com/ShryhakAkizuki/Radar_IA/wiki/prerequisitos)
  * **Extracción de datos**
    * [Descargar Correos](https://github.com/ShryhakAkizuki/Radar_IA/wiki/Descargar_Correos)
    * [Tabla de Detecciones - CSV](https://github.com/ShryhakAkizuki/Radar_IA/wiki/Tabla_Detecciones_CSV)
  * [**Pre-clasificación**](https://github.com/ShryhakAkizuki/Radar_IA/wiki/Pre-clasificacion)
    * [Clasificación de Correos](https://github.com/ShryhakAkizuki/Radar_IA/wiki/Pre-clasificacion_Clasificacion)
    * [Segmentación de Correos](https://github.com/ShryhakAkizuki/Radar_IA/wiki/Pre-clasificacion_Segmentacion)
  * [**Extracción de características**](https://github.com/ShryhakAkizuki/Radar_IA/wiki/Extraccion-Caracteristicas)

## Contribuidores

<a href="https://github.com/ShryhakAkizuki/Radar_IA/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ShryhakAkizuki/Radar_IA" />
</a>

Hecho con [contrib.rocks](https://contrib.rocks).


<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Estructura">
    <img src="https://img.shields.io/badge/Ir%20A%20Estructura/Arquitectura%20→-blue?style=for-the-badge" />
  </a>
</p>
