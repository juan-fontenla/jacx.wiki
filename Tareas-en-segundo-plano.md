A continuación, se muestran las tareas en segundo plano y corrutinas necesarias para la aplicación JACX.

### Visualización de mapas y GPS

### Conexión y Comunicación con Spotify para la gestión de listas de reproducción.

En la aplicación se puede acceder a Spotify mediante el email del usuario, desde la página principal. Una vez logueado, al hacer click en la opción de música del menú, el usuario podrá:

 * visualizar la lista de playlist creadas por el usuario en Spotify
 * hacer click en la opción "Continue via Spotify", en ese momento, empezará a sonar música aleatoria desde la aplicación Spotify. 

La estructura se mantiene, en este caso, un único fragment donde se muestra el contenido de las playlist recuperadas de Spotify en un recyclerview. 