# 🐧 Mis Apuntes de Comando de Linux

Aquí guardo el registro de los comandos que domino y los trucos avanzados que voy aprendiendo para no olvidarlos.

----------------------------------------------------

## 📁 Gestión de Archivos y Directorios (Básicos pero Clave)

* `pwd` -> Muestra la ruta absoluta del directorio actual.
* `ls` -> Lista archivos y carpetas. (Tip: usar `ls -la` para ver archivos ocultos y permisos en detalle).
* `cd [ruta]` -> Cambia de directorio.
* `mkdir [nombre]` -> Crea un directorio.
* `touch [nombre]` -> Crea un archivo vacío.
* `rmdir [nombre]` -> Borra un directorio vacío.
* `rm [archivo]` -> Borra archivos. (Tip: `rm -rf` para borrar carpetas con todo su contenido a la fuerza).

### 🔄 Dominando `mv` y `cp`
A veces estos dos confunden, pero aquí está el truco de cómo usarlos bien:

* **`mv` (Move / Renombrar):**
  * _Para mover:_ `mv archivo.txt /ruta/destino/`
  * _Para renombrar:_ `mv nombre_viejo.txt nombre_nuevo.txt` (Si te quedas en la misma ruta, funciona como renombrador).
* **`cp` (Copy):**
  * _Para copiar un archivo:_ `cp origen.txt /ruta/destino/`
  * _Para copiar una carpeta entera (recursivo):_ `cp -r carpeta_origen/ carpeta_destino/` *(Si no pones el `-r`, Linux te dará error).*

-----------------------------------------------------

## 🔍 Buscando en el Sistema (`find` y `grep`)

Cuando el sistema es gigante, estos dos comandos te salvan la vida.

### 1. Comando `find` (Buscar Archivos o Carpetas)
Sirve para buscar elementos en el árbol de directorios basándose en su tipo, nombre, tamaño o fecha.

* **Filtros principales:**
  * Archivos: `-type f`
  * Directorios: `-type d`

* **Sintaxis y Ejemplos:**
  # Buscar un archivo específico por su nombre (.txt) en una ruta:
  find /ruta/donde/buscar -type f -name "*.txt"

  # Buscar ignorando mayúsculas/minúsculas (-iname):
  find . -type f -iname "notas.txt"

  # Buscar directorios que se llamen "config":
  find /etc -type d -name "config"
