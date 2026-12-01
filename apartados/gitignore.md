## Archivo .gitignore

Los sistemas de control de cambios están hechos para poder dar seguimiento a la historia de los archivos que forman parte de nuestro proyecto. Sin embargo, siempre estamos trabajando con datos, por lo cual es frecuente que se generen *archivos* derivados de nuestro trabajo.

Estos archivos temporales, compilados, dependencias o credenciales privadas (como contraseñas o llaves de API) no deberían subirse al repositorio, ya que solo ocupan espacio innecesario, generan conflictos entre colaboradores o exponen información sensible.

Para evitar que Git rastree estos elementos y los muestre constantemente como archivos sin seguimiento en `git status`, utilizamos un archivo especial llamado **`.gitignore`**.

---

### 1. ¿Cómo crear un archivo `.gitignore`?

El archivo debe llamarse exactamente `.gitignore` (empezando con un punto y sin ninguna extensión) y ubicarse en la **raíz de tu proyecto**. 

Puedes crearlo directamente desde la terminal ejecutando:
```bash
touch .gitignore
```
*(En Windows PowerShell puedes usar `New-Item .gitignore` o crearlo directamente desde tu editor de código).*

---

### 2. Sintaxis y reglas básicas

Dentro del archivo `.gitignore` escribiremos, línea por línea, los patrones de los archivos o carpetas que queremos que Git ignore:

* **Ignorar un archivo específico:**
  ```text
  secreto.txt
  configuracion_local.json
  ```
* **Ignorar por extensión (usando el comodín `*`):**
  ```text
  *.log
  *.tmp
  *.exe
  ```
* **Ignorar una carpeta completa (terminando con `/`):**
  ```text
  node_modules/
  __pycache__/
  build/
  ```
* **Excepciones (usando `!`):** Si ignoraste toda una extensión pero necesitas conservar un archivo en particular:
  ```text
  *.txt
  !notas_importantes.txt
  ```
* **Comentarios (usando `#`):** Sirven para documentar qué hace cada sección dentro del archivo:
  ```text
  # Archivos del sistema operativo
  .DS_Store
  Thumbs.db
  ```

---

### 3. Ejemplo práctico de un `.gitignore`

Así se vería un archivo `.gitignore` típico para un proyecto de desarrollo:

```text
# Credenciales y variables de entorno
.env

# Dependencias y entornos virtuales
venv/
node_modules/

# Archivos compilados y logs
*.log
*.out
*.o

# Carpetas de editores de código
.vscode/
.idea/
```

---

### 4. ¿Qué pasa si ya subí un archivo antes de agregarlo al `.gitignore`?

El `.gitignore` únicamente evita que Git rastree **archivos nuevos**. Si ya habías hecho `git add` o `git commit` de un archivo anteriormente, Git lo seguirá vigilando aunque lo agregues después.

Para dejar de rastrearlo en el repositorio sin borrarlo de tu computadora, ejecuta:
```bash
git rm --cached <nombre_archivo>
```
*(Si se trata de una carpeta completa, agrega la bandera `-r`: `git rm -r --cached <nombre_carpeta>/`).*

Después de ejecutarlo, realiza un `git commit` para guardar el cambio en el historial.

---

### Recomendación extra
Si no sabes qué archivos deberías ignorar según el lenguaje o framework que estés usando (Python, C, Java, Node, etc.), puedes generar plantillas listas para copiar y pegar en [gitignore.io](https://www.toptal.com/developers/gitignore).

---

[Volver al inicio](../README.md)