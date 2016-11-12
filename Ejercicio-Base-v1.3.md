# v1.3 - Lista de personajes

En la versión v1.3.x agregamos la lista de personajes en la MainActivity, y de alli con un menu item iremos a la actividad de búsqueda, permitiendo ir al detalle mediante un click en la celda de la lista o utilizando un filtro de busqueda por nombre.

# v1.3.1 - Implementacion de lista con adapter

Utilizando el repositorio que ya tenemos mostraremos una lista de nombres, mediante el correcto uso de un adaptador.

### Repositorio de datos
Sin cambios

### Reglas a aplicar
Ninguna

### Modificación Actividad: ActivityMain
- Agregar un ListView a activity_main.xml. 
- Crear una clase adaptadora que extienda a _ArrayAdapter_
- Crear el layout que utilizará cada celda y utilizarlo en el adaptador creado.
- Asociar el correspondiente Adapter para que muestre la lista de nombres de personajes en el metodo **onCreate** de la actividad ActivityMain.

### Flujo de Actividades
Sin cambios

_Trip trick: utilizar un intent para lanzar una nueva actividad_

[Pull Request con los cambios](https://github.com/fanky10/fagdut-codigo/pull/4/files)
