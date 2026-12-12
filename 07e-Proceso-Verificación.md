# Paso 7e — Caracterización del proceso: Verificación (ISO/IEC/IEEE 12207:2017, 6.4.9)

**Líder del ejercicio de tailoring del Paso 7 (Verificación):** Samuel Fernando Sosa Medina

> Citas textuales tomadas de ISO/IEC/IEEE 12207:2017 (cláusula 6.4.9) y de CMMI for Development v1.3 (CMU/SEI-2010-TR-033, área de proceso VER y prácticas genéricas), en el idioma original de cada norma.

## 1. Identificación del proceso

- **Nombre del proceso:** Verificación (ISO/IEC/IEEE 12207:2017, cláusula 6.4.9)
- **Relacionado con (de la tabla de selección de 07a):** Calidad, Riesgos y Ruta crítica
- **Justificación de la selección:** Ocupa el #6 del ranking global de [[07a-Aplicacion-Normativa]] (18 afectaciones) y es el primero entre los procesos clave que impactan los tres frentes: 9 RNF medibles, 5 riesgos (`RSG-02`, `RSG-05`, `RSG-10`, `RSG-16`, `RSG-18`) y 4 actividades de ruta crítica con holgura cero (`ACT-42`, `ACT-43`, `ACT-45`, `ACT-46`, hasta H4). Es la puerta técnica antes del piloto con usuarios (H5). Si falla, pueden llegar al piloto defectos graves (mareo por caídas bajo 72 FPS, fallos de seguridad o incumplimiento de protocolos clínicos), invalidar la validación y retrasar la entrega.

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

**Propósito del proceso (6.4.9.1):**
> *"The purpose of the Verification process is to provide objective evidence that a system or system element fulfils its specified requirements and characteristics."*

**Distinción con Validación (nota 1 de 6.4.9.1):** *"The Verification process determines that the “product is built right”. The Validation process determines that the “right product is built”."* En SurgicalSim la Verificación se ejecuta en H4 con el sistema integrado; la Validación con usuarios (SUS ≥ 80) corresponde a H5.

**Resultados esperados (6.4.9.2), todos pertinentes:** *"a) Constraints of verification that influence the requirements, architecture, or design are identified. b) Any enabling systems or services needed for verification are available. c) The system or system element is verified. d) Data providing information for corrective actions is reported. e) Objective evidence that the realized system fulfills the requirements, architecture and design is provided. f) Verification results and anomalies are identified. g) Traceability of the verified system elements is established."*

