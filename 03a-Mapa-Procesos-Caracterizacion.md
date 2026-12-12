# Paso 3 — Mapa de Procesos y Modelo de Ciclo de Vida

## 1. Qué se hace aquí y qué se hace en GitHub Actions

Esta página caracteriza el **mapa de procesos completo** del proyecto SurgicalSim: procesos **estratégicos**, **de apoyo** y **clave/misionales**.

El workflow de GitHub Actions `.github/workflows/mapa-procesos-paralelo.yml`, que genera `docs/mapa-procesos.md`, **solo representa los procesos clave/misionales**. Los procesos estratégicos y de apoyo se caracterizan únicamente en esta página.

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí |
| De apoyo | Solo aquí |
| Clave / misional | Aquí **y** en `docs/mapa-procesos.md` (vía el workflow paralelo de Actions) |

> La definición formal del modelo de ciclo de vida (orden, relación entre procesos y justificación) no se hace en esta página: está en [[04c-Modelo-Ciclo-Vida]].

## 2. Selección y tailoring de procesos

### 2.1 Criterios de selección

La ISO/IEC/IEEE 12207:2017 define 30 procesos en cuatro grupos: acuerdo (6.1), habilitación organizacional (6.2), gestión técnica (6.3) y técnicos (6.4). La norma no exige aplicarlos todos: pide adaptarlos al proyecto. El equipo usó cuatro criterios para decidir cuáles incluir:

1. **Nuestro rol en la licitación.** Somos la consultora que responde al RFP de la Universidad Nacional de Medicina, es decir, el **proveedor**. Por eso aplica el proceso de Suministro y no el de Adquisición, que ejecuta el cliente.
2. **Duración y naturaleza del proyecto.** Es un único proyecto de desarrollo de 12 meses. Los procesos que solo tienen sentido para una organización con varios proyectos (portafolio, gestión del modelo de ciclo de vida a nivel organizacional) no se incluyen.
3. **Características del dominio.** Un simulador quirúrgico en realidad virtual tiene dos tipos de trabajo muy distintos: el **contenido clínico y 3D** (procedimientos, anatomía, instrumental y complicaciones, validados por médicos) y el **software** (motor de simulación en Unity y plataforma de gestión). Esto exige procesos técnicos que se instancian por separado para cada tipo de elemento, y procesos de apoyo específicos (por ejemplo, infraestructura de visores VR de referencia).
4. **Requisitos ya especificados en el Paso 2.** Varios requisitos no funcionales son medibles (SUS ≥ 80, ≥ 72 FPS, carga < 5 s y ≤ 2 s, disponibilidad ≥ 95 %, sesiones ≤ 2 h) y la extensión del Paso 1 exige corrección clínica del 100 % (RNF-12). Esto justifica incluir explícitamente Medición, Verificación y Validación.

> **Nota sobre la versión de la norma.** Algunas diapositivas de clase muestran la estructura de la edición 2008 (por ejemplo, 6.4.1 como requisitos de las partes interesadas y los procesos específicos de software en la cláusula 7). La rúbrica pide la **ISO/IEC/IEEE 12207:2017**, así que toda esta página usa los nombres y numerales de esa edición: la cláusula 7 de 2008 desaparece y sus procesos quedan integrados en los procesos técnicos 6.4.

### 2.2 Resultado del tailoring (todos los procesos de la norma)

