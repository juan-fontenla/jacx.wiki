En nuestra app usamos almacenamiento interno implementado por SharedPreferences. En el almacenamos los siguientes valores:

- Google token: El token de acceso de la API de Google, único por usuario
- Spotify token: El token de acceso de la API de Spotify, único por usuario.

Los guardamos en el almacenamiento interno debido a que son datos sensibles y desde Android 10 este almacemiento permanece cifrado.