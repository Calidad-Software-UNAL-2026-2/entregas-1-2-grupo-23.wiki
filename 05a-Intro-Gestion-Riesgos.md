# Paso 5.1 — Introducción y tailoring de la gestión de riesgos

**Líder del ejercicio de tailoring del Paso 5:** Jerónimo Olaya Saldarriaga

Este paso se apoya en el alcance y la EDT ([[04b-Declaracion-Alcance]]), el ciclo de vida paralelo ([[04c-Modelo-Ciclo-Vida]]), el mapa de procesos ([[03a-Mapa-Procesos-Caracterizacion]]) y los requisitos del Paso 2. El registro de riesgos está en Issues (label `riesgo`, prefijo `[RSG-XX]`) y en la vista **Registro de Riesgos** del Project.

---

## 1. Por qué la gestión de riesgos es crítica en SurgicalSim

Un riesgo no anticipado puede costar el proyecto entero: basta reutilizar código sin analizarlo, probar poco o no manejar errores. SurgicalSim es un sistema de formación médica, así que sus riesgos no son solo de plazo y costo:

- Un escenario clínico mal simulado puede **enseñar una conducta incorrecta** (RNF-12).
- Una tasa de cuadros baja en VR produce **mareo** (RNF-04).
- Dos ramas trabajan en paralelo y **dependen de médicos externos** y de un contrato de contenido definido en H2 (04c).
- Se tratan **datos personales** sujetos a la Ley 1581 de 2012 (RNF-09).

---

## 2. Tailoring de ISO/IEC/IEEE 12207:2017

### 2.1 Proceso seleccionado

Se adopta completo el proceso **6.3.4 — Gestión de riesgos**, clasificado como estratégico en el mapa de procesos ([[03a-Mapa-Procesos-Caracterizacion]]). El texto literal de la cláusula está en la sección 4.1.

La selección se justifica por el dominio. SurgicalSim tiene riesgos clínicos (un protocolo mal simulado), técnicos (72 FPS, fragmentación de SDK), contractuales (médicos y contenido) y de cumplimiento (Ley 1581 de 2012), y las dos ramas del ciclo de vida paralelo hacen que un riesgo de una bloquee a la otra. El 6.3.4 convierte esa incertidumbre en un ciclo continuo de identificar, analizar, tratar y monitorear, con un perfil de riesgos y umbrales explícitos.

No se elige el 6.3.3 (Decision Management) porque atiende decisiones puntuales, no el seguimiento permanente; ni el 6.3.8 (Quality Assurance) porque evalúa la adherencia al proceso, no los riesgos del proyecto. El 6.3.1 y el 6.3.2 aportan el plan y el control, pero no el registro ni los disparadores.

Procesos relacionados que **no se desarrollan aquí** pero se usan: Planificación del proyecto (6.3.1) aporta el alcance y el cronograma; Evaluación y control (6.3.2) revisa los riesgos en cada hito; Gestión de la configuración (6.3.5) congela las líneas base; Medición (6.3.7) aporta los indicadores que activan los disparadores.

### 2.2 Propósito y resultados (6.3.4.1 y 6.3.4.2)

El propósito del proceso es identificar, analizar, tratar y monitorear los riesgos de forma continua. Sus resultados esperados son cinco: riesgos identificados; riesgos analizados; alternativas de tratamiento identificadas, priorizadas y seleccionadas; tratamiento implementado; y riesgos evaluados para ver cambios de estado y avance del tratamiento.

### 2.3 Actividades y tareas (6.3.4.3): qué se adopta y cómo

| Actividad | ¿Se incluye? | Cómo se aplica en SurgicalSim |
|---|---|---|
| **a) Planificar la gestión de riesgos** | Sí | Estrategia, categorías, escalas y umbrales definidos en la sección 5 de esta página. El contexto es el del RFP, los supuestos de 04b y las restricciones de 12 meses y Unity. |
| **b) Gestionar el perfil de riesgos** | Sí | Umbrales de aceptación por nivel (sección 5.4). El perfil se mantiene en la vista **Registro de Riesgos** y se presenta a los interesados en cada hito (H1 a H6). |
| **c) Analizar riesgos** | Sí | Identificación por categoría de dominio, estimación cualitativa de probabilidad e impacto, evaluación contra umbrales y estrategia recomendada. |
| **d) Tratar riesgos** | Sí | Alternativas: evitar, transferir, mitigar o aceptar. Cada riesgo con nivel Medio o Alto tiene plan de acción y plan de contingencia o alternativo. |
| **e) Monitorear riesgos** | Sí | Revisión del estado en cada hito y en cada reunión de seguimiento; disparadores medibles; cálculo del riesgo residual. |

