---
aliases: [Cache replacement and write policies]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:38:08
rating: 
tags: [ComputerArchitecture]
---

# POLÍTICAS DE MEMORIA CACHÉ

> [!seealso]- MIRA TAMBIÉN
> - [Memoria caché](cache_memory.md)
> - [Correspondencia](cache_mapping.md)

> [!important] CONCEPTOS IMPORTANTES
> - La correspondencia limita las posiciones posibles; el reemplazo elige una de ellas.
> - Write-through y write-back determinan cuándo se propaga una escritura.
> - La política de asignación de escritura decide qué hacer ante un fallo de escritura.

## REEMPLAZO DE LÍNEAS

Cuando se produce un fallo y todas las líneas candidatas están ocupadas, se debe elegir una víctima. Si existe una línea inválida, puede utilizarse sin expulsar un bloque válido. En correspondencia directa no hay elección cuando la única línea está ocupada.

| POLÍTICA  | ELECCIÓN                                         |
|:--------- |:------------------------------------------------ |
| FIFO      | La línea que lleva más tiempo desde su inserción |
| LRU       | La línea cuyo último acceso es más antiguo       |
| Aleatoria | Una línea según un mecanismo pseudoaleatorio     |

> [!example] EJEMPLO
> En un conjunto de dos vías, accedemos a A, B, A y C. A y B ocupan inicialmente las dos vías; el tercer acceso es acierto. Al llegar C, LRU expulsa B, porque A se utilizó más recientemente. FIFO expulsa A, porque se insertó primero. El próximo acceso a A sería acierto con LRU y fallo con FIFO.

El LRU exacto requiere información de orden de uso; para muchas vías puede resultar costoso y existen aproximaciones.

## POLÍTICAS DE ESCRITURA

### ESCRITURA DIRECTA (WRITE-THROUGH)

Una escritura actualiza la caché y se propaga al nivel inferior. Facilita mantener actualizada la copia inferior, pero genera tráfico. Puede emplearse un búfer para que la CPU no espere a cada escritura.

### ESCRITURA DIFERIDA (WRITE-BACK)

La escritura modifica la línea local y activa un bit **sucio** (*dirty*). Cuando se expulsa una línea sucia, se escribe al nivel inferior antes de reutilizar su espacio. Una línea limpia se puede descartar sin escribirla.

## FALLO DE ESCRITURA

- **Write-allocate:** se trae el bloque a caché y se modifica.
- **No-write-allocate:** se escribe en el nivel inferior sin cargar el bloque.

Son decisiones distintas de la propagación. Es habitual combinar write-back con write-allocate, pero no es una obligación matemática.

## TIPOS DE FALLOS

- Obligatorio: primer acceso al bloque, sin copia presente.
- De capacidad: la caché no puede alojar todos los bloques necesarios.
- De conflicto: varios bloques compiten por las mismas líneas aunque haya capacidad en otras posiciones.

> [!note] NOTA
> En sistemas con varios procesadores o DMA, una copia puede quedar desactualizada si otro agente escribe el mismo dato. La coherencia de caché o los procedimientos de sincronización e invalidación deben resolver este problema. El reemplazo por sí solo no garantiza coherencia.