**Contexto que justifica la adaptación:** el sistema se verifica en H4, después de integrar las dos ramas (contenido clínico-3D y software). No hay organismo independiente de verificación: el equipo de calidad verifica trabajo de sus pares, y el equipo es de cinco personas. La norma admite este caso: sus notas hablan de decidir *"whether an organizationally independent verification effort is necessary or justified"*. Aquí se compensa con revisión cruzada (otro integrante verifica lo que no construyó). No se aplica el 100 % de cobertura de escenarios, que la propia norma considera inviable (*"verification of every possible scenario (100% code coverage) is typically infeasible"*); sí se exige el 100 % de los escenarios clínicos con aprobación (`RNF-12`).

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **a) Prepare for verification — 1):** *"Define the verification strategy, which includes the following:"* | **Se aplica** | La estrategia se documenta en el Plan y casos de prueba (`ACT-42`). Su nota señala que la estrategia puede documentarse en un plan de verificación o en el plan del proyecto; aquí va en un plan propio enlazado desde el PMP. |
| **a) 1) i):** *"Identify the verification scope, including the software system, element, or artifact, the properties to be verified, and the expected results."* | **Se aplica** | Alcance: los 33 RF, los RNF medibles (`RNF-03` a `RNF-10` y `RNF-12`) y el contrato de contenido. Resultados esperados: los umbrales de la línea base de requisitos (≥ 72 FPS, carga < 5 s y ≤ 2 s, sesión ≤ 2 h, disponibilidad ≥ 95 %, 100 % de coincidencia clínica). |
| **a) 1) ii):** *"Identify the constraints that potentially limit the feasibility of verification actions."* | **Se aplica** | Restricciones: disponibilidad de visores de referencia (`RSG-20`), de médicos validadores (`RSG-01`), la aleatoriedad de las complicaciones (`RSG-16`) y la ventana de unas 6 semanas entre el inicio de la integración (`ACT-41`) y H4. |
| **a) 1) iii):** *"Identify verification priorities."* | **Se aplica** | Prioridad por riesgo: primero RNF-04 (≥ 72 FPS, por mareo), la corrección clínica y la seguridad; después carga, disponibilidad y resto de funciones. Es el criterio de Pareto de 07a aplicado a las pruebas. |
| **a) 2):** *"Identify constraints from the verification strategy to be incorporated in the system/software requirements, architecture, or design."* | **Se aplica** | Se traslada a diseño el requisito de un modo determinista con semilla fija para las complicaciones (`RSG-16`) y puntos de captura de FPS y tiempos de carga en el motor. |
| **a) 3):** *"Define the purpose, conditions and conformance criteria for each verification action."* | **Se aplica** | Cada caso de prueba declara objetivo, condiciones (visor, *build*, escenario) y criterio de aceptación. |
| **a) 4):** *"Select appropriate verification methods or techniques and associated criteria for verification actions, such as inspection, analysis, demonstration, or testing."* | **Se aplica** | Inspección o revisión para documentos y protocolos; pruebas dinámicas para funciones, desempeño, carga y disponibilidad; demostración con el médico validador para la fidelidad clínica. |
| **a) 5):** *"Identify and plan for the necessary enabling systems or services needed to support verification."* | **Se aplica** | Visores de referencia, entorno de pruebas separado del desarrollo, *profiler* de Unity, herramienta de carga y registro de defectos en Issues. La nota recuerda usar Medición para calibrar los habilitadores ([[07d-Proceso-Medición]]). |
| **a) 6):** *"Obtain or acquire access to the enabling systems or services to be used to support verification."* | **Parcial** | Se obtiene acceso a los visores y servidores del cliente (`RSG-20`) y los demás se reutilizan de Gestión de la infraestructura (6.2.2). No se contempla adquirir ni subcontratar nada nuevo. |
| **b) Perform verification — 1):** *"Define the verification procedures, each supporting one or a set of verification actions."* | **Se aplica** | Cada procedimiento enlaza RF/RNF, elemento a verificar, resultado esperado, técnica y condiciones, como describe la nota de la norma. Se automatizan los que se repiten por cada lote (FPS y carga). |
| **b) 2):** *"Perform the verification procedures."* | **Se aplica** | Se ejecutan en `ACT-43` (funcional), `ACT-44` (desempeño en visores de referencia) y `ACT-45` (seguridad, carga y disponibilidad), en el *build* integrado de `ACT-41`. |
| **c) Manage results of verification — 1):** *"Review verification results and anomalies encountered and identify follow‐up actions."* | **Se aplica** | Cada anomalía se analiza para hallar su causa raíz con apoyo de Evaluación y control (6.3.2) y Aseguramiento de la calidad (6.3.8), como indica la nota. |
| **c) 2):** *"Record incidents and problems during verification and track their resolution."* | **Se aplica** | Cada defecto es un Issue con pasos para reproducirlo, visor, *build* y semilla. Los defectos de contenido vuelven a la producción 3D (A2) y los de software a la construcción (B2), según los ciclos de retroalimentación de [[04c-Modelo-Ciclo-Vida]]. |
| **c) 3):** *"Obtain stakeholder agreement that the software system or element meets the specified requirements."* | **Se aplica** | El Gerente y el cliente aprueban el informe de verificación en H4. El médico validador acepta los resultados de fidelidad clínica. |
| **c) 4):** *"Maintain traceability of the verified software system elements."* | **Se aplica** | Matriz de trazabilidad requisito–prueba–resultado (`ACT-46`), bidireccional como pide la nota. |
| **c) 5):** *"Provide key artifacts and information items that have been selected for baselines."* | **Se aplica** | El plan de verificación, los procedimientos y el informe entran a la línea base de H4 por Gestión de la configuración (6.3.5) y Gestión de la información (6.3.6). |

