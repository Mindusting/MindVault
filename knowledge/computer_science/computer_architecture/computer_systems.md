---
aliases: [Computer systems, Information systems]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:10
headerFile: false
modificationDate: 2026-12-01 08:53:07
rating: 
tags: [ComputerArchitecture]
---

# COMPUTADORES Y SISTEMAS DE INFORMACIÓN

> [!seealso]- MIRA TAMBIÉN
> - [Arquitectura y organización](computer_architecture.md)
> - [Historia de los computadores](computer_history.md)
> - [CPU](cpu_components.md)

> [!important] CONCEPTOS IMPORTANTES
> - La informática estudia el tratamiento automático de la información.
> - Un computador ejecuta operaciones sobre datos según instrucciones.
> - La arquitectura y la organización no son equivalentes.

## DEFINICIÓN

Un **sistema de información** es un conjunto organizado de recursos, procedimientos y datos que permite recoger, procesar, almacenar y distribuir información. Puede incluir personas y procedimientos manuales, por lo que no se limita al computador.

Un **computador** es una máquina que permite automatizar el tratamiento de la información. Recibe datos, los interpreta según un formato y ejecuta instrucciones para producir resultados. La **informática** estudia los métodos que hacen posible este tratamiento automático y racional.

- **Dato:** representación de un valor, símbolo o medida (por ejemplo, `23`).
- **Información:** significado que se obtiene al interpretar los datos (por ejemplo, 23 grados de temperatura).
- **Programa:** secuencia organizada de instrucciones que especifica operaciones.
- **Hardware:** componentes físicos.
- **Software:** programas y datos asociados a su funcionamiento.

## FUNCIONES BÁSICAS

| FUNCIÓN        | DESCRIPCIÓN                                                | EJEMPLO                             |
|:-------------- |:---------------------------------------------------------- |:----------------------------------- |
| Procesamiento  | Transformar datos                                          | Calcular una suma                   |
| Almacenamiento | Conservar datos temporalmente o a largo plazo              | Guardar un resultado en memoria     |
| Transferencia  | Intercambiar datos con otros componentes o con el exterior | Enviar una imagen a la pantalla     |
| Control        | Coordinar las operaciones                                  | Seleccionar una operación de la ALU |

Estas funciones se combinan. Copiar un archivo supone transferencia y almacenamiento; comprimirlo añade procesamiento. La unidad de control coordina los pasos necesarios.

## ESTRUCTURA Y FUNCIONAMIENTO

La **estructura** describe cómo se conectan los componentes; el **funcionamiento** describe qué hace cada uno. Debido a la complejidad de un computador, conviene estudiarlo mediante niveles jerárquicos.

```text
Computador
+-- CPU
|   +-- Unidad de control
|   +-- ALU
|   +-- Registros
|   +-- Interconexión interna
+-- Memoria principal
+-- Módulos de entrada/salida
+-- Sistema de interconexión
```

Un enfoque *top-down* empieza por el sistema completo y desciende a sus componentes. El enfoque *bottom-up* parte de puertas lógicas para construir registros, ALU y procesadores. Son dos formas complementarias de estudiar el mismo sistema.

## ARQUITECTURA FRENTE A ORGANIZACIÓN

| ARQUITECTURA                      | ORGANIZACIÓN                                 |
|:--------------------------------- |:-------------------------------------------- |
| Repertorio de instrucciones       | Circuitos que ejecutan las instrucciones     |
| Formatos de datos visibles        | Tecnología y tamaño de las memorias internas |
| Registros visibles al programador | Señales de control y unidades de ejecución   |
| Modos de direccionamiento         | Estructura física de las interconexiones     |

> [!example] EJEMPLO
> Dos CPU pueden admitir el mismo repertorio de instrucciones y ejecutar el mismo programa, aunque una utilice más unidades de ejecución o una memoria caché distinta. Comparten la arquitectura relevante para el programa, pero su organización y rendimiento pueden diferir.

> [!note] NOTA
> La compatibilidad de instrucciones no garantiza por sí sola que cualquier ejecutable funcione en ambos sistemas: también influyen el sistema operativo, la ABI y las extensiones requeridas.

## EJERCICIOS

1. Clasifica guardar un archivo, sumar dos valores y enviar un dato por red según las cuatro funciones básicas.
2. Explica por qué cambiar el tamaño de una caché no implica cambiar el repertorio de instrucciones.
