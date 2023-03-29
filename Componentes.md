# Actividades

## Home

### Descripción

Esta actividad compone uno de los núcleos funcionales de la aplicación, donde un usuario puede:
* Consultar todos sus viajes registrados
* Crear o unirse a nuevos viajes 
* Ver todos sus álbumes de fotos 
* Explorar los viajes más populares compartidos por otros usuarios 
* Acceder a sus datos de usuario

### Disparadores

Esta actividad es creada por la actividad de login, una vez el usuario se ha autenticado correctamente en la aplicación.

### Flujos

Desde esta actividad se puede acceder al resto de componentes de la aplicación, al tratarse de una pieza central de la misma:
* Actividad del detalle de un viaje, ya sea creando o uniéndose a un nuevo viaje o accediendo a uno ya existente.
* Actividad de login, si un usuario hace logout desde su perfil.