## 3. Caracterización según CMMI

#### 3.1 Área de proceso: Verificación (VE, *Verification*, VER en CMMI-DEV v1.3)

**Propósito del área:**
> *"The purpose of Verification (VER) is to ensure that selected work products meet their specified requirements."*

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Preparar la Verificación:** *"Preparation for verification is conducted."* | **Se aplica** | Equivale a ISO 6.4.9.3 a). |
| **SP 1.1 Seleccionar Artefactos para su Verificación:** *"Select work products to be verified and verification methods to be used."* | **Se aplica** | La práctica indica seleccionar según la contribución a los objetivos y *"to addressing project risks"*. Se verifican el sistema integrado, el contrato de contenido, los protocolos clínicos implementados y los manuales. |
| **SP 1.2 Establecer el Ambiente de Verificación:** *"Establish and maintain the environment needed to support verification."* | **Se aplica** | Entorno con visores de referencia y *builds* congelados, separado del entorno de desarrollo. |
| **SP 1.3 Establecer Procedimientos y Criterios de Verificación:** *"Establish and maintain verification procedures and criteria for the selected work products."* | **Se aplica** | Casos de prueba por RF y RNF con criterio de aceptación (`ACT-42`). |
| **SG 2 Realizar Revisiones de Pares:** *"Peer reviews are performed on selected work products."* | **Parcial** | Se aplica a los documentos críticos (especificación de requisitos, contrato de contenido, guiones clínicos, plan de pruebas) por la revisión cruzada que exige la rúbrica. No se hace a cada artefacto. |
| **SP 2.1 Preparar la Revisión de Pares:** *"Prepare for peer reviews of selected work products."* | **Parcial** | Se designa revisor y se entrega una lista de chequeo. No se forman comités formales. |
| **SP 2.2 Conducir la Revisión de Pares:** *"Conduct peer reviews of selected work products and identify issues resulting from these reviews."* | **Se aplica** | Los hallazgos de la revisión cruzada se registran como comentarios en Issues, lo que deja evidencia real de revisión. |
| **SP 2.3 Analizar Datos de la Revisión de Pares:** *"Analyze data about the preparation, conduct, and results of the peer reviews."* | **Parcial** | Se cuentan hallazgos por artefacto y tipo, mediante [[07d-Proceso-Medición]]. No se hace análisis estadístico de eficiencia de las revisiones. |
| **SG 3 Verificar Artefactos Seleccionados:** *"Selected work products are verified against their specified requirements."* | **Se aplica** | Es la ejecución de las pruebas de H4. |
| **SP 3.1 Realizar la Verificación:** *"Perform verification on selected work products."* | **Se aplica** | Se verifica de forma incremental: las pruebas de FPS y carga se corren por lote P1–P5 de la Rama A y no solo al final, para detectar `RSG-05` pronto. La verificación de H4 repite el conjunto sobre el sistema integrado. |
| **SP 3.2 Analizar los resultados de la Verificación e Identificar Acciones Correctivas:** *"Analyze results of all verification activities."* | **Se aplica** | Los resultados reales se comparan con los criterios y se registran como evidencia en el informe de verificación y la matriz de trazabilidad (`ACT-46`). |

#### 3.2 Metas y prácticas genéricas de institucionalización

Se mantiene el criterio de [[07c-Proceso-Evaluación-y-Control-del-Proyecto]] y [[07d-Proceso-Medición]]: **GG 2** parcial y **GG 3** excluida.

