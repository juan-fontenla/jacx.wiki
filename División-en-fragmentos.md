# Home

En la pantalla principal, cada uno de las vistas accesibles desde el menú inferior será un fragmento, de forma que en dispositivos más grandes estos se puedan mostrar agrupados, por ejemplo, en formato dashboard. A su vez, cada uno de estos fragmentos puede estar divido a su vez en subfragmentos:

## Crear/unirse a un viaje

La lista de usuarios está compuesta por el fragmento con la lista y los botones de crear/unirse. Las pantallas a las que conducen estos botones estarán a su vez en un fragmento propio cada una, de forma que en dispositivos más grandes se pueda llegar a visualizar conjuntamente la lista de usuarios y las vistas de crear o unirse a un nuevo viaje.

## Fotos de álbumes

De forma parecida al caso anterior, la vista de álbumes deberá tener una lista con los nombres de todos los álbumes y, a su vez, las fotos de un álbum se muestran en un fragmento diferente, de forma que en dispositivos tipo tablet se puedan visualizar simultáneamente la lista de álbumes y las fotos de aquel que esté seleccionado.

Este fragmento a su vez dispondrá de otro fragmento que se cargará por encima de este al pulsar el botón de la esquina inferior derecha. su función será mostrar una ventana que permita crear un albúm y añadir imagenes (tambien a un album existente). Utilizaremos un fragmento debido a su posible reutilización.

## Lista de música

En este caso se trata de un fragmento que permite visualizar una lista con toda la música cargada en la aplicación por el usuario. Dispone de un botón superior para iniciar sesión en spotify. este inicio de sesión se ejecutará deste un fragmento. También será posible añadir música a través de dicha plataforma. Para esto bastará con pulsar el botón flotante de la vista y se abrirá un nuevo fragmento donde se permite añadir canciones nuevas a la lista.

## Lista de explorar

Desde este fragmento es posible ver una lista de viajes de otros usuarios. Si el usuario hace click en alguno de ellos se abrería otro fragmento, el cual cargaría el detalle de dicho viaje, sea la ruta y las fotos disponibles.

# Detalle de la ruta

En la pantalla de detalle de la ruta, cada uno de las vistas accesibles desde el menú inferior será un fragmento. A su vez, cada uno de estos puede estar divido en subfragmentos:

## Seleccionar Ruta

Está compuesta por un único fragmento para mostrar los detalles de avance de la ruta seleccionada a través de un progresbar y el nombre de las rutas creadas por el usuario a lo largo del viaje. Las pantallas a las que conducen tanto el botón crear como el de guardar estarán a su vez en un fragmento propio cada una.

## Lista de amigos de viaje

La lista de amigos de viaje está compuesta por un único fragmento para mostrar aquellos que se han unido al viaje. La pantalla a la que conducen el botón de crear estará en un fragmento propio.

## Lista de música para el viaje

La lista de música para el viaje está compuesta por un único fragmento para mostrar aquella música disponible para el viaje. La pantalla a la que conduce el botón de crear estará en un fragmento propio al igual que la pantalla que conduce el botón de tres puntos.

## Álbum de viaje

La lista de álbum de viaje está compuesta por un único fragmento para mostrar las publicaciones que han decidido añadir cada uno de los usuarios a lo largo del viaje. La pantalla a la que conduce el botón de crear estará en un fragmento propio.