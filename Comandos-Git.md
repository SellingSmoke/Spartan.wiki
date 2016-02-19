# Git por linea de comandos

## Workflow

![](http://i64.tinypic.com/i605d4.png)

`git init` Crea un nuevo repositorio git en local

`git status` Inspecciona el contenido del área de directorio y la estadificación de trabajo

`git add fileName -am "Comment"` Agrega archivos desde el directorio de trabajo al área de ensayo (-am para añadir un comentario) 

`git diff` Muestra la diferencia entre el directorio de trabajo y el área de ensayo

`git commit` Almacena permanentemente cambios en los archivos desde el área de ensayo en el repositorio

`git log` Muestra una lista de todos los commits anteriores

## Backtraking

![](http://i66.tinypic.com/1z6xfzb.png)

Cada círculo representa un commit .

`git reset HEAD filename`

**Antes del reset**: HEAD está en la commit más reciente

**Después del reset**: HEAD se colocará en el commit que elijas
Los commits grises ya no son parte del proyecto. 

`git checkout HEAD filename` Descarta los cambios en el directorio de trabajo 

`git reset SHA` Se puede utilizar para restablecer a un commit anterior en el historial de commits (SHA = 7 primeros caracteres)

## Branching

![](http://i67.tinypic.com/2cfpavs.png)

`git branch` Lista todas las ramas del proyecto

`git branch branch_name` Crea una nueva branch

`git checkout branch_name` Cambia la branch (a la que hacer commit)

`git merge branch_name` Une los cambios de dos ramas 

Si en ambas ramas se han hecho commits, pude dar lugar a conflictos que git marca de la siguiente forma:
```
<<<<<<< HEAD
master version of line
=======
branch version of line
>>>>>>> branch
```

`git branch -d branch_name` Deletes the branch specified.

## Teamwork

El flujo de trabajo para colaboraciones Git normalmente sigue este orden :

1. Fetch y merge los cambios de la distancia
1. Crear una rama para trabajar en una nueva característica de proyecto
1. Desarrollar las funciones de su rama y confirma su trabajo
1. Fetch y merge desde el remoto de nuevo (en caso de que se hicieron nuevos commits mientras estaba trabajando)
1. Push a tu rama hasta el remoto 

`git clone` Crea una copia local del proyecto

`git remote -v` Lista los proyectos Git remotos

`git fetch` Recupera la información que aun no tienes en tu repositorio local

`git merge origin/master` Une el master remoto con el local 

`git push origin <branch_name>` Actualiza el remoto con tu local 

`git pull` Se recupera la información del servidor del que clonaste, y automáticamente se intenta unir con el código con el que estás trabajando actualmente.

## Ejemplo

Para trabajar con este repositorio 
```
git config --global color.ui true (Opcional te pone colores en la terminal)

cd Escritorio
git clone https://github.com/Maes95/VeryBadFrontEnd.git
cd VeryBadFrontEnd
type NUL > prueba.txt (Windows) // touch prueba.txt (Linux) // Ni zorra (Mac)
git branch <myname>branch
git checkout <myname>branch
git add prueba.txt
git commit -am "Mi primer commit"
git checkout master
git merge <myname>branch
git push
```
El nuevo archivo se encontrará en el master de GitHub (si la rama "<myname>Branch" exite en GitHub tambien puedes hacer push sobre ella y hacer el merge en el remoto).