Esta clase es un descargador de archivos HTML que permite configurar como  se quiere hacer la descarga (tiempos de espera, incognito, ...)

## Argumentos
* url: URL que se quiere descargar.
* incognito: Indica si se quiere acceder a la url de forma incognita o normal
* tiempo: Tiempo máximo a esperar después de cada descarga.
* rSeed: Valor inicial del Seed del random
* proxys: Listado de proxys a utilizar en caso de acceder en incognito
* agents: Listado de user-agents a utilizar en caso de acceder en incognito

## Methods:
* setURL(self, url): Cambia la URL a extraer.
** url: URL que se quiere extraer 
* changeIncognito(self): Cambia la configuración entre incognito y no incognito.
* setTiempo(self,tiempo): Cambia el parametro de tiempo, que modifica el tiempo de espera después de cada extracción.
** tiempo: Tiempo máximo de espera entre cada extracción
* getHtml(self): Descarga el fichero HTML de la url de la configuración. Si está en incognito se aplicará un usar_agent y proxy aleatorio de la lista configurada, sino usara el user_agent y proxy por defecto.