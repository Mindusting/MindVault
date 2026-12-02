---
aliases: ["Leyes de Kirchhoff"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:19:10
rating:
tags: [Electricity]
---

# LEYES DE KIRCHHOFF

> [!seealso]- MIRA TAMBIÉN
> - [Corriente eléctrica y circuitos de corriente continua](electric_current.md)
> - [Resistencia eléctrica y ley de Ohm](ohms_law.md)
> - [Asociaciones de resistencias](resistor_associations.md)
> - [Circuitos RC](rc_circuits.md)
> - [Circuitos RLC en serie y en paralelo](rlc_circuits.md)

> [!important] CONCEPTOS IMPORTANTES
> - En un nodo la suma algebraica de corrientes es cero si no se acumula carga neta.
> - En una malla la suma algebraica de tensiones es cero en el modelo de elementos concentrados.
> - Los sentidos de corriente se pueden elegir arbitrariamente.
> - Una solución negativa indica sentido opuesto al elegido.

## DEFINICIÓN

Las **leyes de Kirchhoff** permiten resolver circuitos con varias ramas, fuentes y componentes aunque no se puedan reducir a una resistencia equivalente sencilla. La primera se basa en la conservación de carga; la segunda relaciona los cambios de potencial al recorrer un camino cerrado.

## LEY DE LOS NODOS (KCL)

> [!abstract] FÓRMULA
> 
> $$\sum I_{\mathrm{entrada}}=\sum I_{\mathrm{salida}},\qquad \sum_k I_k=0$$
> 
> En la segunda expresión se asigna un signo a cada corriente según entre o salga del nodo.

En el modelo ideal, la carga que llega al nodo no se acumula en él. Si existe un condensador conectado, su corriente forma parte de la ecuación: no se ignora su almacenamiento de carga.

```text
             I2 ->
             +------
I1 --------->o nodo
             +------
             I3 ->
```

> [!example] EJEMPLO
> Entran 5 A y salen 2 A por una rama. La corriente de la otra rama saliente es $5-2=3\ \mathrm A$.

## LEY DE LAS MALLAS (KVL)

> [!abstract] FÓRMULA
> 
> $$\sum_k\Delta V_k=0$$
> 
> Se recorre una trayectoria cerrada y se suman los cambios de potencial con su signo.

### CONVENCIÓN DE SIGNOS

| ELEMENTO     | RECORRIDO                  | CAMBIO DE POTENCIAL |
|:------------ |:-------------------------- |:------------------- |
| Fuente ideal | Del terminal - al +        | $+\mathcal E$       |
| Fuente ideal | Del terminal + al -        | $-\mathcal E$       |
| Resistencia  | En el sentido de $I$       | $-IR$               |
| Resistencia  | En sentido contrario a $I$ | $+IR$               |

Para un condensador o un inductor se utiliza su polaridad y la relación constitutiva correspondiente. Si la corriente entra por el terminal positivo, $v_C=q/C$ e $v_L=L\,dI/dt$.

> [!example] EJEMPLO
> Una fuente de 9 V alimenta dos resistencias en serie de 2 y 4 ohmios. Al recorrer la malla desde el terminal negativo de la fuente y en el sentido de la corriente:
> 
> $$9-2I-4I=0\quad\Rightarrow\quad I=1.5\ \mathrm A$$
> 
> Las caídas de 3 V y 6 V compensan los 9 V entregados por la fuente.

## RESOLUCIÓN POR CORRIENTES DE MALLA

En un circuito plano, se asigna una corriente ficticia a cada malla elemental. Una resistencia compartida por dos mallas lleva la diferencia de sus corrientes si ambas mallas se han orientado en sentido horario.

> [!example] EJEMPLO - DOS MALLAS
> Dos fuentes de 10 V y 4 V alimentan las mallas izquierda y derecha. Las resistencias exclusivas son $R_1=2\ \Omega$ y $R_2=4\ \Omega$, y la común es $R_3=2\ \Omega$. Las fuentes tienen las polaridades que muestra el esquema.
> 
> ```text
>       R1               R2
>  +---[ 2 ]----o-------[ 4 ]---+
>  |            |               |
> (+)          [2] R3          (-)
> 10 V   I1     |      I2      4 V
> (-)  horario  |    horario   (+)
>  |            |               |
>  +------------o---------------+
> ```
> 
> Ambas fuentes se recorren de - a + en el sentido horario elegido para su malla. En la rama común, la corriente hacia abajo es $I_1-I_2$.
> 
> Malla izquierda:
> 
> $$10-2I_1-2(I_1-I_2)=0$$
> 
> Malla derecha:
> 
> $$4-4I_2-2(I_2-I_1)=0$$
> 
> Reordenando:
> 
> $$\begin{cases}4I_1-2I_2=10\\-2I_1+6I_2=4\end{cases}$$
> 
> De la primera, $I_2=2I_1-5$. Sustituyendo en la segunda: $10I_1=34$. Por tanto, $I_1=3.4\ \mathrm A$, $I_2=1.8\ \mathrm A$ y la rama común conduce 1.6 A hacia abajo.
> 
> Comprobación: en el nodo superior llegan 3.4 A por la izquierda y salen 1.8 A hacia la derecha y 1.6 A hacia abajo.

## RESOLUCIÓN POR TENSIONES DE NODO

Otra estrategia consiste en seleccionar un nodo de referencia ($0\ \mathrm V$), asignar tensiones desconocidas a los demás y aplicar la ley de nodos. La corriente desde un nodo de tensión $V_a$ hacia otro de tensión $V_b$ a través de $R$ es $(V_a-V_b)/R$.

> [!example] EJEMPLO
> Un nodo $V_x$ está conectado a 12 V mediante $R_1=2\ \Omega$, y a tierra mediante dos ramas de $R_2=6\ \Omega$ y $R_3=3\ \Omega$.
> 
> $$\frac{12-V_x}{2}=\frac{V_x}{6}+\frac{V_x}{3}$$
> 
> Multiplicando por 6: $36-3V_x=V_x+2V_x$, de donde $V_x=6\ \mathrm V$. Las corrientes son 3 A, 1 A y 2 A, respectivamente.

## PROCEDIMIENTO GENERAL

1. Identificar nodos, ramas y lazos independientes.
2. Elegir el nodo de referencia o las corrientes de malla.
3. Anotar polaridades y sentidos antes de escribir las ecuaciones.
4. Aplicar las leyes de Kirchhoff junto con las ecuaciones de los componentes.
5. Resolver el sistema y verificar nodos, mallas y balance de potencia.

> [!note] ALCANCE DEL MODELO
> La ley de mallas en esta forma supone que la inducción electromagnética relevante se representa mediante elementos del circuito (bobinas, fuentes inducidas, etc.). Si existe un flujo magnético variable externo no representado, hay que incorporar la fem de Faraday. En circuitos de alta frecuencia o dimensiones grandes frente a la longitud de onda pueden ser necesarios modelos distribuidos.
