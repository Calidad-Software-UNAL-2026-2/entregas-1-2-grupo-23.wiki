# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

**Líder del ejercicio de tailoring del Paso 6:** Pamela Escobar Palacio

---

## 1. Introducción

Este documento describe cómo el equipo llevará a cabo, bajo criterios normativos, la **planificación de la estimación de esfuerzos, el cronograma y el presupuesto** de SurgicalSim (Paso 6). Retoma lo que el Paso 4 dejó pospuesto de forma explícita: la actividad *b) Planificar la gestión del proyecto y la gestión técnica* de la ISO/IEC/IEEE 12207:2017 (6.3.1) y las prácticas CMMI SP 1.4 y SP 2.1, que en [[04a-Tailoring-Normativo-Planificacion-Proyecto]] se aplicaron solo de forma preliminar.

Su resultado es la línea base de esfuerzo, cronograma y costo del proyecto: una estimación con dos técnicas (Análisis de Puntos de Función y Planning Poker), un cronograma por hitos con PERT, ruta crítica y diagrama de Gantt, y un presupuesto con reservas y curva S. Esa línea base es el insumo del PMP y del contrato (Paso 8), donde se fijan plazos, hitos y precio.

Para ello parte de cuatro insumos de los pasos anteriores: el EDT, las restricciones y los supuestos de [[04b-Declaracion-Alcance]]; el ciclo de vida y los hitos H1 a H6 de [[04c-Modelo-Ciclo-Vida]]; los requisitos funcionales y no funcionales; y el registro de riesgos del Paso 5. Sus resultados se documentan en el *Project* del equipo (cronograma) y en [[06b-Presupuesto-Curva-S]] (presupuesto y curva S).

---

## 2. Uso y adaptación de las normas (*tailoring*)

Las citas de la ISO/IEC/IEEE 12207:2017 se transcriben en el idioma original de la norma (inglés). Las de CMMI se transcriben en su idioma original (inglés) de *CMMI for Development, Version 1.3* (CMU/SEI-2010-TR-033), y se cita cada cláusula con su página.

### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.1 Project Planning

**Contexto que justifica la adaptación.** El propósito del proceso es, textualmente, *"to produce and coordinate effective and workable plans"*. Sus tres actividades ya tenían una decisión en el Paso 4: la actividad *a) Define the project* se ejecutó completa en [[04b-Declaracion-Alcance]] y [[04c-Modelo-Ciclo-Vida]] (objetivos, alcance, ciclo de vida, EDT y procesos), la actividad *b)* se pospuso a este paso y la actividad *c)* no se aplica. Este documento ejecuta la actividad *b)*, que es la que convierte el alcance y el EDT en un cronograma y un presupuesto.