| Objetivo / práctica genérica | Decisión | Justificación |
|---|---|---|
| **GG 2 Institucionalizar un proceso administrado:** *"The process is institutionalized as a managed process."* | **Parcial** | Se aplican GP 2.2, 2.3, 2.4, 2.6, 2.7, 2.8, 2.9 y 2.10. |
| **GP 2.1 Establecer políticas organizacionales:** *"Establish and maintain an organizational policy for planning and performing the process."* | **No se aplica** | No hay organización con varios proyectos. |
| **GP 2.2 Planificar el proceso:** *"Establish and maintain the plan for performing the process."* | **Se aplica** | El plan de verificación (`ACT-42`) es el plan del proceso. |
| **GP 2.3 Proveer Recursos:** *"Provide adequate resources for performing the process, developing the work products, and providing the services of the process."* | **Se aplica** | Visores, entorno de pruebas, tiempo del equipo de calidad y la ventana de pruebas del cronograma (`ACT-42` a `ACT-46`). |
| **GP 2.4 Asignar responsabilidades:** *"Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process."* | **Se aplica** | El Líder de calidad y verificación es el responsable; las correcciones las atienden los líderes de Rama A y Rama B. |
| **GP 2.5 Entrenar al personal:** *"Train the people performing or supporting the process as needed."* | **No se aplica** | No hay un entrenamiento formal planificado. Quien opera los visores y el *profiler* lo aprende dentro de las actividades de construcción. |
| **GP 2.6 Administrar la configuración:** *"Place selected work products of the process under appropriate levels of control."* | **Se aplica** | Plan, procedimientos, resultados y matriz de trazabilidad se versionan; el informe entra a la línea base de H4. |
| **GP 2.7 Identificar e involucrar a los interesados:** *"Identify and involve the relevant stakeholders of the process as planned."* | **Se aplica** | Participan los médicos validadores (fidelidad clínica) y el área de TI de la Universidad (entorno de producción para carga y disponibilidad). |
| **GP 2.8 Monitorear y controlar los procesos:** *"Monitor and control the process against the plan for performing the process and take appropriate corrective action."* | **Se aplica** | Evaluación y control del proyecto (6.3.2) sigue el avance de `ACT-42` a `ACT-46` y revisa en H4 el cumplimiento del plan. |
| **GP 2.9 Evaluar adhesión objetivamente:** *"Objectively evaluate adherence of the process and selected work products against the process description, standards, and procedures, and address noncompliance."* | **Se aplica** | Aseguramiento de la calidad (6.3.8) revisa que se ejecuten los procedimientos definidos antes de aprobar H4. |
| **GP 2.10 Revisar el estado con la alta gerencia:** *"Review the activities, status, and results of the process with higher level management and resolve issues."* | **Se aplica** | El informe de verificación se presenta al Gerente y al cliente en H4. |
| **GG 3 Institucionalizar un proceso definido:** *"The process is institutionalized as a defined process."* (GP 3.1 *"Establish and maintain the description of a defined process."*; GP 3.2 *"Collect process related experiences derived from planning and performing the process to support the future use and improvement of the organization's processes and process assets."*) | **No se aplica** | Requiere procesos estándar y activos organizacionales que un único proyecto de 12 meses no tiene. |

## 4. Narrativa de implementación consolidada

#### 4.1 Preparar la verificación

