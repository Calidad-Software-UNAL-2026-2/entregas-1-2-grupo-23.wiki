# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Identifique qué procesos del ciclo de vida del proyecto (caracterizados en [[03a-Mapa-Procesos-Caracterizacion]]) están involucrados en la gestión de calidad, riesgos y ruta crítica. Complete las tres tablas siguientes.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| **Suministro (6.1.2)** *(Estratégico)* | **Sí** (`RNF-01` a `RNF-12`) | Enmarca la respuesta al RFP (Request For Proposal) y el acuerdo contractual con la Universidad, donde quedan comprometidos los niveles de calidad, el cumplimiento normativo y la entrega final. |
| **Planificación del proyecto (6.3.1)** *(Estratégico)* | **Sí** (`RNF-01` a `RNF-12`, esp. `RNF-04` a `RNF-06`, `RNF-08`, `RNF-11`) | Traduce los RNF en actividades, recursos, visores de referencia, presupuesto y holguras del cronograma para poder cumplirlos y verificarlos. |
| **Evaluación y control del proyecto (6.3.2)** *(Estratégico)* | **Sí** (`RNF-01` a `RNF-12`) | Realiza revisiones técnicas en cada hito (H1–H6) comparando el avance y las métricas contra el plan para ordenar acciones correctivas si un RNF se desvía. |
| **Gestión de la calidad (6.2.5)** *(Estratégico)* | **Sí** (**Todos**: `RNF-01` a `RNF-12`) | Fija la política, los objetivos y los criterios de evaluación de calidad del proyecto a partir de los RNF y la corrección clínica (`RNF-12`), y ordena acciones correctivas y preventivas. |
| **Gestión de riesgos (6.3.4)** *(Estratégico)* | **Sí** (`RNF-01`, `RNF-04`, `RNF-07`, `RNF-08`, `RNF-09`, `RNF-10`, `RNF-12`) | Identifica, analiza y mitiga los riesgos cuyo impacto afecta directamente el cumplimiento de los RNF críticos (mareo < 72 FPS, escenarios no aprobados, Ley 1581, SUS < 80, accesibilidad y disponibilidad). |
| **Gestión de la infraestructura (6.2.2)** *(Apoyo)* | **Sí** (`RNF-04`, `RNF-05`, `RNF-06`, `RNF-08`, `RNF-10`) | Establece y mantiene los visores VR de referencia, estaciones de trabajo y entornos de prueba donde se miden los RNF de desempeño, escalabilidad y disponibilidad. |
| **Gestión de recursos humanos (6.2.4)** *(Apoyo)* | **Sí** (`RNF-01`, `RNF-04`, `RNF-12`) | Asigna perfiles especializados (médicos validadores, modeladores 3D, desarrolladores Unity/VR) indispensables para garantizar la corrección clínica y la fluidez gráfica. |
| **Gestión de la configuración (6.3.5)** *(Apoyo)* | **Sí** (`RNF-08`, `RNF-11`, `RNF-12`) | Controla versiones y líneas base de código, *builds* por visor, assets 3D y escenarios clínicos, impidiendo liberar escenarios sin aprobación vigente. |
| **Gestión de la información (6.3.6)** *(Apoyo)* | **Sí** (`RNF-09`, `RNF-11`) | Define controles de acceso, protección y versionado para los datos personales de estudiantes e instructores (Ley 1581 de 2012) y la documentación técnica/manuales. |
| **Medición (6.3.7)** *(Apoyo)* | **Sí** (**Todos los RNF medibles**: `RNF-01` a `RNF-10`, `RNF-12`) | Recolecta, analiza y reporta las métricas objetivas que exigen los RNF (FPS, tiempos de carga, puntaje SUS, disponibilidad y cobertura de pruebas). |
| **Aseguramiento de la calidad (6.3.8)** *(Apoyo)* | **Sí** (**Todos**: `RNF-01` a `RNF-12`) | Evalúa que los productos y procesos cumplan los estándares y criterios fijados por Gestión de la calidad antes de aprobar cada hito. |
| **Definición de necesidades y requisitos de los interesados (6.4.2)** *(Clave)* | **Sí** (`RNF-01` a `RNF-03`, `RNF-07` a `RNF-09`, `RNF-12`) | Captura las necesidades de los interesados que originan los RNF (sesiones sin fatiga ≤ 2 h, uso sin experiencia VR, accesibilidad, privacidad y aprobación clínica). |
| **Definición de requisitos de sistema/software (6.4.3)** *(Clave)* | **Sí** (**Todos**: `RNF-01` a `RNF-12`) | Especifica los 12 RNF con su característica ISO/IEC 25010, métrica y umbral de aceptación verificable, y establece la línea base en H1. |
| **Definición de la arquitectura (6.4.4)** *(Clave)* | **Sí** (`RNF-04`, `RNF-05`, `RNF-06`, `RNF-08`, `RNF-09`) | Define el contrato de contenido y el presupuesto de polígonos/texturas para sostener ≥ 72 FPS, los tiempos de carga y la arquitectura modular escalable. |
| **A1. Diseño clínico (6.4.5)** *(Clave - Rama A)* | **Sí** (`RNF-12`) | Diseña los guiones y escenarios de complicación con base en protocolos clínicos validados (`RI-05`), asegurando la corrección clínica desde el diseño. |
| **A2. Producción de contenido 3D (6.4.7)** *(Clave - Rama A)* | **Sí** (`RNF-04`, `RNF-05`, `RNF-06`, `RNF-12`) | Modela, anima y optimiza los assets 3D respetando el presupuesto de polígonos y texturas del contrato de contenido para garantizar ≥ 72 FPS y cargas rápidas. |
| **A3. Validación clínica del contenido (6.4.11)** *(Clave - Rama A)* | **Sí** (`RNF-12`) | Ejecuta la revisión por médicos especialistas para garantizar que el 100 % de los escenarios tenga aprobación clínica antes de liberarse en H3a. |
| **B1. Diseño del software (6.4.5)** *(Clave - Rama B)* | **Sí** (`RNF-01` a `RNF-11`) | Diseña las interfaces VR/web, el límite de sesión de 2 h, adaptaciones de accesibilidad, el motor determinista de protocolos y los controles de seguridad. |
| **B2. Construcción del software (6.4.7)** *(Clave - Rama B)* | **Sí** (`RNF-01` a `RNF-11`) | Implementa los módulos (`MOD-01` a `MOD-07`), las optimizaciones de rendimiento en Unity, el cifrado/roles y los ajustes de usabilidad tras el piloto. |
| **Integración (6.4.8)** *(Clave)* | **Sí** (`RNF-04`, `RNF-05`, `RNF-06`, `RNF-08`, `RNF-12`) | Une el contenido clínicamente aprobado (H3a) con el motor y la plataforma (H3b), verificando que la integración no degrade el desempeño ni las interfaces. |
| **Verificación (6.4.9)** *(Clave)* | **Sí** (`RNF-03`, `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-09`, `RNF-10`, `RNF-12`) | Ejecuta las pruebas técnicas de todos los RNF medibles (≥ 72 FPS, carga < 5 s y ≤ 2 s, límite 2 h, disponibilidad ≥ 95 %, seguridad y 100 % coincidencia clínica). |
| **Validación con usuarios (6.4.11)** *(Clave)* | **Sí** (`RNF-01`, `RNF-02`, `RNF-07`) | Ejecuta el piloto con estudiantes, instructores y administradores de la Universidad para medir el cuestionario SUS ≥ 80, la curva de aprendizaje y las adaptaciones. |
| **Transición (6.4.10)** *(Clave)* | **Sí** (`RNF-08`, `RNF-09`, `RNF-10`, `RNF-11`) | Despliega en producción en la infraestructura de la Universidad, capacita usuarios clave y entrega los manuales y el **plan de mantenimiento** (`RNF-11`). |

### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
| **Suministro (6.1.2)** *(Estratégico)* | **Sí** (`RSG-01`, `RSG-13`, `RSG-20`) | Formaliza cláusulas contractuales sobre disponibilidad de médicos validadores (`RSG-01`), exclusiones/control de cambios de alcance (`RSG-13`) y entrega de visores/servidores por la Universidad (`RSG-20`). |
| **Planificación del proyecto (6.3.1)** *(Estratégico)* | **Sí** (`RSG-07`, `RSG-14`, **todos los Altos y Medios**) | Define el cronograma con holguras para la Rama A (`RSG-07`), combina Planning Poker, FPA y PERT para no subestimar el 3D (`RSG-14`) y asigna reservas de contingencia y gestión según el perfil de riesgos. |
| **Evaluación y control del proyecto (6.3.2)** *(Estratégico)* | **Sí** (`RSG-07`, **todos los riesgos en seguimiento**) | Monitorea el avance semanal de las dos ramas para evitar bloqueos en integración (`RSG-07`) y revisa el estado de todo el registro de riesgos en cada hito (H1–H6). |
| **Gestión de la calidad (6.2.5)** *(Estratégico)* | **Sí** (`RSG-02`, `RSG-05`, `RSG-11`, `RSG-16`, `RSG-17`, `RSG-18`) | Fija criterios y políticas preventivas frente a riesgos que comprometen la calidad clínica, la seguridad del usuario (mareo), la usabilidad y la verificabilidad de requisitos. |
| **Gestión de riesgos (6.3.4)** *(Estratégico)* | **Sí** (**Todos**: `RSG-01` a `RSG-20`) | Proceso central que planifica, identifica, analiza cualitativamente (P × I), trata (evitar, mitigar, transferir, aceptar), define disparadores y monitorea los 20 riesgos del proyecto. |
| **Gestión de la infraestructura (6.2.2)** *(Apoyo)* | **Sí** (`RSG-06`, `RSG-19`, `RSG-20`) | Fija visores de referencia y versiones de SDK (`RSG-06`), evalúa el impacto de licenciamiento de Unity/herramientas 3D (`RSG-19`) y previene/respalda la falta de visores o servidores del cliente (`RSG-20`). |
| **Gestión de recursos humanos (6.2.4)** *(Apoyo)* | **Sí** (`RSG-01`, `RSG-08`) | Gestiona la asignación y respaldo de médicos validadores (`RSG-01`) y mitiga la escasez/rotación de modeladores 3D y desarrolladores Unity/VR mediante formación y subcontratación (`RSG-08`). |
| **Gestión de la configuración (6.3.5)** *(Apoyo)* | **Sí** (`RSG-02`, `RSG-13`, `RSG-15`) | Congela líneas base (H1, H2, H3a, H6) para evitar liberar escenarios no aprobados (`RSG-02`), controla solicitudes de cambio de alcance (`RSG-13`) y usa Git LFS/SemVer para evitar pérdida de assets (`RSG-15`). |
| **Gestión de la información (6.3.6)** *(Apoyo)* | **Sí** (`RSG-10`) | Implementa controles de privacidad, minimización de datos y cumplimiento de la Ley 1581 de 2012 para evitar exposición legal o accesos no autorizados (`RSG-10`). |
| **Medición (6.3.7)** *(Apoyo)* | **Sí** (`RSG-05`, **disparadores de todos los riesgos**) | Aporta las mediciones periódicas de FPS en el visor más débil (`RSG-05`) y los indicadores objetivos que activan los disparadores (*triggers*) de los planes de contingencia. |
| **Aseguramiento de la calidad (6.3.8)** *(Apoyo)* | **Sí** (**Transversal**, esp. `RSG-02`, `RSG-15`) | Evalúa objetivamente mediante revisiones cruzadas que los procesos (incluido el de gestión de riesgos) y los productos cumplan lo definido antes de cada hito. |
| **Definición de necesidades y requisitos de los interesados (6.4.2)** *(Clave)* | **Indirecto** (`RSG-01`, `RSG-12`, `RSG-13`, `RSG-17`) | Alinea expectativas de los actores desde el inicio para reducir ambigüedades de alcance, disponibilidad de validadores/piloto y criterios de accesibilidad. |
| **Definición de requisitos de sistema/software (6.4.3)** *(Clave)* | **Sí** (`RSG-13`, `RSG-16`, `RSG-17`) | Acuerda criterios claros de accesibilidad (`RSG-17`), congela la línea base en H1 para contener ampliaciones (`RSG-13`) y define requisitos verificables. |
| **Definición de la arquitectura (6.4.4)** *(Clave)* | **Sí** (`RSG-04`, `RSG-06`, `RSG-09`) | Realiza revisión conjunta y prueba vertical antes de H2 para estabilizar el contrato de contenido (`RSG-04`), aísla SDK de visores (`RSG-06`) y abstrae la autenticación institucional (`RSG-09`). |
| **A1. Diseño clínico (6.4.5)** *(Clave - Rama A)* | **Sí** (`RSG-01`, `RSG-03`) | Acuerda fuente única de protocolo por procedimiento (`RI-05`) y validador titular/suplente en H1 para evitar desacuerdos entre especialistas (`RSG-03`) y bloqueos por disponibilidad (`RSG-01`). |
| **A2. Producción de contenido 3D (6.4.7)** *(Clave - Rama A)* | **Sí** (`RSG-05`, `RSG-07`, `RSG-14`, `RSG-15`) | Trabaja por lotes y prototipa temprano escenas pesadas (hemorragia) para sostener 72 FPS (`RSG-05`), recalibra estimaciones tras P1 (`RSG-14`) y versiona en Git LFS (`RSG-15`). |
| **A3. Validación clínica del contenido (6.4.11)** *(Clave - Rama A)* | **Sí** (`RSG-01`, `RSG-02`, `RSG-03`) | Ejecuta la validación por lotes con médicos titulares/suplentes (`RSG-01`) y aplica `RF-19` para impedir la liberación de escenarios incorrectos o modificados sin re-aprobar (`RSG-02`). |
| **B1. Diseño del software (6.4.5)** *(Clave - Rama B)* | **Sí** (`RSG-05`, `RSG-06`, `RSG-09`, `RSG-16`) | Diseña perfiles de calidad/LOD (`RSG-05`), capa de abstracción por visor (`RSG-06`), interfaz sustituible de autenticación (`RSG-09`) y generador con semilla para pruebas repetibles (`RSG-16`). |
| **B2. Construcción del software (6.4.7)** *(Clave - Rama B)* | **Sí** (`RSG-05`, `RSG-07`, `RSG-10`, `RSG-11`) | Implementa optimizaciones de renderizado (`RSG-05`), trabaja con contenido de prueba para no depender de Rama A (`RSG-07`), aplica cifrado/roles (`RSG-10`) y ejecuta ajustes de usabilidad (`RSG-11`). |
| **Integración (6.4.8)** *(Clave)* | **Sí** (`RSG-04`, `RSG-07`) | Recibe las dos ramas en H3a/H3b; un atraso de la Rama A (`RSG-07`) o un cambio en el contrato de contenido (`RSG-04`) impacta directamente este punto de unión. |
| **Verificación (6.4.9)** *(Clave)* | **Sí** (`RSG-02`, `RSG-05`, `RSG-10`, `RSG-16`, `RSG-18`) | Comprueba el 100 % de casos clínicos (`RSG-02`) con modo determinista (`RSG-16`), mide FPS (`RSG-05`), ejecuta pruebas de seguridad (`RSG-10`) y pruebas de carga para disponibilidad ≥ 95 % (`RSG-18`). |
| **Validación con usuarios (6.4.11)** *(Clave)* | **Sí** (`RSG-11`, `RSG-12`, `RSG-20`) | Programa y ejecuta el piloto con la Universidad (`RSG-12`) usando visores/servidores acordados (`RSG-20`) para verificar el cumplimiento de SUS ≥ 80 (`RSG-11`). |
| **Transición (6.4.10)** *(Clave)* | **Sí** (`RSG-18`, `RSG-20`) | Despliega en la infraestructura de la Universidad (`RSG-20`) y, como contingencia de `RSG-18`, puede repetir pruebas de carga en el entorno de producción durante la transición. |

### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| **Suministro (6.1.2)** *(Estratégico)* | **Sí** (`ACT-01`, `ACT-54`) | Inicia la ruta crítica con la negociación y firma del contrato (`ACT-01`) y participa en el cierre y acta de entrega final (`ACT-54`). |
| **Planificación del proyecto (6.3.1)** *(Estratégico)* | **Sí (Transversal)** (`ACT-02`, y define PERT/CPM de las 26 actividades críticas) | Establece el cronograma, aplica PERT y CPM para identificar las **26 actividades de holgura cero**, serializa los lotes P1–P5 y asigna la reserva de contingencia de 4,4 semanas. |
| **Evaluación y control del proyecto (6.3.2)** *(Estratégico)* | **Sí (Transversal)** (`ACT-56`, control de hitos H1–H6) | Monitorea semanalmente las actividades de holgura cero (Rama A) y la ruta casi crítica (Rama B, con 3 días de holgura) para evitar que cualquier desvío comprima la entrega. |
| **Gestión de la calidad (6.2.5)** *(Estratégico)* | **No directamente** (`ACT-57` es continua) | No tiene tareas en la ruta crítica, aunque los criterios de calidad que fija condicionan la aprobación de las puertas H1–H6 y posibles retrabajos. |
| **Gestión de riesgos (6.3.4)** *(Estratégico)* | **No directamente** (`ACT-55` es continua) | No tiene tareas críticas en el CPM, pero sustenta la reserva de contingencia del cronograma (4,4 sem) y gestiona los riesgos que amenazan la ruta crítica (`RSG-01`, `RSG-07`, `RSG-14`). |
| **Gestión de la infraestructura (6.2.2)** *(Apoyo)* | **No directamente** | Habilita los visores de referencia, estaciones 3D y entornos de prueba antes de iniciar las actividades críticas de producción, verificación y piloto. |
| **Gestión de recursos humanos (6.2.4)** *(Apoyo)* | **No directamente (condiciona la ruta)** | La disponibilidad de los 3 artistas 3D (serialización de P1 a P5) y de los médicos validadores determina la duración de la Rama A en la ruta crítica. |
| **Gestión de la configuración (6.3.5)** *(Apoyo)* | **No directamente** (`ACT-57` es continua) | Acompaña de forma continua congelando las líneas base en los hitos críticos (H1, H2, H3a y H6). |
| **Gestión de la información (6.3.6)** *(Apoyo)* | **No** | Opera como soporte documental y de protección de datos sin actividades en la ruta crítica. |
| **Medición (6.3.7)** *(Apoyo)* | **No directamente** | Suministra los datos de desempeño (FPS, tiempos de carga, SUS) necesarios para cerrar las actividades críticas de verificación y validación. |
| **Aseguramiento de la calidad (6.3.8)** *(Apoyo)* | **No directamente** (`ACT-57` es continua) | Revisa los entregables antes de cada hito de la ruta crítica sin constituir una actividad separada de holgura cero. |
| **Definición de necesidades y requisitos de los interesados (6.4.2)** *(Clave)* | **Sí** (`ACT-03`) | Forma parte del tramo común inicial de la ruta crítica al confirmar las necesidades de negocio e interesados antes de especificar requisitos. |
| **Definición de requisitos de sistema/software (6.4.3)** *(Clave)* | **Sí** (`ACT-04`) | Especifica y congela la línea base de requisitos en H1; al ser secuencial al inicio, tiene holgura cero. |
| **Definición de la arquitectura (6.4.4)** *(Clave)* | **Sí** (`ACT-05`, `ACT-06`) | Define la arquitectura con prueba vertical (`ACT-05`) y el contrato de contenido (`ACT-06`) hasta H2; sin H2 no pueden arrancar las ramas paralelas. |
| **A1. Diseño clínico (6.4.5)** *(Clave - Rama A)* | **Sí** (`ACT-08`) | El guion clínico del procedimiento P1 (`ACT-08`) está en la ruta crítica porque habilita el inicio de la producción 3D en Rama A. |
| **A2. Producción de contenido 3D (6.4.7)** *(Clave - Rama A)* | **Sí** (`ACT-11`, `ACT-15`, `ACT-17`, `ACT-19`, `ACT-21`, `ACT-23`, `ACT-25`) | Concentra el núcleo de la ruta crítica: instrumental común (`ACT-11`), producción 3D serializada de los 5 procedimientos (`P1` a `P5`) y optimización/empaquetado a 72 FPS (`ACT-25`). |
| **A3. Validación clínica del contenido (6.4.11)** *(Clave - Rama A)* | **Sí** (`ACT-26`) | La validación clínica del último lote P5 y de las tres complicaciones (`ACT-26`) cierra H3a con holgura cero y da paso a Integración. |
| **B1. Diseño del software (6.4.5)** *(Clave - Rama B)* | **No (casi crítica, 3 días de holgura)** (`ACT-27`) | No pertenece a la ruta crítica, pero `ACT-27` (diseño del software) tiene solo 3 días de holgura; cualquier atraso mayor la vuelve crítica. |
| **B2. Construcción del software (6.4.7)** *(Clave - Rama B)* | **No en base (casi crítica, 3 días de holgura)** (`ACT-29`, `ACT-31`, `ACT-38`, `ACT-40`; **sí** si `ACT-49` requiere ajustes) | La Rama B termina en H3b con 3 días de holgura antes de H3a; además, participa en la retroalimentación de ajustes tras el piloto (`ACT-49`). |
| **Integración (6.4.8)** *(Clave)* | **Sí** (`ACT-41`) | Une los 5 procedimientos validados con el motor y la plataforma (`ACT-41`) en el tramo común final, con holgura cero. |
| **Verificación (6.4.9)** *(Clave)* | **Sí** (`ACT-42`, `ACT-43`, `ACT-45`, `ACT-46`) | Ejecuta plan/casos de prueba (`ACT-42`), pruebas funcionales (`ACT-43`), pruebas de seguridad/carga/disponibilidad (`ACT-45`) e informe/matriz de trazabilidad (`ACT-46`) hasta H4. |
| **Validación con usuarios (6.4.11)** *(Clave)* | **Sí** (`ACT-47`, `ACT-48`, `ACT-49`) | Prepara el piloto (`ACT-47`), lo ejecuta y analiza el SUS (`ACT-48`) y realiza ajustes de usabilidad (`ACT-49`) para obtener la aceptación del cliente en H5. |
| **Transición (6.4.10)** *(Clave)* | **Sí** (`ACT-50`, `ACT-51`, `ACT-53`, `ACT-54`) | Despliega en la Universidad (`ACT-50`), entrega manuales (`ACT-51`), capacita administradores/instructores (`ACT-53`) y cierra con el acta de entrega final (`ACT-54`) en H6. |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