| Cláusula | Proceso ISO/IEC/IEEE 12207:2017 | ¿Se incluye? | Tipo en el mapa | Justificación |
|---|---|---|---|---|
| 6.1.1 | Adquisición | No | — | Lo ejecuta el cliente (Universidad Nacional de Medicina), no la consultora. |
| 6.1.2 | Suministro | **Sí** | Estratégico | Somos el proveedor: respondemos al RFP, establecemos el contrato (Paso 8) y entregamos el producto. |
| 6.2.1 | Gestión del modelo de ciclo de vida | No | — | Es un proceso organizacional. El modelo del proyecto se define una sola vez en [[04c-Modelo-Ciclo-Vida]], dentro de Planificación. |
| 6.2.2 | Gestión de la infraestructura | **Sí** | Apoyo | El proyecto depende de visores VR de referencia, equipos para Unity y modelado 3D, y servidores de la plataforma. |
| 6.2.3 | Gestión del portafolio | No | — | La consultora gestiona un único proyecto en el contexto de la entrega. |
| 6.2.4 | Gestión de recursos humanos | **Sí** | Apoyo | Se necesitan perfiles escasos y distintos entre sí: desarrolladores Unity/VR, modeladores 3D, médicos especialistas validadores. |
| 6.2.5 | Gestión de la calidad | **Sí** | Estratégico | Fija la política y los objetivos de calidad del proyecto, a partir de los RNF y del requisito de corrección clínica. |
| 6.2.6 | Gestión del conocimiento | No | — | Proceso organizacional de largo plazo; el conocimiento del proyecto se cubre con Gestión de la información. |
| 6.3.1 | Planificación del proyecto | **Sí** | Estratégico | Define alcance, EDT, ciclo de vida, cronograma y presupuesto (Pasos 4 y 6). |
| 6.3.2 | Evaluación y control del proyecto | **Sí** | Estratégico | Compara el avance real con el plan y ordena correcciones; es lo que permite cumplir los 12 meses. |
| 6.3.3 | Gestión de decisiones | No (absorbido) | — | Las decisiones se toman y registran dentro de Planificación y de Evaluación y control; no se crea un proceso aparte. |
| 6.3.4 | Gestión de riesgos | **Sí** | Estratégico | El dominio tiene riesgos altos (contenido clínico incorrecto, mareo por baja tasa de cuadros, disponibilidad de médicos). Se desarrolla en el Paso 5. |
| 6.3.5 | Gestión de la configuración | **Sí** | Apoyo | Controla versiones de código, *builds* por visor, assets 3D y escenarios clínicos aprobados. |
| 6.3.6 | Gestión de la información | **Sí** | Apoyo | Maneja la documentación del proyecto y la información de los usuarios, sujeta a la Ley 1581 de 2012. |
| 6.3.7 | Medición | **Sí** | Apoyo | Recolecta las métricas que exigen los RNF (SUS, FPS, tiempos de carga, disponibilidad) y las del avance del proyecto. |
| 6.3.8 | Aseguramiento de la calidad | **Sí** | Apoyo | Evalúa que productos y procesos cumplan lo definido por Gestión de la calidad. |
| 6.4.1 | Análisis del negocio o misión | No | — | El problema y el espacio de solución ya los definió el cliente en el RFP (modelo verbal). Su resultado se toma como entrada. |
| 6.4.2 | Definición de necesidades y requisitos de los interesados | **Sí** | Clave | Paso 2: actores, necesidades de negocio e interesados. |
| 6.4.3 | Definición de requisitos de sistema/software | **Sí** | Clave | Paso 2: 33 RF, 12 RNF y requisitos de interfaz. |
| 6.4.4 | Definición de la arquitectura | **Sí** | Clave | Define la frontera entre contenido y motor; es lo que permite trabajar las dos ramas en paralelo. |
| 6.4.5 | Definición del diseño | **Sí** (×2) | Clave | Se instancia dos veces: diseño clínico del contenido (rama A) y diseño del software (rama B). |
| 6.4.6 | Análisis del sistema | No (absorbido) | — | Los análisis de desempeño (presupuesto de polígonos y de tiempo por cuadro) se hacen dentro de Arquitectura. |
| 6.4.7 | Implementación | **Sí** (×2) | Clave | Se instancia dos veces: producción de contenido 3D (rama A) y construcción del software (rama B). |
| 6.4.8 | Integración | **Sí** | Clave | Une el contenido validado con el motor y la plataforma. |
| 6.4.9 | Verificación | **Sí** | Clave | Comprueba los requisitos especificados, en especial los RNF medibles. |
| 6.4.10 | Transición | **Sí** | Clave | Despliega el simulador en la universidad y capacita a administradores e instructores. |
| 6.4.11 | Validación | **Sí** (×2) | Clave | Se instancia dos veces: validación clínica del contenido (rama A) y validación con usuarios (SUS). |
| 6.4.12 | Operación | No | — | La operación con los 500 estudiantes ocurre en el primer año de implementación, después del desarrollo. |
| 6.4.13 | Mantenimiento | No | — | Fuera del alcance contractual. Sí se entrega el **plan de mantenimiento** (RNF-11) dentro de Transición. |
| 6.4.14 | Disposición (retiro) | No | — | No aplica dentro de la vida del proyecto. |

