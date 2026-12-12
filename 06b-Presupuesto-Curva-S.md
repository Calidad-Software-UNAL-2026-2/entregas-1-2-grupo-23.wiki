# Paso 6.4 — Presupuesto y Curva S

Todas las cifras están en pesos colombianos (COP) y salen del libro `Presupuesto_CurvaS_SurgicalSim.xlsx`, que se adjunta al final. El presupuesto parte del esfuerzo del Planning Poker y de los roles del cronograma, usa tarifas de noviembre de 2026 y calcula las reservas desde el registro de riesgos del Paso 5.

## Presupuesto

| Concepto | Valor | Cómo se calcula |
|---|---|---|
| Mano de obra | $618,2 millones | Esfuerzo de cada actividad (1.015,9 días-persona ideales, con la gestión continua) por el costo diario de los roles asignados. 80,4 % del costo base |
| Costos directos | $152,2 millones | Visores de referencia ($11,5 M), 10 portátiles con GPU ($62,0 M), 8 puestos de Unity Pro ($59,7 M), nube de pruebas ($4,0 M) y formación en VR ($15,0 M). 19,6 % del costo base |
| **Costo base** | **$770,4 millones** | Mano de obra más costos directos |
| Reserva de contingencia | $120,8 millones | 15,7 % del costo base |
| **Línea base de costo** | **$891,2 millones** | Costo base más contingencia |
| Reserva de gestión | $73,0 millones | 9,5 % del costo base |
| **Presupuesto total** | **$964,2 millones** | Unos US$0,30 millones a una TRM de $3.230 |

El presupuesto no incluye margen o utilidad (se define en el contrato, Paso 8), impuestos sobre la venta, costos financieros ni viáticos.

## Reservas

| Concepto | Valor | Justificación |
|---|---|---|
| Reserva de contingencia | $120,8 millones (15,7 % del costo base) y 4,4 semanas de cronograma | Valor esperado de los 8 riesgos de nivel inicial Alto del Paso 5 (RSG-01, 02, 04, 05, 07, 10, 14 y 20), calculado con su probabilidad residual y las bandas de impacto de 05a. Cubre el riesgo que queda después de ejecutar las mitigaciones, que ya están en el presupuesto base |
| Reserva de gestión | $73,0 millones (9,5 % del costo base) y 2,1 semanas de cronograma | Valor esperado de los 12 riesgos restantes más un 3 % de la base para riesgos no identificados. Queda fuera de la línea base y se libera con aprobación del Gerente de proyecto. Además es la segunda capa de escalamiento de RSG-14 y RSG-19 |

**Sensibilidad.** Con las probabilidades en el límite inferior de cada banda de 05a, la contingencia es de 8,5 % y la de gestión de 6,2 %; con el límite superior, de 26,0 % y 15,9 %. Se adopta el escenario base (punto medio de cada banda) y el libro permite cambiarlo en la hoja *Reservas*. El método suma valores esperados como si los riesgos fueran independientes, así que tiende a sobreestimar.

**Coherencia con el cronograma.** Las reservas de cronograma (4,4 y 2,1 semanas) caben antes del 31 de diciembre de 2027: el cronograma base termina el 8 de noviembre y, con las dos reservas, el 27 de diciembre, con 4 días hábiles de margen.

**Exclusiones y supuestos.** No se pudo cotizar el alquiler de visores en Colombia (no hay tarifas públicas) ni se presupuesta la nube de respaldo del piloto (unos US$270 al mes): ambos se activan con la contingencia de RSG-20, que lo cubre. Tampoco se presupuestan herramientas de modelado comerciales (se asume Blender). El licenciamiento de Unity puede cambiar si el simulador requiere el plan Industry (hallazgo de RSG-19), y ese costo recaería en la Universidad.

## Curva S