| Tarea de 6.3.1.3 | Texto de la norma | Decisión | Justificación |
|---| --- |---| --- |
| **a) Define the project** (tareas 1 a 5) | *"Establish a work breakdown structure (WBS) based on the deliverable products or the evolving architecture of the software system."* (a.4, la más relevante para este paso) | **Ya ejecutada en el Paso 4** | Se usa como entrada: el EDT de 04b y el ciclo de vida de 04c se toman como línea base de alcance. No se repite |
| **b.1** | *"Define and maintain a project schedule based on management and technical objectives and work estimates."* | **Se aplica** | Es el núcleo del paso. Con las estimaciones de esfuerzo se calcula la duración de cada actividad (PERT), la ruta crítica y el cronograma. Se respetan las relaciones de 04c y se incluyen las holguras y reservas de cronograma para riesgos (*"schedule reserves for risk management"*, que es lo que pide RSG-07) |
| **b.2** | *"Define achievement criteria for the life cycle stage decision gates, delivery dates and major dependencies on external inputs or outputs."* | **Se aplica** | Los hitos H1 a H6 de 04c son las puertas de decisión. Aquí se les asigna fecha y se explicitan las dependencias externas que ya identificó el Paso 5: médicos validadores (RSG-01), visores y servidores de la Universidad (RSG-20), autenticación institucional (RSG-09) y grupo piloto (RSG-12) |
| **b.3** | *"Define the costs and plan a budget."* | **Se aplica** | Es el segundo núcleo del paso. El costo se calcula a partir del cronograma, el tamaño estimado, la mano de obra, la infraestructura y las adquisiciones, e incluye reservas por riesgos (*"budget reserves for risk management"*), calculadas a partir del registro de riesgos |
| **b.4** | *"Define roles, responsibilities, accountabilities, and authorities."* | **Parcial** | Solo se definen los roles necesarios para estimar costo (perfiles y tarifas) y los responsables de cada artefacto del paso, con los roles ya usados en el Paso 5. No se definen autoridades legales ni de certificación: la aprobación clínica es del cliente (RF-19), no del proyecto |
| **b.5** | *"Define the infrastructure and services required."* | **Se aplica** | Los requisitos de desempeño (RNF-04 a RNF-06) solo se miden en visores concretos. Se presupuestan los visores de referencia, las estaciones de trabajo, las licencias de Unity y de las herramientas 3D, y los entornos de prueba. La infraestructura de producción es de la Universidad (supuesto de 04b) |
| **b.6** | *"Plan the acquisition of materials and enabling systems and services supplied from outside the project."* | **Parcial** | Se presupuestan únicamente las adquisiciones que ya salieron de riesgos: alquiler de visores y nube como respaldo (RSG-20) y subcontratación de parte del modelado 3D (RSG-08). No se planifica la solicitud de ofertas ni la administración de contratos con proveedores |
| **b.7** | *"Generate and communicate a plan for project and technical management and execution, including reviews."* | **No se aplica en este documento** | La consolidación en un plan se hace en el PMP del Paso 8, según la ISO/IEC/IEEE 16326 |
| **c) Activate the project** | *"Obtain approval to start the project."* / *"Submit requests and obtain commitments for necessary resources to perform the project."* / *"Implement project plans."* | **No se aplica** | Supone una aprobación formal de inicio y la ejecución real del proyecto, que quedan fuera de esta entrega |

**Procesos relacionados considerados y no seleccionados.**

| Proceso | Decisión | Justificación |
|---| --- |---|
| 6.3.2 Evaluación y control del proyecto | No se selecciona | Este paso produce el plan contra el cual ese proceso evaluará. El seguimiento durante la ejecución no es parte de esta entrega; la reestimación tras el primer procedimiento (RSG-14) queda registrada como acción de riesgo |
| 6.3.4 Gestión de riesgos | No se selecciona | Se resolvió en el Paso 5. Aquí se usa su resultado como entrada para las reservas |
| 6.3.7 Medición | No se selecciona | No se establece un programa de medición. La medición de tamaño se limita a la técnica FPA y se usa solo para estimar |

### 2.2 CMMI — Objetivo y prácticas genéricas

Se persigue el mismo objetivo genérico de los pasos anteriores, **GG 2 Institucionalizar un proceso administrado** — *"The process is institutionalized as a managed process."* (p. 69) —, para que la estimación, el cronograma y el presupuesto sean un proceso planificado, con recursos y responsables, y no dependan de la capacidad individual de una persona.

| Práctica genérica | Texto literal (CMMI-DEV v1.3) | Decisión | Cómo se cumple en el proyecto |
|---| --- |---| --- |
| GP 2.1 | *"Establish and maintain an organizational policy for planning and performing the process."* (p. 69) | No se selecciona | El alcance de la entrega no incluye detallar aspectos organizacionales |
| **GP 2.2** | *"Establish and maintain the plan for performing the process."* (p. 72) | **Se aplica** | Un plan breve con pasos secuenciales y criterio de salida (sección 3.1) |
| **GP 2.3** | *"Provide adequate resources for performing the process, developing the work products, and providing the services of the process."* (p. 76) | **Se aplica** | Hoja de cálculo de estimación, GitHub (Issues, Milestones, Project y wiki), el material de clase sobre puntos de función y Planning Poker, y el tiempo de los cinco integrantes para revisar |
| **GP 2.4** | *"Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process."* (p. 82) | **Se aplica** | Cada artefacto del paso tiene un rol responsable (sección 3.1) |
| GP 2.5 | *"Train the people performing or supporting the process as needed."* (p. 83) | No se selecciona | Depende de las necesidades del proyecto y de la capacidad disponible en un contexto hipotético. Lo que sí se presupuesta es la formación en VR del proyecto (RSG-08) |
| **GP 2.6** | *"Place selected work products of the process under appropriate levels of control."* (p. 88) | **Se aplica** | Historial de la wiki y de los Issues; la estimación, el cronograma y el presupuesto aprobados quedan como línea base de cronograma y costo |
| **GP 2.7** | *"Identify and involve the relevant stakeholders of the process as planned."* (p. 93) | **Se aplica** | Las estimaciones representan la perspectiva de los roles del proyecto (desarrollo, plataforma, arte 3D, calidad y liderazgo); los interesados hipotéticos son los de la página de actores y el docente o monitor aclara dudas |
| GP 2.8 | *"Monitor and control the process against the plan for performing the process and take appropriate corrective action."* (p. 100) | No se selecciona | No se aborda el monitoreo de procesos en esta entrega |
| GP 2.9 | *"Objectively evaluate adherence of the process and selected work products against the process description, standards, and procedures, and address noncompliance."* (p. 106) | No se selecciona | Se justifica de forma similar a GP 2.5 |
| **GP 2.10** | *"Review the activities, status, and results of the process with higher level management and resolve issues."* (p. 113) | **Se aplica** | Antes de dar por cerrada la línea base se presenta al docente o monitor, que en el escenario de la licitación representa al comité evaluador |

