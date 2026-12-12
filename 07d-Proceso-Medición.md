# Paso 7d — Caracterización del proceso: Medición (ISO/IEC/IEEE 12207:2017, 6.3.7)

**Líder del ejercicio de tailoring del Paso 7 (Medición):** Alejandro Arias Orozco

> Citas textuales tomadas de ISO/IEC/IEEE 12207:2017 (cláusula 6.3.7) y de CMMI for Development v1.3 (CMU/SEI-2010-TR-033, área de proceso MA y prácticas genéricas), en el idioma original de cada norma.

## 1. Identificación del proceso

- **Nombre del proceso:** Medición (ISO/IEC/IEEE 12207:2017, cláusula 6.3.7)
- **Relacionado con (de la tabla de selección de 07a):** Calidad y Riesgos (con soporte a la ruta crítica)
- **Justificación de la selección:** Ocupa el #3 del análisis de Pareto de [[07a-Aplicacion-Normativa]] (31 afectaciones: 11 RNF medibles y el monitoreo de los disparadores de los 20 riesgos). Casi todos los requisitos de calidad de SurgicalSim tienen un umbral cuantitativo (≥ 72 FPS, carga < 5 s y ≤ 2 s, SUS ≥ 80, disponibilidad ≥ 95 %, sesión ≤ 2 h) y cada riesgo depende de un disparador medible. Si el proceso falla, no hay forma objetiva de comprobar un RNF ni de activar a tiempo un plan de contingencia, y no se pueden cerrar las actividades críticas de Verificación y Validación. Es la causa raíz probable de decidir con datos incompletos o tardíos.

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

**Propósito del proceso (6.3.7.1):**
> *"The purpose of the Measurement process is to collect, analyze, and report objective data and information to support effective management and demonstrate the quality of the products, services, and processes."*

**Resultados esperados (6.3.7.2), todos pertinentes:** *"a) Information needs are identified. b) An appropriate set of measures, based on the information needs, is identified or developed. c) Required data is collected, verified, and stored. d) The data is analyzed and the results interpreted. e) Information items provide objective information that supports decisions."*

**Contexto que justifica la adaptación:** SurgicalSim es un único proyecto de 12 meses con un equipo de cinco personas, sin oficina de métricas ni base de datos histórica de la organización. Se aplican todas las tareas de la cláusula, pero con herramientas livianas (hojas de cálculo, *profiling* de Unity, GitHub Projects) y sin infraestructura organizacional de medición. La norma indica que *"ISO/IEC 15939 provides a more detailed set of measurement activities and tasks"*; no se adopta ese estándar completo por estar fuera del alcance de la entrega.

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **a) Prepare for measurement — 1):** *"Define the measurement strategy."* | **Se aplica** | La estrategia es un plan de medición con una tabla de métricas por RNF y por actividad del cronograma, a cargo del Líder de calidad y verificación. Se aprueba en H1 junto con la línea base de requisitos. |
| **a) 2):** *"Describe the characteristics of the organization that are relevant to measurement, such as business and technical objectives."* | **Se aplica** | Se parte de los objetivos del RFP (500 estudiantes en el primer año, 12 meses, visores comunes) y de los objetivos específicos de [[04b-Declaracion-Alcance]]. |
| **a) 3):** *"Identify and prioritize the information needs."* | **Se aplica** | Las necesidades de información salen de los RNF, de los 20 riesgos del registro (disparadores) y de las decisiones de cada hito H1–H6. La prioridad la da el análisis de riesgos: primero FPS y mareo (`RSG-05`), corrección clínica (`RSG-02`), SUS (`RSG-11`) y avance de la Rama A (`RSG-07`). |
| **a) 4):** *"Select and specify measures that satisfy the information needs."* | **Se aplica** | Cada medida tiene nombre, unidad, umbral, método y frecuencia. Ejemplo: FPS por sesión en el visor más débil de referencia (Meta Quest 3S), umbral ≥ 72 FPS en el 95 % del tiempo. La nota de la norma (*"Measures are defined that are verifiable and cost‐effective"*) descarta medidas que exijan herramientas pagas o muestras que el equipo no puede reunir. |
| **a) 5):** *"Define data collection, analysis, access, and reporting procedures."* | **Se aplica** | Define quién mide, cuándo, dónde se guarda el dato (repositorio de la wiki y hojas versionadas, `adjuntos/`), quién puede modificarlo y a quién se reporta (Gerente y líderes cada semana; cliente en cada hito). |
| **a) 6):** *"Define criteria for evaluating the information items and the Measurement process."* | **Se aplica** | Un informe de métricas es válido si cita la medida, el visor o la muestra, la fecha, la versión del *build* y el umbral. El propio proceso se evalúa en las revisiones de hito con la lista de chequeo de Aseguramiento de la calidad (6.3.8). |
| **a) 7):** *"Identify and plan for the necessary enabling systems or services to be used."* | **Se aplica** | Habilitadores: visores de referencia (Gestión de la infraestructura, 6.2.2), *profiler* de Unity, cuestionario SUS, registros de la plataforma para disponibilidad y GitHub Projects para el avance. La falta de visores es el riesgo `RSG-20`. |
| **b) Perform measurement — 1):** *"Integrate manual or automated procedures for data generation, collection, analysis and reporting into the relevant processes."* | **Se aplica** | El registro de FPS y tiempos de carga se integra a las pruebas de Verificación (6.4.9); el avance se integra a los Issues `[ACT-XX]` (estado, fechas reales) y los disparadores de riesgo a la vista *Registro de Riesgos*. |
| **b) 2):** *"Collect, store, and verify data."* | **Se aplica** | Cada dato se toma en el *build* congelado, lo recolecta una persona y lo revisa otra (revisión cruzada) antes de guardarlo. Los datos personales del piloto (SUS) se tratan según la Ley 1581 de 2012 (`RSG-10`, `RNF-09`). |
| **b) 3):** *"Analyze data and develop information items."* | **Se aplica** | Se comparan los valores medidos con el umbral y con la línea base (curva S, FPA y PERT de [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]]) para producir informes de métricas y de tendencia. |
| **b) 4):** *"Record results and inform the measurement users."* | **Se aplica** | Los informes se publican en la wiki y se enlazan en el Issue del hito; la nota de la norma (*"in a timely, usable fashion to support decision making and assist in corrective actions, risk management, and improvements"*) fija el criterio de oportunidad: antes de cada revisión de hito y de cada reunión semanal. |