El costo de cada actividad se reparte en partes iguales entre sus días hábiles. La contingencia se reparte en proporción al costo base semanal y la reserva de gestión se suma al final, porque no se reparte en el tiempo. La mitad del costo base se alcanza en la semana 15. El arranque está cargado por las compras de equipos y licencias (semanas 2 a 4); el costo semanal alcanza su pico en la semana 14 (unos $32 millones) y baja de forma sostenida hasta quedar por debajo de los $12 millones desde la semana 27, cuando la construcción del software está por terminar (H3b, semana 30) y el esfuerzo se concentra en la rama de contenido y en el cierre.

| Cierre de mes | Semana | Costo base acumulado (millones) | Con contingencia acumulado (millones) |
|---|---|---|---|
| ene-2027 | 4 | 173,1 | 200,2 |
| feb-2027 | 8 | 231,4 | 267,7 |
| mar-2027 | 13 | 337,3 | 390,2 |
| abr-2027 | 17 | 454,4 | 525,7 |
| may-2027 | 21 | 550,0 | 636,3 |
| jun-2027 | 26 | 634,6 | 734,1 |
| jul-2027 | 30 | 666,2 | 770,7 |
| ago-2027 | 35 | 713,4 | 825,2 |
| sep-2027 | 39 | 731,9 | 846,7 |
| oct-2027 | 43 | 764,4 | 884,3 |
| nov-2027 | 48 | 770,4 | 891,2 |
| dic-2027 | 52 | 770,4 | 891,2 |

El presupuesto total, con la reserva de gestión, es de $964,2 millones.

![Curva S de SurgicalSim](imagenes/curva-s-surgicalsim.png)

**Libro del presupuesto y la curva S:** [Presupuesto_CurvaS_SurgicalSim.xlsx](adjuntos/Presupuesto_CurvaS_SurgicalSim.xlsx)

## Cronograma: Gantt y recursos

El cronograma completo (PERT, ruta crítica y semanas de cada actividad) está en [Cronograma_SurgicalSim.xlsx](adjuntos/Cronograma_SurgicalSim.xlsx). En GitHub, cada actividad es un Issue `[ACT-XX]` y la vista **Roadmap** del Project la dibuja como barra por hito.

![Diagrama de Gantt de SurgicalSim](imagenes/gantt-surgicalsim.png)

![Histograma de recursos de SurgicalSim](imagenes/histograma-recursos.png)

---

## Resumen y conclusión del trabajo práctico en GitHub Projects

- El cronograma tiene 57 actividades `[ACT-XX]` agrupadas en los hitos H1, H2, H3a, H3b, H4, H5 y H6 de 04c, y se visualiza en la vista Roadmap del Project, con las fechas de cada actividad.
- Cada actividad lleva su análisis PERT (optimista, más probable y pesimista, en días) y su análisis de ruta crítica (ES, EF, LS, LF y holgura). El esfuerzo sale del Planning Poker y las fechas, del calendario real de Colombia 2027 (19 festivos).
- El cronograma base dura 208 días hábiles (41,6 semanas) y termina el 8 de noviembre de 2027. Respeta las puertas de 04c: la verificación empieza después de la integración, la validación con usuarios después de H4 y la transición después de H5.
- La ruta crítica tiene 26 actividades y pasa por la rama A (producción 3D de los cinco procedimientos y validación del último lote), como anticipaba 04c. La rama B tiene solo 3 días de holgura, así que ambas ramas son casi críticas y el riesgo se concentra en la integración.
- Para que el cronograma cupiera con las reservas, se asignaron los 3 artistas 3D previstos al entorno base y a la producción de dos de los procedimientos. No se agregan personas ni cambia el esfuerzo.
- El equipo llega a 16 personas simultáneas en el pico, con 25 puestos si se suman los picos por rol; las personas se asignan por ventanas de trabajo y el costo se calcula por días de esfuerzo.
- Las reservas salen del registro de riesgos: 4,4 semanas y 15,7 % de contingencia, y 2,1 semanas y 9,5 % de gestión. Con ambas, el proyecto termina el 27 de diciembre, 4 días hábiles antes del límite.
- Los esfuerzos vienen del Planning Poker de `06a` y las tarifas son una propuesta con fuentes de agregadores salariales; ambos son los supuestos de mayor incertidumbre y se recalibran tras el primer procedimiento (RSG-14).
