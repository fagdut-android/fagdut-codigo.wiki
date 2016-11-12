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

_Trip trick: revisar como se extiende un adaptador_

[Pull Request con los cambios](https://github.com/fanky10/fagdut-codigo/pull/4/files)


# v1.3.2 - Modificación repositorio de Strings a uno de Objects

Modificar el repositorio de Strings estatico que tenemos por un modelo de datos mas complejo: arreglo de objetos.
Para ello agregaremos una nueva entidad: PersonajeModel que tendra el nombre y el recurso de imagen.

### Repositorio de datos
Se agrega la entidad PersonajeModel en el paquete data, con los siguientes atributos:

```java

public class PersonajeModel {
    private String mName;
    private int mImageResource;

    PersonajeModel(String mName, int mImageResource) {
        this.mName = mName;
        this.mImageResource = mImageResource;
    }

    public String getName() {
        return mName;
    }

    public int getImageResource() {
        return mImageResource;
    }
}

```

Se modifica el repositorio de datos para que el metodo: findAll() devuelva un arreglo de modelos.

### Reglas a aplicar
Ninguna

### Modificación Adaptador
- Modificar tanto la creacion como el generic type para que sea compatible con PersonajeModel
- Modificar la creación de la vista para que tome el nombre del personaje
- Modificar la creación de la vista para que tome la imagen del personaje mediante el metodo:
ImageView ivPersonaje = (ImageView) convertView.findViewById(R.id.iv_personaje);
ivPersonaje.setImageResource(modeloPersonaje.getImageResource());

### Modificación Actividad: ActivityMain
- Modificar la creación del Adapter pasándole la lista de personajes.

### Flujo de Actividades
Sin cambios

[Pull Request con los cambios](https://github.com/fanky10/fagdut-codigo/pull/5/files)


