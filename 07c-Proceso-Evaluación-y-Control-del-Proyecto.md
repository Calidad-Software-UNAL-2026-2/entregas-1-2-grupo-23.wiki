# Paso 7b — Molde de Caracterización de Proceso

## 1. Identificación del proceso

- **Nombre del proceso:** Evaluación y control del proyecto (ISO/IEC/IEEE 12207:2017 — cláusula 6.3.2)
- **Relacionado con (de la tabla de selección de 07a):** Calidad, Riesgos y Ruta crítica
- **Justificación de la selección:** Ocupa el #1 del análisis de Pareto (32 afectaciones: 12 RNF, 20 riesgos en seguimiento y control transversal de los hitos H1–H6). Al trabajar con dos ramas paralelas (contenido clínico-3D y software) donde la Rama B queda a solo 3 días de la ruta crítica, una falla en este proceso sería la causa raíz de detectar tarde los desvíos en las puertas H1–H6, bloquear la integración en H3a/H3b y no activar a tiempo las acciones correctivas ni los planes de contingencia.

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

**Propósito del proceso (6.3.2.1):**
> *"The purpose of the Project Assessment and Control process is to assess if the plans are aligned and feasible; determine the status of the project, technical and process performance; and direct execution to help ensure that the performance is according to plans and schedules, within projected budgets, to satisfy technical objectives."*

**Contexto que justifica la adaptación:** El proyecto tiene una duración acotada de 12 meses en un entorno académico sin una organización multi-proyecto ni subcontratación formal de proveedores externos, por lo que se aplican íntegramente las actividades de planificación del control, evaluación por hitos (H1–H6), análisis de variaciones y dirección de acciones correctivas, y se acotan o descartan únicamente las tareas ligadas a madurez tecnológica externa o renegociación formal con terceros proveedores.

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **a) Plan for project assessment and control — a.1:** *"Define the project assessment and control strategy."* | **Se aplica** | Define los puntos de control (hitos H1–H6), la frecuencia de seguimiento semanal en GitHub Project (*Roadmap*) y los criterios para activar acciones correctivas. |
| **b) Assess the project — b.1:** *"Assess alignment of project objectives and plans with the project context."* | **Se aplica** | Verifica que los planes de las ramas A y B sigan alineados con las restricciones del RFP (12 meses, Unity, visores de referencia y 500 estudiantes en el primer año). |
| **b.2:** *"Assess management and technical plans against objectives to determine adequacy and feasibility."* | **Se aplica** | Evalúa si el cronograma (208 días hábiles base + reservas) y la asignación de los 3 artistas 3D siguen siendo factibles frente a los objetivos técnicos y de calidad. |
| **b.3:** *"Assess project and technical status against appropriate plans to determine actual and projected cost, schedule, and performance variances."* | **Se aplica** | Compara el avance real de los Issues `[ACT-XX]` y el consumo de presupuesto (curva S) contra la línea base para detectar variaciones en la ruta crítica y en la holgura de 3 días de la Rama B. |
| **b.4:** *"Assess the adequacy of roles, responsibilities, accountabilities, and authorities."* | **Parcial** | Se verifica la suficiencia de los roles asignados por ventana de trabajo y la claridad de responsabilidades en los Issues, sin evaluar competencias formales de RR. HH. a nivel organizacional. |
| **b.5:** *"Assess the adequacy and availability of resources."* | **Se aplica** | Controla la disponibilidad oportuna de los recursos críticos identificados en riesgos: médicos validadores (`RSG-01`), artistas 3D (`RSG-08`) y visores/servidores de la Universidad (`RSG-20`). |
| **b.6:** *"Assess progress using measured achievement and milestone completion."* | **Se aplica** | Evalúa el cumplimiento objetivo de cada puerta H1–H6 usando las métricas de Medición (6.3.7): FPS ≥ 72, tiempos de carga, SUS ≥ 80 y 100 % de aprobación clínica. |
| **b.7:** *"Conduct required management and technical reviews, audits and inspections."* | **Se aplica** | Ejecuta las revisiones técnicas de fin de hito (H1–H6) y las revisiones cruzadas de entregables entre integrantes antes de aprobar el paso de etapa. |
| **b.8:** *"Monitor critical processes and new technologies."* | **Parcial** | Se monitorean los procesos críticos del mapa (producción 3D, validación clínica, verificación) y la estabilidad de los SDK de visores VR (`RSG-06`), sin hacer vigilancia formal de madurez tecnológica (TRL). |
| **b.9:** *"Analyze measurement results and make recommendations."* | **Se aplica** | Analiza las mediciones de rendimiento (FPS en visor más débil), avance y disparadores de riesgos para recomendar optimizaciones o ajustes antes de que bloqueen H3a o H4. |
| **b.10:** *"Record and provide status and findings from assessment tasks."* | **Se aplica** | Registra los informes de avance por hito, el estado de los riesgos y los hallazgos en la wiki y en los Issues de GitHub para mantener informados a los interesados. |
| **b.11:** *"Monitor process execution within the project."* | **Parcial** | Se verifica que el flujo de trabajo definido (ramas paralelas, control de cambios y validación `RF-19`) se cumpla en coordinación con Aseguramiento de la calidad (6.3.8), sin recopilar métricas estadísticas de capacidad organizacional. |
| **c) Control the project — c.1:** *"Initiate necessary actions needed to address identified issues."* | **Se aplica** | Dispara las acciones correctivas, preventivas y los ciclos de retroalimentación permitidos en `04c` (rechazo clínico, fallo de verificación, ajustes tras piloto) cuando un indicador se desvía. |
| **c.2:** *"Initiate necessary project replanning."* | **Se aplica** | Activa la recalibración de esfuerzos y cronograma tras completar el primer procedimiento P1 (`RSG-14`) o cuando una desviación supera la holgura disponible. |
| **c.3:** *"Initiate change actions when there is a contractual change to cost, time or quality due to the impact of an acquirer or supplier request."* | **Parcial** | Se aplica únicamente ante solicitudes de cambio de alcance de la Universidad (`RSG-13`) para evaluar su impacto en costo, plazo y calidad antes de aprobarlas; no aplica para subcontratistas porque no se gestionan contratos externos en esta entrega. |
| **c.4:** *"Authorize the project to proceed toward the next milestone or event, if justified."* | **Se aplica** | Opera como autoridad formal de paso en las puertas H1 a H6 del ciclo de vida paralelo: ninguna etapa siguiente inicia sin la autorización de cierre del hito anterior. |

