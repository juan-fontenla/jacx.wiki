# Actividades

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

## Lista de viajes

Componente que presenta en formato lista un conjunto de viajes. Lanza la actividad de detalle de un viaje al pulsar sobre un viaje de la lista.

## Formulario de creación de viajes

Formulario que permite crear un nuevo viaje asociado al usuario. Dispara la actividad de detalle de un viaje si se completa satisfactoriamente la creación del nuevo viaje.

## Unirse a un viaje

Vista desde la cual un usuario puede asociarse a un viaje ya creado. Da acceso la actividad detalle de un viaje si el proceso se completa satisfactoriamente.

## Lista de álbumes

Vista donde se presentan un conjunto de álbumes en formato lista. Al pulsar sobre uno de ellos, se muestran las fotos que estos contienen.

## Perfil de usuario

Vista de los datos de un usuario, desde la que es posible editar dicha información. Se vuelve a la actividad de login en caso de que el usuario haga logout desde este componente.