A partir de las tres tablas anteriores se ordenan los procesos por número de afectaciones (principio de Pareto) y se seleccionan tres que podrían representar la causa raíz de un posible fallo de calidad, cronograma o riesgo.

| # | Proceso del ciclo de vida | Tipo | RNF (/12) | Riesgos (/20) | Act. Críticas (/26) | Total afectaciones | % del total | % acumulado |
|---|---|---|---|---|---|---|---|---|
| 1 | **Evaluación y control del proyecto (6.3.2)** | Estratégico | 12 | 20 | 0 | **32** | 9,7 % | 9,7 % |
| 2 | **Planificación del proyecto (6.3.1)** | Estratégico | 12 | 19 | 0 | **31** | 9,4 % | 19,1 % |
| 3 | **Medición (6.3.7)** | Apoyo | 11 | 20 | 0 | **31** | 9,4 % | 28,6 % |
| 4 | **Gestión de riesgos (6.3.4)** | Estratégico | 7 | 20 | 0 | **27** | 8,2 % | 36,8 % |
| 5 | **Gestión de la calidad (6.2.5)** | Estratégico | 12 | 6 | 0 | **18** | 5,5 % | 42,2 % |
| 6 | **Verificación (6.4.9)** | Clave | 9 | 5 | 4 | **18** | 5,5 % | 47,7 % |
| 7 | **Suministro (6.1.2)** | Estratégico | 12 | 3 | 2 | **17** | 5,2 % | 52,9 % |
| 8 | **Def. requisitos de sistema/software (6.4.3)** | Clave | 12 | 3 | 1 | **16** | 4,9 % | 57,8 % |
| 9 | **B1. Diseño del software (6.4.5)** | Clave (Rama B) | 11 | 4 | 0 | **15** | 4,6 % | 62,3 % |
| 10 | **B2. Construcción del software (6.4.7)** | Clave (Rama B) | 11 | 4 | 0 | **15** | 4,6 % | 66,9 % |
| 11 | **A2. Producción de contenido 3D (6.4.7)** | Clave (Rama A) | 4 | 4 | 7 | **15** | 4,6 % | 71,4 % |
| 12 | **Aseguramiento de la calidad (6.3.8)** | Apoyo | 12 | 2 | 0 | **14** | 4,3 % | 75,7 % |
| 13 | **Def. necesidades y req. de interesados (6.4.2)** | Clave | 7 | 4 | 1 | **12** | 3,6 % | **79,3 %** |
| 14 | **Definición de la arquitectura (6.4.4)** | Clave | 5 | 3 | 2 | **10** | 3,0 % | **82,4 %** |
| 15 | **Transición (6.4.10)** | Clave | 4 | 2 | 4 | **10** | 3,0 % | 85,4 % |
| 16 | **Validación con usuarios (6.4.11)** | Clave | 3 | 3 | 3 | **9** | 2,7 % | 88,1 % |
| 17 | **Gestión de la infraestructura (6.2.2)** | Apoyo | 5 | 3 | 0 | **8** | 2,4 % | 90,6 % |
| 18 | **Integración (6.4.8)** | Clave | 5 | 2 | 1 | **8** | 2,4 % | 93,0 % |
| 19 | **Gestión de la configuración (6.3.5)** | Apoyo | 3 | 3 | 0 | **6** | 1,8 % | 94,8 % |
| 20 | **Gestión de recursos humanos (6.2.4)** | Apoyo | 3 | 2 | 0 | **5** | 1,5 % | 96,4 % |
| 21 | **A3. Validación clínica del contenido (6.4.11)** | Clave (Rama A) | 1 | 3 | 1 | **5** | 1,5 % | 97,9 % |
| 22 | **A1. Diseño clínico (6.4.5)** | Clave (Rama A) | 1 | 2 | 1 | **4** | 1,2 % | 99,1 % |
| 23 | **Gestión de la información (6.3.6)** | Apoyo | 2 | 1 | 0 | **3** | 0,9 % | 100,0 % |
| **Total acumulado** | | | **164** | **138** | **27\*** | **329** | **100 %** | |