## 3. Caracterización según CMMI

#### 3.1 Área de proceso: Monitoreo y Control del Proyecto (PMC)

**Propósito del área:** *"su propósito es monitorear la ejecución del proyecto -empleando para ello el plan- y gestionar acciones correctivas en el caso de detectarse desvíos."*

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Monitorear el Proyecto:** *"El avance y la performance del proyecto se monitorean respecto a lo establecido en el plan de proyecto."* | **Se aplica** | Es el núcleo del seguimiento semanal y por hitos de *SurgicalSim* frente al PMP, el cronograma y la curva S. |
| **SP 1.1:** *"Monitorear los parámetros de planificación del proyecto"* | **Se aplica** | Monitorea esfuerzo real vs. estimado (recalibración tras P1), avance de las 57 actividades, holgura de 3 días en Rama B y consumo de reservas en la curva S. |
| **SP 1.2:** *"Monitorear los compromisos"* | **Se aplica** | Vigila el cumplimiento de compromisos críticos del cliente y del equipo: disponibilidad de médicos validadores (`RSG-01`), entrega de visores/servidores (`RSG-20`) y grupo piloto (`RSG-12`). |
| **SP 1.3:** *"Monitorear los riesgos del proyecto"* | **Se aplica** | Revisa en cada reunión y en cada hito (H1–H6) el Registro de Riesgos (`RSG-01` a `RSG-20`) y sus disparadores, en enlace directo con el proceso 6.3.4 del Paso 5. |
| **SP 1.4:** *"Monitorear la administración de datos del proyecto"* | **Se aplica** | Controla que los artefactos vivos (Issues de requisitos, riesgos y cronograma), las líneas base en GitHub y los datos sensibles bajo Ley 1581 (`RSG-10`) se mantengan íntegros y actualizados. |
| **SP 1.5:** *"Monitorear la participación de los interesados"* | **Se aplica** | Da seguimiento a la participación oportuna de médicos validadores en H3a, del equipo de TI de la Universidad (`RSG-09`) y de estudiantes/instructores en el piloto H5 (`RSG-12`). |
| **SP 1.6:** *"Conducir revisiones de avance"* | **Se aplica** | Realiza reuniones semanales de seguimiento para verificar el avance de los lotes P1–P5 en Rama A y de los módulos en Rama B antes de que afecten la integración. |
| **SP 1.7:** *"Conducir revisiones de cumplimiento de hitos"* | **Se aplica** | Ejecuta las revisiones formales de cierre en cada puerta de decisión del ciclo de vida (H1, H2, H3a, H3b, H4, H5 y H6) antes de autorizar la etapa siguiente. |
| **SG 2 Gestionar Acciones Correctivas:** *"Cuando los resultados o la performance del proyecto se desvian significativamente del plan se gestionan acciones correctivas."* | **Se aplica** | Permite encauzar las desviaciones de cronograma, presupuesto o calidad mediante los ciclos de retroalimentación y planes de contingencia. |
| **SP 2.1:** *"Analizar temas pendientes"* | **Se aplica** | Analiza los bloqueos, defectos de verificación (p. ej. caídas < 72 FPS), rechazos clínicos (`RF-19`) o riesgos materializados para definir su causa y tratamiento. |
| **SP 2.2:** *"Ejecutar acciones correctivas"* | **Se aplica** | Pone en marcha acciones concretas como reasignar artistas 3D, activar el respaldo de visores/nube (`RSG-20`) o ejecutar los ciclos de corrección hacia A1, A2 o B2. |
| **SP 2.3:** *"Administrar acciones correctivas"* | **Se aplica** | Registra y hace seguimiento a cada acción correctiva en Issues de GitHub hasta verificar su cierre efectivo y actualizar el estado del hito. |

