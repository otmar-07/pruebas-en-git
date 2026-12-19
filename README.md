# Pruebas en Git

Este repositorio es de práctica para aprender el flujo básico de Git.

## Propósito

Experimentar con los comandos primordiales de control de versiones de git y comprender el flujo de trabajo local.

## Comandos Utilizados

### 01 · Fundamentos

Comandos para orientarse, inicializar el repositorio y registrar cambios. 

- `ls` -- lista archivos y carpetas visibles; sirve para comprobar dónde estás.
- `cd carpeta` -- cambia de carpeta; los comandos siguientes se ejecutan ahí.
- `git --version` -- muestra la versión de Git instalada.
- `git init` -- crea el repositorio local (la carpeta oculta `.git`).
- `git status` -- compara trabajo, staging y último commit; muestra qué está pendiente.
- `git add archivo` -- pasa un archivo del directorio de trabajo al staging.
- `git add .` -- pasa todos los cambios de la carpeta actual al staging.
- `git commit -m "mensaje"` -- guarda en el repositorio local lo que está en staging.

### 02 · Historial

Comandos para consultar el registro de commits del repositorio local.

- `git log` -- muestra los commits del más reciente al más antiguo.
- `git log --oneline` -- muestra una línea por commit con el hash corto y el mensaje.
- `git log archivo` -- muestra solo los commits que modificaron ese archivo.
- `git log --since='AAAA-MM-DD'` -- muestra los commits posteriores a esa fecha.
- `git show <hash>` -- abre un commit concreto: autor, fecha, mensaje y cambios.

### 02 · Comparación

Comandos para ver diferencias entre zonas o entre commits.

- `git diff` -- cambios del directorio de trabajo que aún no están en staging.
- `git diff archivo` -- lo mismo que el anterior, pero limitado a un archivo.
- `git diff --staged` -- cambios en staging respecto al último commit (lo que se confirmará).
- `git diff --staged archivo` -- lo mismo, pero limitado a un archivo.
- `git diff <hash1> <hash2>` -- diferencias entre dos commits (primero el más antiguo).

### 03 · Deshacer cambios

Comandos para revertir cambios locales sin afectar el historial.

- `git restore --staged archivo` -- quita un archivo del staging sin borrar sus cambios.
- `git restore archivo` -- descarta los cambios del directorio de trabajo y lo deja como en el último commit.

### 04 · Remotos

Comandos para enlazar el repositorio local con GitHub y subir los commits.

- `git remote add origin <url>` -- enlaza el repositorio local con el remoto de GitHub.
- `git remote -v` -- muestra los remotos configurados.
- `git push -u origin main` -- sube la rama `main` y deja configurado el remoto.
- `git push` -- sube los commits nuevos al remoto.

### 05 · Ramas

Una rama es un puntero movible a un commit, permite trabajar en paralelo sin afectar `main`.

- `git branch` -- lista las ramas locales e indica en cuál estás.
- `git switch -c nombre` -- crea una rama y se cambia a ella.
- `git switch nombre` -- cambia a una rama existente.
- `git merge rama` -- fusiona la rama indicada en la rama actual.
- `git branch -d rama` -- borra una rama ya fusionada.
- `git log --oneline --graph --all --decorate` -- muestra el historial con todas las ramas.

## Configuración y paginador

Cuando la salida de un comando de Git es más larga que la pantalla, Git la muestra en un paginador (`less`). Se reconoce porque aparece `(END)` al final y espera una tecla antes de volver al prompt.

### Navegación básica del paginador

- `q` -- salir del paginador y volver al prompt.
- `Espacio` o `Av Pág` -- avanzar una pantalla.
- `b` -- retroceder una pantalla.
- Flechas arriba/abajo -- desplazarse línea por línea.
- `/texto` -- buscar dentro de la salida.

### Desactivar el paginador

- `git config --global core.pager cat` -- imprime la salida completa y vuelve al prompt sin pausa.
- `git config --global core.pager less` -- restaura el paginador por defecto.
- `git --no-pager <comando>` -- evita el paginador solo en ese comando.
- `git config --list` -- muestra la configuración activa (global y local); también usa el paginador.

> Nota: este README se irá ampliando a medida que avance la práctica.