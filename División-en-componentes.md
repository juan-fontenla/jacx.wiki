# Actividades

## Login

### Descripción

Esta es la actividad inicial de la aplicación, donde el usuario puede:
* Ingresar en la aplicación, ya sea con un usuario y una contraseña o a través de Google/Spotify.
* Registrarse en la aplicación, si aún no ha ingresado.
* Cambiar su contraseña en caso de olvido.

### Componentes utilizados

Para facilitar lo descrito anteriormente, la actividad Login utiliza los siguientes componentes:
* Actividad Login.
* Actividad Register.
* Actividad Reset Password.

### Disparadores

Esta actividad es la actividad inicial y se crea al arrancar la aplicación.

### Flujos

Desde esta actividad se puede acceder:
* Componente Home: Si el nombre y la contraseña introducidos por el usuario son correctos, en caso contrario se mostraría un mensaje de error.O por otra parte, si el usuario selecciona alguno de los botones de conectarse con Google/Spotify.
* Componente Register: Si el usuario selecciona el botón de 'Register'
* Componente Reset Password: Si el usuario solicita recuperar su contraseña.

## Registrarse

### Descripción

En esta actividad el usuario puede registrarse en la aplicación.

### Disparadores

Esta actividad se crea cuando el usuario selecciona el botón de registro desde la actividad de Login.

### Flujos

Cuando el usuario ha rellenado todos los campos y estos no presentan ningún error, se accede a la actividad de Login, desde donde el usuario podrá iniciar sesión y acceder a la aplicación.

## Resetear contraseña

### Descripción

En esta actividad el usuario puede introducir una nueva contraseña en caso de que se olvide de la misma.

### Disparadores

Esta actividad se crea cuando el usuario selecciona la opción de recuperar la contraseña, bien sea desde la actividad de login o la actividad de detalle del usuario.

### Flujos

Desde esta actividad se puede acceder:
* Componente Login: Una vez que el usuario introduce la nueva contraseña, la aplicación vuelve a la actividad de Login para que el usuario pueda iniciar sesión.

## Home

### Descripción

Esta actividad compone uno de los núcleos funcionales de la aplicación, donde un usuario puede:
* Consultar todos sus viajes registrados.
* Crear o unirse a nuevos viajes.
* Ver todos sus álbumes de fotos.
* Explorar los viajes más populares compartidos por otros usuarios,
* Acceder a sus datos de usuario.

### Componentes utilizados

Para facilitar lo descrito anteriormente, la actividad Home utiliza los siguientes componentes:
* Lista de viajes.
* Formulario de creación de viajes.
* Vista de unirse a un viaje.
* Lista de álbumes.
* Perfil del usuario.

### Disparadores

Esta actividad es creada por la actividad de login, una vez el usuario se ha autenticado correctamente en la aplicación.

### Flujos

Desde esta actividad se puede acceder al resto de componentes de la aplicación, al tratarse de una pieza central de la misma:
* Actividad del detalle de un viaje, ya sea creando o uniéndose a un nuevo viaje o accediendo a uno ya existente.
* Actividad de login, si un usuario hace logout desde su perfil.

# Componentes

## Home

Componente que presenta dos inputs donde el usuario puede introducir su nombre y su contraseña, en caso de ser correctos cuando se pulsa sobre el botón de iniciar sesión se lanza la actividad de Home, si no, se muestra un mensaje de error. Además se podría acceder también a la actividad de Home si el usuario pulsa sobre el botón de conectar por Google/Spotify. Por otra parte, se podrían lanzar las siguientes actividades: 
* Actividad de Registro: Si el usuario selecciona el botón de registro.
* Actividad de Resetear contraseña: Si el usuario selecciona el link de resetear contraseña.

## Registrarse

Componente que presenta 4 inputs donde el usuario debe introducir los datos solicitados(nombre, contraseña, correo, fecha de nacimiento) para poder crear una cuenta nueva. En caso de que los datos sean correctos, lanza la actividad de Login cuando el usuario pulsa sobre el botón de registrar, si no, se muestra un mensaje de error.

## Resetear contraseña

Componente que presenta 2 inputs donde el usuario debe introducir la nueva contraseña dos veces, en caso de que ambas coincidan, se lanza la actividad de Login cuando el usuario pulsa sobre el botón de resetear. En caso de que no coincidan, se muestra un mensaje de error.

## Lista de viajes

Componente que presenta en formato lista un conjunto de viajes. Lanza la actividad de detalle de un viaje al pulsar sobre un viaje de la lista.

## Formulario de creación de viajes

Formulario que permite crear un nuevo viaje asociado al usuario. Dispara la actividad de detalle de un viaje si se completa satisfactoriamente la creación del nuevo viaje.

## Unirse a un viaje

Vista desde la cual un usuario puede asociarse a un viaje ya creado. Da acceso la actividad detalle de un viaje si el proceso se completa satisfactoriamente.

## Lista de álbumes

Vista donde se presentan un conjunto de álbumes en formato lista. Al pulsar sobre uno de ellos, se muestran las fotos que estos contienen.

## Perfil de usuario

Vista de los datos de un usuario, desde la que es posible editar dicha información. Se vuelve a la actividad de login en caso de que el usuario pulse sobre el botón del logout desde este componente.

## Seleccionar Ruta

Componente que presenta la actividad de detalle de un viaje. Este fragmento permite añadir, actualizar o eliminar una nueva parada en la ruta indicada y, tiene como objetivo facilitar el registro de nuevas paradas sobre la ubicación seleccionada para el viaje que realiza el usuario.

* Trip Start: permite al usuario iniciar el viaje indicándole según avanza, las paradas asociadas a la ruta creada.
* Trip End: permite al usuario finalizar el viaje de la ruta.

## Lista de amigos de viaje

Este componente se lanza tras pulsar la sección "Friends" del menú de detalle de un viaje. Presenta en formato lista, los amigos asociados a un determinado viaje. 

En este fragmento, el usuario podrá confirmar si están todos los amigos que van a realizar el viaje y, en caso de que falte alguno, podrá añadirlo a través del botón más que lanzará una actividad para asociar un nuevo amigo al viaje.

## Lista de música para el viaje

Este componente se lanza tras pulsar la sección "Music" del menú de detalle de un viaje. Presenta en formato lista, la música añadida por el grupo de amigos que van a realizar el viaje.

En este fragmento, tanto el usuario como el grupo de amigos tienen la posibilidad de añadir más música a través del botón más que lanzará una actividad para agregar una o varias canciones. Además, a través del icono de los tres puntos, se lanza una actividad para ver los detalles de cada una.

## Álbum de viaje

Este componente se lanza tras pulsar la sección "Album" del menú de detalle de un viaje. Presenta en formato lista, las publicaciones sobre el viaje que han hecho cada uno de los usuarios que pertenecen al grupo de amigos. Además, a través del botón más, se lanza una actividad para crear nuevas publicaciones por parte de los usuarios de ese viaje. 