Cuando se aprueba la línea base de requisitos, el Líder de calidad y verificación define la estrategia de verificación (**ISO 6.4.9.3 a) 1)**), que queda como el plan del proceso (**GP 2.2**). El alcance abarca los 33 requisitos funcionales, los RNF medibles y el contrato de contenido, con los resultados esperados que fija cada umbral (**ISO a) 1) i)**; **VE SP 1.1**, que manda elegir los productos por su relación con los objetivos y con los riesgos). Las restricciones se identifican de antemano: visores de referencia, médicos validadores, complicaciones aleatorias y una ventana corta entre integración y H4 (**ISO a) 1) ii)**). Las prioridades siguen el análisis de riesgos: desempeño en el visor más débil (`RSG-05`), corrección clínica (`RSG-02`) y seguridad (`RSG-10`) primero (**ISO a) 1) iii)**). De esta estrategia se derivan requisitos de diseño, como el modo determinista con semilla para las complicaciones y los puntos de captura de FPS y carga (**ISO a) 2)**; `RSG-16`). Para cada acción se definen propósito, condiciones y criterio de conformidad (**ISO a) 3)**; **VE SP 1.3**), y se escogen las técnicas: inspección para documentos y protocolos, pruebas dinámicas para funciones, desempeño, carga y disponibilidad, y demostración con el médico validador para la fidelidad clínica (**ISO a) 4)**). Los habilitadores se planifican y se obtienen: visores y servidores de la Universidad, entorno separado del de desarrollo y *profiler* de Unity (**ISO a) 5)** y **6)**; **VE SP 1.2**; **GP 2.3**). Los visores se calibran con el proceso de Medición ([[07d-Proceso-Medición]]). Cada acción queda en un procedimiento con requisito, técnica, condiciones y resultado esperado (**ISO b) 1)**), y se asignan responsables (**GP 2.4**).

#### 4.2 Verificar durante la construcción y en H4

Para no descubrir un problema de FPS al final, las pruebas de desempeño y carga se corren sobre cada lote P1–P5 de la Rama A conforme se entrega (**VE SP 3.1**, verificación incremental), y se repiten completas sobre el sistema integrado en H4 (**ISO b) 2)**; `ACT-43`, `ACT-44`, `ACT-45`). Antes, la revisión cruzada de la especificación, el contrato de contenido, los guiones clínicos y el plan de pruebas deja hallazgos como comentarios en Issues (**VE SG 2**, **SP 2.1**, **SP 2.2**; parcial, **SP 2.3** con conteo simple de hallazgos). Los participantes clave son los médicos validadores y el área de TI de la Universidad (**GP 2.7**). Los resultados se comparan con los criterios y se guardan como evidencia (**VE SP 3.2**).

#### 4.3 Gestionar resultados, trazabilidad y cierre en H4

Cada anomalía se analiza con Evaluación y control y Aseguramiento de la calidad para encontrar su causa raíz (**ISO c) 1)**) y se registra como Issue con pasos de reproducción, visor, *build* y semilla (**ISO c) 2)**). El defecto vuelve a la producción 3D (A2) o a la construcción (B2) por los ciclos de retroalimentación del ciclo de vida, y luego se reverifica. El proceso mantiene la matriz de trazabilidad requisito–prueba–resultado (**ISO c) 4)**; `ACT-46`) y entrega al cliente el informe de verificación para su acuerdo (**ISO c) 3)**; **GP 2.10**). El informe, el plan y los procedimientos se incorporan a la línea base de H4 (**ISO c) 5)**; **GP 2.6**). Evaluación y control del proyecto monitorea que se cumpla el plan (**GP 2.8**) y Aseguramiento de la calidad evalúa la adherencia a los procedimientos antes de aprobar H4 (**GP 2.9**).

#### 4.4 Alcance y adaptaciones al contexto académico

Se excluyen la política organizacional (**GP 2.1**), el entrenamiento formal (**GP 2.5**) y **GG 3** (**GP 3.1**, **GP 3.2**), por tratarse de un único proyecto de 12 meses sin activos organizacionales. Las revisiones por pares son parciales (**SG 2**), porque el equipo es pequeño y se concentran en los documentos críticos. Esta Verificación no sustituye la Validación con usuarios (SUS ≥ 80), que ocurre en H5, ni se pretende probar todos los escenarios posibles. Como limitación declarada, la verificación de desempeño solo cubre los visores de referencia y no todos los visores comunes del mercado.
