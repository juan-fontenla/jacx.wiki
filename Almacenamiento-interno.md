En nuestra app usamos almacenamiento interno implementado por SharedPreferences. En el almacenamos los siguientes valores:

- Google token: El token de acceso de la API de Google, único por usuario
- Spotify token: El token de acceso de la API de Spotify, único por usuario.
- DB token: El token de acceso del backend, único por usuario, se genera aleatoriamente cuando el usuario se registra y caduca cada cierto tiempo.
- Información del usuario: Cada vez que el usuario se registra se almacena su información de usuario.

Los guardamos en el almacenamiento interno debido a que son datos sensibles y desde Android 10 este almacenamiento permanece cifrado.