**Decisiones de alcance:**
- La norma contempla oportunidades y amenazas. El equipo gestiona **solo amenazas**; las oportunidades se tratan como mejoras, igual que en BABOK v3 (6.3), que las recoge como necesidades y no como riesgos.
- No se hace análisis cuantitativo (Monte Carlo o árboles de decisión): no hay datos históricos del proyecto y la escala cualitativa basta para priorizar y decidir el tratamiento.
- Las escalas y los umbrales son propios del equipo; la norma pide definirlos, no fija valores.

---

## 3. Tailoring de CMMI-DEV v1.3

Las citas literales de este apartado están en las secciones 4.2 a 4.4.

### 3.1 Área de proceso principal: RSKM (Gestión de riesgos, nivel 3)

| Meta específica | Práctica específica | ¿Se incluye? | Cómo se aplica |
|---|---|---|---|
| **SG 1** Preparar la gestión de riesgos | SP 1.1 Determinar fuentes y categorías de riesgo | Sí | Siete categorías propias del dominio (sección 5.1). |
| | SP 1.2 Definir parámetros de riesgo | Sí | Escalas de probabilidad e impacto, matriz y umbrales (sección 5.2 a 5.4). |
| | SP 1.3 Establecer una estrategia de gestión de riesgos | Sí | Flujo de trabajo en GitHub y revisión por hitos (sección 5.5). |
| **SG 2** Identificar y analizar riesgos | SP 2.1 Identificar riesgos | Sí | Riesgos RSG-01 a RSG-20, derivados de supuestos de 04b, limitaciones de 04c y requisitos medibles del Paso 2. |
| | SP 2.2 Evaluar, categorizar y priorizar riesgos | Sí | Nivel = probabilidad × impacto; priorización por nivel. |
| **SG 3** Mitigar riesgos | SP 3.1 Desarrollar planes de mitigación | Sí | Plan de acción, contingencia y disparador por riesgo. |
| | SP 3.2 Implementar planes de mitigación | Sí | Seguimiento del plan en cada hito; el responsable actualiza el Issue. |

### 3.2 Áreas complementarias

PP SP 2.2 pertenece a PP SG 2 (Desarrollar el plan de proyecto) y PMC SP 1.3 a PMC SG 1 (Monitorear el proyecto). Se adoptan únicamente esas prácticas, no el área completa, porque el resto de PP y PMC se cubre en los pasos 4 y 6.

| Área / práctica | ¿Se incluye? | Justificación |
|---|---|---|
| PP SP 2.2 Identificar riesgos del proyecto | Sí | Conecta los riesgos con la planificación; los riesgos alimentan la reserva de contingencia del Paso 6. |
| PMC SP 1.3 Monitorear riesgos del proyecto | Sí | Es el seguimiento de riesgos dentro de Evaluación y control. |

### 3.3 Metas y prácticas genéricas (institucionalización)

El proyecto no busca una certificación CMMI. RSKM se adopta como área de nivel 3 en la representación por etapas; esa etiqueta indica dónde está el área en el modelo, no que el proyecto alcance ML3 ni un nivel de capacidad. La institucionalización se limita a lo que un proyecto único de 12 meses puede sostener: GG 2 parcial y GG 3 fuera de alcance.

| Práctica | ¿Se incluye? | Justificación |
|---|---|---|
| **GG 2** Institucionalizar un proceso administrado | Parcial | Se aplican GP 2.2 y GP 2.4 a 2.10; GP 2.1, 2.3 y 2.5 se remiten a la organización (filas siguientes). |
| GP 2.2 Planificar el proceso | Sí | Esta página es ese plan. |
| GP 2.4 Asignar responsabilidad | Sí | Cada riesgo tiene un responsable (campo *Assignee*). |
| GP 2.6 Controlar los productos de trabajo | Sí | Issues y wiki versionados; línea base de riesgos en H1. |
| GP 2.7 Identificar e involucrar a los interesados | Sí | Los médicos validadores y la Universidad participan en riesgos clínicos y contractuales. |
| GP 2.8 Monitorear y controlar el proceso | Sí | Revisión por hitos. |
| GP 2.9 Evaluar objetivamente el cumplimiento | Sí | Revisión cruzada entre integrantes (Aseguramiento de la calidad, 6.3.8). |
| GP 2.10 Revisar el estado con la alta gerencia | Sí | Informe de riesgos en cada hito al gerente del proyecto y a la Universidad. |
| GP 2.1 Política organizacional | No | Es de la organización, no del proyecto; la consultora gestiona un solo proyecto. |
| GP 2.3 Proveer recursos / GP 2.5 Capacitar | No (absorbidas) | Se cubren en Gestión de recursos humanos (6.2.4). |
| GG 3 (proceso definido, GP 3.1 y 3.2) | No | Requiere activos de proceso organizacionales; no aplica a un proyecto único de 12 meses. |

