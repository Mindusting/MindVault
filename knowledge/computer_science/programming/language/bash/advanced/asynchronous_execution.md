---
ai: "x"
aliases: ["Ejecución asíncrona y sincronización en Bash", "Asynchronous execution", "Concurrencia", "Procesos en segundo plano", "wait", "wait -n", "wait -f"]
author: Mindusting
corrected: false
creationDate: 2026-12-28
headerFile: false
modificationDate: 2026-12-28
rating:
tags: [BashScript, OS/Linux/BASH, Programming]
---

# EJECUCIÓN ASÍNCRONA Y SINCRONIZACIÓN EN BASH

> [!external-link]- REFERENCIAS WEB
> - [Manual de GNU Bash: listas de comandos](https://www.gnu.org/software/bash/manual/html_node/Lists.html) #WWW/GNU
> - [Manual de GNU Bash: control de trabajos](https://www.gnu.org/software/bash/manual/html_node/Job-Control-Builtins.html) #WWW/GNU
> - [Manual de GNU Bash: parámetros especiales](https://www.gnu.org/software/bash/manual/html_node/Special-Parameters.html) #WWW/GNU

> [!seealso]- MIRA TAMBIÉN
> - [Bash Script](../bash.md)
> - [Procesos y subshells](processes.md)
> - [Control de trabajos](job_control.md)
> - [Estado de salida](../basics/exit_status.md)
> - [Comandos y listas](../basics/commands.md)
> - [Señales y trap](traps.md)
> - [Redirecciones](../io/redirections.md)

> [!important] CONCEPTOS IMPORTANTES
> - `&` inicia una tarea asíncrona; `$!` permite guardar el PID correspondiente.
> - ==🟠El éxito de la orden asíncrona al iniciarse no es el éxito de la tarea cuando termina.==
> - `wait` permite esperar a procesos hijos y obtener sus estados de salida.
> - ==🟣Un wait sin argumentos no comprueba el éxito de cada trabajo.==
> - Las tareas concurrentes no tienen un orden de finalización garantizado.

## DEFINICIÓN

Una ejecución es **síncrona** cuando la siguiente instrucción depende de que haya terminado la actual. Una ejecución es **asíncrona** cuando el shell inicia una tarea y continúa interpretando otras órdenes sin esperar inmediatamente su finalización.

La sincronización consiste en coordinar la ejecución de tareas. Por ejemplo, si dos procesos generan resultados independientes y una tercera tarea necesita ambos, se pueden iniciar los dos primeros de forma asíncrona y esperar a que estén preparados antes de iniciar la tercera.

## OPERADOR &

> [!abstract] SINTAXIS
> 
> ```bash
> command &
> worker_pid=$!
> ```

```bash
sleep 3 &
printf 'Esta orden no necesita esperar tres segundos\n'
```

El shell ejecuta la lista terminada con `&` en un entorno asíncrono y continúa. Este operador ya sirve como separador; `command &;` no es sintaxis válida.

```bash
(
    sleep 2
    printf 'Primer mensaje\n'
) &

(
    sleep 1
    printf 'Segundo mensaje\n'
) &

wait
```

En circunstancias normales aparece primero el segundo mensaje a pesar de que la segunda tarea se inició después. Los tiempos de espera facilitan la observación, no establecen una garantía general sobre el orden.

### LISTAS ASÍNCRONAS

Las listas AND y OR (`&&`, `||`) tienen mayor precedencia que `;` y `&`. Por ello:

```bash
sleep 2 && printf 'Terminó la espera\n' &
```

pone en segundo plano la lista AND completa, no únicamente el `printf`.

Para delimitar el trabajo con claridad también pueden usarse paréntesis o llaves:

```bash
(
    sleep 2 &&
    printf 'Terminó la espera\n'
) &
worker_pid=$!
wait "$worker_pid"
```

El PID identifica el proceso asociado al trabajo asíncrono. En trabajos compuestos no equivale necesariamente al PID de cada programa que se ejecutará dentro del grupo.

### CAPTURAR EL PID

```bash
sleep 2 &
first_pid=$!

sleep 3 &
second_pid=$!

printf 'Primer PID: %s\n' "$first_pid"
printf 'Segundo PID: %s\n' "$second_pid"
wait "$first_pid"
wait "$second_pid"
```

`$!` cambia cada vez que se inicia otro trabajo en segundo plano. Se guarda inmediatamente después de iniciar el trabajo que se desea identificar.

## WAIT

`wait` es un comando integrado de Bash (*builtin*) que sincroniza el shell con trabajos o procesos hijos de los que conoce el estado. No requiere sondear continuamente el sistema operativo.

> [!abstract] SINTAXIS
> 
> ```bash
> wait [-f] [PID ...]
> wait [-f] [jobspec ...]
> wait -n [-f] [-p variable] [id ...]
> ```

| FORMA                  | COMPORTAMIENTO                                                                                       |
|:---------------------- |:---------------------------------------------------------------------------------------------------- |
| `wait "$pid"`          | Espera al hijo identificado por ese PID.                                                             |
| `wait -f %1`           | Con control de trabajos activo, espera a la terminación real de todos los procesos del trabajo 1.    |
| `wait "$pid1" "$pid2"` | Espera a ambos y devuelve el estado del último argumento.                                            |
| `wait`                 | Espera a los trabajos asíncronos activos; normalmente devuelve 0, sin agregar sus errores.           |
| `wait -n`              | Espera una finalización elegible entre los hijos indicados o entre los disponibles si no se indican. |
| `wait -n -p variable`  | Además guarda el identificador correspondiente al estado devuelto.                                   |

`-f` sirve cuando el control de trabajos está habilitado: sin esta opción, `wait` puede retornar al detectar que el trabajo se ha detenido. `-f` no reanuda un trabajo suspendido; para ello se utiliza `bg` o `fg`. Si nadie lo reanuda, la espera puede durar indefinidamente.

La opción `-n` está disponible desde Bash 4.3; `-f`, desde Bash 5.0; `-p`, desde Bash 5.1. Usa `help wait` para consultar la versión instalada.

### ESPERAR A UN PROCESO

```bash
sleep 2 &
worker_pid=$!

printf 'El trabajo está en curso\n'

wait -f "$worker_pid"
printf 'La espera ha terminado\n'
```

Bash puede conservar el estado de un hijo que ya haya terminado antes de ejecutar la espera. Es preferible guardar su PID que depender de que el trabajo aún aparezca en `jobs`.

### ESTADO DE SALIDA

En una espera de un único hijo, si la espera se completa normalmente, su estado de terminación pasa a ser el resultado de `wait`. Observa la diferencia entre el inicio y la terminación de un proceso que falla:

```bash
( sleep 1; exit 7 ) &
worker_pid=$!
# En este punto el trabajo puede seguir activo.

if wait -f "$worker_pid"; then
    printf 'Éxito\n'
else
    status=$?
    printf 'La tarea devolvió %d\n' "$status"
fi
# La tarea devolvió 7
```

Un estado 127 también puede significar que `wait` no encuentra un hijo válido o que `wait -n` no dispone de hijos elegibles. Si la espera se interrumpe por una señal capturada, el estado puede ser superior a 128 sin que el hijo haya terminado. Por ello, un valor no nulo no siempre describe la terminación del hijo.

> [!note] COMPROBAR EL RESULTADO
> Guarda `$?` inmediatamente o utiliza `if wait...; then`. No utilices `if! wait...` si necesitas conservar el estado original en la rama del error: el operador `!` lo niega.

### EJECUTAR ALGO DESPUÉS DE UNA TAREA

Si la siguiente orden solo debe ejecutarse cuando la anterior termine correctamente:

```bash
(
    sleep 2
    printf 'Resultado preparado\n'
) &
worker_pid=$!

wait -f "$worker_pid" && printf 'Procesando resultado\n'
```

Esta forma es la equivalente asíncrona de una dependencia sencilla con `&&`: se puede hacer otro trabajo independiente entre el lanzamiento y la espera.

### ESPERAR DESDE EL PADRE

`wait` no es un programa que pueda esperar de forma genérica a cualquier PID del sistema: obtiene información de los hijos conocidos por el shell que ejecuta la espera.

```text
Bash A
    Proceso X
    Bash B

Bash A puede esperar a X.
Bash B no puede obtener el estado de X mediante wait:
X no es hijo de B.
```

Esto significa que `wait "$pid" &` o `(wait "$pid")` no son métodos válidos para crear un observador que espere a un hijo ajeno al nuevo subshell. Tampoco se puede abrir otro terminal y recuperar así el estado de salida de un proceso que fue iniciado por el primero.

Comprobar la existencia de un PID mediante `ps` o `kill -0` es una operación distinta: no recupera el estado de salida y puede confundirse por la reutilización del PID. Si se necesita coordinar procesos lanzados por otros programas, se pueden utilizar protocolos explícitos, archivos de resultados, tuberías o un gestor de servicios.

## ESPERAR A VARIAS TAREAS

### ESPERAR A TODAS SIN COMPROBAR ERRORES

```bash
sleep 2 &
sleep 3 &
wait
```

La orden siguiente espera aproximadamente tres segundos. Esta es una barrera de sincronización, pero no una comprobación individual de resultados. Si una tarea falla, `wait` sin argumentos normalmente devuelve 0 de todos modos.

También `wait "$first_pid" "$second_pid"` espera a los dos, pero devuelve el estado correspondiente al último identificador indicado, aunque el primero haya fallado.

### COMPROBAR TODOS LOS ESTADOS

Cuando se necesita verificar cada tarea, los PID se guardan en un array y se espera a cada uno de ellos.

```bash
#!/usr/bin/env bash

pids=()

( sleep 1; exit 0 ) &
pids+=("$!")

( sleep 2; exit 5 ) &
pids+=("$!")

failed=0
for pid in "${pids[@]}"; do
    if wait -f "$pid"; then
        printf 'PID %s: éxito\n' "$pid"
    else
        status=$?
        printf 'PID %s: estado %s\n' "$pid" "$status" >&2
        failed=1
    fi
done

if (( failed == 0 )); then
    printf 'Todas las tareas terminaron correctamente\n'
else
    printf 'Alguna tarea falló\n' >&2
    exit 1
fi
```

El bucle espera a todos aunque uno falle. Esperarlos uno a uno no vuelve secuencial su ejecución: todos se pusieron en marcha antes del bucle. En ausencia de interrupciones externas, este patrón permite recuperar cada estado y decidir el resultado global.

### ESPERAR A LA PRIMERA FINALIZACIÓN

Cuando interesa reaccionar en cuanto una tarea termine, se utiliza `wait -n`. Con Bash 5.1 o posterior, `-p` permite guardar el identificador del trabajo o proceso cuyo estado se devuelve.

```bash
sleep 2 &
first_pid=$!
sleep 4 &
second_pid=$!

if wait -n -p completed "$first_pid" "$second_pid"; then
    status=0
else
    status=$?
fi

if [[ -v completed ]]; then
    printf 'Terminó %s (estado %d)\n' "$completed" "$status"
else
    printf 'No se obtuvo una finalización elegible (%d)\n' "$status" >&2
fi

wait
```

La última orden es solo una barrera para recoger los trabajos que siguen activos; este ejemplo no comprueba el estado de las demás tareas. `wait -n` no es una cola que garantice entregar uno por uno todos los resultados de hijos ya finalizados. Si una tarea termina antes de establecer la espera, puede dejar de ser elegible; para comprobar todos los estados, conserva los PID y usa el patrón anterior.

## LIMITAR EL NÚMERO DE TAREAS CONCURRENTES

Iniciar demasiados procesos simultáneamente puede saturar la CPU, la memoria, el almacenamiento o la red. Una solución sencilla consiste en procesarlos por lotes de tamaño limitado.

```bash
#!/usr/bin/env bash

worker() {
    local item=$1
    sleep 1
    printf 'Tarea %s terminada\n' "$item"
}

wait_batch() {
    local pid
    local failed=0
    for pid in "$@"; do
        if ! wait -f "$pid"; then
            failed=1
        fi
    done
    return "$failed"
}

max_workers=3
pids=()
failed=0

for item in 1 2 3 4 5 6 7; do
    worker "$item" &
    pids+=("$!")

    if (( ${#pids[@]} == max_workers )); then
        wait_batch "${pids[@]}" || failed=1
        pids=()
    fi
done

# Esperar también al último lote, aunque esté incompleto.
wait_batch "${pids[@]}" || failed=1
exit "$failed"
```

Se ejecutan como máximo tres trabajadores por lote, y se verifica el estado de todos. El nuevo lote arranca cuando termina el anterior; por eso puede quedar capacidad ociosa si una tarea tarda más que las demás. Un sistema más avanzado puede reponer trabajadores conforme terminan mediante `wait -n`, manejando explícitamente la identidad y los estados pendientes.

## ENTRADAS, SALIDAS Y DATOS COMPARTIDOS

Los trabajos asíncronos no comparten las variables de Bash como si fueran hilos. Cada entorno asíncrono tiene su propia copia del estado del shell. Sin embargo, pueden acceder a los mismos archivos.

Si dos procesos escriben simultáneamente en stdout, la salida puede entremezclarse. Si modifican un mismo archivo, existe riesgo de condiciones de carrera: el resultado puede depender del orden de ejecución. Es preferible dar a cada trabajador un archivo de salida independiente y combinar los resultados después de comprobar todos los estados, o usar un bloqueo cooperativo como `flock` cuando sea necesario.

Cuando el control de trabajos está desactivado, Bash conecta por defecto stdin de los comandos asíncronos a `/dev/null` si no existe redirección explícita. Con control de trabajos interactivo, un trabajo en segundo plano que intente leer del terminal puede suspenderse. Consulta [control de trabajos](job_control.md#ENTRADA%20Y%20SALIDA%20DEL%20TERMINAL).

## EJERCICIOS

1. Lanza tres órdenes `sleep` con duraciones de 1, 2 y 3 segundos. Compara el tiempo total al ejecutarlas con `;` y al ejecutarlas con `&` y `wait`.
2. Inicia dos trabajos que devuelvan los estados 4 y 0. Comprueba qué estado devuelve `wait` sin argumentos y modifica el código para detectar el fallo del primero.
3. Implementa un programa que simule seis tareas independientes con un límite de dos trabajadores simultáneos y devuelva un estado no nulo si cualquiera falla.