### 2.3 CMMI — Área de proceso Planificación del Proyecto (PP)

El propósito del área es, textualmente, *"to establish and maintain plans that define project activities"* (p. 281). Se seleccionan sus tres objetivos específicos, con distinta profundidad.

| Objetivo / práctica | Texto literal (CMMI-DEV v1.3) | Aplicación |
|---| --- |---|
| **SG 1 Establecer estimaciones** | *"Estimates of project planning parameters are established and maintained."* (p. 283) | **Aplica** |
| SP 1.1 | *"Establish a top-level work breakdown structure (WBS) to estimate the scope of the project."* (p. 283) | Ya cubierta en [[04b-Declaracion-Alcance]]; no se repite |
| **SP 1.2** | *"Establish and maintain estimates of work product and task attributes."* (p. 284) | **Aplica ahora con métricas de tamaño.** En el Paso 4 se aplicó sin ellas. Aquí el tamaño del software se mide con puntos de función y el de cada tarea con puntos de Planning Poker |
| SP 1.3 | *"Define project lifecycle phases on which to scope the planning effort."* (p. 286) | Ya cubierta en [[04c-Modelo-Ciclo-Vida]]; no se repite |
| **SP 1.4** | *"Estimate the project's effort and cost for work products and tasks based on estimation rationale."* (p. 287) | **Aplica completa**, en lugar de la versión preliminar del Paso 4 |
| **SG 2 Desarrollar el plan de proyecto** | *"A project plan is established and maintained as the basis for managing the project."* (p. 288) | **Aplica parcialmente** |
| **SP 2.1** | *"Establish and maintain the project's budget and schedule."* (p. 289) | **Aplica completa**: PERT, ruta crítica, Gantt, presupuesto, reservas y curva S |
| SP 2.2 | *"Identify and analyze project risks."* (p. 290) | No se aplica aquí: corresponde al Paso 5. Su resultado es entrada de las reservas |
| SP 2.3 | *"Plan for the management of project data."* (p. 292) | No se aplica |
| **SP 2.4** | *"Plan for resources to perform the project."* (p. 293) | **Aplica**: personas por rol, visores, estaciones, licencias y entornos |
| SP 2.5 | *"Plan for knowledge and skills needed to perform the project."* (p. 294) | **Aplica con profundidad acotada**: solo la partida presupuestaria de formación en VR (RSG-08), sin un plan de capacitación detallado |
| SP 2.6 | *"Plan the involvement of identified stakeholders."* (p. 295) | No se aplica: la gestión de comunicaciones e interesados no es parte de esta entrega |
| SP 2.7 | *"Establish and maintain the overall project plan."* (p. 296) | No se aplica en este paso: se ejecuta en el Paso 8 al consolidar el PMP |
| SG 3 Obtener el compromiso de los interesados acerca del plan de proyecto (SP 3.1 a SP 3.3) | *"Commitments to the project plan are established and maintained."* (p. 297) | **No se aplica**: se sustituye por GP 2.10, más liviana y suficiente para el alcance de este ejercicio |

> Referencia normativa: CMMI Product Team, *CMMI for Development, Version 1.3* (CMU/SEI-2010-TR-033), área de proceso *Project Planning (PP)* y *Generic Goals and Generic Practices*. Las páginas citadas corresponden a esa edición.

---

