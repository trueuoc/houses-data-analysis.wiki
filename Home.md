# Houses data analysis:

<br />
<p align="center">
<img src="https://github.com/trueuoc/spa_housing_crawler/blob/master/assets/image.png" width='400' class="centerImage">
</p>
<br />

Este proyecto ha sido desarrollado por **Marcos Rullan** y **Haritz Laboa**, en el marco de la asignatura Ciclo y vida de los Datos del máster de Ciencia de Datos de la UOC. En el se ha elaborado la parte de integración, limpieza y análisis de los datos obtenidos por el proyecto [spa_housing_crawler](https://github.com/trueuoc/spa_housing_crawler)

Para la elaboración del proyecto se creó un [Pipeline](https://github.com/trueuoc/houses-data-analysis/blob/master/pipeline%20HOUSES.txt) que contiene un boceto preliminar de los pasos a seguir para mantener un orden durante todo el proceso. Tal y como se puede leer en el pipeline, para el estudio solo se han usado datos de Bizkaia y Gipuzkoa, a fin de acotar un tanto el alcance. No obstante, el proceso es perfectamente extrapolable a otras provincias y comunidades de España.

Ya con el pipeline expuesto, vamos a mostrar la diferente información que contiene el proyecto y su estructura. Éstas son las diferentes partes que componen el proyecto:

+ [Raw data](https://github.com/trueuoc/houses-data-analysis/tree/master/raw_data): Contiene todos los ficheros con los datos que se obtuvieron en la práctica anterior (aún sin tratar)
+ [Processed data](https://github.com/trueuoc/houses-data-analysis/tree/master/processed_data): Contiene los datos procesados en varias etapas de nuestro estudio:
     + [house_integrated.csv](http://localhost:8890/edit/Documents/DATA%20SCIENCE/-%20Projects%20in%20Python%20-/Spanish%20housing%20crawler/houses-data-analysis/processed_data/houses_integrated.csv): Contiene los datos que se usan en el estudio (aún sin tratar) tras integrar los diversos archivos
     + [house_cleaned.csv](http://localhost:8890/edit/Documents/DATA%20SCIENCE/-%20Projects%20in%20Python%20-/Spanish%20housing%20crawler/houses-data-analysis/processed_data/houses_cleaned.csv): Contiene los datos que se usan el estudio tras haber sido debidamente tratados

+ [Notebooks](https://github.com/trueuoc/houses-data-analysis/tree/master/notebooks): Contiene los scripts de código creados con los notebooks de Jupyter para realizar las diferentes tareas del proyecto.

Dada la extensión del estudio, se ha decidido dividir el estudio en seis notebooks, los cuales se muestran ya renderizados en los siguientes enlaces:

+ [Notebook 0: descripción del dataset](http://htmlpreview.github.io/?https://github.com/trueuoc/houses-data-analysis/blob/master/html_files/0_descripcion_dataset.html)
+ [Notebook 1: Integración de los datos](http://htmlpreview.github.io/?https://github.com/trueuoc/houses-data-analysis/blob/master/html_files/1_integracion_datos.html)
+ [Notebook 2: Limpieza de los datos](http://htmlpreview.github.io/?https://github.com/trueuoc/houses-data-analysis/blob/master/html_files/2_limpieza_datos.html)
+ [Notebook 3: Estudio de las variables para su seleccion](http://htmlpreview.github.io/?https://github.com/trueuoc/houses-data-analysis/blob/master/html_files/3_eda.html)
+ [Notebook 4: Modelos de machine learning](http://htmlpreview.github.io/?https://github.com/trueuoc/houses-data-analysis/blob/master/html_files/4_model.html)
+ [Notebook 5: Conclusiones](http://htmlpreview.github.io/?https://github.com/trueuoc/houses-data-analysis/blob/master/html_files/5_conclusiones.html)