## 3. Caracterización según CMMI

#### 3.1 Área de proceso: Medición y Análisis (MA)

**Propósito del área:**
> *"The purpose of Measurement and Analysis (MA) is to develop and sustain a measurement capability used to support management information needs."*

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Alinear actividades de medición y análisis:** *"Measurement objectives and activities are aligned with identified information needs and objectives."* | **Se aplica** | Equivale a la preparación de la medición de ISO 6.3.7.3 a). Evita medir lo que no se usa. |
| **SP 1.1 Establecer objetivos de las mediciones:** *"Establish and maintain measurement objectives derived from identified information needs and objectives."* | **Se aplica** | Cada objetivo de medición se deriva de un RNF, un riesgo o un hito. Ejemplo: "saber en cada lote P1–P5 si se mantiene ≥ 72 FPS en el visor más débil". |
| **SP 1.2 Especificar métricas:** *"Specify measures to address measurement objectives."* | **Se aplica** | Los objetivos se convierten en medidas precisas en las cuatro categorías de la práctica que interesan al proyecto: avance y cronograma, esfuerzo y costo, tamaño y estabilidad (puntos de función, polígonos), y calidad (FPS, carga, SUS, disponibilidad, defectos). |
| **SP 1.3 Especificar procedimientos de recolección y almacenamiento de datos:** *"Specify how measurement data are obtained and stored."* | **Se aplica** | Se documentan método de captura, responsable, frecuencia y ubicación del dato. Es la pieza que hace repetibles las pruebas de rendimiento (`RSG-16`). |
| **SP 1.4 Especificar procedimientos de análisis:** *"Specify how measurement data are analyzed and communicated."* | **Se aplica** | Se define de antemano la comparación con el umbral y el formato del informe. Un valor en el límite de un umbral (p. ej. 72 FPS) se trata como alerta, no como cumplimiento. |
| **SG 2 Proveer los resultados de la medición:** *"Measurement results, which address identified information needs and objectives, are provided."* | **Se aplica** | Es la ejecución periódica (semanal y por hito) de ISO 6.3.7.3 b). |
| **SP 2.1 Recolectar datos:** *"Obtain specified measurement data."* | **Se aplica** | La práctica añade *"checked for completeness and integrity"*. Se aplica con una segunda persona que revisa cada captura. |
| **SP 2.2 Analizar datos:** *"Analyze and interpret measurement data."* | **Se aplica** | Los resultados se revisan con los interesados pertinentes (líderes de rama, cliente) en la reunión de hito. |
| **SP 2.3 Almacenar datos y resultados:** *"Manage and store measurement data, measurement specifications, and analysis results."* | **Se aplica** | Se guardan dato, especificación y resultado en la wiki y en archivos versionados. Los datos históricos de P1 sirven para recalibrar P2–P5 (`RSG-14`). |
| **SP 2.4 Comunicar resultados:** *"Communicate results of measurement and analysis activities to all relevant stakeholders."* | **Se aplica** | Alimenta a Evaluación y control del proyecto ([[07c-Proceso-Evaluación-y-Control-del-Proyecto]]) y a Verificación ([[07e-Proceso-Verificación]]). |

