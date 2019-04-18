
## Descripción
Esta práctica se ha realizado bajo el contexto de la asignatura Tipología y ciclo de vida de los datos, perteneciente al Máster en Ciencia de Datos de la Universitat Oberta de Catalunya. En ella, se aplican técnicas de web scraping mediante el lenguaje de programación Python para extraer así datos de la web https://subastas.boe.es/ y generar un dataset. El resultado es un dataset con información sobre las subastas judiciales y administrativas ocurridas en España desde 2016.


## Miembros del equipo
La actividad ha sido realizada de manera individual por Ander Estebanez Centeno.


## Ficheros del código fuente
* src/main.py: Sirve para ejecutar las clases para las provincia de Cataluña.
* [src/scraper.py](./SubastaBOEScraper): Contiene la implementación de la clase SubastaBOEScraper cuyos métodos generan el conjunto de datos a partir de la web https://subastas.boe.es/.
* [download_html.py](./download_html): contiene la implementación de la clase download_html.py que permite descargar los html de forma visible, o en caso de ser necesario con user_agent y proxys aleatorios.

## Recursos
Subirats, L., Calvo, M. (2019). Web Scraping. Editorial UOC.
Lawson, R. (2015). Web Scraping with Python. Packt Publishing Ltd. Chapter 2. Scraping the Data.