---

## 4. Citas textuales de las normas

Las citas son literales y se conservan en el idioma original de cada norma. Se omite el texto explicativo, salvo la nota de 6.3.4.1, que define el riesgo y sustenta la decisión sobre oportunidades.

### 4.1 ISO/IEC/IEEE 12207:2017, cláusula 6.3.4 — Proceso de gestión de riesgos

**6.3.4.1 Propósito**

> The purpose of the Risk Management process is to identify, analyze, treat and monitor the risks continually. The Risk Management process is a continual process for systematically addressing risk throughout the life cycle of a system product or service. It can be applied to risks related to the acquisition, development, maintenance or operation of a system.
>
> NOTE Risk is defined in ISO Guide 73:2009 as “The effect of uncertainty on objectives”. This has an attached Note 1, “An effect is a deviation from the expected — positive and/or negative”. A positive risk is commonly known as an opportunity, and can be addressed within the Risk Management process.

**6.3.4.2 Resultados**

> As a result of the successful implementation of the Risk Management process:
> a) Risks are identified.
> b) Risks are analyzed.
> c) Risk treatment options are identified, prioritized, and selected.
> d) Appropriate treatment is implemented.
> e) Risks are evaluated to assess changes in status and progress in treatment.

**6.3.4.3 Actividades y tareas**

> The project shall implement the following activities and tasks in accordance with applicable organization policies and procedures with respect to the Risk Management process.
>
> a) Plan risk management. This activity consists of the following tasks:
> 1) Define the risk management strategy.
> 2) Define and record the context of the Risk Management process.
>
> b) Manage the risk profile. This activity consists of the following tasks:
> 1) Define and record the risk thresholds and conditions under which a level of risk may be accepted.
> 2) Establish and maintain a risk profile.
> 3) Periodically provide the relevant risk profile to stakeholders based upon their needs.
>
> c) Analyze risks. This activity consists of the following tasks:
> 1) Identify risks in the categories described in the risk management context.
> 2) Estimate the likelihood of occurrence and consequences of each identified risk.
> 3) Evaluate each risk against its risk thresholds.
> 4) For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures.
>
> d) Treat risks. This activity consists of the following tasks:
> 1) Identify recommended alternatives for risk treatment.
> 2) Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable.
> 3) When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed.
> 4) Once a risk treatment is selected, coordinate management action.
>
> e) Monitor risks. This activity consists of the following tasks:
> 1) Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed.
> 2) Implement and monitor measures to evaluate the effectiveness of risk treatments.
> 3) Continually monitor for the emergence of new risks and sources throughout the life cycle.

### 4.2 CMMI-DEV v1.3 — Área de proceso RSKM (Gestión de riesgos, nivel 3)

**Propósito** (p. 349)

> The purpose of Risk Management (RSKM) is to identify potential problems before they occur so that risk handling activities can be planned and invoked as needed across the life of the product or project to mitigate adverse impacts on achieving objectives.

**SG 1 Preparar la gestión de riesgos** (p. 350)

> Preparation for risk management is conducted.

**SP 1.1 Determinar fuentes y categorías de riesgo** (p. 351)

> Determine risk sources and categories.

**SP 1.2 Definir parámetros de riesgo** (p. 352)

> Define parameters used to analyze and categorize risks and to control the risk management effort.

**SP 1.3 Establecer una estrategia de gestión de riesgos** (p. 353)

> Establish and maintain the strategy to be used for risk management.

**SG 2 Identificar y analizar riesgos** (p. 354)

> Risks are identified and analyzed to determine their relative importance.

**SP 2.1 Identificar riesgos** (p. 354)