**Resultado:** 20 de 30 procesos. Cinco estratégicos, seis de apoyo y nueve procesos clave de la norma; tres de los clave (Diseño, Implementación y Validación) se instancian dos veces, lo que da **12 procesos clave en el mapa**.

> **Adaptación razonada de la norma.** La ISO/IEC/IEEE 12207:2017 permite aplicar los procesos técnicos a cada elemento del sistema por separado. El equipo aprovecha esto para el dominio: el *contenido clínico-3D* y el *software* son elementos distintos, con especialistas distintos y criterios de aceptación distintos. Por eso Diseño, Implementación y Validación aparecen una vez en cada rama. La norma no habla de "ramas"; esa es una decisión del equipo para representar el trabajo simultáneo.

## 3. Molde de caracterización

Cada proceso se caracteriza con el molde del curso: tipo, justificación, entradas, actividades, salidas y recursos. Las actividades siguen las que define la norma para cada proceso.

### 3.1 Procesos estratégicos

### Proceso: Suministro (6.1.2)

- **Tipo:** Estratégico
- **Justificación de la selección:** La consultora es el proveedor que responde a la licitación. Este proceso es el que enmarca todo el proyecto y conecta con el contrato del Paso 8.
- **Entradas:** RFP / modelo verbal de SurgicalSim; condiciones de la licitación; capacidades de la consultora.
- **Actividades:** Preparar la respuesta a la licitación; responder a la solicitud con la propuesta (PMP); establecer y mantener el acuerdo con la Universidad; ejecutar el acuerdo; entregar el producto y dar soporte durante la garantía.
- **Salidas:** Propuesta técnica y económica; contrato firmado; actas de entrega y aceptación.
- **Recursos:** Equipo de la consultora (rol de gerencia); plantilla de contrato vista en clase; PMP (Paso 8).

### Proceso: Planificación del proyecto (6.3.1)

- **Tipo:** Estratégico
- **Justificación de la selección:** Traduce los requisitos en un plan ejecutable. Sin este proceso no existen alcance, EDT, ciclo de vida, cronograma ni presupuesto.
- **Entradas:** Línea base de requisitos (Paso 2); mapa de procesos (esta página); restricciones del RFP (12 meses, Unity, visores comunes).
- **Actividades:** Definir el proyecto (objetivos, restricciones, alcance, EDT y modelo de ciclo de vida); planificar la gestión técnica (estimación, cronograma, presupuesto, roles); activar el proyecto.
- **Salidas:** Declaración de alcance y EDT ([[04b-Declaracion-Alcance]]); modelo de ciclo de vida ([[04c-Modelo-Ciclo-Vida]]); cronograma y presupuesto (Paso 6).
- **Recursos:** GitHub (wiki, Issues, Milestones, Project); hoja de cálculo para estimación; técnicas FPA, Planning Poker y PERT.

### Proceso: Evaluación y control del proyecto (6.3.2)

