## Clonar repositorios privados
Para clonar un repositorio privado necesitas acceso a él, esto se comprueba en la terminal iniciando sesión, sin embargo, al colocar tu contraseña, no te dejará clonarlo por más que lo intentes, esto es porque necesitas de un `token` para acceder a ello.

Ahora, ¿Cómo generamos un token? La verdad es bastante sencilo, primero tenemos que irnos a la sección de `Ajustes` en nuestra cuenta de GitHub y buscar la opción `Ajustes de desarrollador` (Normalmente es la última opción entonces solo tienes que scrollear hasta abajo).

![Mostrar Opción](./imagenes/developer_settings.png)

Una vez dentro, se nos desplegará la siguiente interfaz en donde se nos dará la opción de generar un token, en este caso nosotros crearemos un token clásico.

![Menu DevSet](./imagenes/token.png)

Ahora simplemente tenemos que configurar nuestro token. Para tener acceso al repositorio privado, así como poder hacer modificaciones (`push`, `pull`, `fetch`, etc.) tenemos que marcar la casilla `repo`. También podemos elegir el tiempo de expiración de nuestro token o si queremos que sea permanente. En este caso, yo elegí 90 días.

![Menú tokens](./imagenes/token_generate.png)

Damos click en `Generar token` y nos aparecerá la ventana anterior con la opción de copiar nuestro token (Inicia con *ghp*). No olvides guardarlo en un lugar importante ya que **no podrás acceder a él de ninguna manera después**, por lo que tendrás que generar un nuevo token.