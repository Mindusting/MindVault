---
ai: "x"
aliases: ["Chuleta de bash"]
author: Mindusting
corrected: false
creationDate: 2026-11-25
headerFile: false
modificationDate: 2026-12-28
rating:
tags: [BashScript, OS/Linux/BASH, Programming]
---

# CHULETA DE BASH

> [!external-link]- REFERENCIAS WEB
> - [Manual de GNU Bash](https://www.gnu.org/software/bash/manual/html_node/Shell-Expansions.html) #WWW/GNU

> [!seealso]- MIRA TAMBIÉN
> - [Bash Script](bash.md)
> - [Comillas y caracteres de escape en bash](basics/quoting.md)
> - [Estado de salida en bash](basics/exit_status.md)
> - [Redirecciones en bash](io/redirections.md)
> - [Gestión de errores en bash](advanced/error_handling.md)
> - [Control de trabajos](advanced/job_control.md)
> - [Ejecución asíncrona y wait](advanced/asynchronous_execution.md)
> - [Señales y trap](advanced/traps.md)

## EJECUCIÓN

| SINTAXIS              | DESCRIPCIÓN                              |
|:--------------------- |:---------------------------------------- |
| `#!/usr/bin/env bash` | Shebang.                                 |
| `bash script.sh`      | Ejecutar con Bash.                       |
| `chmod u+x script.sh` | Dar permiso de ejecución al propietario. |
| `./script.sh`         | Ejecutar directamente.                   |
| `bash -n script.sh`   | Comprobar sintaxis.                      |
| `source script.sh`    | Cargar en el shell actual.               |

## VARIABLES Y EXPANSIONES

| SINTAXIS               | DESCRIPCIÓN                                    |
|:---------------------- |:---------------------------------------------- |
| `name='Adelio'`        | Asignar sin espacios alrededor de `=`.         |
| `"$name"`, `"${name}"` | Expandir como un argumento.                    |
| `${name:-default}`     | Valor alternativo si no definida o vacía.      |
| `${#name}`             | Longitud.                                      |
| `${name:0:3}`          | Subcadena.                                     |
| `${file##*/}`          | Último componente de una ruta sin barra final. |
| `${file%.*}`           | Eliminar sufijo desde el último punto.         |
| `${text//a/b}`         | Sustituir todas las coincidencias.             |
| `$(command)`           | Capturar stdout sin saltos finales.            |
| `$((a + b))`           | Evaluar aritmética entera.                     |
| `"$@"`                 | Argumentos independientes.                     |
| `$#`, `$?`, `$!`       | Cantidad, último estado y PID asíncrono.       |

## CONTROL DE FLUJO

```bash
if [[ -f $file ]]; then
    printf '%s\n' "$file"
fi
for item in "${items[@]}"; do
    printf '%s\n' "$item"
done
while IFS= read -r line || [[ -n $line ]]; do
    printf '%s\n' "$line"
done < "$file"
```

`[[ ]]`: pruebas y cadenas; `(())`: aritmética; `[]`: comando de prueba portable. Estado 0 = éxito. En aritmética, valor 0 = falso. Para `case`, patrones glob; para `[[ ... =~ ... ]]`, regex ERE.

## ARRAYS Y FUNCIONES

```bash
items=('a b' c)
items+=('d')
printf '%s\n' "${items[@]}"
function_name() {
    local value=$1
    printf '%s\n' "$value"
}
```

`return` devuelve un estado; stdout transporta datos. `"${items[@]}"` mantiene cada elemento por separado.

## ENTRADA Y SALIDA

| SINTAXIS                 | DESCRIPCIÓN                                   |
| ------------------------ | --------------------------------------------- |
| `>`, `>>`, `<`           | Sobrescribir, añadir, leer.                   |
| `2> file`                | Redirigir stderr.                             |
| `> file 2>&1`            | stdout y stderr al archivo.                   |
| a \| b                   | stdout de a a stdin de b.                     |
| `IFS= read -r line`      | Leer una línea preservando espacios y barras. |
| `printf '%s\n' "$value"` | Imprimir datos literalmente.                  |

## PROCESOS Y CONTROL DE TRABAJOS

| SINTAXIS            | DESCRIPCIÓN                                              |
|:------------------- |:-------------------------------------------------------- |
| `command &`         | Iniciar una tarea en segundo plano.                      |
| `pid=$!`            | Guardar el PID del último trabajo asíncrono.             |
| `(commands)`      | Grupo en un subshell.                                    |
| `{ commands; }`     | Grupo en el entorno actual, salvo contextos como `&`.    |
| `$$`, `$BASHPID`    | PID original del shell y PID actual de Bash.             |
| Ctrl+Z              | Suspender el trabajo de primer plano.                    |
| Ctrl+C              | Enviar una interrupción al grupo de primer plano.        |
| `jobs -l`           | Listar trabajos con sus PID.                             |
| `bg %1`             | Reanudar el trabajo 1 en segundo plano.                  |
| `fg %1`             | Llevar el trabajo 1 al primer plano.                     |
| `wait -f "$pid"`    | Esperar la terminación de un hijo y recuperar su estado. |
| `wait -f %1`        | Esperar la terminación del trabajo 1.                    |
| `wait`              | Esperar trabajos activos sin agregar errores.            |
| `wait -n`           | Esperar una finalización elegible.                       |
| `wait -n -p id`     | Identificar la finalización (Bash 5.1+).                 |
| `kill -TERM "$pid"` | Solicitar la terminación del proceso.                    |
| `kill -STOP "$pid"` | Suspender el proceso.                                    |
| `kill -CONT "$pid"` | Reanudar el proceso.                                     |
| `disown -h %1`      | Evitar el reenvío de SIGHUP por Bash a ese trabajo.      |

```bash
command1 &
pid1=$!
command2 &
pid2=$!

failed=0
for pid in "$pid1" "$pid2"; do
    wait -f "$pid" || failed=1
done

if (( failed == 0 )); then
    command3
fi
```

En este esquema los comandos 1 y 2 se ejecutan concurrentemente. El tercero depende de que ambos terminen con éxito. `wait` debe ejecutarse en el shell que inició los trabajos. Verifica los números de trabajo antes de utilizarlos.

## REGLAS IMPORTANTES

- Protege expansiones de datos con comillas dobles; usa arrays para argumentos múltiples.
- Valida entradas antes de evaluarlas aritméticamente.
- Usa `--` cuando la herramienta lo admita y pueda recibir rutas que empiecen por `-`.
- No analices `ls`; usa glob o `find -print0` / `find -exec`.
- Comprueba errores de operaciones reales. `set -euo pipefail` no sustituye estas comprobaciones.
- Usa `mktemp` y `trap` para temporales; no ejecutes código desconocido mediante `source` o `eval`.
