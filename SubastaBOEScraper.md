### Descripción
La clase permite descargar de la web _https://subastas.boe.es/_ todas las subastas que cumplan los filtros aplicados. 

### Argumentos
* _http_: Clase download_html configurada. Se descargarán todos los enlaces con la configuración de este objeto.

### Métodos
* _setFilter_: Crea la URL a scrapear a través de los filtros especificados.
  * resetFilter: Indica si se quiere añadir un filtro a los ya indicados o si se inicializan todos
  * [Estado](./Valor-de-estado-subasta): Estado del la subasta.
  * [tipo_Bien](./Valores-de-tipo-de-bien): Tipo de bien que se está subastando.
  * [provincia](./Valor-de-provincia): Código de la provincia de las subastas.
  * fchFin: Fecha inicio de la subasta
  * fchIni: Fecha fin de la subasta            

* _getSubastaLink(self, url = "", listSubastas = None)_: Extrae todas las subastas existentes en en la url.
  * _url_: Url con los filtros aplicados. Si no se indica nada se usará el parametro url del objeto.
  * _listSubastas_: Listado de subastas ya generados. Las subastas se incluirán a esta lista. 
* _setListSubasta(self, listSubastas)_: Carga una lista de subastas para luego poder ser scrapeadas. Antes comprueba que no haya ningún elemento en la lista sin todos los campos imprescindibles informado y descarta los registros erróneos.
  * listSubastas: Lista de subastas. Cada subasta será un diccionario con al menos los campos __codSubasta__,  __link__ y __estado__. 
* ___evaluate_complexity(self)__: Evalua la complejidad del scrapeo
* ___scrape_StructGeneral(self, urlSubasta, prefij="", sufij="")_: Código que permite scrapear las pestañas que tienen una estructura genera de tabla. 
  * urlSubasta: URL que a scrapear
  * prefij: Prefiero en cada uno de los keys generados  
  * sufij: Sufijo en cada uno de los keys generados
* ___scrape_Pujas(self,urlSubasta)_: Código que permite scrapear la pestaña de pujas. 
  * urlSubasta: URL que a scrapear           
* ___scrape_Lote(self,urlSubasta)_: Código que permite scrapear la pestaña de lotes. 
  * urlSubasta: URL que a scrapear           
* ___scrape_Interesados(self,urlSubasta)_: Código que permite scrapear la pestaña de interesados. 
  * urlSubasta: URL que a scrapear           
* ___scrape_Acreedores(self,urlSubasta)_: Código que permite scrapear la pestaña de acredores. 
  * urlSubasta: URL que a scrapear           
* ___scrape_execute(self,argument, url, index)_: Código que permite parametrizar el tratamiento que se tiene que hacer según el nombre de la pestaña de la url principal. 
  * argument: Nombre de la pestaña. Según el nombre se aplicará un method u otro.
  * url: URL para acceder a la pestaña
* _scrape(self, soloPendienteScrap=False)_: Scrapea todas las subastas de la lista de subastas. 
  * soloPendienteScrap: Indica si solo se quieren scrapear las subastas que están pendientes de scrapear.
* _getErrors(self)_: Contar el número de subastas con error o pendientes de scrapear.
* _data2csv(self, path, dictFilename={})_: El siguiente método extrae el diccionario con todos los campos disponibles a csv. Se generará un csv diferenciado para las subastas, lotes, pujas, interesados y acreedores.
  * path: Directorio en el que guardar los csv.           
  * dictFilename: Permite definir el nombre de algun csv de salida. El formato del parametro tiene que ser diccionario y con nombres específicos.        
