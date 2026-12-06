---
ai: "0"
aliases: [Estilo de notas]
author: Mindusting
corrected: false
creationDate: 2026-12-03
headerFile: false
modificationDate: 2026-12-04
rating:
tags: [Mindusting]
---

# ESTILO DE NOTAS

> [!unfinished-file]- ESTE APARTADO ESTÁ INCOMPLETO
> 
> > [!todo] #TODO
> > - [ ] Nombres de archivos y directorios:
> >     - [ ] Describir que requisitos deben cumplir los nombres de los archivos.
> >     - [ ] Indicar que el nombre de los archivos de *Excalidraw* deben terminar con `.excalidraw`.
> > - [ ] Metadatos:
> >     - [x] Explicar que los niveles de importancia entre el contenido marcado se representa con un sistema de colores.
> > - [ ] Metadatos:
> >     - [x] Rating: un valor entre 0 y 1 indicando la calidad de la nota.

## NOMBRES DE CARPETAS Y ARCHIVOS

Tanto las carpetas como archivos debe de tener

### ARCHIVOS DE EXCALIDRAW

Los nombres de los archivos de Excalidraw en el formato de Obsidian tienen que terminar en `.excalidraw`, a parte de la extensión `.md` del archivo.

## ESTILO DEL TEXTO

## MARCADO

El texto ==marcado== es aquél que tiene información importante, según el estilo ==**Mindusting**== (*ya que la temática es de un [cerebro](../imgs/mindusting_logo.png)*) el texto marcado genérico es rosa en vez de amarillo.

Mientras leía la documentación (*suelo leer notas de forma aleatoria como revisión del estado de las notas*) me he dado cuenta que a veces te puede interesar encontrar de forma fácil lo puntos más importantes de un documento, para esto se puede usar el marcador, el problema es que asta ahora (*2026-12-03*) marcaba muy poco las cosas importantes y considero que hacerlo puede ayudar anto a otras personas que estén leyendo esta documentación como a mi en el futuro, por lo que he decidido que como me he encontrado con esta situación y ahora se pueden tener múltiples colores en el marcado (*lo han añadido en una actualización nueva*), voy ha usar estos colores para marcar información importante y con niveles de importancia, así que como hay un estandar de colores de calidad en videojuegos, he decidido usar ese mismo patrón para facilitar el uso de los niveles de marcado.

Si eres daltónico no te preocupes, he pensado en ello, he revisado como se ve la tabla de colores con unos filtros que imitan como lo verían los daltónicos (*con los distintos tipos*) y es vastante dificil de identificar, así que he puesto un archivo de [CSS](../knowledge/computer_science/style_language/css/css.md) que podeis activar si estáis usando Obsidian para visualizar esta documentación; se activa llendo a la configuración \> apariencia \> CSS snipets y activar el que se llamda `mark_color_blind`; esto hará que en cada texto marcado aparezca al principio unas llaves (`{}`) con una letra mayúscula entre ellas, esta letra es la inicial de cada uno de los colores en inglés (*rojo es **R**, verde es **G**, azúl es **B**, etc*), la única excepción sería el color rosa, culla letra es **D** porque en realidad es el color por defecto (*default*); así podrás identificar el color del que está marcado.

| COLOR          | CATEGORÍA          | DESCRIPCIÓN                      |
|:-------------- |:------------------ |:-------------------------------- |
| ==Rosa==       | Genérico           | Importante sin categoría         |
| (*Sin color*)  | Común              | No esencial o no categorizada    |
| ==🟢Verde==    | Poco común         | Algo más importante que el común |
| ==🔵Azúl==     | Raro               | Importante                       |
| ==🟣Morado==   | Épico              | Muy importante                   |
| ==🟠Naranja==  | Legendario         | De vital importancia             |
| ==🔴Rojo==     | Erróneo u obsoleto | Información que no es válida     |
| ==🟡Amarillo== | *N/A*              | (*No está en uso*)               |

- ==Genérico==: es el marcado genérico, indica que es algo importante, pero no se ha valorado el nivel de importancia; esta opción existe principalmente para mantener la retrocompativilidad con los archivos antiguos; se puede usar cuando no se sabe que nivel de importancia tiene la información marcada, por lo que es la versión "comodín", pero hay que tratar de evitar usarlo con este propósito.
- Común: el texto común es aquél que no está marcado.
- ==🟢Poco común==: marcar el texto que es algo más relevante que el texto común y por tanto vale la pena prestarle algo más de atención.
- ==🔵Raro==: marca el texto importante y merece la pena prestar atención.
- ==🟣Épico==: marca el texto que no es de vital importancia, pero es extremadamente recomendable su comprensión y memorización.
- ==🟠Legendario==: marca el texto que es absolutamente necesario comprender y memorizar; ya que es de vital importancia para el tema que se esté tratande en dicha documentación.
- ==🔴Erróneo u obsoleto==: marca el texto que es erróneo u obsoleto.

> [!note] NOTA
> A la hora de escribir esto (*2026-12-04*) el color amarillo no está en uso, esto podría cambiar en el futuro.

## METADATOS

- `ai`: indica el [nivel de uso de Inteligencia Artificial](ai_usage.md) (*Artificial Inteligence*) usado en el documento; este metadato es opcional ya que he tomado la decisión se añadir este metadado tiempo después de haber usado la IA por primera vez, por lo que trataré de ir añadiendo este metadado tirando de memoria; pudiendo tener los valores: `0`, `r`, `w` o `x`.
- `rating`: esta propiedad es opcional; indica la calificación que le he dado, indicando como de buena es la documentación según mis estándares; debe tener un número en el rango $[0, 1] \in \mathbb{R}$, siendo el $0$ la peor nota que puede tener y $1$ la mejor.