> Identify and document risks.

**SP 2.2 Evaluar, categorizar y priorizar riesgos** (p. 357)

> Evaluate and categorize each identified risk using defined risk categories and parameters, and determine its relative priority.

**SG 3 Mitigar riesgos** (p. 358)

> Risks are handled and mitigated as appropriate to reduce adverse impacts on achieving objectives.

**SP 3.1 Desarrollar planes de mitigación de riesgos** (p. 358)

> Develop a risk mitigation plan in accordance with the risk management strategy.

**SP 3.2 Implementar planes de mitigación de riesgos** (p. 360)

> Monitor the status of each risk periodically and implement the risk mitigation plan as appropriate.

### 4.3 CMMI-DEV v1.3 — Prácticas complementarias

**PP SP 2.2 Identificar riesgos del proyecto** (p. 290)

> Identify and analyze project risks.

**PMC SP 1.3 Monitorear riesgos del proyecto** (p. 274)

> Monitor risks against those identified in the project plan.

### 4.4 CMMI-DEV v1.3 — Metas y prácticas genéricas de institucionalización

| Meta / práctica | Página | Cita textual |
|---|---|---|
| **GG 2** Institucionalizar un proceso administrado | 69 | "The process is institutionalized as a managed process." |
| GP 2.2 Planificar el proceso | 72 | "Establish and maintain the plan for performing the process." |
| GP 2.4 Asignar responsabilidad | 82 | "Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process." |
| GP 2.6 Controlar los productos de trabajo | 88 | "Place selected work products of the process under appropriate levels of control." |
| GP 2.7 Identificar e involucrar a los interesados | 93 | "Identify and involve the relevant stakeholders of the process as planned." |
| GP 2.8 Monitorear y controlar el proceso | 100 | "Monitor and control the process against the plan for performing the process and take appropriate corrective action." |
| GP 2.9 Evaluar objetivamente el cumplimiento | 106 | "Objectively evaluate adherence of the process and selected work products against the process description, standards, and procedures, and address noncompliance." |
| GP 2.10 Revisar el estado con la alta gerencia | 113 | "Review the activities, status, and results of the process with higher level management and resolve issues." |

**Referencias normativas:** ISO/IEC/IEEE 12207:2017, *Systems and software engineering — Software life cycle processes*, cláusula 6.3.4; CMMI Product Team, *CMMI for Development, Version 1.3* (CMU/SEI-2010-TR-033), área de proceso RSKM y prácticas PP SP 2.2, PMC SP 1.3 y GP 2.2 a 2.10.

---

## 5. Cómo abordará el equipo la gestión de riesgos

El equipo gestiona los riesgos como un proceso continuo, no como un documento que se escribe una vez. Cada riesgo se registra como un Issue con la forma «si ocurre esta condición, entonces esta consecuencia» (BABOK 10.38), se califica de forma cualitativa y se trata con una de cuatro estrategias: evitar, transferir, mitigar o aceptar. Todo riesgo tratado tiene responsable, plan de acción, plan de contingencia o alternativo y un **disparador**: el indicador medible que avisa que el riesgo se está materializando.

Después del tratamiento se calcula el **riesgo residual** y los riesgos se revisan en cada hito, de H1 a H6.

### 5.1 Fuentes y categorías (CMMI SP 1.1)

| Categoría | Qué cubre | Ejemplo en SurgicalSim |
|---|---|---|
| Clínico | Corrección y validación del contenido médico | Escenario de complicación con protocolo incorrecto |
| Técnico | Motor, VR, desempeño, integración | Caída de cuadros por debajo de 72 FPS |
| Cronograma y estimación | Plazos, ruta crítica, esfuerzo | Atraso de la rama A |
| Recursos humanos | Perfiles escasos, rotación | Modeladores 3D y desarrolladores Unity/VR |
| Cliente y contrato | Supuestos sobre la Universidad, alcance | Médicos validadores sin disponibilidad; visores y servidores no entregados |
| Normativo | Privacidad, accesibilidad | Ley 1581 de 2012 |
| Calidad y configuración | Versionado, pruebas, usabilidad | Versión no aprobada de un escenario cargada al motor |

### 5.2 Escala de probabilidad (definida por el equipo)

| Valor | Nivel | Criterio |
|---|---|---|
| 1 | Baja | Menos del 20 %; sin antecedentes cercanos |
| 2 | Media | Entre 20 % y 50 %; puede ocurrir |
| 3 | Alta | Más del 50 %; es probable que ocurra durante el proyecto |

