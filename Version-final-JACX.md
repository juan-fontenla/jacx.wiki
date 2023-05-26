<p align="center">
  <img src="https://github.com/juan-fontenla/jacx/assets/115803181/a0ed2da7-8b22-4ce4-a97c-c316aef847e4" />
</p>

## Estado inicial

**JACX** se planteó como una aplicación formada por un subsistema de gestión de usuarios que permitiera gestionarlos internamente. Además, que fuera posible permitir a los usuarios registrarse en la aplicación a través de los servicios de Google o bien, mediante Spotify para poder crear listas de música compartidas entre los distintos usuarios.

Además, se gestionó como una API de comunicación con Google Maps que permitiera a los usuarios seleccionar la ruta que fueran a realizar, calcular las distintas alternativas, navegación y ver la información de las cafeterías/gasolineras solicitadas. Se gestiono como una API de gestión de viajes que permitiera a los usuarios crear un nuevo viaje y compartirlo con el resto de los amigos.

## Estado final

**JACX** es una aplicación que facilita la gestión de viajes en grupo y permite realizar diferentes funcionalidades. Entre ellas, permite detectar la ubicación en tiempo real de los miembros del grupo y la posibilidad de crear rutas especificando su origen y destino. Esta aplicación está dirigida para aquellas personas que quieran realizar viajes en grupo ya que su otra función a destacar es la posibilidad de asociar a tus amigos al viaje. 

JACX añade una sección para aquellas personas aventureras y fotógrafas ya que permite crear álbumes de fotos por viaje permitiendo así compartirlos y almacenarlos por usuario. El usuario se podrá registrar directamente en la propia aplicación o tendrá la posibilidad de acceder mediante la cuenta de Google o Spotify. En caso de que acceda mediante la cuenta de Spotify, le mostrará aquellas playlists creadas y sus canciones.

### Sincronización con Google 

Para poder establecer la conexión con una cuenta de google es necesario realizar los siguientes pasos:

1. Crear un nuevo proyecto **jacx** para especificar las [credencias](https://console.cloud.google.com/project/_/google/maps-apis/credentials?utm_source=Docs_Credentials&hl=es-419&_gl=1*1txe4fw*_ga*MjM3MDU4NTIyLjE2Nzk0NDA4Njk.*_ga_NRWSTWS78N*MTY4NTEyMzQyMi4xLjEuMTY4NTEyMzYxOS4wLjAuMA..)

2. Seleccionar la clave API para la que deseas establecer una restricción.

3. Cuando registre la aplicación, incluir el nombre del paquete (com.apm.jacx) para que el servicio de cuentas de Google devuelva la llamada a la aplicación después de autorizarla. Además, se debe añadir la huella digital del certificado.

Una vez realizamos los pasos anteriores, guardamos.

### Sincronización con Spotify

A la hora de comprobar el funcionamiento en Spotify es necesario realizar los siguientes pasos:

1. Registrar la aplicación  [panel de control del desarrollador de Spotify](https://developer.spotify.com/dashboard)
2. Obtener una identificación de cliente (CLIENT_ID)
3. Cuando registre la aplicación, incluir una URI de redirección (jacx://authcallback) para que el servicio de cuentas de Spotify devuelva la llamada a la aplicación después de autorizarla.
4. Agregar el nombre del paquete (com.apm.jacx) y la huella digital de la aplicación, y así, verificar la identidad de la aplicación. Para ello ejecute el siguiente comando en su terminal:

```
keytool -alias androiddebugkey -keystore %HOMEPATH%\.android\debug.keystore -list -v
```

Una vez ejecutado el comando anterior, debería recibir una huella digital similar a esta:

`SHA1: E7:47:B5:45:71:A9:B4:47:EA:AD:21:D7:7C:A2:8D:B4:89:1C:BF:75`

Copia la huella digital y el nombre del paquete e ingrésalo en el [panel de control del desarrollador de Spotify](https://developer.spotify.com/dashboard), en la sección `Editar configuración`.



