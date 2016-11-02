# Curso Android - Fagdut.

# Ejercicio Base

Este ejercicio propone una integración de conocimientos del alumno, creando una aplicación desde cero con los conocimientos obtenidos hasta ahora. La aplicación a construir ayuda a encontrar a los personajes de Game Of Thrones, visualizar información sobre ellos como puede ser si están vivos en la temporada actual o si murieron, cuando fue.

## v1.0.0 - Inicial

El alumno debe crear una aplicación desde cero, teniendo en cuenta:
- El nombre de la aplicación
- El nombre del paquete
- El minSDK debe ser 18
- La actividad principal o main con nombre: MainActivity y su correspondiente layout asociado: activity_main.xml

El usuario al iniciar la aplicación debe poder ver un mensaje de bienvenida:
"Bienvenido al ejercicio base"
Color primario: #795548
Color primario oscuro: #5D4037

Se debe prestar especial atención al buen uso de las herramientas del marco de trabajo, como son los recursos.



## v1.2.0 - Detalle del personaje

### Repositorio de datos
- Crear un nuevo package: data
- Crear una clase Repositorio que tenga un metodo estatico que devuelva un String[] de nombres de personajes.

### Modificación Actividad: ActivityMain
- Agregar botón con texto: "Ir"
- Cambiar el mensaje de bienvenida por: "Detalle de personaje".

### Agrega Actividad: DetalleActivity
- Se debe crear una nueva Actividad: DetalleActivity con el layout asociado correspondiente: activity_detalle.xml
- La misma muestra simplemente el nombre del primero de los personajes.

### Flujo de Actividades
- ActivityMain debe lanzar DetalleActivity

_Trip trick: utilizar un intent para lanzar una nueva actividad_

[Pull Request con los cambios](https://github.com/fanky10/fagdut-codigo/pull/1/files)

## v1.2.1 - Busqueda de personaje

### Repositorio
Sin cambios

### Modificación Actividad: ActivityMain
- Cambiar el mensaje de bienvenida por: "Busqueda de personajes".
- Modificar botón con texto: "Nueva Busqueda"

### Agrega Actividad: Busqueda Activity
- Se debe crear una nueva Actividad: BusquedaActivity con el layout asociado correspondiente: activity_busqueda.xml
- Al hacer click en el boton "Buscar" entonces buscar con el texto ingresado en la lista de elementos guardados en el repositorio.
- Se desea que se vea de la siguiente forma:

[[res/v1.2.0-SearchActivity.png|align=center]]


### Reglas a aplicar:
- Si no se encuentra el nombre ingresado, mostrar un Toast comentando la situacion.
- Si el nombre ingresado es vacio, mostrar un Toast comentando la situacion.
- Si se encuentra el nombre ingresado, mostrar la actividad de detalle con el nombre encontrado.
El nombre ingresado puede contener una parte del nombre en la base de datos.

### Flujo de Actividades
- MainActivity debe lanzar BusquedaActivity
- BusquedaActivity debe lanzar (segun corresponda) DetalleActivity

**Trip trick:**
- _Utilizar String.contains(String) para comparar los distintos valores_
- _Utilizar Intent.putStringExtra para pasar el valor encontrado a la actividad de detalle_

[Pull Request con los cambios](https://github.com/fanky10/fagdut-codigo/pull/7/files)