#### 3.2 Metas y prácticas genéricas de institucionalización

Siguiendo el mismo criterio de adaptación de `05a` y `06a`, el proyecto adopta parcialmente **GG 2** y excluye **GG 3** porque corresponde a un único proyecto académico de 12 meses sin activos de proceso organizacionales.

| Objetivo / práctica genérica | Decisión | Justificación |
|---|---|---|
| **GG 2:** *"Institucionalizar un proceso administrado"* | **Parcial** | Se aplican las prácticas ejecutables a nivel de proyecto (GP 2.2, 2.3, 2.4, 2.6, 2.7, 2.8, 2.9 y 2.10) para asegurar disciplina sin burocracia organizacional. |
| **GP 2.1:** *"Establecer políticas organizacionales"* | **No se aplica** | Corresponde al nivel corporativo de una organización multi-proyecto; la consultora gestiona un único proyecto en esta entrega. |
| **GP 2.2:** *"Planificar el proceso"* | **Se aplica** | Esta página y la estrategia de control por hitos documentan el plan de evaluación y control. |
| **GP 2.3:** *"Proveer Recursos"* | **Se aplica** | Se asignan GitHub Project (*Roadmap*, *Registro de Riesgos*), Milestones H1–H6, curva S y el tiempo semanal de seguimiento del gerente y los líderes. |
| **GP 2.4:** *"Asignar responsabilidades"* | **Se aplica** | El Gerente lidera el control general y los hitos, apoyado por los líderes de Rama A, Rama B, Calidad y Configuración en sus respectivos frentes. |
| **GP 2.5:** *"Entrenar al personal"* | **No se aplica** | El equipo ya domina el uso de GitHub Projects e hitos; la capacitación técnica en VR se cubre en Gestión de RR. HH. (6.2.4). |
| **GP 2.6:** *"Administrar la configuración"* | **Se aplica** | Los informes de avance, el historial de cambios en la wiki y las líneas base congeladas en H1, H2, H3a y H6 quedan bajo control de versiones. |
| **GP 2.7:** *"Identificar e involucrar a los interesados"* | **Se aplica** | Involucra a la Universidad (y al docente/monitor en el escenario de licitación) en las revisiones de hitos H1, H3a, H5 y H6. |
| **GP 2.8:** *"Monitorear y controlar los procesos"* | **Se aplica** | Se verifica en cada hito que las revisiones de avance y el cierre de acciones correctivas se ejecuten conforme a lo planificado. |
| **GP 2.9:** *"Evaluar adhesión objetivamente"* | **Se aplica** | Se ejecuta mediante revisión cruzada entre integrantes y listas de chequeo de Aseguramiento de la calidad (6.3.8) antes de cerrar cada hito. |
| **GP 2.10:** *"Revisar el estado con la alta gerencia"* | **Se aplica** | Se presenta el informe de estado por hito ante la gerencia de la consultora y el comité evaluador de la Universidad. |
| **GG 3:** *"Institucionalizar un proceso definido"* (GP 3.1 *"Establecer un proceso definido"*, GP 3.2 *"Recolectar información para mejoras"*) | **No se aplica** | Requiere un conjunto de procesos estándar y repositorio de activos organizacionales fuera del alcance de un proyecto único de 12 meses. |

## 4. Narrativa de implementación consolidada

Una vez caracterizado el proceso, redacte aquí una única narrativa que **integre absolutamente todas las cláusulas normativas seleccionadas** (ISO y CMMI, de todos los procesos), a modo de historia con un ejemplo práctico de implementación — de la misma forma en que se hizo en [[02a-Tailoring-Normativo-Requisitos]] y en [[04a-Tailoring-Normativo-Planificacion-Proyecto]].

-
