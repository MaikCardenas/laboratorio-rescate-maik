# Bitácora del laboratorio de rescate

## Reto 1: Ver el historial
- **`git log`:** Muestra el historial completo de commits con su identificador largo (hash), autor, fecha y mensaje.
- **`git log --oneline`:** Muestra cada commit en una sola línea, resumido con el código corto y el mensaje.
- **`git log --oneline --graph --all`:** Dibuja un gráfico con líneas/ramas del historial y muestra todas las ramas del repositorio.
- **Código al inicio de cada commit:** Es el *hash* (identificador único generado por Git para esa versión/foto del proyecto); sirve para identificar y referenciar exactamente ese commit.

## Reto 2: Ver qué cambió antes de guardar
- **`git diff`:** Muestra las diferencias línea por línea en el directorio de trabajo que aún no se han pasado al área de preparación (*staging*).
- **Por qué el segundo `git diff` no mostró nada:** Porque tras hacer `git add notas.txt`, los cambios ya pasaron al área de preparación (*staging*) y no quedan cambios sin preparar en el directorio de trabajo.
- **`git diff --staged`:** Muestra los cambios que ya están en *staging* (listos para el próximo commit) comparados con el último commit.

## Reto 3: Borré un archivo por error
- **Error:** Borré `notas.txt` sin querer.
- **Comando:** `git restore notas.txt`
- **Qué hace:** Recupera el archivo desde el último commit (o desde *staging* si estaba preparado), devolviéndolo a su estado guardado.
- **¿Funcionaría si nunca hubiera hecho commit?** No, porque Git no tendría una versión guardada previa de ese archivo para restaurar.

## Reto 4: Agregué un archivo que no debía subir
- **`git restore --staged secreto.env`:** Saca `secreto.env` del área de preparación (*staging*) para que no entre en el próximo commit, pero conserva el archivo y su contenido en tu carpeta local.
- **Diferencia con `git restore`:** `git restore` (sin `--staged`) descarta o revierte cambios del archivo en tu carpeta de trabajo, mientras que `git restore --staged` solo lo quita de *staging* sin borrar tus cambios locales. Además, `.gitignore` evita que archivos como `*.env` se vuelvan a agregar por accidente.

## Reto 5: Escribí mal el mensaje del commit
- **Comando:** `git commit --amend -m "docs: agrega línea 4 a notas"`
- **Qué hace:** Reemplaza el último commit local (su mensaje y/o los cambios que agregues en *staging*) por uno nuevo corregido.
- **Por qué solo usar antes de `push`:** Porque reescribe el historial; si ya hiciste `push` y otros descargaron ese commit, cambiarlo puede generar conflictos y desincronización con el equipo.

## Reto 6: Subí un commit que dañó el proyecto
- **Comando:** `git revert HEAD`
- **Qué hace:** No borra el commit anterior; crea un **commit nuevo** que aplica los cambios inversos para deshacer lo que hizo el commit problemático.
- **Por qué es seguro tras `push`:** Porque mantiene el historial intacto y agrega un commit nuevo encima, evitando reescribir la historia compartida con el equipo.

## Reto 7: Hice un commit antes de tiempo
- **Comando:** `git reset --soft HEAD~1`
- **Qué hace:** Retrocede el puntero de la rama un commit atrás (`HEAD~1`), deshaciendo el commit pero dejando los cambios conservados en *staging* listos para corregir o completar.
- **Diferencia con `git revert` y cuándo usar cada uno:** `git reset --soft` mueve el historial hacia atrás de forma local (ideal para commits locales aún no subidos que quieres ajustar); `git revert` crea un commit nuevo inverso (ideal para commits ya subidos a remoto). Evitamos `git reset --hard` porque borra cambios locales sin dejarlos listos para recuperar fácilmente.

## Reto 8: Tengo trabajo a medias y debo cambiar de tarea
- **`git stash`:** Guarda temporalmente los cambios sin commit (de trabajo y *staging*) en una pila apartada y deja el directorio limpio para cambiar de rama o atender algo urgente.
- **`git stash pop`:** Recupera los últimos cambios guardados en el *stash* y los aplica de nuevo en tu carpeta de trabajo, eliminando esa entrada de la lista de *stash*.

## Reto 9: Cierre — Salida de `git log --oneline --graph`
```text
* 4087859 (HEAD -> main, origin/main, origin/HEAD) docs: agrega línea 5 a notas
* b38a464 (fix/urgente) feat: agrega borrador completo
* b6f3d4e Revert "fix: limpia notas"
* eecc672 fix: limpia notas
* 16d99f9 docs: agrega línea 4 a notas
* f554650 chore: agrega .gitignore para archivos .env
* fb00b44 docs: modifica línea 2 de notas
* 0ec4b78 feat: agrega notas y bitácora
* 7298d5f Initial commit
```[cite: 18]