- **Tipo:** Estratégico
- **Justificación de la selección:** Con dos ramas que avanzan al mismo tiempo, el riesgo principal de cronograma es que una rama se atrase y bloquee la integración. Este proceso detecta esas desviaciones a tiempo.
- **Entradas:** Plan del proyecto (cronograma, presupuesto, hitos); mediciones de avance; estado de los riesgos.
- **Actividades:** Planificar la evaluación y el control; evaluar el avance de cada rama contra el plan (revisiones técnicas en cada hito); controlar el proyecto con acciones correctivas y replanificación cuando haga falta.
- **Salidas:** Informes de avance por hito; acciones correctivas; solicitudes de cambio al plan.
- **Recursos:** Vista *Roadmap* del GitHub Project; Milestones; reuniones de seguimiento.

### Proceso: Gestión de la calidad (6.2.5)

- **Tipo:** Estratégico
- **Justificación de la selección:** En un simulador de formación médica, un defecto de calidad no es solo un error técnico: puede enseñar una conducta clínica equivocada. Este proceso fija los objetivos de calidad que guían a todos los demás.
- **Entradas:** RNF-01 a RNF-12; requisito de calidad de la extensión (RNF-12, corrección clínica); normativa aplicable.
- **Actividades:** Planificar la gestión de la calidad (política, objetivos y criterios de evaluación); evaluar la gestión de la calidad con los resultados del aseguramiento; ejecutar acciones correctivas y preventivas.
- **Salidas:** Objetivos y criterios de calidad del proyecto; informes de evaluación de calidad; acciones correctivas/preventivas.
- **Recursos:** ISO/IEC 25010 (características de calidad); escala SUS; resultados de Aseguramiento de la calidad y Medición.

### Proceso: Gestión de riesgos (6.3.4)

- **Tipo:** Estratégico
- **Justificación de la selección:** El dominio concentra riesgos que pueden cambiar decisiones del proyecto: escenarios clínicos incorrectos, mareo por caídas de cuadros, poca disponibilidad de médicos validadores y fragmentación de visores. Se desarrolla en detalle en el Paso 5.
- **Entradas:** Alcance, EDT y cronograma; requisitos; lecciones de proyectos de simulación similares.
- **Actividades:** Planificar la gestión de riesgos; gestionar el perfil de riesgos; analizar riesgos (probabilidad × impacto); tratar riesgos; monitorear riesgos.
- **Salidas:** Registro de riesgos (Issues `[RSG-XX]` y vista *Registro de Riesgos*); planes de respuesta.
- **Recursos:** Formulario de riesgo en GitHub; matriz probabilidad × impacto; responsables asignados por riesgo.

### 3.2 Procesos de apoyo

### Proceso: Gestión de la infraestructura (6.2.2)

- **Tipo:** De apoyo
- **Justificación de la selección:** Los RNF de desempeño (RNF-04 a RNF-06) solo se pueden medir en visores concretos. El proyecto necesita definir y mantener visores de referencia, además de los equipos y servidores de desarrollo.
- **Entradas:** Requisitos de plataforma (visores autónomos y conectados a PC); requisitos de la plataforma de gestión; presupuesto.
- **Actividades:** Establecer la infraestructura (definir requisitos, identificar y adquirir visores de referencia, equipos con capacidad para Unity y modelado 3D, entornos de pruebas y servidores); mantener la infraestructura disponible durante el proyecto.
- **Salidas:** Inventario de visores de referencia; entornos de desarrollo, pruebas y producción disponibles.
- **Recursos:** Visores VR de referencia; estaciones de trabajo; servicios de nube o servidores institucionales.

### Proceso: Gestión de recursos humanos (6.2.4)

- **Tipo:** De apoyo
- **Justificación de la selección:** El proyecto mezcla perfiles que no son comunes en una consultora de software (modeladores 3D, médicos especialistas). Si un perfil falta, se detiene una rama completa.
- **Entradas:** EDT y cronograma; perfiles requeridos por cada rama.
- **Actividades:** Identificar las competencias necesarias; desarrollar competencias (por ejemplo, formación del equipo en desarrollo VR); adquirir y asignar a las personas.
- **Salidas:** Matriz de roles y responsabilidades; equipo asignado por rama; plan de formación.
- **Recursos:** Equipo de la consultora; red de médicos especialistas del grupo multidisciplinario (hospitales aliados).