#### 3.2 Metas y prácticas genéricas de institucionalización

Igual que en [[07c-Proceso-Evaluación-y-Control-del-Proyecto]], [[05a-Intro-Gestion-Riesgos]] y [[06a-Intro-Estimacion]], se adopta parcialmente **GG 2** y se excluye **GG 3**: es un único proyecto académico de 12 meses, sin activos de proceso organizacionales.

| Objetivo / práctica genérica | Decisión | Justificación |
|---|---|---|
| **GG 2 Institucionalizar un proceso administrado:** *"The process is institutionalized as a managed process."* | **Parcial** | Se aplican las prácticas que se pueden ejecutar a nivel de proyecto (GP 2.2, 2.3, 2.4, 2.6, 2.7, 2.8, 2.9 y 2.10). |
| **GP 2.1 Establecer políticas organizacionales:** *"Establish and maintain an organizational policy for planning and performing the process."* | **No se aplica** | La política corresponde a una organización con varios proyectos. Este es un único proyecto. |
| **GP 2.2 Planificar el proceso:** *"Establish and maintain the plan for performing the process."* | **Se aplica** | El plan de medición (ISO 6.3.7.3 a) 1)) es el plan del proceso. |
| **GP 2.3 Proveer Recursos:** *"Provide adequate resources for performing the process, developing the work products, and providing the services of the process."* | **Se aplica** | Visores de referencia, *profiler* de Unity, cuestionario SUS y tiempo semanal del Líder de calidad. |
| **GP 2.4 Asignar responsabilidades:** *"Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process."* | **Se aplica** | El Líder de calidad y verificación es el responsable. El Líder de configuración, infraestructura y datos custodia el almacenamiento y los visores. |
| **GP 2.5 Entrenar al personal:** *"Train the people performing or supporting the process as needed."* | **No se aplica** | El equipo no necesita formación adicional para tomar estas medidas. El manejo del *profiler* de Unity se cubre dentro de Gestión de recursos humanos (6.2.4). |
| **GP 2.6 Administrar la configuración:** *"Place selected work products of the process under appropriate levels of control."* | **Se aplica** | El plan de medición y los informes quedan versionados en la wiki, y los datos de línea base de H1, H2, H3a y H6 se congelan. |
| **GP 2.7 Identificar e involucrar a los interesados:** *"Identify and involve the relevant stakeholders of the process as planned."* | **Se aplica** | El cliente valida las medidas de aceptación (SUS, disponibilidad) y los médicos validadores las de corrección clínica. |
| **GP 2.8 Monitorear y controlar los procesos:** *"Monitor and control the process against the plan for performing the process and take appropriate corrective action."* | **Se aplica** | La verifica Evaluación y control del proyecto (6.3.2) en cada hito. |
| **GP 2.9 Evaluar adhesión objetivamente:** *"Objectively evaluate adherence of the process and selected work products against the process description, standards, and procedures, and address noncompliance."* | **Se aplica** | La hace otro integrante (no quien midió) con la lista de chequeo de Aseguramiento de la calidad. |
| **GP 2.10 Revisar el estado con la alta gerencia:** *"Review the activities, status, and results of the process with higher level management and resolve issues."* | **Se aplica** | El informe de métricas se presenta al Gerente y, en los hitos, al cliente. |
| **GG 3 Institucionalizar un proceso definido:** *"The process is institutionalized as a defined process."* (GP 3.1 *"Establish and maintain the description of a defined process."*; GP 3.2 *"Collect process related experiences derived from planning and performing the process to support the future use and improvement of the organization's processes and process assets."*) | **No se aplica** | Exige un conjunto de procesos estándar y un repositorio de activos organizacionales que un único proyecto de 12 meses no tiene. |

