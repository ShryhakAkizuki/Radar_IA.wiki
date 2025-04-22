# Estructura/Arquitectura

Dado que el objetivo principal de este repositorio es la clasificación de información contenida en correos electrónicos, el primer paso consiste en extraer dicha información para su posterior procesamiento. Para desarrollar una herramienta capaz de clasificar de manera precisa el contenido relevante, es necesario etiquetar y clasificar las imágenes adjuntas a los correos. Sin embargo, debido al gran volumen de datos, esta tarea resulta difícil de realizar manualmente. Por ello, se propone una etapa de preclasificación utilizando herramientas de código abierto que optimicen el proceso.


Una vez que la información ha sido clasificada correctamente, se analiza cuántas detecciones han sido exitosas y los parámetros asociados a estas detecciones. Es importante destacar que, al basarse únicamente en la información visual adjunta, el análisis considera únicamente las detecciones diurnas que cuentan con imágenes válidas. Las imágenes tomadas de noche suelen tener baja calidad y, en algunos casos, los correos pueden no incluir imágenes adjuntas.

Con el fin de automatizar el proceso para futuras detecciones, se entrena un modelo de Machine Learning/IA. Este modelo no solo se apoya en la información visual, sino también en los parámetros obtenidos directamente por el radar, permitiendo así una clasificación más robusta y menos dependiente de la calidad de las imágenes.

A continuación, se presenta un esquema que resume la estructura propuesta:


<!-- 

En caso de que funcione realmente todo, se podria plantear un nuevo esquema, tipo:

<Datos de un rango de fechas> --- IA ---- Detecciones importantes por ID de correo, Cantidad de correos analizados, porcentaje de correos con detecciones validas

-->

```mermaid
graph LR;
    A(Extracción de datos) ---> B(Pre-Clasificación);
    B --> C(Análisis de datos);
    C --> D(Machine Learning
    /IA);
```


<p align="center">
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki">
    <img src="https://img.shields.io/badge/←%20Ir%20a%20home-EE5310?style=for-the-badge" />
  </a>
  <a href="https://github.com/ShryhakAkizuki/Radar_IA/wiki/Extraccion_Datos">
    <img src="https://img.shields.io/badge/Ir%20a%20extracción%20de%20datos%20→-blue?style=for-the-badge" />
  </a>
</p>