### Proceso: Gestión de la configuración (6.3.5)

- **Tipo:** De apoyo
- **Justificación de la selección:** Hay que controlar versiones de código, *builds* para distintos visores, assets 3D y escenarios clínicos. Un escenario solo se puede liberar en la versión que aprobó el médico (RF-19), y eso exige control de configuración.
- **Entradas:** Elementos de configuración (código, assets, escenarios, documentos); solicitudes de cambio.
- **Actividades:** Planificar la gestión de la configuración; identificar los elementos de configuración y sus líneas base; controlar los cambios; controlar las liberaciones; registrar el estado de la configuración.
- **Salidas:** Líneas base (requisitos, arquitectura, contenido aprobado, *release*); historial de cambios; registro de liberaciones.
- **Recursos:** Git y GitHub (repositorio, wiki, Issues); almacenamiento de archivos grandes para assets 3D.

### Proceso: Gestión de la información (6.3.6)

- **Tipo:** De apoyo
- **Justificación de la selección:** El proyecto genera mucha documentación (requisitos, protocolos clínicos, manuales) y maneja datos personales de estudiantes e instructores, regulados por la Ley 1581 de 2012 (RNF-09).
- **Entradas:** Documentos del proyecto; datos de usuarios; política de privacidad.
- **Actividades:** Preparar la gestión de la información (qué se guarda, dónde, quién accede); ejecutar la gestión de la información (almacenar, mantener, proteger, distribuir y archivar).
- **Salidas:** Documentación organizada y versionada; clasificación de la información; registros de acceso.
- **Recursos:** Wiki del proyecto; normativa de protección de datos; controles de acceso.

### Proceso: Medición (6.3.7)

- **Tipo:** De apoyo
- **Justificación de la selección:** Casi todos los RNF tienen una métrica con umbral. Sin un proceso de medición no hay forma objetiva de decir si se cumplen.
- **Entradas:** Métricas y umbrales de los RNF; necesidades de información de gestión (avance, esfuerzo).
- **Actividades:** Preparar la medición (definir métricas, procedimientos y herramientas); ejecutar la medición (recolectar, analizar y reportar).
- **Salidas:** Informes de métricas (FPS, tiempos de carga, SUS, disponibilidad, avance).
- **Recursos:** Herramientas de *profiling* de Unity; cuestionario SUS; registros de la plataforma.

### Proceso: Aseguramiento de la calidad (6.3.8)

- **Tipo:** De apoyo
- **Justificación de la selección:** Revisa de forma independiente que productos y procesos cumplan los criterios definidos en Gestión de la calidad, antes de que lleguen al cliente.
- **Entradas:** Criterios de calidad; productos de cada proceso; procedimientos del proyecto.
- **Actividades:** Preparar el aseguramiento; evaluar productos; evaluar procesos; gestionar registros e informes de aseguramiento; tratar incidentes y problemas.
- **Salidas:** Informes de evaluación; registro de no conformidades; incidentes resueltos.
- **Recursos:** Listas de chequeo; revisión cruzada entre integrantes; Issues de GitHub.

### 3.3 Procesos clave / misionales

> Estos procesos, además de caracterizarse aquí, están representados en `docs/mapa-procesos.md` mediante el workflow **paralelo** de GitHub Actions. Los tres primeros son secuenciales y compartidos; luego se abren dos ramas simultáneas (**A: contenido clínico y 3D**, **B: software**); al final se unen en Integración y siguen secuencialmente hasta Transición.

#### Tramo común inicial

### Proceso: Definición de necesidades y requisitos de los interesados (6.4.2)

