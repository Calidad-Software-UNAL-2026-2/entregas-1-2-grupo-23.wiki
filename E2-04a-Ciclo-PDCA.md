# Entrega 2 · Paso 4a — Ciclo PDCA

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.
>
> Se simula **un (1) ciclo PDCA** sobre el proceso de Verificación. **Todos los valores, fechas de ejecución y datos de defectos de esta página son simulados**: el proyecto todavía no ha empezado y no hay mediciones reales. El resultado del ciclo queda a criterio del equipo: este ciclo mejora el indicador, pero no alcanza la meta.

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** Verificación (ISO/IEC/IEEE 12207:2017, 6.4.9), página de KPI [[E2-03d-KPI-Verificacion]]. Se elige porque es el proceso con la ruta crítica más apretada hacia H4 (ACT-42, ACT-43, ACT-45 y ACT-46 con holgura cero) y porque un ciclo de corrección lento durante la construcción se traslada a esa ventana de 10 días hábiles.
- **Momento del cronograma en que ocurre:** semana 19 del proyecto (10 al 14 de mayo de 2027), durante la verificación incremental del lote P3 (producción 3D en ACT-19, validación clínica en ACT-22), cuando la Rama A ya trabaja en el lote P4 (ACT-21).
- **KPI que cruzó su umbral de alerta:** KPI-3 *Tiempo de ciclo de corrección* de [[E2-03d-KPI-Verificacion]] (meta ≤ 5 días hábiles; alerta > 7).
- **Qué pasó:** en la revisión semanal, el informe de Medición muestra que el promedio de las últimas 4 semanas pasó de 5,2 a 8,1 días hábiles. En esas 4 semanas se cerraron 18 defectos de los lotes P2 y P3 y 11 de ellos (61 %) tardaron más de 7 días. Al revisar los issues, el Líder de calidad y verificación encuentra que en 9 de esos 11 el desarrollador o el artista pidió datos que faltaban en el reporte y lo devolvió a Verificación antes de empezar a corregir.
- **Valor observado del KPI (línea base del ciclo):** 8,1 días hábiles (simulado).
- **Umbral de alerta del KPI:** más de 7 días hábiles.
- **Por qué es una señal real de desviación y no una variación normal:** el promedio móvil del KPI subió tres semanas seguidas (5,2; 5,8; 6,7 y 8,1 días hábiles, semanas 16 a 19) y cruzó el umbral de 7 recién en la semana 19, y no por un solo defecto atípico: la mediana de los 18 defectos es de 8 días y los 11 lentos están repartidos entre defectos de rendimiento, de escena y de lógica de la complicación. Con la ventana de ACT-43 a ACT-45 de 10 días hábiles, un ciclo de 8 días permitiría una sola vuelta de corrección y reverificación en H4, sin margen para un segundo defecto.

## 1. Planificar

### 1.1 Diagrama de Ishikawa

![Diagrama de Ishikawa del tiempo de ciclo de corrección](imagenes/ishikawa-verificacion-surgicalsim.png)

| Categoría | Causa | Explicación |
|---|---|---|
| Personas | Los 3 artistas 3D están en el lote P4 (ACT-21) y nadie corrige P3 a tiempo (RSG-08) | El equipo de arte es pequeño y tiene la ruta crítica de la Rama A. Un defecto de P3 compite con el trabajo planeado de P4. |
| Personas | Quien corrige interpreta distinto el reporte que quien lo escribió | Los reportes se escriben en lenguaje libre («se ve lento en la escena 2») y cada lector entiende algo distinto. |
| Proceso | Reporte sin semilla, visor ni build: se devuelve a Verificación para pedir datos | Las complicaciones son aleatorias (RSG-16). Sin la semilla, el corrector no puede repetir la situación y debe esperar a que Verificación la reproduzca. |
| Proceso | Los defectos se atienden por orden de llegada, sin regla de prioridad | Un defecto leve de una escena puede ir antes que uno que viola el protocolo clínico. |
| Herramientas | El issue de defecto es texto libre: nada obliga a incluir los datos de reproducción | El proceso (07e) pide pasos de reproducción, visor, *build* y semilla, pero la herramienta no lo exige. |
| Herramientas | El registro de la sesión (semilla, *build*) no se adjunta al issue; hay que copiarlo a mano | Quien reporta tiene que abrir el archivo de registro y copiar los datos, y a menudo no lo hace. |
| Entorno | Pocos visores de referencia: los comparten verificación, arte y desarrollo (RSG-20) | Reproducir un defecto de FPS exige el Meta Quest 3S; si está ocupado, el defecto espera. |
| Entorno | Los defectos del lote P3 llegan juntos al cerrar su validación clínica | Se acumulan en pocos días y se forma una cola. |
| Medición | El tiempo de ciclo se calcula solo al cerrar el defecto: la espera no se ve antes | El indicador reacciona tarde: cuando se ve el problema, los defectos lentos ya cerraron. |
| Medición | No se distingue el tiempo de espera del tiempo de corrección | No se sabe cuánto del ciclo es trabajo y cuánto es espera. |

### 1.2 Cinco porqués