## 3. Narrativa de implementación: cómo se lleva a cabo el proceso

### 3.1 Institucionalización: un proceso planificado, con recursos y responsables

El equipo trata la estimación, el cronograma y el presupuesto como un proceso administrado y no como una tarea individual (**GG 2 Institucionalizar un proceso administrado**). Primero deja por escrito un plan breve de cinco pasos con su orden y su criterio de salida, que es una línea base de cronograma y costo revisada por el equipo (**GP 2.2 Planificar el proceso**): (1) fijar convenciones y supuestos, (2) estimar con FPA y Planning Poker y revisar la estimación entre todos, (3) construir el cronograma, (4) construir el presupuesto, (5) verificar la consistencia con los Pasos 1 a 5. Como recursos declara la hoja de cálculo de estimación, GitHub (Issues, Milestones y Project para el cronograma; wiki para el presupuesto), el material de clase sobre las dos técnicas y el tiempo de revisión de todo el equipo (**GP 2.3 Proveer Recursos**).

Las responsabilidades se reparten por rol, los mismos del Paso 5 (**GP 2.4 Asignar responsabilidades**): el Gerente de proyecto coordina el paso y es responsable del cronograma y de las reservas; el Líder de software y arquitectura responde por el conteo FPA y las estimaciones de la rama B; el Líder de contenido clínico y 3D, por las estimaciones de la rama A; el Líder de configuración, infraestructura y datos, por los costos directos y por las líneas base; y el Líder de calidad y verificación, por la revisión de consistencia. Ningún artefacto queda en manos de una sola persona: todos se revisan de forma cruzada.

### 3.2 Estimación de esfuerzos

La actividad parte de las unidades que dejó el Paso 4: los paquetes de trabajo del EDT y los 33 requisitos funcionales (**ISO 6.3.1.3 b.1**, que pide basar el cronograma en *"work estimates"*; **CMMI SP 1.2** y **SP 1.4**). El equipo aplica las dos técnicas de la rúbrica con un reparto que es coherente con el registro de riesgos:

- **Planning Poker**, como se enseñó en clase, estima todo el proyecto: los 33 RF, el software que no corresponde a un RF, el contenido clínico y 3D, y las etapas de integración, pruebas, validación y transición. Se usa la escala Fibonacci modificada (0, 1, 2, 3, 5, 8, 13, 20, 40, 100) y dos historias de referencia por equipo (software, contenido y transversal), con las que se triangula cada carta. Cada estimador vota en privado, las cartas se revelan a la vez, se discuten los extremos y se vuelve a votar sin promediar. Se conservan los votos de todas las rondas: el voto más bajo y el más alto de la primera ronda son el punto de partida de las estimaciones optimista y pesimista del PERT. Como el equipo no tiene velocidad observada, la clase indica que los puntos no son horas, pero para poder planificar se fija una velocidad inicial supuesta de un punto por día-persona ideal, que se recalibra tras el primer procedimiento.  
- **FPA** sigue los pasos de la clase: funciones elementales (archivos y transacciones), pesos estándar por complejidad, suma, los 14 factores de ajuste y la productividad en horas por punto de función. Mide únicamente el software (los 33 RF). No se aplica al contenido 3D ni al clínico porque el FPA mide funcionalidad de software y no modelado ni guiones, que es justo la causa de **RSG-14**. Se usa para contrastar el resultado del Poker en el software.

El esfuerzo de gestión continua del proyecto (riesgos, seguimiento, calidad y configuración) no se estima con cartas, porque es un esfuerzo de dedicación continua que depende de la duración y del tamaño del equipo y no de un entregable. Se estima como un porcentaje del esfuerzo directo, definido y justificado en la etapa de presupuesto. El PMP y el contrato, que sí son entregables discretos, tienen carta.

### 3.3 Cronograma

Con las estimaciones, el equipo agrupa los paquetes de trabajo del EDT en los hitos H1 a H6 del ciclo de vida, que se registran como Milestones del repositorio, y define las actividades de cada hito como Issues `[ACT-XX]` (**ISO 6.3.1.3 b.1**; **CMMI SP 2.1**). A cada actividad le aplica PERT con tres estimaciones en días, calcula el inicio y el fin más tempranos y más tardíos y la holgura, identifica la ruta crítica y organiza el resultado en semanas. Las dependencias salen de 04c: las ramas A y B son independientes entre sí y se unen en Integración. El análisis confirma o refuta que la rama A es la ruta crítica, como anticipa 04c.

