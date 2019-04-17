### Descripción
Esta clase es un descargador de archivos HTML que permite configurar como  se quiere hacer la descarga (tiempos de espera, incognito, ...)

### Argumentos
* _url_: URL que se quiere descargar.
* _incognito_: Indica si se quiere acceder a la url de forma incognita o normal
* _tiempo_: Tiempo máximo a esperar después de cada descarga.
* _rSeed_: Valor inicial del Seed del random
* _proxys_: Listado de proxys a utilizar en caso de acceder en incognito
* _agents_: Listado de user-agents a utilizar en caso de acceder en incognito

### Methods:
* _setURL(self, url)_: Cambia la URL a descargar.
  * url: URL que se quiere extraer 
* _changeIncognito(self)_: Cambia la configuración entre incognito y no incognito.
* _setTiempo(self,tiempo)_: Cambia el parametro de tiempo, que modifica el tiempo de espera después de cada extracción.
  * tiempo: Tiempo máximo de espera entre cada extracción
* _getHtml(self)_: Descarga el fichero HTML de la url de la configuración. Si está en incognito se aplicará un usar_agent y proxy aleatorio de la lista configurada, sino usara el user_agent y proxy por defecto.