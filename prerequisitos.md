# Pre-requisitos

Este proyecto está desarrollado en **Python** debido a su flexibilidad para gestionar múltiples dependencias. Por esta razón, se dedica esta sección a la instalación de las librerías y herramientas necesarias.

## Python Base – 3.13.3

El proyecto utiliza la versión **3.13.3** de Python, la cual puede descargarse desde la página oficial: [python.org](https://www.python.org/).

Se recomienda crear un entorno virtual para evitar conflictos entre librerías. Esto puede lograrse con el siguiente comando:

```powershell
python.exe -m venv Radar_IA
```

Para activar el entorno virtual:

```powershell
Radar_IA\scripts\activate.bat
```

## Dependencias

A continuación, se listan las librerías requeridas para el proyecto (se deben especificar aquí con sus versiones exactas):

- **GMAIL API**
  - `google-api-python-client==2.167.0`  
  - `google-auth-httplib2==0.2.0`  
  - `google-auth-oauthlib==1.2.2`
- **Análisis y manipulación de datos**
  - `numpy~=2.2.0`
  - `matplotlib~=3.10.0`
  - `pandas~=2.3.0`
  - `geopandas~=1.1.0`
  - `contextily~=1.6.0`  
- **Analisis de Archivos HTML**
  - `beautifulsoup4==4.13.4`
- **Procesamiento de Imagenes**
  - `opencv-python==4.12.0.88`
- **Modelo de IA**
  - `ultralytics==8.3.169`
- **(Opcional) notebooks de Jupyter**
  - `jupyterlab==4.4.9`

Para facilitar su instalación, se ha incluido un archivo llamado `requerimientos.txt`, el cual contiene todas las dependencias necesarias. Puedes instalar todas las librerías ejecutando el siguiente comando:

```bash
pip install -r requerimientos.txt
```

## (Opcional) Aceleración con GPU Nvidia

Para aquellos que deseen acelerar el entrenamiento de modelos utilizando una GPU Nvidia, se recomienda instalar las siguientes herramientas:

- **CUDA Toolkit**: [Descargar](https://developer.nvidia.com/cuda-downloads)
- **PyTorch con soporte CUDA**: Asegúrate de seguir las instrucciones en la [página oficial de PyTorch](https://pytorch.org/get-started/locally/) para instalar la versión correcta con soporte para CUDA.

---

<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Estructura">
    <img src="https://img.shields.io/badge/←%20Ir%20a%20Estructura/Arquitectura-EE5310?style=for-the-badge" />
  </a>
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Descargar_Correos">
    <img src="https://img.shields.io/badge/Ir%20a%20Descargar%20los%20Correos%20→-blue?style=for-the-badge" />
  </a>
</p>