## 4. Narrativa de implementación consolidada

#### 4.1 Preparar la medición: objetivos, medidas y procedimientos

Al comenzar el proyecto, el Líder de calidad y verificación redacta el plan de medición, que es el plan del proceso (**GP 2.2**) y la estrategia exigida por ISO (**6.3.7.3 a) 1)**). Parte de los objetivos del RFP y del alcance (**ISO a) 2)**) y de las necesidades de información que salen de los requisitos no funcionales, del registro de riesgos y de las decisiones de cada hito (**ISO a) 3)**; **MA SG 1**, **SP 1.1**). Esas necesidades se ordenan por riesgo: primero los FPS y el mareo (`RSG-05`), la corrección clínica (`RSG-02`), el SUS (`RSG-11`) y el atraso de la Rama A (`RSG-07`). Luego el equipo especifica cada medida con nombre, unidad, umbral, método y frecuencia (**ISO a) 4)**; **MA SP 1.2**), cubriendo avance, esfuerzo y costo, tamaño y calidad. Por ejemplo, la medida de desempeño es "FPS por sesión en el Meta Quest 3S, con umbral ≥ 72 FPS en el 95 % del tiempo". En la misma tabla se define cómo se capturan y guardan los datos (**ISO a) 5)**; **MA SP 1.3**), cómo se analizan y a quién se informan (**MA SP 1.4**), con qué criterios se acepta un informe y se evalúa el propio proceso (**ISO a) 6)**), y qué habilitadores hacen falta: visores de referencia, *profiler* de Unity, cuestionario SUS y registros de la plataforma (**ISO a) 7)**; **GP 2.3**). El Líder de calidad y verificación es el responsable (**GP 2.4**); el cliente y los médicos validadores participan en las medidas de aceptación y de corrección clínica (**GP 2.7**). El plan se aprueba junto con la línea base de requisitos en H1 y queda versionado en la wiki (**GP 2.6**).

#### 4.2 Medir, analizar y comunicar

Durante la ejecución, las capturas se integran en los procesos donde nacen (**ISO b) 1)**): las pruebas de desempeño de Verificación registran FPS y tiempos de carga, los Issues `[ACT-XX]` registran avance real y los disparadores de los riesgos se actualizan en el *Registro de Riesgos*. Un integrante toma el dato sobre un *build* congelado y un segundo integrante lo revisa antes de guardarlo (**ISO b) 2)**; **MA SP 2.1**, **SP 2.3**), en archivos versionados de la wiki. Si el dato proviene del piloto y contiene información personal, se aplica la Ley 1581 de 2012 (`RSG-10`). Después se compara cada valor con su umbral y con la línea base de FPA, PERT y curva S, y se elaboran los informes de métricas (**ISO b) 3)**; **MA SP 2.2**). Un valor en el borde del umbral, como 72 FPS exactos, genera una alerta y no se da por cumplido. Los resultados se comunican antes de cada reunión semanal y de cada revisión de hito (**ISO b) 4)**; **MA SP 2.4**), de modo que el proceso 6.3.2 pueda decidir con datos oportunos y activar las contingencias de los riesgos (`RSG-05`, `RSG-07`, `RSG-14`). Los datos de P1 se conservan para recalibrar las estimaciones de P2–P5 (`RSG-14`).

#### 4.3 Seguimiento del proceso y límites de la adaptación

Evaluación y control del proyecto monitorea que el plan de medición se ejecute según lo previsto (**GP 2.8**); otro integrante evalúa objetivamente la adherencia con la lista de Aseguramiento de la calidad (**GP 2.9**); y el Gerente revisa el estado con el cliente en los hitos (**GP 2.10**). Quedan fuera la política organizacional (**GP 2.1**), la formación específica (**GP 2.5**) y todo **GG 3** (**GP 3.1**, **GP 3.2**), por tratarse de un único proyecto académico sin activos organizacionales. Tampoco se adopta el estándar ISO/IEC 15939 completo. Una limitación que el equipo declara: las medidas de FPS se toman en visores de referencia, que pueden diferir del hardware que use cada estudiante, y la nota de ISO 6.4.9 sobre calibrar los habilitadores de verificación con el proceso de Medición se aplica solo a los visores de referencia.
