# Credenciales del club Barcelona

El cliente nos pidió que hagamos una app donde un usuario se pueda loguear y ver su credencial virtual. Además como ta tiene aplicaciones en el Playstore nos pidió que la aplicación tenga el siguiente package name y minSDK:
- Package: com.fcbarcelona.mobile.socios
- MinSDK: API 21 - Android 5.0 (Lollipop)

## LoginActivity
En principio nos pidieron que mediante el login un usuario pueda ver su credencial virtual.

Para ello se necesita:
- Logo de barcelona: [ic_barcelona.png](https://raw.githubusercontent.com/wiki/fagdut-android/fagdut-codigo/res/ic_barcelona.png)
- Color primario: #9C1737
- Color primario oscuro: 72142E
- Colr acento: 314F81

```xml
    <color name="colorPrimary">#9C1737</color>
    <color name="colorPrimaryDark">#72142E</color>
    <color name="colorAccent">#314F81</color>
```

### Datos
Utilizar un arreglo estatico del modelo: Usuario que tiene los siguientes atributos

```java
public class Usuario {
  int id;
  String nombre;
  String apellido;
  String sexo;
  int edad;
  String email;
  String password;
}
```

### Reglas a aplicar:
- Si el usuario esta logueado, entonces no mostrar la pantalla y mostrar HomeActivity.
- Si no se ingresa email, informarlo mediante Toast con mensaje: "Ingrese un email"
- Si el email no es valido, informarlo mediante Toast con mensaje: "Ingrese un email válido"
- Si no se ingresa contraseña, informarlo mediante Toast con mensaje: "Ingrese una contraseña"
- Si se ingresa un email y password invalido, informarlo mediante Toast con mensaje: "Verifique email y contraseña ingresado"
- Si se ingresa un email y password valido, informarlo mediante Toast con mensaje: "Ingreso correcto" y lanzar actividad: HomeActivity


### Imagen:
[[res/socios_login_activity.png|align=center]]