- **Tipo:** Clave
- **Justificación de la selección:** Todo el sistema depende de entender qué necesitan estudiantes, instructores, administradores y médicos validadores. Corresponde al Paso 2.
- **Entradas:** Modelo verbal (RFP); extensión del modelo verbal (complicaciones intraoperatorias, Paso 1); decisiones de la reunión del equipo sobre actores y necesidades.
- **Actividades:** Identificar a los interesados; definir sus necesidades; desarrollar el concepto de operación (cómo se usará el simulador en la formación); transformar las necesidades en requisitos de los interesados; analizarlos.
- **Salidas:** Actores, incluido el experto clínico validador que surge de la extensión ([[02b-Actores]]); necesidades de negocio ([[02c-Necesidades-Negocio]]); necesidades de los interesados ([[02d-Necesidades-Interesados]]).
- **Recursos:** BABOK v3; equipo de la consultora; grupo multidisciplinario del cliente (médicos y educadores).

### Proceso: Definición de requisitos de sistema/software (6.4.3)

- **Tipo:** Clave
- **Justificación de la selección:** Convierte las necesidades en requisitos verificables, que son la base de la estimación (FPA y Planning Poker) y de las pruebas.
- **Entradas:** Necesidades y requisitos de los interesados (proceso anterior).
- **Actividades:** Definir requisitos funcionales por módulo y no funcionales con métrica; definir requisitos de interfaz; analizar los requisitos (consistencia, viabilidad, verificabilidad); gestionarlos y establecer la línea base.
- **Salidas:** Línea base de requisitos: módulos MOD-01 a MOD-07 más MOD-00 Transversal, RF-01 a RF-33, RNF-01 a RNF-12 (Issues y vista *Registro de Requisitos*); requisitos de interfaz RI-01 a RI-05 ([[02e-Requisitos-Interfaz]]).
- **Recursos:** BABOK v3; ISO/IEC 25010; formularios de Issues de GitHub.

### Proceso: Definición de la arquitectura (6.4.4)

- **Tipo:** Clave
- **Justificación de la selección:** Es el proceso que hace posible el paralelismo. Define el **contrato de contenido**: el formato con el que los procedimientos, escenarios de complicación y modelos 3D se cargan en el motor. Así, la rama A produce contenido y la rama B construye el motor sin esperarse.
- **Entradas:** Línea base de requisitos; requisitos de desempeño (RNF-04 a RNF-06) y de escalabilidad (RNF-08); visores de referencia.
- **Actividades:** Preparar la definición de la arquitectura; desarrollar los puntos de vista (cliente VR, plataforma de gestión, contenido); modelar las arquitecturas candidatas; relacionar la arquitectura con el diseño; evaluar las candidatas y elegir una.
- **Salidas:** Documento de arquitectura (componentes: cliente VR en Unity, servicios de la plataforma, base de datos); contrato de contenido (formato de procedimientos y escenarios, presupuesto de polígonos y texturas por escena para sostener 72 FPS); interfaces externas definidas: visores y controladores VR (RI-01), Unity y herramientas 3D (RI-02), autenticación institucional (RI-03), base de datos de usuarios, sesiones y resultados (RI-04) y repositorio de protocolos clínicos (RI-05).
- **Recursos:** Unity; especificaciones de los visores de referencia; arquitecto de software.

#### Rama A — Contenido clínico y 3D

### Proceso: Diseño clínico de procedimientos y complicaciones (6.4.5, aplicado al contenido)

