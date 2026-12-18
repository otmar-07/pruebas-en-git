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
- `git log archivo` -- muestra solo los commits que modificaron ese archivo.
- `git show <hash>` -- abre un commit concreto: autor, fecha, mensaje y cambios.