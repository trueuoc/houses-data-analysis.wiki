# Houses data analysis:

<br />
<p align="center">
<img src="https://github.com/trueuoc/spa_housing_crawler/blob/master/assets/image.png" width='400' class="centerImage">
</p>
<br />

Este proyecto ha sido desarrollado por **Marcos Rullan** y **Haritz Laboa**, en el marco de la asignatura Ciclo y vida de los Datos del máster de Ciencia de Datos de la UOC. En el se ha elaborado la parte de integración, limpieza y análisis de los datos obtenidos por el proyecto [spa_housing_crawler](https://github.com/trueuoc/spa_housing_crawler)

Para la elaboración del proyecto Haritz creo un [Pipeline](https://github.com/trueuoc/houses-data-analysis/blob/master/pipeline%20HOUSES.txt) que contienen el orden de los pasos a seguir para mantener un orden durante todo el proceso.

Como se puede leer en el pipeline solo se han usado datos de Bizkaia y Gipuzkoa. Esto es debido al volumen de datos que había generado el script y que para ser procesados se necesitaba más máquina de la que podemos tener como usuarios. No obstante, los datos a modificar en el resto de los dataset no sería muy grandes y el proceso podría ser perfectamente extrapolable.

Ya con el pipeline expuesto vamos a mostrar la diferente información que contiene el proyecto y como esta estructurada. Estas son las diferentes partes del proyecto:

+ [Raw data](https://github.com/trueuoc/houses-data-analysis/tree/master/raw_data): Son los datos que el robot extrajo del escrapeo.
+ [Notebooks](https://github.com/trueuoc/houses-data-analysis/tree/master/html_files): Scrips creados con los notebooks de jupyter para realizar las diferentes tareas del proyecto.
+ [Processed data](https://github.com/trueuoc/houses-data-analysis/tree/master/processed_data): Datos procesados tras las pasar el proceso de los scripts.

La parte de los notebook es más extensa y para realizar un análisis de dataset más legible se ha decidido dividir el estudio en cinco notebooks:

+ [Notebook 0: descripción del dataset](http://htmlpreview.github.io/?https://github.com/trueuoc/houses-data-analysis/blob/master/html_files/0_descripcion_dataset.html)
+ [Notebook 1: Integración de los datos](http://htmlpreview.github.io/?https://github.com/trueuoc/houses-data-analysis/blob/master/html_files/1_integracion_datos.html)
+ [Notebook 2: Limpieza de los datos](http://htmlpreview.github.io/?https://github.com/trueuoc/houses-data-analysis/blob/master/html_files/2_limpieza_datos.html)
+ [Notebook 3: Estudio de las variables para su seleccion](http://htmlpreview.github.io/?https://github.com/trueuoc/houses-data-analysis/blob/master/html_files/3_eda.html)
+ [Notebook 4: Modelos de machine learning](http://htmlpreview.github.io/?https://github.com/trueuoc/houses-data-analysis/blob/master/html_files/4_model.html)

