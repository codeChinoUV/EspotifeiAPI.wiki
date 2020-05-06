**Espotifei API** cuenta con un sistema de versiones, en cada versión existen categorias que contienen los endpoint de dicha categoria:
* Versión 1: 
  * Login
    * [/v1/login]()
  * Usuarios
    * /v1/usuario
  * Creadores de contenido
    * /v1/creador-de-contenido
    * /v1/creador-de-contenido/artistas
    * /v1/creador-de-contenido/artista/<int: id_artista>
    * /v1/creador-de-contenido/generos
    * /v1/creador-de-contenido/generos/<int: id_genero>
    * /v1/creador-de-contenido/buscar/<string: cadena_busqueda>
    * /v1/creador-de-contenido/<int: id_creador_de_contenido>
    * /v1/creador-de-contenido/<int: id_creador_de_contenido>/artistas
  * Albumes
    * /v1/creador-de-contenido/album
    * /v1/creador-de-contenido/album/<int: id_album>
    * /v1/creador-de-contenido/<int: id_creador_de_contenido>/album
    * /v1/creador-de-contenido/<int: id_creador_de_contenido>/album/<int: id_album>
    * /v1/album/buscar/<string: cadena_busqueda>
  * Generos
    * /v1/generos
  * Canciones
    * /v1/creador-de-contenido/album/<int: id_album>/cancion
    * /v1/creador-de-contenido/album/<int: id_album>/cancion/<int: id_cancion>
    * /v1/creador-de-contenido/<int: id_creador_de_contenido>/album/<int: id_album>/cancion
    * /v1/creador-de-contenido/<int: id_creador_de_contenido>/album/<int: id_album>/cancion/<int: id_cancion>
    * /v1/creador-de-contenido/canciones
    * /v1/cancion/buscar/<string: cadena_busqueda>
    * /v1/cancion/genero/<int: id_genero>
  * Valoraciones
    * /v1/cancion/<int: id_cancion>/valoraracion
  * Listas de reproducción
    * /v1/lista-de-reproduccion
    * /v1/lista-de-reproduccion/<int : id_lista-de-reproduccion>
    * /v1/lista-de-reproduccion/buscar/<string: cadena_busqueda>
    * /v1/lista-de-reproduccion/radio
  * Disqueras
    * /v1/creador-de-contenido/disquera
  * Historial de reproducción
    * /v1/usuario/historial-reproduccion