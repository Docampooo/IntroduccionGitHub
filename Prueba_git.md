# Prueba Git

## 1 Los primeros pasos de Git

se crea el directorio prueba_git y se accede a él

**mkdir prueba_git**

**cd prueba_git**

Se crean 2 archivos mediante un editor de texto

**nano texto.txt y nano script.sh**

Se inicializa como nuevo repositorio local

**git init**

Para ver el estado de los archivos se debe hacer asi

**git status**

Actualizar el nombre a main

**git branch -m main**

## 2 Añadir archivos

Añadir los archivos texto.txt y script.sh

**git add texto.txt**

**git commit  -m "Añadido archivo texto.txt"**

**git add script.sh**

**git commit -m "Confirmacion inicial"**

## 3 Modificacion de archivos

Modificar el archivo texto.txt y volver a añadirlo más ampliado

**nano texto.txt**

**git add texto.txt**

**git commit -m "Archivo texto ampliado y vuelto a subir"**

## 4 Ciclo de vida de Git e informacion

Para ver el historial de modificaciones y commits realizados en un proyecto, tenemos 2 comandos muy útiles

**git show --> informacion sobre la ultima version**

**git log --> informacion de todos los commits realizados**

Además también contamos con este comando que permite ver los cambios de forma individual con información sobre el directorio tree y el commit previo 

**git cat-file "code" -p**

## 5 Diferencias (git diff)

Mediante el comando diff se comprueban las diferencias entre la ulitma version de un archivo y su modificacion más reciente sin esta ser añadida al repositorio, de esta manera so comprueban los cambios realizados en el archivo 

**git diff**

A la hora de hacer el commit, se puede utilizar un modificador para comprobar también los cambios realizados

**git commit -a -m "Probando diff"**

## 6 Ignorar Archivos (.gitignore)

Para evitar archivos que no interese guardar, se utiliza el .gitignore, que es un archivo dentro del propio directorio de trabajo

**nano .gitignore -->**  *.class ***~ --> Ahora git está ignorando los archivos terminados por .class y ~**

Para comprobarlo, al añadirle archivos al directorio se ejecuta un 

**ls -a --> Se veran todos los archivos del directorio**

para comprobar que ha funcionado, se ejecuta un git status y se comprueba que unicamente aparezcan los archivos buscados y se añaden al repositorio

**git add .**
**git commit -m "Añadiendo fuentes en java y archivos importantes"**

## 7 Tags y gestión de versiones (git tag y git checkout)

Al Ejecutar un git log, aparecen un gran identificador, es un número bastante complejo, es por ello que git permite acceder a él por medio de sus 4 primeros dígitos y también da la opcion de introducirle un tag

**git tag v0.7 --> etiqueta para la version actual**

**git tag v0.3 ea6ab741187d768bc1b1dd2c99092eaf5ad5c5bb --> tag para una version anterior**

**git log --oneline --> version resumida de usar el log**

Se puede utilizar el git show con la etiqueta para consultar la informacion de la version del tag

**git checkout v0.3 --> Consultar una version antigua**

**git checkout main --> Volver a la version mñas reciente**

**los tags se almacenan en el directorio .git/refs/tags**

## 8 Ramas

Las ramas son algo esencial en el control de versiones, sirven para hacer pruebas o poner en practica ideas

**git branch Prueba --> creacion de una rama llamada Prueba**

**Las ramas se almacenan en el directorio .git/refs/heads**

**git switch Prueba --> cambiar a la rama Prueba**

**git Branch --> muestra la rama en la que te encuentras**

A la hora de modificar archivos en la rama paralela a la principal, se pueden hacer todas las pruebas necesarias, si estas convencen se puede luego implementar a la rama principal con el comando merge y informa de los cambios realizados

**git merge Prueba**

## 9 Eliminar y quitar de seguimiento

**git rm --> eliminar archivo**

**git reset main + archivo** --> sirve para sacar a los archivos de la zona de seguimiento 

## 10 Repositorios remotos: Github

Git es una herramienta para hacer uso de repositorios grupales tanto publicos como privados, funciona como proveedor de repositorios para distintos usuarios y que estos puedan compartir sus proyectos

**git clone proyecto --> clona un proyecto**

**git push -u origin main --> enviar los datos al repositorio remoto por primera vez**

**git push** despues del primer push




