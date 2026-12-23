# Predicción de jugadas en la NFL: pase o carrera

Proyecto personal de Machine Learning, hecho por entretenimiento. Queremos predecir si la siguiente jugada ofensiva de un equipo de la NFL será un pase (1) o una carrera (0), utilizando solo la información que se conoce antes del snap.

El proyecto está en desarrollo. De momento, el mejor modelo es un Random Forest que acierta el 71,63 % de las jugadas de 2023. Si predecimos siempre pase, acertamos el 58,19 %.

## Datos

Trabajamos con los archivos play-by-play de [nflverse](https://github.com/nflverse/nflverse-data) de las temporadas 2021, 2022 y 2023. Partimos de 149.021 filas y 372 columnas. Nos quedamos solo con las jugadas de pase y de carrera y quitamos las que no tienen down, así que al final tenemos 106.382 jugadas.

Los CSV no están en el repositorio porque ocupan unos 100 MB cada uno. El notebook los lee directamente de nflverse, así que no hay que descargarlos a mano.

nflverse corrige sus datos de vez en cuando, por lo que los resultados pueden variar unas centésimas. Los de este README son de diciembre de 2026.

El significado de cada columna está en el [diccionario de datos de nflverse](https://nflreadr.nflverse.com/articles/dictionary_pbp.html).

## Cómo ejecutarlo

1. Instalar las librerías:

   ```bash
   pip install -r requirements.txt
   ```

2. Abrir `nflverse.ipynb` en Jupyter o en Google Colab.
3. Ejecutar todas las celdas en orden. Hace falta conexión a internet, porque en cada ejecución se descargan unos 300 MB.

## Qué vemos en los datos

- En primer down, pases y carreras están muy parejos. En segundo y tercer down la diferencia crece a favor del pase.
- Con 1-3 yardas por avanzar se pasa algo más del 40 % de las veces. Con 11 o más, cerca del 80 %.
- En el último cuarto, los equipos que van perdiendo pasan bastante más que los que van ganando.

## Cómo lo hacemos

Entrenamos con 2021 y 2022 y dejamos 2023 para evaluar. No mezclamos las temporadas al azar porque el modelo tiene que predecir jugadas futuras a partir de jugadas pasadas.

Los modelos utilizan 15 variables: el down, las yardas por avanzar, la posición en el campo, el tiempo restante, el marcador, los tiempos muertos y si el equipo juega en shotgun o sin huddle, entre otras. Dejamos fuera las columnas que solo se conocen cuando la jugada ha terminado, como las yardas ganadas o el EPA, porque le darían al modelo información del futuro.

La imputación con la mediana y el escalado van dentro de un `Pipeline` de scikit-learn, que se ajusta solo con los datos de entrenamiento.

## Resultados

| Modelo | Acierto en train (2021-2022) | Acierto en test (2023) |
| :--- | :---: | :---: |
| DummyClassifier (siempre pase) | 58,10 % | 58,19 % |
| Regresión logística | 71,10 % | 70,33 % |
| Árbol de decisión (`max_depth=9`) | 73,26 % | 71,01 % |
| Random Forest (200 árboles, `max_depth=12`) | 74,78 % | 71,63 % |

El Random Forest solo mejora 1,30 puntos a la regresión logística, y también es el modelo con más diferencia entre train y test.

A la regresión logística le cuestan mucho más las carreras que los pases. Acierta el 86 % de los pases, pero falla 7.543 de las 14.830 carreras de 2023, algo más de la mitad.

## Limitaciones

- La profundidad del árbol se ajustó mirando los resultados de 2023, así que su acierto puede ser algo optimista. Falta ajustarla con una temporada de validación aparte.
- nflverse cuenta como carrera los scrambles, las jugadas en las que el quarterback sale corriendo aunque se hubiera llamado un pase. Parte de los fallos puede venir de ahí, pero todavía no lo hemos comprobado.
- Los modelos no saben qué equipo ataca ni cómo suele jugar.

## Créditos

Los datos son de [nflverse](https://github.com/nflverse).