\* Son 27 asignaciones para 26 actividades críticas: ACT-54 (acta de entrega final) se cuenta tanto en Suministro como en Transición. El total de 329 suma las tres columnas tal como están.

**Comportamiento de la curva 80/20:** los primeros **13 procesos (56,5 %)** acumulan el **79,3 %** de las afectaciones (y con el puesto 14 se llega al **82,4 %**). No se cumple una concentración extrema en 4 o 5 procesos porque los procesos estratégicos y de apoyo actúan transversalmente sobre casi todos los RNF y riesgos.

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| **Evaluación y control del proyecto (6.3.2)** | **Calidad / Riesgos / Ruta crítica** *(transversal)* | Ocupa el **#1 del análisis de Pareto** (32 afectaciones: 12 RNF, 20 riesgos en seguimiento y control transversal de los hitos H1–H6). Al trabajar con dos ramas paralelas (contenido clínico-3D y software) donde la Rama B queda a solo 3 días de la ruta crítica, una falla en este proceso sería la **causa raíz** de detectar tarde los desvíos en las puertas H1–H6, bloquear la integración en H3a/H3b y no activar a tiempo las acciones correctivas ni los planes de contingencia. |
| **Medición (6.3.7)** | **Calidad / Riesgos** *(y soporte a ruta crítica)* | Ocupa el **#3 del ranking global** (31 afectaciones: 11 RNF medibles y el monitoreo de los disparadores de los 20 riesgos). Casi todos los requisitos de calidad de SurgicalSim tienen umbrales cuantitativos (≥ 72 FPS, carga < 5 s y ≤ 2 s, SUS ≥ 80, disponibilidad ≥ 95 %) y cada riesgo depende de un disparador medible. Sin un proceso formal de medición, es imposible comprobar objetivamente el cumplimiento de los RNF ni activar a tiempo las contingencias, y tampoco se podrían cerrar las actividades críticas de Verificación y Validación. |
| **Verificación (6.4.9)** | **Calidad / Riesgos / Ruta crítica** | Ocupa el **#6 del ranking global** (18 afectaciones) y es el **#1 entre los procesos clave/misionales que impactan simultáneamente los tres frentes**: 9 RNF medibles, 5 riesgos (`RSG-02`, `RSG-05`, `RSG-10`, `RSG-16`, `RSG-18`) y 4 actividades de ruta crítica con holgura cero (`ACT-42`, `ACT-43`, `ACT-45`, `ACT-46` hasta H4). Funciona como la puerta técnica obligatoria antes del piloto con usuarios (H5): si falla, pueden liberarse defectos graves (mareo por caídas < 72 FPS, fallos de seguridad o incumplimiento de protocolos clínicos) que invalidarían la validación y retrasarían directamente la entrega. |