- **Tipo:** Clave
- **Justificación de la selección:** Cada procedimiento y cada complicación necesita un guion clínico antes de modelarse. Si el guion está mal, todo lo demás también.
- **Entradas:** Contrato de contenido (arquitectura); RF de catálogo, simulación, complicaciones y evaluación (MOD-02 a MOD-05); protocolos clínicos de referencia (RI-05).
- **Actividades:** Preparar el diseño de cada procedimiento; definir los pasos, decisiones, errores posibles (los que disparan avisos, RF-25) y métricas específicas de cada uno de los cinco procedimientos (RF-21), con sus umbrales iniciales de aprobación (RF-22); diseñar los escenarios de complicación (hemorragia, paro cardíaco, reacción adversa, RF-16) con su respuesta ante cada decisión del estudiante (RF-17) y su frecuencia según el nivel de experiencia (básico, clínico, interno, residente; RF-03 y RF-15); gestionar el diseño.
- **Salidas:** Guiones clínicos de los 5 procedimientos; especificación de escenarios de complicación; lista de assets 3D requeridos.
- **Recursos:** Médicos especialistas del grupo multidisciplinario; diseñador instruccional; protocolos clínicos.

### Proceso: Producción de contenido 3D (6.4.7, aplicado al contenido)

- **Tipo:** Clave
- **Justificación de la selección:** El modelo verbal exige herramientas de modelado 3D para entornos y objetos. Es el trabajo más largo de la rama A.
- **Entradas:** Guiones clínicos y lista de assets (proceso anterior); presupuesto de polígonos y texturas (contrato de contenido).
- **Actividades:** Preparar la producción; modelar el quirófano, la anatomía y el instrumental; animar las respuestas fisiológicas y las complicaciones; optimizar los assets para el presupuesto de desempeño; empaquetar cada procedimiento en el formato del contrato de contenido.
- **Salidas:** Paquetes de contenido por procedimiento (modelos, texturas, animaciones, escenarios), versionados.
- **Recursos:** Herramientas de modelado 3D (p. ej. Blender); modeladores 3D; referencias anatómicas.

### Proceso: Validación clínica del contenido (6.4.11, aplicado al contenido)

- **Tipo:** Clave
- **Justificación de la selección:** Es el control de la extensión del Paso 1: el 100 % de los escenarios debe tener aprobación clínica antes de liberarse (RF-19, RNF-12).
- **Entradas:** Paquetes de contenido (proceso anterior); protocolos clínicos; criterios de aprobación.
- **Actividades:** Preparar la validación (criterios y casos de prueba clínicos); ejecutar la revisión con médicos especialistas, con las mismas reglas que tendrá el sistema (RF-19): cada rechazo lleva comentario obligatorio, cada aprobación registra validador y fecha, y un escenario modificado vuelve a quedar pendiente; gestionar los resultados (aprobar o devolver al diseño clínico).
- **Salidas:** Contenido clínicamente aprobado (versión congelada en configuración); actas de aprobación; observaciones para corrección.
- **Recursos:** Médicos especialistas validadores; visor de referencia; casos de prueba clínicos.

#### Rama B — Software

### Proceso: Diseño del software (6.4.5, aplicado al software)

- **Tipo:** Clave
- **Justificación de la selección:** Detalla los módulos funcionales y el motor que reproducirá el contenido, a partir de la arquitectura.
- **Entradas:** Documento de arquitectura y contrato de contenido; RF-01 a RF-33; RNF.
- **Actividades:** Preparar el diseño; diseñar cada elemento (motor de simulación, interacción con controladores, motor de complicaciones, cálculo de métricas, retroalimentación, plataforma de usuarios, grupos y contenido, base de datos); evaluar alternativas (construir o reutilizar componentes de Unity); gestionar el diseño.
- **Salidas:** Especificación de diseño por módulo; modelo de datos; diseño de interfaces de usuario (cliente VR y panel web).
- **Recursos:** Unity; herramientas de modelado UML; desarrolladores senior.

### Proceso: Construcción del software (6.4.7, aplicado al software)

- **Tipo:** Clave
- **Justificación de la selección:** Produce el cliente VR y la plataforma de gestión.
- **Entradas:** Especificación de diseño (proceso anterior); contenido de prueba en el formato del contrato de contenido.
- **Actividades:** Preparar la implementación (entornos, estándares de código); implementar los módulos MOD-01 a MOD-07 y las pruebas unitarias; gestionar los resultados (registro de defectos y versiones).
- **Salidas:** Cliente VR compilado para los visores de referencia; plataforma de gestión desplegada en pruebas; pruebas unitarias.
- **Recursos:** Unity y SDK de los visores; lenguaje y *framework* del backend; repositorio Git; integración continua.