Causas seleccionadas del Ishikawa: *reporte sin semilla, visor ni build*, *issue de defecto en texto libre* y *el registro de la sesión no se adjunta*. Se eligen porque explican 9 de los 11 defectos lentos, el equipo las controla por completo y atacarlas no cuesta presupuesto adicional. Las causas de entorno (visores) y de personas (carga del arte) quedan para otro ciclo porque dependen de la Universidad y de la planificación de la Rama A.

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué el tiempo de ciclo promedio llegó a 8,1 días? | Porque 11 de 18 defectos esperaron más de 7 días, casi siempre antes de que empezara la corrección. |
| 2 | ¿Por qué esperaron antes de corregir? | Porque en 9 de los 11 casos el corrector no pudo reproducir el defecto con lo que decía el reporte y lo devolvió a Verificación para pedir datos. |
| 3 | ¿Por qué no pudo reproducirlo? | Porque el reporte no traía la semilla de la complicación, el modelo de visor ni la versión del *build*. |
| 4 | ¿Por qué faltaban esos datos? | Porque el issue de defecto es de texto libre y los datos están en el registro de la sesión, que no se adjunta automáticamente. |
| 5 | ¿Por qué el issue no los exige? | Porque el plan de verificación describe los datos obligatorios en texto (07e), pero nunca se creó un formulario de defecto que los pida. El equipo puede crearlo. |

### 1.3 Hipótesis de causa raíz

La causa raíz es que **el proceso exige datos de reproducción que la herramienta no pide**: sin un formulario de defecto con campos obligatorios, cada reporte depende de la memoria de quien lo escribe, y los defectos regresan a Verificación a pedir datos. Se agrupan las tres causas porque tienen el mismo origen (la plantilla) y se corrigen con la misma acción. Si la hipótesis es cierta, las devoluciones por falta de datos deben bajar a casi cero y el tiempo de ciclo debe acercarse a la meta.

### 1.4 Plan de acción

| Acción | Responsable | Plazo |
|---|---|---|
| Crear el formulario de issue «Defecto» con campos obligatorios: requisito afectado, severidad, semilla, modelo de visor y SDK, versión del *build*, versión del protocolo, pasos de reproducción y evidencia (registro o video) | Líder de calidad y verificación | 2 días hábiles (semana 20) |
| Hacer que el *build* de pruebas exporte, al terminar cada sesión, un bloque de texto «datos de reproducción» listo para pegar en el formulario | Líder de software y arquitectura | 5 días hábiles (semana 20) |
| Definir una regla de prioridad: primero los defectos de protocolo clínico (RNF-12) y de FPS (RNF-04); el resto, por orden de llegada | Líder de calidad y verificación, con el Gerente de proyecto | 2 días hábiles (semana 20) |
| Probar el cambio solo con los defectos del lote P4 (semanas 21 y 22) y medir en la semana 23 | Líder de calidad y verificación | Semana 23 |

- **Valor del KPI que se espera alcanzar:** tiempo de ciclo de corrección ≤ 5 días hábiles, con menos de 1 de cada 10 defectos devueltos por falta de datos.

## 2. Hacer

Se ejecutó como piloto sobre el lote P4. El formulario «Defecto» quedó listo en la semana 20, un día después de lo previsto, porque hubo que ajustar los nombres de los campos para que el equipo de arte los entendiera. La exportación del bloque de reproducción no llegó a tiempo: el Líder de software la entregó en la semana 22, y durante las semanas 21 y 22 los datos se copiaron a mano desde el archivo de registro. La regla de prioridad se aplicó desde el primer día. Durante el piloto se reportaron 8 defectos del lote P4 con el formulario. Hubo dos desviaciones: en 2 reportes faltó la evidencia en video porque la grabación del visor no estaba activada, y en 3 casos el defecto esperó turno para usar el único Meta Quest 3S disponible.

## 3. Verificar

| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| 8,1 días hábiles (18 defectos de P2 y P3, 4 semanas) | ≤ 5 días hábiles | 5,9 días hábiles (8 defectos del lote P4, semana 23) |

- **Comparación con la línea base y con la meta:** el tiempo de ciclo baja 2,2 días (27 %) respecto a la línea base y queda por debajo del umbral de alerta (7), pero 0,9 días por encima de la meta. Los defectos devueltos por falta de datos pasaron de 9 de 18 (50 %) a 1 de 8 (12,5 %).
- **¿Se confirma la hipótesis?** Se confirma en lo principal: casi desaparecen las devoluciones por falta de datos y el ciclo mejora de forma clara. No explica toda la desviación: de los 8 defectos, 3 esperaron turno de visor, lo que corresponde a la causa de entorno del Ishikawa que se dejó fuera del ciclo. Con 8 defectos la muestra es pequeña, por lo que el resultado es una señal y no una prueba.

## 4. Actuar

La mejora no alcanzó la meta, pero el cambio sí funcionó y se estandariza. Además se registra una lección y se propone un segundo ciclo.

**Qué se estandariza:**

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| [[07e-Proceso-Verificación]], sección 4.3 (gestionar resultados) | El defecto se registra siempre con el formulario «Defecto» y sus campos obligatorios. Un reporte incompleto no se acepta. |
| [[08a-PMP]], sección 8.9 (verificación y validación) | Se agrega el formulario «Defecto» y la regla de prioridad como parte del procedimiento de verificación. |
| *Build* de pruebas | Exporta el bloque de datos de reproducción al terminar cada sesión de prueba (es también la fuente de la medida [MED-13] del Paso 1). |
| [[E2-03d-KPI-Verificacion]] | Se agrega el seguimiento de las devoluciones por falta de datos como dato de apoyo del KPI-3. |

**Lección aprendida:** el tiempo que se pierde en corregir defectos no está en la corrección, sino en la espera de datos y de recursos. Medir solo el tiempo total oculta esa diferencia; hay que registrar por separado la espera.

**Siguiente ciclo propuesto (no se simula):** atacar la causa de entorno, la disponibilidad de visores de referencia. El Gerente de proyecto propone a la Universidad un calendario de turnos por función (verificación, arte, desarrollo) y se evalúa la compra de un segundo Meta Quest 3S con la reserva de contingencia (RSG-20). Meta del ciclo: tiempo de ciclo ≤ 5 días hábiles y ningún defecto esperando visor más de 1 día hábil.