### Nota sobre por qué no se eligen 6.3.4, 6.3.1 ni 6.2.5

Aunque en el conteo de Pareto **Planificación del proyecto (6.3.1)** (#2, con 31 afectaciones) y **Gestión de riesgos (6.3.4)** (#4, con 27 afectaciones) aparecen entre los primeros lugares, **se excluyen de la selección del Paso 7** porque ambos ya cuentan con su ejercicio completo de *tailoring* normativo (ISO/IEC/IEEE 12207:2017 y CMMI, con citas textuales y narrativa de implementación):

* **Gestión de riesgos (6.3.4)** se desarrolló íntegramente en el **Paso 5** (`05a-Intro-Gestion-Riesgos`).
* **Planificación del proyecto (6.3.1)** se desarrolló en el **Paso 6** (`06a-Intro-Estimacion`) y el Paso 4.

**Gestión de la calidad (6.2.5)** ocupa el #5 con 18 afectaciones, empatada con Verificación (#6). Se elige Verificación por tres razones: es el único de los dos con actividades de la ruta crítica (4, con holgura cero), no solo con RNF y riesgos; es el proceso que ejecuta los criterios de calidad antes de H4, de modo que un fallo allí es una causa directa de defectos que llegan al piloto; y 6.2.5 queda cubierta por el plan de calidad de la Entrega 2 (objetivos de calidad, medidas de producto y de uso, KPI de proceso y ciclo de mejora), que cumple las actividades de planificar y evaluar la gestión de la calidad y de tomar acciones correctivas y preventivas.
