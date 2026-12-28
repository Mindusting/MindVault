---
ai: "x"
aliases: ["Procesos, subshells y trabajos en Bash", "Procesos padre e hijo", "Processes", "Subshells", "PID", "PGID"]
author: Mindusting
corrected: false
creationDate: 2026-11-25
headerFile: false
modificationDate: 2026-12-28
rating:
tags: [BashScript, OS/Linux/BASH, Programming]
---

# PROCESOS, SUBSHELLS Y TRABAJOS EN BASH

> [!external-link]- REFERENCIAS WEB
> - [Manual de GNU Bash: entorno de ejecución](https://www.gnu.org/software/bash/manual/html_node/Command-Execution-Environment.html) #WWW/GNU
> - [Manual de GNU Bash: control de trabajos](https://www.gnu.org/software/bash/manual/html_node/Job-Control-Basics.html) #WWW/GNU
> - [ps(1)](https://man7.org/linux/man-pages/man1/ps.1.html)

> [!seealso]- MIRA TAMBIÉN
> - [Bash Script](../bash.md)
> - [Control de trabajos](job_control.md)
> - [Ejecución asíncrona y sincronización](asynchronous_execution.md)
> - [Señales y trap en Bash](traps.md)
> - [Tuberías en Bash](../io/pipes.md)
> - [Variables de entorno en Bash](../environment/environment_variables.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un programa es código; un proceso es una instancia de un programa en ejecución.
> - Un trabajo (*job*) puede abarcar varios procesos, y su identificador no es un PID.
> - Los cambios de variables de un subshell no se propagan al shell padre.
> - ==🟣Ejecutar una tarea en segundo plano no es lo mismo que suspenderla.==
> - Para coordinar tareas se emplea el [comando wait](asynchronous_execution.md#WAIT).

## DEFINICIÓN

Un **proceso** (*process*) es una instancia de un programa gestionada por el sistema operativo. Tiene un estado de ejecución, un espacio de direcciones virtual, descriptores de archivos y un identificador.

Si se abre Bash desde un terminal, Bash es un proceso. Cuando interpreta una orden externa como `sleep 10`, normalmente crea un proceso hijo que ejecuta dicho programa. Mientras la orden se ejecuta en primer plano, Bash espera a que finalice o a que se suspenda antes de recuperar el control del terminal.

Un comando integrado (*builtin*), como `cd`, no necesita crear otro proceso para ejecutarse en el shell actual. Esto es importante: si `cd` se ejecutara siempre en un hijo, no podría cambiar el directorio de trabajo de Bash.

## PROCESOS PADRE E HIJO

Un proceso puede crear otros procesos. El proceso que realiza la creación es el padre (*parent*) y el nuevo proceso es el hijo (*child*).

```text
Terminal
    Bash
        sleep
        grep
```

El esquema muestra relaciones de parentesco ilustrativas, no todos los procesos del equipo.

Cuando un proceso hijo termina, el sistema operativo conserva información sobre su terminación hasta que su padre la recoge mediante una operación de espera. Bash gestiona esta recogida y conserva los estados que pueden obtenerse con su builtin `wait`. Un proceso ya terminado cuyo estado aún no se ha recogido se denomina zombi (*zombie*); no es un programa que siga ejecutando instrucciones.

## IDENTIFICADORES

| IDENTIFICADOR | SIGNIFICADO                                                    |
|:------------- |:-------------------------------------------------------------- |
| PID           | Identificador de un proceso (*Process ID*).                    |
| PPID          | PID de su proceso padre (*Parent Process ID*).                 |
| PGID          | Identificador de su grupo de procesos (*Process Group ID*).    |
| SID           | Identificador de la sesión a la que pertenece (*Session ID*).  |
| Job ID        | Número que Bash asigna a un trabajo dentro de su propia tabla. |

El sistema operativo asigna los PID y puede reutilizarlos cuando los procesos han terminado. Un número de trabajo, por ejemplo `%1`, solo tiene significado dentro de la instancia de Bash que lo ha asignado.

### PID DESDE BASH

| EXPRESIÓN        | SIGNIFICADO                                                                               |
|:---------------- |:----------------------------------------------------------------------------------------- |
| `$$`             | PID del shell original; puede conservarse dentro de un subshell.                          |
| `$BASHPID`       | PID del proceso Bash que evalúa la expresión.                                             |
| `$PPID`          | PID del padre registrado por Bash al iniciarse; no se recalcula al entrar en un subshell. |
| `$!`             | PID asociado al último trabajo iniciado en segundo plano.                                 |
| `$BASH_SUBSHELL` | Nivel de anidamiento de entornos subshell en esta instancia.                              |

```bash
printf 'Bash: %s, PID actual: %s\n' "$$" "$BASHPID"
(
    printf 'Bash: %s, PID actual: %s\n' "$$" "$BASHPID"
)
```

En una ejecución habitual, las dos líneas muestran el mismo valor de `$$`, pero distintos valores de `BASHPID`. Para obtener el PPID que el núcleo atribuye actualmente a un proceso concreto se puede consultar `ps`.

### CONSULTAR PROCESOS

```bash
sleep 5 &
worker_pid=$!

ps -o pid,ppid,pgid,sid,stat,comm -p "$worker_pid"
wait "$worker_pid"
```

`ps` toma una instantánea del estado de los procesos. Las columnas solicitadas muestran los identificadores, el estado y el nombre del proceso. Algunos códigos de `STAT` en GNU/Linux son:

| ESTADO | DESCRIPCIÓN                                        |
|:------:|:-------------------------------------------------- |
|  `R`   | En ejecución o preparado para ejecutarse.          |
|  `S`   | En espera interrumpible.                           |
|  `D`   | En espera no interrumpible (habitualmente de E/S). |
|  `T`   | Detenido.                                          |
|  `Z`   | Zombi.                                             |

Pueden aparecer caracteres adicionales. Por ejemplo, `+` indica que el proceso pertenece al grupo de primer plano del terminal.

## GRUPOS DE PROCESOS Y TRABAJOS

Un grupo de procesos reúne procesos relacionados para que puedan gestionarse conjuntamente, por ejemplo, al entregar una señal a todos sus miembros. Una sesión puede contener varios grupos; si tiene un terminal de control, este distingue un grupo de primer plano.

En Bash interactivo, cuando el control de trabajos está activo, una tubería como la siguiente suele constituir un único trabajo con varios procesos en el mismo grupo:

```bash
sleep 10 | cat &
jobs -l
```

```text
Bash
    Trabajo 1 (grupo de procesos)
        sleep
        cat
```

Aunque haya dos programas en la tubería, se puede gestionar el trabajo como unidad con `fg %1` o esperar a todos sus componentes con `wait -f %1` (si su número es 1). El estado final de la tubería se rige por las reglas de [pipefail](../io/pipes.md).

## SUBSHELLS

Un *subshell* es un entorno de ejecución separado del shell actual. En Bash se crea, entre otros casos, mediante paréntesis, sustitución de comandos o ejecución asíncrona. Las variables, el directorio de trabajo y otras partes del estado del shell se copian o se heredan según las reglas de Bash.

### AGRUPAR CON PARÉNTESIS

> [!abstract] SINTAXIS
> 
> ```bash
> (
>     command1
>     command2
> )
> ```

```bash
value='original'

(
    value='subshell'
    printf '%s\n' "$value"
)

printf '%s\n' "$value"
# subshell
# original
```

La variable modificada en el subshell no altera la variable del padre. Tampoco un cambio de directorio con `cd` dentro de los paréntesis cambia el directorio del shell padre.

### AGRUPAR CON LLAVES

> [!abstract] SINTAXIS
> 
> ```bash
> { command1; command2; }
> ```

```bash
value='original'

{
    value='actual'
    printf '%s\n' "$value"
}

printf '%s\n' "$value"
# actual
# actual
```

Las llaves agrupan órdenes sin crear por sí mismas un subshell. Los espacios y el separador antes de `}` son necesarios. No obstante, si se ejecuta el grupo con `&`, dentro de paréntesis o en ciertos pipelines, el contexto sí puede crear un subshell.

> [!note] AISLAMIENTO
> El aislamiento afecta al entorno de ejecución, no significa que se copien todos los archivos del equipo. Un hijo puede escribir en un archivo real, enviar datos por una tubería o comunicarse por otros medios con el padre. Los cambios en esos recursos compartidos son observables fuera del subshell.

## CONCURRENCIA Y PARALELISMO

- **Concurrencia**: varias tareas progresan durante un intervalo de tiempo común. Pueden alternarse incluso en una única CPU.
- **Paralelismo**: dos o más tareas se ejecutan físicamente al mismo tiempo, por ejemplo, en núcleos distintos.

Bash permite iniciar varios trabajos sin esperar a cada uno mediante `&`. La planificación concreta de los procesos corresponde al sistema operativo; Bash no garantiza el orden de finalización ni que se ejecuten en núcleos distintos.

```bash
sleep 2 &
first_pid=$!

sleep 3 &
second_pid=$!

wait "$first_pid"
wait "$second_pid"
```

Ambas esperas de `sleep` se solapan: el tiempo total se aproxima a tres segundos, no a cinco. Para sincronizar resultados y detectar errores de cada tarea, consulta [ejecución asíncrona](asynchronous_execution.md).

## EXEC

`exec command` sustituye el proceso Bash actual por el programa indicado. Si la sustitución tiene éxito, se conserva su PID y no se vuelve a las instrucciones siguientes del shell.

```bash
(
    printf 'Antes de exec: %s\n' "$BASHPID"
    exec bash -c 'printf "Después de exec: %s\n" "$BASHPID"'
    printf 'No se ejecuta\n'
)
```

Los paréntesis protegen el shell original de la sustitución. Sin ellos, un `exec` exitoso en el terminal reemplazaría el propio intérprete interactivo.

## EJERCICIOS

1. Ejecuta los ejemplos de paréntesis y llaves y explica por qué las variables se comportan de forma distinta.
2. Inicia `sleep 20 | cat &`, inspecciona el trabajo con `jobs -l` y termina de recogerlo con `wait`. Identifica el número de trabajo y los PID.
3. Explica por qué conocer el PID de un proceso no implica que la instancia actual de Bash pueda obtener su código de salida.
