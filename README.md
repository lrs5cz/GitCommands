# Tutorial básico para usar comandos de git en terminal

## Tabla de contenidos

- [Instalar git en tu computadora](#instalación-de-git)
- [Hacer una copia local del repositorio](#1-hacer-una-copia-del-repositorio-en-tu-computadora)
- [Hacer cambios en el repositorio](#2-hacer-cambios-en-el-repositorio)
- [Manejo de Ramas](#3-ramas)
- [Actualizar repositorio local](#4-actualizar-repositorio-local)
- [Ver historial de commits](#5-historial-de-commits)
### Apartados
- [Copiar repositorio privado](./apartados/repositorio_privado.md)
- [Archivo .gitignore](./apartados/gitignore.md)
- [Forkear un repositorio](./apartados/fork_repositorio.md)

---

## Instalación de git

Git es una herramienta que nos ayuda mucho al momento de colaborar en proyectos y actualizar repositorios, por lo cual es indispensable saber manejarla adecuadamente, ya que es algo que usaremos en toda nuestra vida laboral.

Antes de empezar, tenemos que descargar `git` en nuestra computadora, para poder tener acceso a los comandos de la misma.

**En Windows:**
Abre tu terminal y ejecuta lo siguiente:
```bash
winget install --id Git.Git -e --source winget
```
***
**En MacOs:**
* Opción 1: Ejecuta cualquier comando de `git` (Ejemplo: `git --version`) y se desplegará una ventanilla con la opción de instalarlo.
* Opción 2: Si se tiene instalado `Homebrew`, puedes ejecutar el siguiente comando:
```bash
brew install git
```
***
**En Linux:**
Utiliza el gestor de paquetes de tu distribución desde la terminal:
*Ubuntu/Debian:*
```bash
sudo apt update
sudo apt install git
```
*Fedora:*
```bash
sudo dnf install git
```
*Arch Linux:*
```bash
sudo pacman -S git
```
***
Una vez hecho lo anterior, tenemos que comprobar que `git` se haya instalado correctamente, para lo cual usaremos el comando `git --version`, con el fin de comprobar que hay una versión instalada.

Comprobado esto, procederemos a la configuración. Tenemos que configurar nuestro *usuario* y *correo electrónico* para futuros commits de la siguiente manera:
```bash
git config --global user.name "Tu Usuario"
git config --global user.email "tu@correo.com"
```
Ahora si, ya tenemos `git` configurado en nuestra computadora para los proyectos a futuro que tengamos que realizar.

---

## 1. Hacer una copia del repositorio en tu computadora

Para trabajar en un proyecto, no es muy práctico estar subiendo y bajando archivos de **GitHub**, por lo cual es necesario que tengamos acceso al repositorio directamente de nuestra computadora.

Pero, ¿cómo hacemos esto? Pues esto se logra gracias al comando `git clone`, el cual básicamente hace una copia local del repositorio en nuestro dispositivo. La estructura básica del comando es la siguiente:
```bash
git clone https://github.com/usuario/repositorio
```

En dado caso de querer guardar el repositorio con un nombre de carpeta específico, simplemente se especifica después del url.
```bash
git clone https://github.com/usuario/repositorio nombre-carpeta
```
También se pueden clonar solamente ramas con la siguiente estructura:
```bash
git clone -b nombre-rama https://github.com/usuario/proyecto.git
```

Pero ahora llevémoslo a la práctica, hay que intentarlo con este mismo repositorio ejecutando el siguiente comando:
```bash
git clone https://github.com/lrs5cz/GitCommands TutorialGit
```
Este comando debería copiar el repositorio en una carpeta llamada TutorialGit.

Cabe resaltar que van a haber repositorios privados donde tendremos que tener acceso a ellos para poder copiarlos en nuestra computadora, para ello dejamos el siguiente apartado: [Clonar Repositorios Privados](./apartados/repositorio_privado.md)

---
## 2. Hacer cambios en el repositorio

Ya con el repositorio en nuestro dispositivo, podemos empezar a trabajar en los archivos del mismo, pero, ¿Cómo vamos a subir las versiones actualizadas?

Antes de ello, es una buena práctica verificar el estado actual de nuestro directorio de trabajo, para lo cual usaremos el comando `git status`. Este nos mostrará tres cosas: 
1. Nos muestra en verde los archivos o modificaciones que hemos agregado y se encuentran listos para incluirse en el siguiente commit.
2. Nos muestra en rojo los archivos que no hemos agregado pero git sí los detecta o detecta modificaciones no agregadas.
3. Nos muestra en rojo los archivos creados que git aún no vigila (a menos de que se incluyan en un `.gitignore`)
- **Nota:** Verificar apartado: [Archivo .gitignore](./apartados/gitignore.md)


Para poder registrar nuestras modificaciones o adiciones, vamos a usar los comandos `git add` y `git commit`. Primero tendremos que agregar las modificaciones de nuestros archivos de la siguiente manera:
```bash
git add nombre_archivo
```
Sin embargo, habrá veces donde queramos incluir bastantes archivos en un mismo commit, para ello ejecutaremos lo siguiente:
```bash
git add .
```

Una vez con los archivos listos, vamos a incluirlos en un commit de la siguiente manera:
```bash
git commit -m "Descripción del commit"
```

Sin embargo, puede suceder que una vez hecho el commit nos demos cuenta de algún error que realizamos o alguna modificación que faltó hacer y no queremos ensuciar el historial con otro commit, para ello usaremos `--amend`, que básicamente reemplaza el commit anterior por uno nuevo, de la siguiente manera:
```bash
git commit --amend -m "Descripción del nuevo commit"
```

Ahora bien, `git commit` solo incluye nuestras modificaciones de una manera local, pero de nada nos sirve tenerlos en nuestra computadora en un trabajo colaborativo, para ello necesitamos también actualizar el repositorio donde estamos trabajando. Esto se logra gracias a `git push`.
```bash
git push origin main # Forma estandar de git push
```

---
## 3. Ramas 
A veces solo queremos modificar alguna sección de nuestro proyecto sin afectar alguna otra, sin embargo, puede haber una sobrecarga de archivos cada que hacemos commits al proyecto, lo cual puede resultar confuso a largo plazo. Para resolver esto, existen las **ramas**, las cuales nos ayudan a hacer cambios aislados al proyecto sin afectar al código principal (`main`).

### 3.1 Creación y trabajo en ramas
Para crear una rama usaremos el comando `git branch`. El comando por sí solo se encarga de enlistar las ramas activas dentro del proyecto, pero para crear una ejecutaremos lo siguiente:
```bash
git branch <nombre_rama>
```

Sin embargo, este comando solo crea la rama de trabajo, para poder trabajar en una rama utilizaremos el comando `git switch`, el cual se encarga de ir cambiando de rama en rama. Para cambiar de rama ejecutamos lo siguiente:
```bash
git switch <nombre_rama>
```
Nos debería de imprimir en la terminal que ahora estamos trabajando en la rama especificada o, de ya estar ubicado previamente en dicha rama, debería imprimir que ya estabas antes en ella.

También podemos crear la rama directamente con `git switch` de la siguiente manera:
```bash
git switch -c <nombre_rama>
```
Esto es útil para ahorrarte el paso de crear la rama y luego cambiar a ella.
### 3.2 Actualizar cambios de ramas
Cuando estamos trabajando en una rama, no vamos a subir nuestros commit directamente a la rama `main` de nuestro repositorio, sino que vamos a hacerlo a nuestra respectiva rama. para ello ajustaremos la forma estándar de `push` que vimos anteriormente, de la siguiente manera:
```bash
git push origin <nombre_rama>
```
De esta forma, nuestros cambios se suben en nuestra rama adecuadamente, sin mover nada del main.
### 3.3 Integración de ramas
Una vez que hayamos terminado el trabajo en una rama, querremos integrarla al proyecto, para ello tendremos que cambiar de rama a la receptora (usualmente `main`) y utilizar `git merge` para integrar los cambios de la rama en la que hemos estado trabajando. Esto se hace de la siguiente manera:
```bash
git switch <rama_receptora> # Generalmente main
git merge <nombre_rama>
```
Por ejemplo, estamos trabajando en un proyecto con una rama `interfaz` en donde se está implementando una interfaz gráfica para el proyecto. Una vez finalizada se integra al proyecto de la siguiente manera.
```bash
git switch main # Rama Receptora
git merge interfaz # Rama trabajada
```
### 3.4. Eliminación/Renombración de ramas
Una vez integrada nuestra rama, ya no la necesitamos, puesto que los cambios ya se están reflejando en `main` o en alguna otra rama donde lo hayamos integrado. Una buena práctica es eliminar estas ramas para que ya no ocupen espacio en nuestro proyecto.
Esto se hace de la siguiente manera:
```bash
git branch -d <nombre_rama>
```
Si se quiere forzar la eliminación de la rama (si tiene cambios sin fusionar que se quieren descartar), reemplaza `-d` por `-D`.

Para eliminar la rama en el repositorio original, se utiliza:
```bash
git push origin --delete <nombre_rama>
```
Para modificar el nombre de una rama se ejecuta lo siguiente (dentro de la rama en la que se quiere hacer el cambio de nombre):
```bash
git branch -m <nuevo_nombre>
```
---
## 4. Actualizar repositorio local

Para actualizar nuestro repositorio local, utilizaremos `git pull` (básicamente `git fetch` + `git merge`), que se encarga básicamente de conectarse al servidor remoto (`origin`) descarga los nuevos commits, ramas y etiquetas que otros hayan subido, guardando los cambios en sus respectivas ramas (`git fetch`) e integra estos cambios en el repositorio local (`git merge`).

```bash
git pull
```
---
## 5. Historial de commits
Para verificar el historial de commits desde la terminal usamos `git log`. El comando por si solo nos muestra todos los commits que se han hecho con sus respectivos datos y descripción, sin embargo, hay maneras para visualizar de una manera diferente este historial.

* En una sola línea
```bash
git log --oneline
```
* Gráfico visual de ramas y merges
```bash
git log --oneline --graph --all
```
* Limitar commits mostrados a cierto número
```bash
git log -n 5 # Limita los commits a 5
```
* Ver qué archivos cambiaron y cuántas líneas se agregaron o borraron
```bash
git log --stat
```
* Filtrar por autor, fecha o palabra clave
```bash
git log --author="Nombre"
git log --since="2 weeks ago"
git log --grep="login"
```

---
## Recomendación final :)
Si quieren usar este repositorio para experimentar con los comandos, les recomiendo hacer su propio `fork` (copia del repositorio en GitHub). Checar [Forkear un repositorio](./apartados/fork_repositorio.md)