Los hitos H1 a H6 funcionan como puertas de decisión: cada uno tiene su criterio de terminación en 04c, y este paso les asigna fecha (**ISO b.2**). El equipo explicita además las dependencias externas que ya identificó en el Paso 5 y que pueden mover esas fechas: la disponibilidad de los médicos validadores, la entrega de visores y servidores por parte de la Universidad, el acceso al servicio de autenticación y el grupo piloto. El cronograma incluye holgura explícita en la ruta crítica y una reserva de cronograma, como exige la acción de **RSG-07**. La duración de cada actividad se obtiene dividiendo su esfuerzo entre las personas asignadas y el factor de enfoque (0,7), y las fechas se calculan sobre días hábiles reales de Colombia en 2027. El diagrama de Gantt es la vista *Roadmap* del Project, alimentada con las fechas de inicio y fin de cada actividad.

### 3.4 Presupuesto

El presupuesto se construye a partir del cronograma y de las estimaciones (**ISO b.3**, que basa los costos en el cronograma, el tamaño estimado, la mano de obra, la infraestructura y las adquisiciones). Al costo de la mano de obra de cada actividad (días reales pagados, es decir, el esfuerzo dividido entre el factor de enfoque, por la tarifa del perfil, con los perfiles definidos según **b.4**) se suman los costos directos de la infraestructura (**b.5**, **SP 2.4**): visores de referencia, estaciones de trabajo para Unity y modelado 3D, licencias (RSG-19) y entornos de prueba. Se suman también las adquisiciones identificadas en el Paso 5 (**b.6**): el alquiler de visores y el despliegue en la nube como respaldo ante el riesgo RSG-20, y la subcontratación de parte del modelado 3D ante RSG-08. Se incluye la partida de formación en VR que pide RSG-08 (**SP 2.5**, acotada).

Sobre ese costo base el equipo establece dos reservas: una **reserva de contingencia**, calculada a partir de los riesgos del registro (probabilidad, impacto y costo estimado de la respuesta de cada riesgo Alto y Medio), y una **reserva de gestión** para los imprevistos no identificados. El resultado se integra en una curva S de costo acumulado planificado en el tiempo (**SP 2.1**), que se documenta en [[06b-Presupuesto-Curva-S]].

### 3.5 Línea base y revisión

Antes de cerrar el paso, cada integrante revisa lo producido por los demás y se verifica la consistencia con los pasos anteriores: que cada actividad corresponda a un paquete del EDT, que los hitos coincidan con 04c, que las reservas respondan a los riesgos del Paso 5 y que los costos sean coherentes con el alcance de 04b. El equipo presenta la estimación, el cronograma y el presupuesto al docente o monitor (**GP 2.10 Revisar el estado con la alta gerencia**), involucra a los interesados del ejercicio (**GP 2.7**) e incorpora los ajustes. Con eso quedan como línea base de cronograma y costo, y cualquier cambio posterior debe quedar registrado en el historial de los Issues y de la wiki y justificado, no sobrescrito (**GP 2.6 Administrar la configuración**).

### 3.6 Resultado

Al terminar, el equipo cuenta con una estimación con dos técnicas, un cronograma por hitos con PERT, ruta crítica y Gantt, y un presupuesto con reservas y curva S, todo trazable al EDT, al ciclo de vida y al registro de riesgos, y con responsables y recursos declarados, de modo que otra persona del equipo podría repetir el proceso. Esa línea base es el insumo directo del PMP y del contrato del Paso 8.

---

## 4. Limitaciones y adaptaciones razonadas

