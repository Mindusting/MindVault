---
aliases: ["Magnetorresistencia gigante (GMR) y de túnel (TMR)"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:04:23
rating:
tags: [Memory]
---

# MAGNETORRESISTENCIA GIGANTE (GMR) Y DE TÚNEL (TMR)

> [!seealso]- MIRA TAMBIÉN
> - [Efecto magnetorresistivo (MR)](magnetoresistance.md)
> - [Escritura y lectura magnética](magnetic_recording.md)
> - [Materiales magnéticos e histéresis](magnetic_materials.md)
> - [Efecto túnel cuántico](../electronics/quantum_tunneling.md)
> - [Memoria magnetorresistiva (MRAM)](mram.md)

> [!important] CONCEPTOS IMPORTANTES
> - El espín es una propiedad cuántica intrínseca del electrón, no una rotación clásica de una esfera.
> - La GMR usa capas magnéticas separadas por un conductor.
> - En una válvula de espín típica, la configuración paralela tiene resistencia menor que la antiparalela.
> - La TMR usa una barrera aislante delgada y transporte por efecto túnel.

## DEFINICIÓN

La **magnetorresistencia gigante** (GMR, *Giant Magnetoresistance*) es un efecto de transporte electrónico en estructuras que contienen capas ferromagnéticas separadas por capas conductoras no magnéticas. La resistencia depende de la orientación relativa de la magnetización de las capas.

El adjetivo "gigante" se refiere a que el cambio relativo puede ser considerablemente mayor que en la magnetorresistencia anisótropa convencional. No significa que todas las estructuras GMR tengan el mismo porcentaje de cambio.

## ESPÍN Y TRANSPORTE

El electrón posee un **espín** y un momento magnético asociado. En una dirección de cuantificación elegida, se distinguen dos proyecciones de espín, a menudo llamadas *spin up* y *spin down*. Es una propiedad cuántica; imaginar una esfera girando solo sirve como analogía muy limitada.

En un material ferromagnético, la estructura de bandas y la dispersión pueden ser diferentes para ambos canales de espín. En un modelo simple de dos corrientes, una población de electrones tiene una resistencia efectiva menor y otra mayor. La clasificación de cuál canal es más favorable depende del material.

## VÁLVULA DE ESPÍN

Una **válvula de espín** utiliza una capa de magnetización de referencia (fijada mediante una estructura adecuada) y una capa libre capaz de modificar su magnetización bajo un campo externo. Entre ambas hay un separador conductor no magnético.

```text
 CONFIGURACION PARALELA         CONFIGURACION ANTIPARALELA

 referencia  >>>>>>>            referencia  >>>>>>>
 separador   -------            separador   -------
 libre       >>>>>>>            libre       <<<<<<<

 resistencia baja               resistencia alta
 (modelo GMR habitual)          (modelo GMR habitual)
```

### CONFIGURACIÓN PARALELA

Las magnetizaciones se orientan de forma semejante. En el modelo de dispersión dependiente del espín, existe un canal que atraviesa ambas capas con relativamente poca dispersión. La resistencia total resulta menor.

### CONFIGURACIÓN ANTIPARALELA

Una capa favorece un canal de espín y la otra el opuesto. Los dos canales experimentan dispersión elevada en alguna capa y la resistencia equivalente resulta mayor.

> [!note] NOTA
> Esta explicación es un modelo de dos corrientes que ilustra la tendencia habitual. No implica que los electrones de un canal no sufran ninguna colisión, ni que siempre exista una relación universal entre la proyección de espín y la facilidad de conducción.

## MODELO DE DOS CANALES

Para visualizar el mecanismo, consideremos una geometría idealizada donde los electrones atraviesan ambas capas. Sean $r=1\ \Omega$ y $R=5\ \Omega$ las resistencias de una capa para sus dos canales de espín. Se desprecia la resistencia del separador y la inversión de espín.

> [!example] EJEMPLO
> En paralelo magnético, el canal favorable atraviesa dos resistencias $r$ en serie (2 ohmios) y el desfavorable dos $R$ (10 ohmios). Los dos canales conducen en paralelo:
> 
> $$R_P=\frac{2\times10}{2+10}\approx1.67\ \Omega$$
> 
> En antiparalelo magnético, cada canal encuentra $r+R=6\ \Omega$. La resistencia total de los dos canales en paralelo es:
> 
> $$R_{AP}=6/2=3\ \Omega$$
> 
> Este modelo pedagógico muestra por qué la configuración paralela puede tener menor resistencia. No pretende predecir la resistencia de un cabezal comercial.

## RELACIÓN MAGNETORRESISTIVA

Una convención habitual expresa el cambio relativo como:

> [!abstract] FÓRMULA
> 
> $$\mathrm{MR}=\frac{R_{AP}-R_P}{R_P}$$
> 
> Para expresarlo como porcentaje, se multiplica el resultado por 100.

Si $R_P=100\ \Omega$ y $R_{AP}=120\ \Omega$, la magnetorresistencia según esta convención es 20 %. Conviene indicar siempre la resistencia de referencia, pues otras definiciones pueden utilizar otro denominador.

## APLICACIÓN A CABEZAS DE LECTURA

La magnetización de la capa libre cambia al pasar cerca de regiones magnetizadas del disco. La capa fijada proporciona una referencia estable. Al hacer pasar corriente por el sensor, el cambio de resistencia genera una señal eléctrica. La mayor sensibilidad respecto a una AMR convencional facilita leer regiones magnéticas de menor tamaño.

## MAGNETORRESISTENCIA DE TÚNEL (TMR)

La **magnetorresistencia de túnel** (*Tunneling Magnetoresistance*, TMR) se produce en una unión de túnel magnética (*Magnetic Tunnel Junction*, MTJ). Su estructura contiene dos capas ferromagnéticas separadas por una barrera aislante extremadamente delgada, a diferencia del separador metálico conductor de una GMR.

```text
 capa de referencia  >>>>>>>
 barrera aislante    |||||||  (tunel cuantico)
 capa libre          <<<<<<<
```

Los electrones pueden atravesar la barrera por efecto túnel. La probabilidad de transmisión depende de los estados electrónicos y de las orientaciones magnéticas relativas. En una unión TMR típica, el estado paralelo tiene resistencia menor que el antiparalelo.

La TMR permite sensores de alta sensibilidad y celdas MRAM que almacenan datos en la orientación de la capa libre. Una unión de túnel no es simplemente un conductor convencional de gran resistencia: su transporte depende de la mecánica cuántica.

## DIFERENCIAS ENTRE AMR, GMR Y TMR

| EFECTO | ESTRUCTURA CARACTERÍSTICA | DEPENDENCIA PRINCIPAL |
|:--|:--|:--|
| AMR | Película ferromagnética | Ángulo entre corriente y magnetización |
| GMR | Capas magnéticas con separador conductor | Magnetización relativa y dispersión dependiente del espín |
| TMR | Capas magnéticas con barrera aislante | Magnetización relativa y transmisión por túnel |

La orientación longitudinal o perpendicular de los bits del disco es una decisión distinta de la elección del mecanismo de lectura. Pueden diseñarse diferentes cabezales y medios según la densidad, estabilidad y sensibilidad que se necesite.
