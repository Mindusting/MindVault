---
aliases: [Potencial eléctrico y diferencia de potencial]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-02 03:58:55
rating:
tags: [Electricity]
---

# POTENCIAL ELÉCTRICO Y DIFERENCIA DE POTENCIAL

> [!seealso]- MIRA TAMBIÉN
> - [Campo eléctrico](electric_field.md)
> - [Potencial de cargas puntuales](electric_potential_point_charges.md)
> - [Relación entre campo eléctrico y potencial](electric_field_and_potential.md)
> - [Herramientas matemáticas para el electromagnetismo](../mathematical_tools.md)

> [!important] CONCEPTOS IMPORTANTES
> - El potencial eléctrico es una magnitud escalar con signo; su unidad es el voltio (V).
> - El potencial es energía potencial eléctrica por unidad de carga.
> - La diferencia de potencial es independiente de la trayectoria en electrostática.
> - El trabajo del campo eléctrico es el negativo de la variación de energía potencial.

## DEFINICIÓN

El **potencial eléctrico** ($V$) en un punto expresa la energía potencial eléctrica que tendría una carga de prueba positiva por cada culombio de carga. El campo eléctrico nos informa sobre la fuerza por unidad de carga; el potencial nos informa sobre la energía por unidad de carga.

> [!abstract] FÓRMULA
> 
> $$V=\frac{U}{q},\qquad U=qV$$
> 
> - $V$: potencial eléctrico (V).
> - $U$: energía potencial eléctrica (J).
> - $q$: carga de prueba (C), distinta de cero.
> 
> $$1\ \mathrm{V}=1\ \mathrm{J/C}$$

El valor de $V$ depende de la referencia elegida como potencial cero. Para cargas localizadas suele escogerse $V=0$ a distancia infinita. Cambiar la referencia suma una constante a todos los potenciales, pero no cambia el campo ni las diferencias de potencial.

## DIFERENCIA DE POTENCIAL

La **diferencia de potencial** o tensión entre dos puntos indica la variación de energía potencial por unidad de carga al pasar de uno a otro. Adoptamos la convención final menos inicial:

> [!abstract] FÓRMULA
> 
> $$\Delta V=V_B-V_A=\frac{U_B-U_A}{q}$$
> 
> $$\Delta U=q\Delta V$$

Una tensión no requiere que exista una corriente. Una batería desconectada mantiene una diferencia de potencial entre sus terminales.

## TRABAJO Y ENERGÍA

La fuerza electrostática es conservativa: el trabajo que realiza sobre una carga depende solo de sus posiciones inicial y final, no del camino que recorra.

> [!abstract] FÓRMULA
> 
> $$W_{A\to B}^{\mathrm{campo}}=-\Delta U=q(V_A-V_B)$$
> 
> $$V_B-V_A=-\int_A^B\vec E\cdot d\vec l$$

Si un agente externo mueve lentamente la carga sin cambiar su energía cinética, su trabajo es $W_{\mathrm{ext}}=\Delta U$. Si solo actúa la fuerza eléctrica, $\Delta K=-\Delta U$ y la energía mecánica $K+U$ se conserva.

### CAMPO ELÉCTRICO UNIFORME

Si una carga se desplaza una distancia $d$ en la dirección del campo uniforme:

$$V_B-V_A=-Ed,\qquad W_{\mathrm{campo}}=qEd$$

Si el desplazamiento forma un ángulo $\theta$ con el campo, $\Delta V=-Ed\cos\theta$. En dirección perpendicular, la diferencia de potencial es cero.

```text
A          E ->        B
V alto               V bajo
```

La fuerza sobre una carga positiva apunta hacia potenciales menores; sobre una negativa, hacia potenciales mayores. En ambos casos, un desplazamiento espontáneo desde el reposo por la acción del campo disminuye $U=qV$.

## EJEMPLOS

> [!example] EJEMPLO 1 - ENERGÍA Y TRABAJO
> Una carga $q=+2\ \mu\mathrm C$ pasa de $V_A=100\ \mathrm V$ a $V_B=20\ \mathrm V$.
> 
> $$\Delta V=20-100=-80\ \mathrm V$$
> 
> $$\Delta U=(2\times10^{-6})(-80)=-1.6\times10^{-4}\ \mathrm J$$
> 
> $$W_{\mathrm{campo}}=+1.6\times10^{-4}\ \mathrm J$$
> 
> Si la carga fuera negativa con igual módulo, se invertirían los signos de la energía y del trabajo.

> [!example] EJEMPLO 2 - CAMPO UNIFORME Y VELOCIDAD
> Una partícula positiva de masa $m=2\times10^{-6}\ \mathrm{kg}$ y carga $q=1\ \mu\mathrm C$ parte del reposo. Recorre $d=0.5\ \mathrm m$ en un campo uniforme $E=400\ \mathrm{N/C}$, sin otras fuerzas.
> 
> $$\Delta V=-Ed=-200\ \mathrm V$$
> 
> $$W=qEd=2\times10^{-4}\ \mathrm J$$
> 
> Como el trabajo aumenta su energía cinética:
> 
> $$\frac12 mv^2=qEd$$
> 
> $$v=\sqrt{\frac{2qEd}{m}}=\sqrt{200}\approx14.14\ \mathrm{m/s}$$

> [!note] ELECTRONVOLTIO
> Un electronvoltio (eV) es una unidad de energía, no de potencial. Es la energía que gana una partícula con carga de módulo $e$ al atravesar una diferencia de potencial de 1 V en el sentido favorable: $1\ \mathrm{eV}=1.602176634\times10^{-19}\ \mathrm J$.
