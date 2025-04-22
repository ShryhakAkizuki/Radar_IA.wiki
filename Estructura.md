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


<div style="
  width: 100%;
  display: flex;
  justify-content: space-between;
  margin-top: 40px;
">

  <!-- Previous Page Button (Left) -->
  <a href="[Home.md](https://github.com/ShryhakAkizuki/Radar_IA/wiki)" role="button" style="
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background-image: linear-gradient(144deg,#AF40FF, #5B42F3 50%,#00DDEB);
    border: none;
    border-radius: 8px;
    box-shadow: rgba(151, 65, 252, 0.2) 0 15px 30px -5px;
    box-sizing: border-box;
    color: #FFFFFF;
    font-family: Phantomsans, sans-serif;
    font-size: 20px;
    line-height: 1em;
    min-width: 140px;
    padding: 3px;
    text-decoration: none;
    cursor: pointer;
    white-space: nowrap;
  ">
    <span style="
      background-color: rgb(5, 6, 45);
      padding: 16px 24px;
      border-radius: 6px;
      width: 100%;
      height: 100%;
      display: block;
      transition: 300ms;
    ">
      ← Ir a Home
    </span>
  </a>

  <!-- Next Page Button (Right) -->
  <a href=".md" role="button" style="
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background-image: linear-gradient(144deg,#AF40FF, #5B42F3 50%,#00DDEB);
    border: none;
    border-radius: 8px;
    box-shadow: rgba(151, 65, 252, 0.2) 0 15px 30px -5px;
    box-sizing: border-box;
    color: #FFFFFF;
    font-family: Phantomsans, sans-serif;
    font-size: 20px;
    line-height: 1em;
    min-width: 140px;
    padding: 3px;
    text-decoration: none;
    cursor: pointer;
    white-space: nowrap;
  ">
    <span style="
      background-color: rgb(5, 6, 45);
      padding: 16px 24px;
      border-radius: 6px;
      width: 100%;
      height: 100%;
      display: block;
      transition: 300ms;
    ">
      ... →
    </span>
  </a>

</div>