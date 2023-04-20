A continuación, se muestran las tareas en segundo plano y corrutinas necesarias para la aplicación JACX.

### Visualización de mapas y GPS

Una vez el usuario crea una nueva ruta se carga el mapa de google maps, además, en una actividad en segundo plano se obtiene la localización del usuario, esto es necesario en todo momento para poder indicarle la distancia y duración hasta el punto seleccionado.

Para la visualización del mapa, este se introdujo en el fragment de detalles de la ruta. Por otra parte, para la localización se creó un servicio que se encarga de obtener la posición del usuario cada x segundos, este servicio se enlaza con una actividad que recibe los datos de la posición y se envían al fragment que contiene el mapa para actualizar la ubicación del marcador del mapa.

### Conexión y Comunicación con Spotify para la gestión de listas de reproducción.

En la aplicación se puede acceder a Spotify mediante el email del usuario desde la pantalla de login. Una vez dentro, al hacer click en la opción de música del menú, el usuario podrá:

 * visualizar la lista de playlist creadas por el usuario en Spotify
 * hacer click en la opción "Continue via Spotify", en ese momento, empezará a sonar música aleatoria desde la aplicación Spotify. 

Actualmente, no hay una actividad en segundo plano, el objetivo es que en las siguientes iteraciones se obtenga la canción que está sonando en Spotify y se muestre en la aplicación.

La estructura se mantiene, en este caso, un único fragment donde se muestra el contenido de las playlist recuperadas de Spotify en un recyclerview. 