- **No hay datos históricos de la organización.** CMMI espera que las estimaciones se apoyen en datos de proyectos anteriores. El equipo no los tiene, así que la productividad (horas por punto de función) y las tarifas son supuestos declarados. Se mitigan con dos técnicas independientes, con los votos de todas las rondas del Poker y con la reestimación tras terminar el primer procedimiento (RSG-14).  
- **La matriz de complejidad del FPA no aparece en el material de clase.** Se usó la matriz estándar de IFPUG, y el libro la deja editable. Los pesos sí son los de la clase.  
- **Los puntos del Poker de los tres equipos de estimación se suman con la misma equivalencia**, aunque la clase indica que los puntos solo son comparables dentro de un equipo. Es una simplificación para poder planificar y presupuestar.  
- **Los procedimientos quirúrgicos no están nombrados en el enunciado.** La estimación del contenido usa un perfil de complejidad por procedimiento. Los procedimientos concretos se acuerdan con el grupo multidisciplinario del cliente al inicio (RSG-03).  
- **El FPA subestima la interacción física en realidad virtual.** RF-08, RF-10, RF-16 y RF-17 aportan pocas transacciones y mucho esfuerzo. Por eso el Poker es la base y el FPA solo contrasta.  
- **El PERT y la ruta crítica asumen recursos suficientes.** Se comprobará que la carga por rol sea coherente con el calendario; si no lo es, se ajustan las fechas o los recursos.  
- **El calendario es hipotético.** Se usa una fecha de inicio ficticia (lunes 4 de enero de 2027, 52 semanas) y días hábiles reales, descontando los festivos de Colombia en 2027. Los festivos son días conocidos, por lo que entran en el calendario base y no consumen la reserva de cronograma, que se mantiene para la incertidumbre de los riesgos. Las vacaciones del equipo no se modelan día por día: se declaran como limitación.  
- **El factor de enfoque es un supuesto.** Se usa 0,7 (una persona aporta 0,7 días ideales de trabajo por día hábil) para convertir esfuerzo en duración y en costo. Es un valor usual en la práctica, pero el equipo no tiene datos propios que lo respalden; se revisa en la revisión del equipo y tras el primer procedimiento (RSG-14).  
- **La activación del proyecto y el compromiso de los interesados** (ISO 6.3.1.3 c y CMMI SG 3) no se ejecutan porque no hay un cliente real que apruebe o se comprometa.

---

## 5. Estimación de esfuerzos (FPA + Planning Poker)

La estimación se desarrolló en una hoja de cálculo externa, adjunta al final de esta sección. Debajo, la tabla-resumen con los resultados finales de ambas técnicas.

### Enfoque

| Elemento | FPA | Planning Poker |
|---| --- |---|
| Software (rama B, los 33 RF) | Sí, como contraste | Sí, como base |
| Contenido clínico y 3D (rama A) | No aplica | Sí, única técnica |
| Gestión inicial, requisitos, arquitectura, integración, pruebas y transición | No aplica | Sí, única técnica |
| Gestión continua (riesgos, seguimiento, calidad y configuración) | No aplica | No aplica: porcentaje sobre el esfuerzo directo |

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---| --- |---|
| FPA | 286 PF sin ajustar (UFP), factor de ajuste 1,15 (suma de los 14 factores: 50), **329 PF ajustados**. Con 15 horas por PF: 4.934 horas, unos 617 días de 8 horas | Mide solo el software (33 RF). No mide el contenido 3D ni clínico y subestima la interacción física en VR. Se usa para contrastar |
| Planning Poker | **907 puntos** en 85 cartas = 907 días-persona ideales = 1.296 días pagados (63,5 meses-persona) con el factor de enfoque de 0,7. Con la gestión continua (12 %): 1.451 días pagados (71,1 meses-persona). Por hito: H3a 329 puntos, H3b 409, H4 67, H5 26, H6 29, H2 21, H1 13, gestión inicial 13 | Base de la estimación. Cubre software, contenido clínico y 3D, y etapas transversales. Escala Fibonacci modificada, referencias por equipo, estimadores por rol |
| Comparación (software) | Poker de los 33 RF: 313 puntos, unas 3.577 horas. FPA a 15 h/PF: 4.934 horas, un 38 % más. Ambas técnicas coinciden a 10,9 h/PF | Ese valor es el del ejemplo de clase y el extremo bajo del rango de un sistema empresarial mediano (10 a 15). Con los rangos de tiempo real o regulado (20 a 40), el FPA sería de 1,8 a 3,7 veces el Poker, lo que señala riesgo de optimismo en el cliente VR; se cubre con la contingencia de RSG-14 y la reestimación tras el primer procedimiento |

**Hoja de cálculo de la estimación:** [Estimacion_Esfuerzos_SurgicalSim.xlsx](adjuntos/Estimacion_Esfuerzos_SurgicalSim.xlsx)

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en el Project del equipo, vista "Roadmap". El presupuesto y la curva S se documentan en [[06b-Presupuesto-Curva-S]].
