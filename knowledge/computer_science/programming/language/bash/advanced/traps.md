---
ai: "x"
aliases: ["Señales y trap en Bash", "Signals", "SIGINT", "SIGTERM", "SIGTSTP", "SIGCONT", "SIGHUP", "kill", "trap"]
author: Mindusting
corrected: false
creationDate: 2026-11-25
headerFile: false
modificationDate: 2026-12-28
rating:
tags: [BashScript, OS/Linux/BASH, Programming]
---

# SEÑALES Y TRAP EN BASH

> [!external-link]- REFERENCIAS WEB
> - [Manual de GNU Bash: señales](https://www.gnu.org/software/bash/manual/html_node/Signals.html) #WWW/GNU
> - [Manual de GNU Bash: trap](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html) #WWW/GNU
> - [signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html)

> [!seealso]- MIRA TAMBIÉN
> - [Bash Script](../bash.md)
> - [Procesos y subshells](processes.md)
> - [Control de trabajos](job_control.md)
> - [Ejecución asíncrona](asynchronous_execution.md)
> - [Gestión de errores en Bash](error_handling.md)
> - [Gestión de archivos y directorios en Bash](../tools/file_management.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una señal es una notificación entregada a un proceso por el sistema operativo.
> - ==🟣Suspender no equivale a terminar: un proceso suspendido puede reanudarse.==
> - `SIGTERM` permite que un programa maneje la petición de terminación.
> - ==🟠SIGKILL y SIGSTOP no pueden ser capturadas, bloqueadas ni ignoradas.==
> - `trap` permite indicar cómo debe reaccionar Bash a ciertas señales y eventos.

## DEFINICIÓN

Una señal (*signal*) es una notificación asíncrona entregada a uno o más procesos. Puede originarse en el núcleo, en el controlador del terminal o en una petición realizada desde otro proceso con los permisos adecuados.

Cada señal dispone de una acción predeterminada. Algunas terminan el proceso, otras lo suspenden, otras lo reanudan y otras se ignoran por defecto. Un programa puede definir su comportamiento para muchas de ellas.

### SEÑALES IMPORTANTES

Los números de esta tabla son los habituales en GNU/Linux sobre x86-64. No todos los números son portables entre arquitecturas; para consultar las señales disponibles utiliza `kill -l`. En los scripts es preferible usar sus nombres.

| SEÑAL     | NÚMERO | FUNCIÓN O ACCIÓN HABITUAL                                                                    |
|:--------- | ------:|:-------------------------------------------------------------------------------------------- |
| `SIGHUP`  |      1 | Indica, entre otros usos, que se ha perdido la terminal; por defecto termina.                |
| `SIGINT`  |      2 | Interrupción interactiva (Ctrl+C); por defecto termina.                                      |
| `SIGQUIT` |      3 | Petición de salida (Ctrl+barra invertida); puede generar un volcado de memoria.              |
| `SIGKILL` |      9 | Termina de forma forzosa. No permite ejecutar una limpieza propia.                           |
| `SIGPIPE` |     13 | Escritura en una tubería sin lectores; por defecto termina.                                  |
| `SIGTERM` |     15 | Petición de terminación; es posible manejarla.                                               |
| `SIGCHLD` |     17 | Notifica cambios de estado de un hijo.                                                       |
| `SIGCONT` |     18 | Reanuda un proceso suspendido.                                                               |
| `SIGSTOP` |     19 | Suspende de forma incondicional.                                                             |
| `SIGTSTP` |     20 | Solicita una suspensión interactiva (Ctrl+Z).                                                |
| `SIGTTIN` |     21 | Habitualmente detiene un grupo de segundo plano que intenta leer del terminal.               |
| `SIGTTOU` |     22 | Puede detener a un grupo de segundo plano al realizar ciertas operaciones sobre el terminal. |

### SEÑALES DEL TERMINAL

Con la configuración habitual de un terminal interactivo, las teclas especiales no se limitan a enviar caracteres a Bash.

- Ctrl+C provoca el envío de `SIGINT` al grupo de procesos en primer plano.
- Ctrl+Z provoca el envío de `SIGTSTP` a ese grupo.

Bash obtiene el control del terminal después de que su trabajo de primer plano termine o se detenga. Para devolver el primer plano o continuar en segundo plano utiliza `fg` o `bg`, respectivamente (consulta [control de trabajos](job_control.md)).

## KILL

A pesar de su nombre, `kill` no siempre termina procesos; permite solicitar el envío de señales. Bash posee un builtin `kill`, que admite identificadores de trabajo si el control de trabajos está activo, además de PID.

> [!abstract] SINTAXIS
> 
> ```bash
> kill -SIGNAL PID
> kill -s SIGNAL PID
> kill -SIGNAL %JOB_ID
> ```

Por defecto se envía `SIGTERM`. Usa un PID o trabajo que hayas identificado previamente; evita enviar señales a procesos ajenos, a procesos del sistema o a grupos que no hayas comprobado.

### SUSPENDER Y REANUDAR UN PROCESO

```bash
sleep 30 &
worker_pid=$!

kill -STOP "$worker_pid"
ps -o pid,stat,comm -p "$worker_pid"

kill -CONT "$worker_pid"
wait -f "$worker_pid"
```

`SIGSTOP` detiene el proceso sin que este pueda rechazar la señal, mientras que `SIGCONT` permite que continúe. La notificación y la observación de estos cambios son asíncronas: en una instantánea de `ps` puede no haberse aplicado aún la suspensión.

Enviar `SIGCONT` mediante `kill` no cambia por sí mismo el grupo de primer plano del terminal; en el uso interactivo, `bg` y `fg` gestionan además la relación entre el trabajo, Bash y el terminal.

### SOLICITAR LA TERMINACIÓN

```bash
sleep 30 &
worker_pid=$!

kill -TERM "$worker_pid"
if wait -f "$worker_pid"; then
    printf 'Terminación con éxito\n'
else
    status=$?
    printf 'Estado: %d\n' "$status"
fi
```

En una ejecución habitual, el estado devuelto es 143, es decir, 128 + 15. El éxito de `kill` solo indica que la petición se pudo enviar; no confirma que el proceso haya terminado. `wait` recoge su estado si es un hijo conocido de Bash.

`SIGKILL` debe reservarse para casos excepcionales. Un proceso que recibe esta señal no puede ejecutar sus rutinas normales de limpieza, como guardar datos o eliminar archivos temporales.

### SEÑALES Y GRUPOS

```bash
sleep 30 | cat &
jobs -l
```

Si ese trabajo tiene asignado el número 1, con el control de trabajos activo:

```bash
kill -TERM %1 && wait -f %1
```

El builtin `kill` puede enviar la señal al grupo correspondiente al trabajo. En cambio, enviar la señal a un PID positivo concreto se dirige a ese único proceso, aunque tenga hijos.

## TRAP

`trap` registra una acción para ciertas señales o eventos del shell. Resulta útil para liberar recursos y terminar de forma ordenada.

> [!abstract] SINTAXIS
> 
> ```bash
> trap 'commands' SIGNAL
> trap '' SIGNAL
> trap - SIGNAL
> trap -p
> ```

- La primera forma registra un manejador.
- La segunda solicita ignorar la señal, si es posible.
- La tercera restaura la disposición original de la señal en el shell.
- La última muestra las trampas configuradas.

No se puede utilizar `trap` para manejar `SIGKILL` ni `SIGSTOP`. `EXIT` es un evento de Bash, no una señal del sistema operativo.

### EJEMPLO DE CAPTURA DE UNA SEÑAL

Guarda el siguiente contenido en `signals.sh`:

```bash
#!/usr/bin/env bash

trap 'printf "Interrupción recibida\n"; exit 130' INT
trap 'printf "Terminación solicitada\n"; exit 143' TERM
trap 'printf "Fin del script\n"' EXIT

printf 'PID: %s\n' "$BASHPID"
sleep 10
```

Ejecútalo en primer plano mediante `bash signals.sh` y pulsa Ctrl+C. La trampa de `INT` finaliza el script con un estado explícito y la de `EXIT` muestra el mensaje final. Al ejecutarlo sin interrumpirlo, únicamente se ejecuta la trampa de `EXIT` al terminar.

Si Bash está esperando que termine un programa externo en primer plano al recibir una señal para la que tiene una trampa, puede aplazar el manejador hasta que termine esa orden. Una señal recibida por todo el grupo (como Ctrl+C) y una señal enviada solo al PID del shell no tienen por qué producir exactamente el mismo comportamiento.

### LIMPIEZA DE ARCHIVOS TEMPORALES

```bash
#!/usr/bin/env bash
tmp_dir=$(mktemp -d) || exit 1

cleanup() {
    rm -rf -- "$tmp_dir"
}

trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

printf 'Datos temporales\n' > "$tmp_dir/data.txt" || exit 1
cat -- "$tmp_dir/data.txt"
```

`mktemp -d` crea un directorio temporal con nombre impredecible. Aquí la limpieza se limita al directorio obtenido de una creación correcta y nunca se reutiliza la variable. Evita `rm -rf` con rutas de usuario o variables cuyo valor no puedas garantizar.

`EXIT` se ejecuta cuando el shell termina normalmente o mediante `exit`; las trampas INT y TERM convierten esas señales en una salida que permite realizar la limpieza. No hay garantía de limpieza ante SIGKILL, un apagado abrupto o determinados fallos del sistema.

### EXPANSIÓN AL REGISTRAR O EJECUTAR

```bash
value='inicial'
trap 'printf "%s\n" "$value"' EXIT
value='final'
```

La acción entre comillas simples expande `$value` cuando se ejecuta la trampa, no cuando se registra. Ejecuta este ejemplo en un script separado.

### WAIT Y SEÑALES

Cuando Bash espera a un trabajo mediante el builtin `wait` y recibe una señal para la que ha instalado una trampa, la espera puede finalizar anticipadamente con un estado mayor que 128 y ejecutar el manejador inmediatamente.

En esta situación, el trabajo al que esperaba no tiene por qué haber terminado. Un script con tareas asíncronas debe decidir si las deja continuar, solicita su terminación o vuelve a esperarlas. La trampa no cancela automáticamente todos los procesos hijos ni sus descendientes.

Si hay recursos compartidos (por ejemplo, un directorio temporal donde trabajan varios hijos), el programa debe coordinar su terminación antes de eliminar los recursos que todavía puedan necesitar.

## ERR, DEBUG Y RETURN

Bash también permite registrar trampas para `ERR`, `DEBUG` y `RETURN`. `ERR` tiene excepciones similares a `set -e`; no es un mecanismo universal de excepciones. `DEBUG` y `RETURN` son útiles para instrumentación avanzada.

## EJERCICIOS

1. Inicia un `sleep` en segundo plano y detenlo mediante `kill -STOP`. Compara su estado con el obtenido después de `kill -CONT`.
2. Envía `SIGTERM` a un proceso `sleep` que hayas iniciado tú y obtén su estado mediante `wait -f`. Explica la diferencia entre este estado y el de `kill`.
3. Crea un script que registre una trampa de `EXIT` y comprueba cuándo se ejecuta si el script finaliza con un estado de salida distinto de cero.