### 5.3 Escala de impacto (definida por el equipo; adaptada de BABOK 10.38)

El nivel de impacto de un riesgo es el **más alto** entre las dimensiones afectadas.

| Dimensión | Bajo (1) | Medio (2) | Alto (3) |
|---|---|---|---|
| Alcance | Afecta un RF de baja prioridad | Afecta varios RF o un módulo, con alternativa viable | Un objetivo específico (OE) o un procedimiento queda sin entregar |
| Calidad | Defecto menor sin efecto en la formación | Se degrada un RNF, pero hay solución temporal | Se incumple un RNF crítico (RNF-03, 04, 09, 12) o el simulador puede enseñar una conducta clínica incorrecta |
| Cronograma | Atraso de hasta 2 semanas en un hito | Entre 2 y 6 semanas | Más de 6 semanas |
| Costo | Menos del 3 % del presupuesto | Entre 3 % y 10 % | Más del 10 % |
| Reputación y seguridad del usuario | Molestia menor | Queja formal de la Universidad o malestar leve en usuarios | Daño reputacional ante la Universidad y los hospitales, o mareo intenso en usuarios |

### 5.4 Matriz y umbrales (nivel = probabilidad × impacto)

| | Impacto 1 | Impacto 2 | Impacto 3 |
|---|---|---|---|
| **Probabilidad 3** | 3 Medio | 6 Alto | 9 Alto |
| **Probabilidad 2** | 2 Bajo | 4 Medio | 6 Alto |
| **Probabilidad 1** | 1 Bajo | 2 Bajo | 3 Medio |

| Nivel | Valor | Tratamiento exigido |
|---|---|---|
| **Alto** | 6 a 9 | Se trata siempre (evitar, mitigar o transferir). Tiene plan de acción, contingencia, disparador y reserva en el Paso 6. Se revisa en cada reunión de seguimiento. |
| **Medio** | 3 a 4 | Se mitiga si el costo es razonable. Tiene plan de acción y plan de contingencia. Se revisa en cada hito. |
| **Bajo** | 1 a 2 | Se acepta y se monitorea en cada hito. |

**Cálculo del riesgo residual:** se aplica de nuevo la matriz con la probabilidad y el impacto que quedan después de ejecutar el plan de acción. La probabilidad baja si el plan elimina o controla la causa; el impacto baja si el plan limita la consecuencia o activa la contingencia. El valor resultante se registra en el Issue y no puede ser mayor que el valor inicial.

### 5.5 Responsables y flujo de trabajo

**Responsables por rol.** Ningún riesgo depende de una sola persona: la revisión cruzada es parte del flujo.

| Rol | Riesgos que lidera |
|---|---|
| Gerente de proyecto | 01, 07, 08, 13, 14, 20 |
| Líder de contenido clínico y 3D (rama A) | 02, 03 |
| Líder de software y arquitectura (rama B) | 04, 05, 09, 19 |
| Líder de calidad y verificación | 11, 12, 16, 17 |
| Líder de configuración, infraestructura y datos | 06, 10, 15, 18 |

**Flujo de trabajo:**
1. Cada riesgo se crea con el formulario **Riesgo**, con label `riesgo` y título `[RSG-XX] …`. El campo *Assignee* es el responsable.
2. La vista **Registro de Riesgos** (filtro `label:riesgo`) es la línea base de riesgos.
3. En cada hito (H1 a H6), Evaluación y control revisa la vista, actualiza probabilidad, impacto y estado, y registra nuevos riesgos.
4. Cuando un disparador se activa, el responsable ejecuta el plan de contingencia y lo comenta en el Issue.
5. Un riesgo materializado o cerrado se conserva con su historial; no se borra.

### 5.6 Relación con los demás pasos

- **Paso 6:** los riesgos Altos y Medios con costo de tratamiento alimentan las reservas de contingencia y de gestión del presupuesto, y el cronograma incluye las holguras de las actividades afectadas.
- **Paso 7:** la columna "Proceso relacionado" del registro sirve como insumo para escoger los procesos críticos (principio de Pareto).
- **Paso 8:** las medidas contractuales de los riesgos 01, 13, 17 y 20 (disponibilidad de médicos, control de cambios, criterio de accesibilidad y entrega de visores y servidores) pasan a las cláusulas del contrato.