#### Tramo común final

### Proceso: Integración (6.4.8)

- **Tipo:** Clave
- **Justificación de la selección:** Es el punto de unión de las dos ramas: el contenido validado se carga en el motor y se conecta con la plataforma.
- **Entradas:** Contenido clínicamente aprobado (rama A); cliente VR y plataforma (rama B).
- **Actividades:** Preparar la integración (orden y procedimientos); integrar procedimiento por procedimiento; revisar las interfaces entre contenido, motor y plataforma; gestionar los resultados y anomalías.
- **Salidas:** Sistema integrado con los 5 procedimientos y sus complicaciones; registro de anomalías de integración.
- **Recursos:** Entorno de pruebas; visores de referencia; equipos de ambas ramas.

### Proceso: Verificación (6.4.9)

- **Tipo:** Clave
- **Justificación de la selección:** Confirma que el sistema cumple los requisitos especificados. Los RNF de desempeño son críticos en VR: una tasa baja de cuadros produce mareo.
- **Entradas:** Sistema integrado; línea base de requisitos; métricas y umbrales.
- **Actividades:** Preparar la verificación (plan y casos de prueba por RF y RNF); ejecutar las pruebas (funcionales, ≥ 72 FPS, carga < 5 s y ≤ 2 s, límite de 2 h, disponibilidad ≥ 95 %, seguridad y privacidad); gestionar los resultados (defectos devueltos a construcción o producción de contenido).
- **Salidas:** Informe de verificación; matriz de trazabilidad requisito–prueba; defectos corregidos.
- **Recursos:** Visores de referencia; herramientas de *profiling*; equipo de pruebas.

### Proceso: Validación con usuarios (6.4.11)

- **Tipo:** Clave
- **Justificación de la selección:** Comprueba que el simulador sirve a quienes lo van a usar, no solo que cumple la especificación. El RFP exige SUS ≥ 80 (RNF-01).
- **Entradas:** Sistema verificado; necesidades de los interesados; criterios de validación.
- **Actividades:** Preparar la validación (grupo piloto de estudiantes, instructores y administradores); ejecutar sesiones piloto y aplicar el cuestionario SUS; gestionar los resultados (ajustes de usabilidad).
- **Salidas:** Informe de validación con puntaje SUS; ajustes aprobados; aceptación del cliente.
- **Recursos:** Grupo piloto de la Universidad; visores; cuestionario SUS.

### Proceso: Transición (6.4.10)

- **Tipo:** Clave
- **Justificación de la selección:** Deja el simulador funcionando en la universidad y a sus usuarios preparados, lo que habilita la meta de capacitar a más de 500 estudiantes en el primer año.
- **Entradas:** Sistema validado y aceptado; plan de despliegue.
- **Actividades:** Preparar la transición (sitio, visores y servidores); instalar la plataforma y el cliente VR; cargar las cuentas iniciales; capacitar a administradores e instructores; entregar manuales y el plan de mantenimiento; gestionar los resultados de la transición.
- **Salidas:** SurgicalSim en producción; usuarios capacitados; manuales; plan de mantenimiento (RNF-11); acta de entrega final.
- **Recursos:** Infraestructura de la universidad; equipo de la consultora; material de capacitación.

## 4. Diagrama del mapa de procesos

El diagrama muestra los tres tipos de procesos en franjas. Los estratégicos (arriba) dirigen y controlan; los clave (centro) transforman las necesidades del cliente en el simulador desplegado; los de apoyo (abajo) dan recursos, control de versiones y métricas.

![Mapa de procesos de SurgicalSim](imagenes/mapa-procesos-surgicalsim.png)
