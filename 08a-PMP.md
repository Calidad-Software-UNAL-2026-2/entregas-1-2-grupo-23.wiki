# Plan de Gestión del Proyecto (PMP) — SurgicalSim

> Estructura de la ISO/IEC/IEEE 16326:2009, cláusula 5 (elementos del PMP). Cada sección resume cómo el proyecto cumple la norma y enlaza al detalle solo como referencia. Las brechas se declaran donde ocurren y se reúnen en la sección 10.

---

## Portada

| Campo | Valor |
|---|---|
| Nombre del proyecto | SurgicalSim: simulador de cirugía en realidad virtual |
| Documento | Plan de Gestión del Proyecto (PMP) |
| Identificador y versión | PMP-SurgicalSim v2.0, actualización de la Entrega 2 (plan de calidad). La línea base de la Entrega 1 es la v1.0 |
| Organización emisora | Consultora proveedora, Grupo 23 (curso de Calidad de Software, Universidad Nacional de Colombia, Sede Medellín, 2026-2) |
| Cliente | Universidad Nacional de Medicina |
| Fecha de emisión | Fecha de la primera publicación de esta página en la wiki (queda en el historial de la wiki) |

## Página de firmas

La norma exige que la firmen quienes revisan y aprueban el PMP.

| Función | Nombre | Firma y fecha |
|---|---|---|
| Gerente de proyecto (aprueba) | | |
| Líder de software y arquitectura (revisa) | | |
| Líder de contenido clínico y 3D (revisa) | | |
| Líder de calidad y verificación (revisa) | | |
| Líder de configuración, infraestructura y datos (revisa) | | |
| Representante de la Universidad Nacional de Medicina (aprueba, en el acuerdo con el cliente) | | |

## Historial de cambios

| Versión | Fecha | Páginas o secciones cambiadas | Descripción |
|---|---|---|---|
| 1.0 | Fecha de publicación de esta página | Todas | Primera versión: consolida los Pasos 1 a 7 de la Entrega 1. No hay versiones anteriores. |
| 2.0 | Fecha de publicación de esta versión (el commit en la wiki la fija) | Portada; 1.2; 4.2 (reescrita); 6.5; 6.7; 8.6; 8.7; 8.8; 8.9; 10.1; 10.3; este historial | Entrega 2: incorpora el plan de calidad. Cierra la brecha del plan de mejora de procesos (4.2) con los KPI de los tres procesos críticos, el ciclo PDCA y las cinco prácticas de mejora continua; agrega a 6.5, 8.6, 8.7 y 8.9 las medidas de calidad de producto y de calidad en uso; incorpora al procedimiento de verificación el formulario de defecto que salió del ciclo PDCA; y agrega a 6.7 el formato de lecciones aprendidas. No cambia el cronograma, el presupuesto ni el contrato. |

El historial de la página en la wiki conserva cada cambio con su autor y su fecha; la columna «Páginas o secciones cambiadas» de esta tabla debe coincidir con las diferencias entre las versiones de la wiki. Cada nueva revisión agrega una fila.

## Prefacio

Este documento es el plan de gestión del proyecto SurgicalSim, que la consultora ejecutará para la Universidad Nacional de Medicina durante 12 meses. Describe qué se entrega, cómo se organiza el trabajo, cuánto cuesta, cuándo termina y cómo se controla. Está dirigido a tres lectores: el equipo de la consultora, que lo usa para trabajar; la Universidad, que lo usa para verificar lo que se le promete; y los evaluadores de la entrega, que lo usan para comprobar la aplicación de la norma. El contrato [[08b-Contrato]] fija los compromisos legales y económicos que este plan sostiene.

Contexto académico: el cliente, el equipo de 16 personas y las fechas de 2027 son parte de un ejercicio. Lo simulado se declara en la sección 10.

## Contenido

1. Panorama del proyecto
2. Referencias
3. Definiciones
4. Contexto del proyecto
5. Planificación del proyecto
6. Evaluación y control del proyecto
7. Entrega del producto
8. Planes de los procesos de apoyo
9. Planes adicionales
10. Cobertura de la norma, brechas y adaptaciones
11. Anexos

## Lista de figuras

| Figura | Ubicación |
|---|---|
| Figura 1. Mapa de procesos | Sección 4.1 |
| Figura 2. Modelo de ciclo de vida paralelo | Sección 4.1 |
| Figura 3. EDT | Sección 5.2.1 |
| Figura 4. Diagrama de Gantt | Sección 5.2.2 |
| Figura 5. Histograma de recursos | Sección 5.2.3 |
| Figura 6. Curva S | Sección 5.2.4 |

## Lista de tablas

Las tablas están numeradas por la sección que las contiene. Las principales son: cobertura de la norma (sección 10), hitos y fechas (1.1.4), entregables (1.1.3), roles y responsabilidades (4.6.3), dotación del equipo (5.1.2), presupuesto (5.2.4) y registro de riesgos por rol (8.3).

---

## 1. Panorama del proyecto

### 1.1 Resumen del proyecto

#### 1.1.1 Propósito, alcance y objetivos

**Necesidad.** La Universidad Nacional de Medicina no puede ofrecer a sus estudiantes suficiente práctica quirúrgica sin poner en riesgo a pacientes reales. Con hospitales y educadores, la Universidad propone un simulador en realidad virtual (necesidades de negocio NN-01 a NN-05 en [[02c-Necesidades-Negocio]]).

**Propósito.** Entregar, en 12 meses, un simulador de procedimientos quirúrgicos en realidad virtual que estudiantes y profesionales puedan practicar y repetir, con evaluación objetiva y retroalimentación.

**Objetivos** (detalle en [[04b-Declaracion-Alcance]]):

| Objetivo | Resultado que se compromete | Cómo se comprueba |
|---|---|---|
| OE-1 Procedimientos | Cinco procedimientos quirúrgicos comunes simulados | Los cinco cargados en los visores de referencia (informe de verificación) |
| OE-2 Evaluación | Métricas de rendimiento por intento | Pruebas de los RF-20 a RF-24 |
| OE-3 Retroalimentación | Retroalimentación en tiempo real y revisión del instructor | Pruebas de los RF-25 a RF-28 |
| OE-4 Complicaciones (extensión del equipo) | Hemorragia, paro cardíaco y reacción adversa, activables por el instructor o de forma automática | 100 % de los escenarios con aprobación clínica antes de liberarse (RNF-12) |
| OE-5 Gestión | Administración de usuarios, contenido y progreso | Pruebas de los RF-29 a RF-33 |
| OE-6 Preparación para la meta del cliente | Plataforma desplegada y capaz de atender a más de 500 estudiantes | Prueba de escalabilidad (RNF-08) y capacitación de administradores e instructores |

**Alcance.** Entra el software (cliente VR y plataforma de gestión), el contenido clínico y 3D de los cinco procedimientos y de las tres complicaciones, la verificación y la validación con un piloto, la transición y el plan de mantenimiento. No entra la capacitación directa de los más de 500 estudiantes, la operación del primer año, el mantenimiento evolutivo posterior a la garantía, procedimientos adicionales, hápticos, multijugador ni la certificación oficial del contenido ([[04b-Declaracion-Alcance]], secciones 3 y 4).

**Relación con otros proyectos.** SurgicalSim es el único proyecto de la consultora en este contexto. No se integra con otros proyectos ni con sistemas académicos de la Universidad, salvo la autenticación institucional (RI-03).

**Requisitos oficiales del producto.** La línea base son los 7 módulos, 33 requisitos funcionales y 12 requisitos no funcionales del Registro de Requisitos (issues del repositorio, vista del Project), más los requisitos de interfaz de [[02e-Requisitos-Interfaz]]. La extensión del equipo está en [[01-Extension-Modelo-Verbal]].

#### 1.1.2 Supuestos y restricciones

| Tipo | Contenido | Efecto en el plan |
|---|---|---|
| Restricción de tiempo | Desarrollo en 12 meses, con fecha límite contractual el 31 de diciembre de 2027 | El cronograma base termina el 8 de noviembre y con las dos reservas el 27 de diciembre (sección 5.2.2) |
| Restricción tecnológica | Unity y herramientas de modelado 3D; visores de uso común; controladores estándar | Se fijan visores de referencia (Meta Quest 3S como el más débil y Meta Quest 3) |
| Restricción de calidad | Sesiones de máximo 2 horas, ≥ 72 FPS en el 95 % del tiempo, cargas < 5 s y ≤ 2 s, SUS ≥ 80, disponibilidad ≥ 95 %, corrección clínica del 100 % | Son los criterios de aceptación (sección 4.5) |
| Restricción normativa | Ley 1581 de 2012 y accesibilidad (RNF-09, RNF-07) | Actividades específicas de seguridad y privacidad (ACT-33) |
| Supuesto | La Universidad asigna médicos validadores con disponibilidad regular | Riesgo RSG-01; cláusula del contrato |
| Supuesto | La Universidad provee visores para los usuarios finales y los servidores | Riesgo RSG-20; cláusula del contrato |
| Supuesto | La Universidad ofrece autenticación institucional y un grupo piloto | Riesgos RSG-09 y RSG-12; cláusulas del contrato |
| Supuesto | Los salarios, las tarifas y la productividad son propuestas sin datos históricos propios | Se recalibran al terminar el primer procedimiento (RSG-14) |
| Exclusión | Lo que [[04b-Declaracion-Alcance]] declara fuera de alcance | Todo cambio sobre esa lista pasa por el control de alcance (sección 6.2) |

#### 1.1.3 Entregables del proyecto

Los entregables salen del EDT ([[04b-Declaracion-Alcance]], sección 5) y se entregan a la Universidad en la fecha del hito que los cierra. El medio de entrega es digital: instalación en la infraestructura de la Universidad, repositorio y documentación. No hay medios físicos, salvo los visores de referencia, que el proyecto compra para uso propio y no entrega.

| Entregable | Para el cliente | Hito (fecha prevista) |
|---|---|---|
| Línea base de requisitos aprobada | Sí | H1 (22 de enero de 2027) |
| Documento de arquitectura y contrato de contenido | Sí | H2 (15 de febrero de 2027) |
| Software construido: cliente VR y plataforma de gestión | Sí | H3b (29 de julio de 2027) |
| Contenido clínico y 3D de los cinco procedimientos y tres complicaciones, con las actas de aprobación clínica | Sí | H3a (3 de agosto de 2027) |
| Sistema integrado, informe de verificación y matriz de trazabilidad | Sí | H4 (14 de septiembre de 2027) |
| Resultados del piloto, SUS y ajustes de usabilidad | Sí | H5 (14 de octubre de 2027) |
| Sistema desplegado, manuales de usuario, capacitación, plan de mantenimiento y acta de entrega final | Sí | H6 (8 de noviembre de 2027) |
| PMP, contrato, registro de riesgos, cronograma, presupuesto, informes de avance, líneas base | Internos, con copia al cliente cuando el contrato lo pide | Continuo |
| Planes de medición y de verificación, datos de métricas | Internos | Desde H1 |

#### 1.1.4 Resumen del cronograma y del presupuesto

Los detalles están en 5.2.2 y 5.2.4. Resumen a nivel de hitos (el cronograma completo tiene 57 actividades y 7 hitos):

| Hito | Cierre | Costo base del hito (mano de obra, millones de COP) |
|---|---|---|
| H1 Línea base de requisitos | 22-ene-2027 | 19,8 |
| H2 Arquitectura y contrato de contenido | 15-feb-2027 | 15,8 |
| H3a Contenido clínicamente aprobado | 3-ago-2027 | 180,5 |
| H3b Software construido | 29-jul-2027 | 242,5 |
| H4 Sistema integrado y verificado | 14-sep-2027 | 39,0 |
| H5 Aceptación del cliente | 14-oct-2027 | 15,2 |
| H6 Entrega final | 8-nov-2027 | 105,4 |
| **Mano de obra total** | | **618,2** |

El costo base es de $770,4 millones (mano de obra más $152,2 millones de costos directos). Con la reserva de contingencia ($120,8 millones) la línea base de costo es de $891,2 millones, y con la reserva de gestión ($73,0 millones) el presupuesto total es de $964,2 millones. El precio del contrato, con margen, y el calendario de pagos están en [[08b-Contrato]] (cláusulas de precio y forma de pago). Los pagos se ligan a la aceptación de los hitos.

### 1.2 Evolución del plan

Este PMP es un documento vivo. Se actualiza de dos maneras:

- **Programada:** en cada hito (H1 a H6), el Gerente revisa el plan junto con el registro de riesgos y el estado de las líneas base, y propone los cambios. La Entrega 2 del curso agregó el plan de calidad y actualizó este PMP (versión 2.0).
- **No programada:** cuando una solicitud de cambio aprobada (sección 6.2), un riesgo materializado o la recalibración tras el primer procedimiento (RSG-14) alteran el alcance, el cronograma o el costo.

Cada versión se publica en la wiki, que conserva el historial con el autor y la fecha. El número de versión y la descripción del cambio se registran en el historial de cambios del comienzo. Un cambio al PMP lo propone cualquier líder, lo revisa otro integrante y lo aprueba el Gerente; si afecta lo pactado con la Universidad, se tramita además como cambio del contrato. La página de la wiki es la línea base del PMP, y las líneas base de H1, H2, H3a y H6 se congelan según la sección 8.4.

---

## 2. Referencias

| Documento | Uso en este plan |
|---|---|
| Modelo verbal (RFP) de SurgicalSim | Fuente del enunciado; no tiene número de reporte |
| ISO/IEC/IEEE 16326:2009, *Systems and software engineering. Life cycle processes. Project management* | Estructura de este PMP |
| ISO/IEC/IEEE 12207:2017, *Systems and software engineering. Software life cycle processes* | Procesos del mapa, cláusulas de las páginas de *tailoring* (3, 5, 6 y 7) |
| CMMI for Development, Version 1.3 (CMU/SEI-2010-TR-033) | Prácticas específicas y genéricas de las páginas de *tailoring* |
| ISO/IEC 25010 | Características de calidad de producto en los requisitos no funcionales |
| BABOK Guide v3 | Estructura de necesidades y requisitos; escala de impacto de riesgos |
| Ley 1581 de 2012 (Colombia) | Protección de datos personales |
| Páginas de la wiki de este proyecto | [[01-Extension-Modelo-Verbal]], [[02b-Actores]] a [[02e-Requisitos-Interfaz]], [[03a-Mapa-Procesos-Caracterizacion]], [[04b-Declaracion-Alcance]], [[04c-Modelo-Ciclo-Vida]], [[05a-Intro-Gestion-Riesgos]], [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]], [[07a-Aplicacion-Normativa]], [[07c-Proceso-Evaluación-y-Control-del-Proyecto]], [[07d-Proceso-Medición]], [[07e-Proceso-Verificación]], [[08b-Contrato]] |
| Registros del repositorio | Issues de módulos y requisitos, de riesgos `[RSG-XX]` y de actividades `[ACT-XX]`; Project con vistas Registro de Requisitos, Registro de Riesgos y Roadmap; hitos H1 a H6 |
| Libros de cálculo adjuntos | `Estimacion_Esfuerzos_SurgicalSim.xlsx`, `Cronograma_SurgicalSim.xlsx` y `Presupuesto_CurvaS_SurgicalSim.xlsx`, en la carpeta de adjuntos de la wiki |

**Desviaciones de las normas.** Se declaran en la sección 10 (adaptaciones razonadas), con su justificación, como lo pide la norma.

## 3. Definiciones

| Término | Definición en este plan |
|---|---|
| Adquiriente, cliente | Universidad Nacional de Medicina |
| Proveedor | La consultora que ejecuta el proyecto |
| Hito (H1 a H6) | Puerta de control: la etapa siguiente solo empieza cuando el hito se aprueba |
| Rama A, rama B | Rama A: contenido clínico y 3D. Rama B: software. Se ejecutan en paralelo entre H2 y la integración |
| Procedimiento P1 a P5 | Los cinco procedimientos quirúrgicos de alcance, que se acuerdan con el grupo multidisciplinario del cliente |
| Contrato de contenido | Formato en que cada procedimiento y escenario se carga en el motor, más el presupuesto de polígonos y texturas que sostiene los 72 FPS. Es distinto del contrato legal de [[08b-Contrato]] |
| Escenario de complicación | Hemorragia, paro cardíaco o reacción adversa a un medicamento, con su protocolo clínico |
| Validador clínico | Médico especialista del grupo del cliente que aprueba o rechaza un escenario |
| Visor de referencia | Meta Quest 3S y Meta Quest 3, sobre los que se miden los RNF de desempeño |
| RF, RNF, RI | Requisito funcional, no funcional y de interfaz |
| RSG-XX, ACT-XX | Riesgo y actividad del cronograma, registrados como issues |
| COP | Pesos colombianos |
| EDT | Estructura de desglose del trabajo (WBS) |
| FPA | Análisis de puntos de función |
| PERT | Técnica de evaluación y revisión de programas, con tres estimaciones por actividad |
| SUS | System Usability Scale, cuestionario de usabilidad |
| FPS | Cuadros por segundo |
| PMP | Plan de gestión del proyecto |
| SDK | Kit de desarrollo de software de los visores |

---

## 4. Contexto del proyecto

### 4.1 Modelo de procesos

El proyecto sigue un **modelo de ciclo de vida paralelo**: un tramo inicial secuencial (requisitos de los interesados, requisitos de software, arquitectura), dos ramas simultáneas y un tramo final secuencial. La rama A produce el contenido clínico y 3D (diseño clínico, producción 3D, validación clínica). La rama B diseña y construye el software. Ambas se unen en la integración, y siguen verificación, validación con usuarios y transición. Cada etapa cierra con un hito que actúa como puerta de control.

![Mapa de procesos de SurgicalSim](imagenes/mapa-procesos-surgicalsim.png)

*Figura 1. Mapa de procesos.*

![Modelo de ciclo de vida paralelo de SurgicalSim](imagenes/ciclo-vida-surgicalsim.png)

*Figura 2. Modelo de ciclo de vida paralelo.*

Por qué este modelo: el dominio tiene dos tipos de trabajo distintos (contenido validado por médicos y software) que pueden avanzar a la vez, y el plazo de 12 meses no cabe en una cascada. La validación clínica tiene su propio espacio y su propio hito (H3a). El riesgo del modelo es que las ramas no encajen; se controla con el contrato de contenido acordado en H2 y con contenido de prueba en la rama B desde el principio. Se descartaron la cascada, el incremental por procedimiento y la espiral ([[04c-Modelo-Ciclo-Vida]]).

**Procesos de la ISO/IEC/IEEE 12207:2017 aplicados.** De los 30 procesos de la norma, el proyecto adopta 20: 5 estratégicos (suministro, planificación, evaluación y control, gestión de riesgos y gestión de la calidad), 6 de apoyo (infraestructura, recursos humanos, configuración, información, medición y aseguramiento de la calidad) y 9 técnicos, tres de los cuales se instancian dos veces (diseño, implementación y validación, una vez para el contenido y otra para el software). Los 10 restantes son procesos organizacionales sin sentido en un proyecto único, corresponden al cliente (adquisición, operación) o quedan fuera del alcance contractual (mantenimiento). La gestión de decisiones (6.3.3) no es un proceso aparte: se absorbe en planificación y en evaluación y control ([[03a-Mapa-Procesos-Caracterizacion]]).

**Retroalimentación permitida.** Tres ciclos acotados: de validación clínica a diseño clínico (un escenario rechazado vuelve solo, no toda la rama), de verificación a producción 3D o construcción, y de validación con usuarios a construcción. Un cambio de requisitos después de H1 no reinicia el ciclo: entra como solicitud de cambio (sección 6.2).

**Inicio y terminación.** El proyecto inicia con la firma del contrato (ACT-01) y termina con el acta de entrega final (ACT-54, H6). El cierre se planifica en 6.7.

**Normas y procedimientos que gobiernan los productos de trabajo.** Los requisitos siguen la estructura de BABOK v3 y las características de ISO/IEC 25010. El contenido clínico sigue protocolos validados por los especialistas del cliente (RI-05). El código y los *assets* se versionan según 8.4. Los procesos críticos (evaluación y control, medición y verificación) están caracterizados con ISO/IEC/IEEE 12207:2017 y CMMI en 07c, 07d y 07e.

### 4.2 Plan de mejora de procesos

El proyecto mejora sus procesos en tres niveles, de lo pequeño a lo formal. El detalle está en las páginas de la Entrega 2 y aquí se resume lo que obliga al Gerente y a los líderes.

**1. Indicadores de proceso (KPI).** Los tres procesos críticos de la Entrega 1 tienen objetivo GQM, preguntas, KPI, meta y umbral de alerta: Evaluación y control del proyecto ([[E2-03b-KPI-Evaluacion-y-Control-del-Proyecto]]), Medición ([[E2-03c-KPI-Medicion]]) y Verificación ([[E2-03d-KPI-Verificacion]]). Son 9 KPI. El Líder de calidad y verificación los calcula cada semana (en el informe de métricas de 8.7) y los presenta en la reunión de seguimiento.

**2. Prácticas de mejora continua.** Cinco hábitos que mejoran el proceso en pasos pequeños ([[E2-05a-Practicas-Mejora-Continua]]): revisión por pares con lista de verificación, pruebas de desempeño automatizadas en cada *build*, retrospectiva al cerrar cada lote y cada hito, formulario de defecto con regla de prioridad, e informe semanal de métricas con doble revisión.

**3. Ciclo PDCA.** Cuando un KPI cruza su umbral de alerta, el Gerente abre un ciclo PDCA con un issue que registra el KPI, la línea base y el responsable. El ciclo sigue el formato de [[E2-04a-Ciclo-PDCA]]: diagrama de Ishikawa, cinco porqués, hipótesis de causa raíz, plan de acción con plazo, prueba a pequeña escala, nueva medición y decisión de estandarizar. Se abre un ciclo cuando el KPI sigue en alerta en dos mediciones consecutivas, o de inmediato si la desviación afecta una puerta de hito o un riesgo de nivel Alto. Solo se admite un ciclo abierto por proceso a la vez.

**Estandarización.** Lo que funciona en un ciclo se incorpora a la definición del proceso (07c, 07d o 07e), a este PMP o a las plantillas, y la versión se anota en el historial de cambios. El ciclo simulado de la Entrega 2 (verificación, tiempo de ciclo de corrección) ya cambió dos cosas: el formulario de defecto en 8.9 y el dato de apoyo del KPI-3 de Verificación.

**Limitación.** Las metas y umbrales de los KPI son decisiones del equipo sin datos históricos propios, y el ciclo simulado usa valores simulados. Se recalibran al cerrar el primer lote (P1), junto con las estimaciones (RSG-14).

### 4.3 Plan de infraestructura

La infraestructura de desarrollo se presupuesta en los costos directos ($152,2 millones) y se gestiona con el proceso de infraestructura (6.2.2):

| Recurso | Cantidad | Para qué | Cuándo |
|---|---|---|---|
| Visores de referencia: 2 Meta Quest 3S y 2 Meta Quest 3 | 4 | Pruebas de desempeño y de compatibilidad (RNF-04 a RNF-06) | Semana 3 |
| Portátiles con GPU para VR y 3D | 10 | Desarrolladores VR, artistas 3D y artistas técnicos | Semana 2 |
| Licencias de Unity Pro | 8 puestos | Desarrolladores VR, artistas técnicos y líder de software | Semana 4 |
| Entorno de pruebas en la nube (API, base de datos y almacenamiento) | Aprox. 8,3 meses | Desarrollo de la plataforma y pruebas | Semanas 10 a 45 |
| Herramientas de modelado 3D | Blender y software libre | Producción de contenido | Desde la semana 8 |
| Repositorio, wiki, Issues, Project y Actions | GitHub | Gestión del proyecto y del código | Desde la semana 1 |
| Servidores y visores de los usuarios finales | Los provee la Universidad | Producción y uso | Antes del despliegue (ACT-50) |

Brecha: el plan no cubre instalaciones físicas (oficinas, puestos, seguridad física ni servicios administrativos) que la norma menciona. El equipo se asume distribuido y con herramientas en la nube. Tampoco hay una política formal de respaldo del entorno de desarrollo; la custodia de las versiones se resuelve con GitHub (sección 8.4).

### 4.4 Métodos, herramientas y técnicas

| Etapa | Métodos y técnicas | Herramientas |
|---|---|---|
| Requisitos | BABOK v3; criterios de aceptación en forma dado-cuando-entonces; ISO/IEC 25010 para los RNF | Issues y sub-issues de GitHub, Project |
| Diseño y construcción del software | Arquitectura modular con capa de abstracción de SDK; modo determinista con semilla para las complicaciones | Unity, C#, servicios de API y base de datos |
| Contenido clínico y 3D | Guiones clínicos por procedimiento, modelado y animación con presupuesto de polígonos y texturas | Blender, herramientas de Unity |
| Estimación | FPA y Planning Poker (escala Fibonacci modificada), PERT y ruta crítica | Libros de cálculo |
| Riesgos | Registro con probabilidad × impacto, riesgo residual y disparadores | Issues `[RSG-XX]`, Project |
| Verificación y validación | Inspección, pruebas dinámicas, demostración con el médico validador, SUS | Perfilador de Unity, casos de prueba, matriz de trazabilidad |
| Gestión | Seguimiento semanal, puertas de hito, revisión cruzada | GitHub (wiki, Issues, Project, Actions) |

### 4.5 Plan de aceptación del producto

La Universidad acepta el producto por hitos y al final. Los criterios son objetivos y se fijan en el contrato (anexo de criterios de aceptación en [[08b-Contrato]]):

| Criterio | Umbral | Método | Hito |
|---|---|---|---|
| Funcionalidad | 33 RF probados con trazabilidad a requisitos | Pruebas funcionales (inspección y prueba) | H4 |
| Fluidez | ≥ 72 FPS en el 95 % del tiempo de sesión, en el Meta Quest 3S | Pruebas de desempeño | H4 |
| Cargas | Carga del entorno < 5 s; nuevo procedimiento ≤ 2 s | Pruebas de desempeño | H4 |
| Sesión | Aviso y corte a las 2 horas continuas | Prueba funcional | H4 |
| Seguridad y privacidad | Roles, cifrado y cumplimiento de la Ley 1581 | Pruebas de seguridad e inspección | H4 |
| Disponibilidad | ≥ 95 % en periodos de uso intensivo | Pruebas de carga y disponibilidad | H4 |
| Corrección clínica | 100 % de los escenarios con aprobación del validador y coincidencia con el protocolo en el 100 % de los casos de prueba | Revisión clínica y demostración | H3a y H4 |
| Usabilidad | SUS ≥ 80 con el grupo piloto | Piloto con cuestionario | H5 |
| Escalabilidad | 500 estudiantes registrados sin degradar las cargas | Prueba de carga | H4 |
| Transición | Despliegue en producción, usuarios clave capacitados, manuales y plan de mantenimiento | Demostración e inspección | H6 |

La aceptación se formaliza con un acta firmada por ambas partes. Si un criterio no se cumple, se corrige y se vuelve a verificar; el hito no se cierra hasta que todos sus criterios se cumplan.

### 4.6 Organización del proyecto

#### 4.6.1 Interfaces externas

| Entidad | Relación con el proyecto |
|---|---|
| Universidad Nacional de Medicina (cliente) | Firma el contrato, acepta los hitos, provee servidores, visores para los usuarios finales y el grupo piloto |
| Grupo multidisciplinario del cliente (médicos, educadores) | Provee los validadores clínicos y los protocolos (RI-05) |
| Área de TI de la Universidad | Provee la autenticación institucional (RI-03) y la infraestructura de despliegue |
| Fabricantes de visores y de Unity | Proveedores de SDK, licencias y hardware; sus cambios generan los riesgos RSG-06 y RSG-19 |
| Subcontratistas | Ninguno en la línea base (ver 6.6) |

Brecha: no hay un organigrama formal de la consultora ni de su organización matriz; el proyecto se trata como el único proyecto de una consultora pequeña. Las interfaces con el cliente se dan por el Gerente de proyecto.

#### 4.6.2 Interfaces internas

El equipo tiene cinco roles de liderazgo que acompañan el proyecto completo. Los demás roles entran por ventanas de trabajo.

| Rol de liderazgo | Dirige | Interfaz de apoyo |
|---|---|---|
| Gerente de proyecto | Seguimiento, cronograma, presupuesto, reservas, contrato y relación con el cliente | Coordina a los demás líderes |
| Líder de software y arquitectura | Rama B y arquitectura | Desarrolladores Unity/VR y de plataforma |
| Líder de contenido clínico y 3D | Rama A y validaciones clínicas | Analistas clínicos, artistas 3D y técnicos |
| Líder de calidad y verificación | Aseguramiento de la calidad, medición, verificación y piloto | Ingenieros de QA |
| Líder de configuración, infraestructura y datos | Líneas base, entornos, seguridad y datos | Todos los equipos |

La calidad (verificación, aseguramiento y medición) tiene un líder propio que no construye el producto. Con el equipo reducido, la independencia total no es posible: se compensa con la revisión cruzada, en la que otra persona revisa lo que un integrante produjo (sección 8.9). Ningún artefacto es propiedad de una sola persona.

#### 4.6.3 Autoridades y responsabilidades

| Actividad o proceso | Responsable | Autoridad |
|---|---|---|
| Aprobar hitos y liberar la reserva de gestión | Gerente de proyecto | Decide el cierre de cada hito, con la aprobación del cliente en la aceptación |
| Evaluación y control | Gerente | Autoriza acciones correctivas y replanificación |
| Requisitos y arquitectura | Líder de software y arquitectura | Aprueba el contrato de contenido con el líder de contenido |
| Contenido clínico y 3D | Líder de contenido clínico y 3D | Decide los lotes de validación; los médicos del cliente aprueban el contenido |
| Verificación, medición, aseguramiento de la calidad | Líder de calidad y verificación | Bloquea un hito si no se cumplen los criterios |
| Configuración, infraestructura y datos | Líder de configuración, infraestructura y datos | Controla líneas base, versiones liberables y entornos |
| Gestión de riesgos | Cada riesgo tiene un responsable por rol (sección 8.3) | El Gerente cierra o escala |

Cualquier integrante debe poder explicar cualquier sección de este plan, no solo la de su rol.

---

## 5. Planificación del proyecto

### 5.1 Inicio del proyecto

#### 5.1.1 Plan de estimación

La estimación usa dos técnicas ([[06a-Intro-Estimacion]]). **Planning Poker** estima todo el proyecto: 85 cartas y 907 puntos, equivalentes a 907 días-persona ideales, 1.296 días pagados con un factor de enfoque de 0,7, y 1.451 con la gestión continua (12 %). **FPA** mide solo el software (33 RF): 286 puntos sin ajustar y 329 ajustados, unas 4.934 horas con 15 horas por punto; se usa para contrastar el Poker, que es la base. El FPA da un 38 % más de horas que el Poker en el software, lo que indica un posible optimismo en el contenido VR.

**Base de la estimación y confianza.** No hay datos históricos. Las tarifas son una propuesta con fuentes públicas. Se declaran como los supuestos de mayor incertidumbre. La confianza se expresa con el PERT de cada actividad (optimista, probable y pesimista) y con las reservas, calculadas a partir de los riesgos.

**Reestimación.** Al terminar el primer procedimiento (P1) se recalibran obligatoriamente el esfuerzo, la velocidad y el factor de enfoque (RSG-14), y se reestima en cada hito si la desviación acumulada lo justifica (sección 6.3).

#### 5.1.2 Plan de dotación de personal

Dotación por rol, según el cronograma ([[06b-Presupuesto-Curva-S]] y libro del cronograma):

| Rol | Personas (pico) | Días-persona | Semanas |
|---|---|---|---|
| Gerente de proyecto | 1 | 28 (más gestión continua) | 1 a 45 |
| Líder de software y arquitectura | 1 | 36 | 1 a 9 |
| Desarrollador Unity/VR | 5 | 389 | 4 a 41 |
| Desarrollador de plataforma | 4 | 244 | 7 a 43 |
| Líder de contenido clínico y 3D | 1 | 94 | 2 a 31 |
| Analista clínico | 3 | 128 | 2 a 43 |
| Artista 3D | 3 | 250 | 8 a 32 |
| Artista técnico | 2 | 94 | 8 a 27 |
| Líder de calidad y verificación | 1 | 43 | 32 a 44 |
| Ingeniero de QA | 3 | 52 | 32 a 41 |
| Líder de configuración, infraestructura y datos | 1 | 61 | 10 a 43 |

El pico es de 16 personas simultáneas; sumando picos por rol, 25 personas distintas. Los cinco líderes son el núcleo permanente; los demás entran por ventanas de trabajo, a tiempo parcial o por contrato. Las fuentes son personal propio y contratación por ventana; no hay personal del cliente alojado en el equipo, salvo los validadores clínicos, que trabajan desde la Universidad.

#### 5.1.3 Plan de adquisición de recursos

Parcial. La adquisición de equipos, visores y licencias está calendarizada en semanas (ver 4.3) y tiene responsable: el Líder de configuración, infraestructura y datos. Los recursos humanos se adquieren por ventanas: el cronograma fija cuándo entra cada perfil, y el riesgo RSG-08 (perfiles escasos y rotación) tiene mitigación (formación, suplentes y, como contingencia, subcontratación parcial del modelado). 

Brecha: no están definidos los tiempos de entrega de cada compra ni el procedimiento de liberación de recursos al terminar. La liberación del personal por ventana se entiende al cerrar su última actividad; el destino de los equipos al cierre no está definido.

#### 5.1.4 Plan de capacitación del personal

Parcial. Se presupuestan 3 días de formación en realidad virtual para 8 personas del equipo VR y 3D (24 días-persona, semanas 3 a 6), como respuesta a RSG-08. La capacitación a los usuarios del cliente es distinta y está en la sección 7.

Brecha: no están definidos los criterios de entrada y salida de la formación, el método (cursos, mentoría) ni la formación en gestión. Tampoco hay formación en dominio clínico para los desarrolladores; esa transferencia se resuelve con los analistas clínicos.

### 5.2 Planes de trabajo del proyecto

#### 5.2.1 Actividades de trabajo

El EDT está orientado a entregables y sigue el ciclo de vida paralelo. Sus siete ramas son gestión del proyecto, requisitos, arquitectura, contenido clínico y 3D (rama A), software (rama B), integración y pruebas, y transición. Los paquetes de trabajo del último nivel dan origen a las 57 actividades `[ACT-XX]`, cada una con descripción, esfuerzo, roles, dependencias, análisis PERT y análisis de ruta crítica.

![EDT de SurgicalSim](imagenes/edt-surgicalsim.png)

*Figura 3. EDT.*

La descomposición llega hasta lo que expone los riesgos: cada procedimiento tiene guion, producción 3D y validación como actividades separadas, porque ahí está el riesgo de la ruta crítica (RSG-07, RSG-14).

#### 5.2.2 Asignación del cronograma

El cronograma base dura 208 días hábiles (41,6 semanas) desde el lunes 4 de enero de 2027 y termina el 8 de noviembre de 2027, sobre el calendario de Colombia con 19 festivos. La ruta crítica tiene 26 actividades y pasa por la rama A (producción 3D de P1 a P5, optimización y validación del último lote). La rama B queda a 3 días de la ruta crítica, así que ambas ramas son casi críticas y el riesgo se concentra en la integración.

![Diagrama de Gantt de SurgicalSim](imagenes/gantt-surgicalsim.png)

*Figura 4. Diagrama de Gantt.*

Restricciones externas que pueden mover las fechas: disponibilidad de los validadores (RSG-01), visores y servidores de la Universidad (RSG-20), autenticación institucional (RSG-09) y grupo piloto (RSG-12). Los hitos son puertas con criterios objetivos de terminación (04c). Las reservas de cronograma son de 4,4 semanas (contingencia) y 2,1 semanas (gestión), con lo que el proyecto terminaría el 27 de diciembre, 4 días hábiles antes de la fecha límite.

#### 5.2.3 Asignación de recursos

Cada actividad `[ACT-XX]` declara los roles y la cantidad de personas que necesita. El histograma muestra la carga por semana; el pico de 16 personas ocurre durante el trabajo en paralelo de las dos ramas.

![Histograma de recursos de SurgicalSim](imagenes/histograma-recursos.png)

*Figura 5. Histograma de recursos.*

#### 5.2.4 Asignación del presupuesto

Todas las cifras en COP, de [[06b-Presupuesto-Curva-S]]:

| Concepto | Valor |
|---|---|
| Mano de obra (1.015,9 días-persona ideales) | $618,2 millones |
| Costos directos (visores, portátiles, Unity, nube, formación) | $152,2 millones |
| **Costo base** | **$770,4 millones** |
| Reserva de contingencia (15,7 %) | $120,8 millones |
| **Línea base de costo** | **$891,2 millones** |
| Reserva de gestión (9,5 %) | $73,0 millones |
| **Presupuesto total** | **$964,2 millones** (unos US$0,30 millones con una TRM de $3.230) |

La mano de obra por rol y la lista de costos directos están en la hoja de presupuesto adjunta. El presupuesto no incluye margen, impuestos sobre la venta, costos financieros ni viáticos; el margen se define en el contrato. Las reservas salen del registro de riesgos: la de contingencia cubre los 8 riesgos de nivel inicial Alto (RSG-01, 02, 04, 05, 07, 10, 14 y 20) con su probabilidad residual, y la de gestión cubre los otros 12 más 3 % de riesgos no identificados.

![Curva S de SurgicalSim](imagenes/curva-s-surgicalsim.png)

*Figura 6. Curva S.*

#### 5.2.5 Plan de adquisiciones

Parcial. Lo que se compra está identificado, con cantidad, precio de referencia, fuente y semana (4.3). Se compra a proveedores locales y de licencias en línea; la compra de equipos y licencias la conduce el Líder de configuración, infraestructura y datos, con la aprobación del Gerente. El tipo de contrato con el cliente es de **precio fijo con pagos por hitos** ([[08b-Contrato]]), porque los requisitos son claros y se congelan en H1; el riesgo de costo lo asume el proveedor y se cubre con las reservas.

Brecha: no hay plazos de entrega (*lead times*) ni documentos estándar de compra; el alquiler de visores en Colombia no se pudo cotizar y la nube de respaldo del piloto no está presupuestada (se activan con la contingencia de RSG-20).

---

## 6. Evaluación y control del proyecto

El proceso de evaluación y control está caracterizado en [[07c-Proceso-Evaluación-y-Control-del-Proyecto]]. Aquí se resumen los planes de control que pide la norma.

### 6.1 Plan de gestión de requisitos

La línea base es el Registro de Requisitos (módulos como issues padre, requisitos como sub-issues), congelada en H1. Cada requisito tiene origen, métrica y criterio de aceptación, y se traza a la necesidad de negocio y al interesado ([[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]]). La trazabilidad se completa hacia adelante con la matriz de trazabilidad del informe de verificación (ACT-46): cada RF y RNF queda ligado a su módulo, a su actividad y a su prueba.

Después de H1, un cambio de requisitos entra como solicitud de cambio (sección 6.2). Se evalúa su impacto en alcance, calidad, cronograma, costo, recursos y riesgos antes de aprobarse. Las técnicas son trazabilidad, análisis de impacto y revisión cruzada. El prototipo vertical de un procedimiento en la arquitectura (ACT-05) reduce el cambio tardío.

### 6.2 Plan de control de cambios de alcance

**Detección.** Un trabajo está fuera de alcance si aparece en la lista de exclusiones de [[04b-Declaracion-Alcance]] o no corresponde a un RF, RNF o RI de la línea base. El Gerente revisa el alcance en cada reunión semanal, y cualquier integrante puede señalar un trabajo fuera de alcance.

**Procedimiento de cambio:**
1. Quien detecta o recibe el cambio abre un issue con la etiqueta de solicitud de cambio, con descripción, origen (cliente o equipo) y justificación.
2. El Gerente y el líder afectado evalúan el impacto en alcance, calidad, cronograma, costo, riesgos y contrato en un máximo de 5 días hábiles.
3. El Gerente aprueba o rechaza. Los cambios que afectan costo, plazo o alcance se acuerdan por escrito con la Universidad antes de ejecutarse, según la cláusula de control de cambios de [[08b-Contrato]]. La Universidad no puede exigir trabajo fuera de la línea base sin ese acuerdo.
4. Si se aprueba, se actualiza la línea base (requisitos, cronograma, presupuesto) y se versiona. Ningún valor se sobrescribe: el cambio queda en el historial.
5. Un cambio de alcance puede ser una oportunidad: las reservas se tocan solo por riesgos ya identificados, no por ampliaciones del cliente.

Los casos que el equipo anticipa y que pasarían por este procedimiento son la ampliación de alcance (RSG-13), el cambio del contrato de contenido después de H2 (RSG-04), la ambigüedad de accesibilidad (RSG-17) y un nuevo procedimiento (fuera de alcance por definición).

### 6.3 Plan de control del cronograma

Hay dos ritmos: una **revisión semanal** de avance por lote y módulo, y una **revisión de puerta** en cada hito. El avance se mide en las actividades `[ACT-XX]` (la etiqueta `ruta-critica` marca las 26 críticas) y se compara con la línea base del Roadmap. Se vigilan especialmente los lotes P1 a P5 de la rama A y las cinco actividades casi críticas de la rama B (ACT-27, 29, 31, 38 y 40, con 3 días de holgura).

**Valor ganado.** La norma recomienda técnicas de valor ganado. Este plan las adopta así: el valor planificado (PV) es la curva S de la línea base; el valor ganado (EV) se calcula con la regla 0/100 por actividad (una actividad vale su costo presupuestado solo cuando se cierra su issue con el criterio de terminación cumplido); el costo real (AC) viene del gasto ejecutado. Se calculan el índice de cronograma SPI = EV / PV y el de costo CPI = EV / AC cada semana. Un valor menor de 0,9 en cualquiera de los dos dispara una revisión y un plan correctivo (los umbrales son un supuesto del equipo, a calibrar tras P1). Además, un lote de la rama A con más de una semana de atraso activa la contingencia de RSG-07.

**Acción correctiva.** Se analiza la causa, se abre un issue de acción con responsable y plazo, y se vigila hasta cerrarla. Si el desvío amenaza la ruta crítica, el Gerente replanifica y usa primero la reserva de contingencia de cronograma, y después la de gestión.

Brecha: los umbrales del SPI y del CPI y la regla 0/100 se definen aquí por primera vez; no están en un paso anterior y no se han calibrado.

### 6.4 Plan de control del presupuesto

El costo real ejecutado se compara cada semana con la curva S (costo base por semana). El Gerente reporta el gasto acumulado, el CPI y el costo estimado a la terminación en cada hito. La reserva de contingencia ($120,8 millones) está dentro de la línea base y se usa por los riesgos Altos con aprobación del Gerente; la reserva de gestión ($73,0 millones) queda fuera de la línea base y se libera solo con su aprobación y, si afecta el precio, con el acuerdo del cliente. Los umbrales de intervención son los de la sección 6.3. Las compras relevantes (equipos, licencias) se controlan contra el calendario de costos directos.

Frecuencia de reporte de costos: semanal para el equipo directivo y por hito para la Universidad.

### 6.5 Plan de aseguramiento de la calidad

La política de calidad se deriva de los 12 requisitos no funcionales y del requisito de corrección clínica. El aseguramiento de la calidad se detalla en 8.6. Incluye verificación y validación (8.9), revisiones conjuntas (8.8) y medición (8.7).

**Plan de calidad (Entrega 2).** El control de calidad se hace desde tres perspectivas:

- **Producto:** 6 características de la ISO/IEC 25010:2011 (adecuación funcional, eficiencia de desempeño, usabilidad, fiabilidad, seguridad y mantenibilidad) y 13 medidas de la ISO/IEC 25023:2016 con su umbral ([[E2-01a-Seleccion-Caracteristicas]]; issues `[CAR-XX]` y `[MED-XX]`).
- **Calidad en uso:** 4 características de la ISO/IEC 25010:2011 y 4 medidas de la ISO/IEC 25022:2016 sobre 4 escenarios de uso ([[E2-02a-Calidad-En-Uso]]).
- **Proceso:** 9 KPI de los tres procesos críticos (4.2).

Cuatro medidas de producto provienen de necesidades implícitas que la Entrega 1 no recogió. Su registro no cambia la línea base de requisitos; en H1 se decide si alguna conviene convertirla en requisito, por la vía del control de cambios (6.2).

La evaluación de proveedores se limita a los proveedores de insumos (visores, licencias y nube): se verifica compatibilidad con los visores de referencia y condiciones de licencia antes de comprar. No hay proveedores que aporten productos de trabajo (6.6).

### 6.6 Plan de gestión de subcontratistas

No aplica en la línea base, y la ausencia se justifica: el trabajo se ejecuta con personal propio por ventanas, sin subcontratos. La subcontratación parcial del modelado 3D existe solo como respuesta de contingencia a RSG-08. Si se activa, se elaborará un plan para el subcontrato, adaptado de este PMP, que incluya como mínimo gestión de requisitos, seguimiento técnico, control de cronograma y presupuesto, criterios de aceptación, aseguramiento de la calidad, medición y riesgos, como pide la norma. Su costo saldría de la reserva de contingencia.

### 6.7 Plan de cierre del proyecto

Parcial. El cierre está en el cronograma: despliegue (ACT-50), manuales (ACT-51), plan de mantenimiento (ACT-52), capacitación (ACT-53) y cierre con acta de entrega final (ACT-54), que cierra H6. El cierre incluye:

- **Acta de entrega final** firmada por ambas partes.
- **Archivo del proyecto:** wiki, issues, Project, código y datos de métricas quedan en el repositorio y se congela la línea base final.
- **Reasignación del personal:** cada persona se libera al cerrar su última actividad (sección 5.1.3).
- **Informe final** con los objetivos logrados, la comparación entre lo planeado y lo real y las lecciones aprendidas.

**Lecciones aprendidas.** Se registran con el formato de la retrospectiva (práctica PR-03 de [[E2-05a-Practicas-Mejora-Continua]]): qué funcionó, qué no y qué acción se adopta, con responsable y plazo. Se hacen al cerrar cada lote y cada hito, y el informe final las reúne. Cada ciclo PDCA aporta además una lección, como la de [[E2-04a-Ciclo-PDCA]].

Brecha: no hay una sesión de cierre con el equipo definida con fecha y participantes.

---

## 7. Entrega del producto

La entrega es digital y se hace en tres momentos:

1. **Entregas parciales por hito.** Cada hito (H1 a H6) entrega los productos de 1.1.3 a la Universidad con el informe de estado y los criterios cumplidos. El contenido se entrega después de la aprobación clínica (H3a).
2. **Despliegue (ACT-50).** El sistema se instala en la infraestructura de la Universidad (servidores, base de datos, autenticación institucional, carga inicial de cuentas) y en los visores de los usuarios. Se hace con un plan de despliegue y una verificación posterior; la versión entregada es la *release* final congelada en H6.
3. **Documentación y capacitación.** Se entregan los manuales de usuario por rol (ACT-51), el plan de mantenimiento (ACT-52, RNF-11) y la capacitación de administradores e instructores (ACT-53). El proveedor no capacita directamente a los más de 500 estudiantes: lo hace la Universidad, con los instructores capacitados.

El flujo de información: el Gerente envía al cliente el informe de cada hito y recibe su aceptación o sus observaciones; el Líder de configuración controla la versión que se entrega. Los visores de los usuarios finales los provee la Universidad (RSG-20). Después de H6 empieza el periodo de garantía y soporte del contrato. El mantenimiento evolutivo posterior es otro acuerdo.

---

## 8. Planes de los procesos de apoyo

### 8.1 Supervisión del proyecto y entorno de trabajo

El Gerente da las instrucciones diarias y fija metas por equipo e individuales a partir del cronograma. Cada semana hay una reunión de seguimiento por lote y módulo (6.3) donde se reparten tareas, se revisan los riesgos y se resuelven bloqueos. El entorno de trabajo es el repositorio en GitHub (wiki, Issues, Project, Actions), que da a todos la misma información y deja el historial como evidencia de quién hizo qué. Las diferencias de criterio técnico se discuten y se resuelven con el líder del área; si no hay acuerdo, decide el Gerente (sección 8.2).

Brecha: no hay un plan de gestión de conflictos del equipo ni de bienestar para las ventanas de trabajo intenso; se supone buena comunicación en un equipo pequeño.

### 8.2 Gestión de decisiones

**Parcial, definido en este PMP.** Las decisiones se agrupan en categorías según su origen, y cada una tiene una estrategia y un responsable:

| Categoría | Origen | Estrategia | Decide | Éxito se mide con |
|---|---|---|---|---|
| Aprobación de hito | Fin de una etapa | Revisión de puerta con criterios objetivos y revisión cruzada | Gerente, con el cliente en H1, H2, H3a, H5 y H6 | Criterios del hito cumplidos |
| Cambio de requisitos o alcance | Solicitud del cliente o del equipo | Procedimiento de 6.2 | Gerente, con acuerdo del cliente | Impacto evaluado y línea base actualizada |
| Riesgo que supera su disparador | Registro de riesgos | Ejecutar la contingencia, escalar si no basta | Responsable del riesgo; escala al Gerente | Riesgo residual vuelve al nivel esperado |
| Compromiso técnico | Intercambio entre calidad, desempeño y alcance | Reunión con el líder de cada rama, registrada en la wiki | Líder del área; Gerente si no hay acuerdo | Los RNF siguen cumpliéndose |
| Rechazo clínico | Validación de un escenario | Vuelve al diseño clínico con comentario obligatorio (RF-19) | El validador del cliente | Escenario aprobado |
| Uso de reservas | Desvío frente a la línea base | Contingencia dentro de la línea base; gestión con aprobación del Gerente | Gerente | Plan sin pasar el presupuesto total |

Cada decisión relevante se registra en la wiki o en el issue correspondiente. Brecha: no hay criterios cuantitativos de éxito para todas las categorías ni un método estándar de análisis de decisiones (por ejemplo, matriz de criterios) más allá de lo anterior.

### 8.3 Gestión de riesgos

El plan completo, con la escala de probabilidad e impacto, la matriz y el flujo, está en [[05a-Intro-Gestion-Riesgos]]. En resumen: los riesgos se registran como issues `[RSG-XX]` en la forma «si ocurre esta condición, entonces esta consecuencia», se califican por probabilidad × impacto (Alto 6 a 9, Medio 3 a 4, Bajo 1 a 2), se tratan con evitar, transferir, mitigar o aceptar, y cada uno tiene responsable, plan de acción, plan de contingencia, disparador medible y riesgo residual. Se revisan en cada reunión semanal (los Altos) y en cada hito (todos). Un riesgo cerrado o materializado no se borra.

El registro tiene 20 riesgos. Los 8 de nivel inicial Alto son RSG-01 (médicos sin disponibilidad), RSG-02 (escenario clínico incorrecto), RSG-04 (cambio del contrato de contenido), RSG-05 (menos de 72 FPS), RSG-07 (atraso de la rama A), RSG-10 (Ley 1581), RSG-14 (esfuerzo 3D subestimado) y RSG-20 (la Universidad no provee visores ni servidores). Cubren las categorías que pide la norma: relación con el cliente, riesgos contractuales, tecnología, tamaño y complejidad, entorno, personal, cronograma y presupuesto, y aceptación por el cliente.

| Rol responsable | Riesgos que lidera |
|---|---|
| Gerente de proyecto | 01, 07, 08, 13, 14, 20 |
| Líder de contenido clínico y 3D | 02, 03 |
| Líder de software y arquitectura | 04, 05, 09, 19 |
| Líder de calidad y verificación | 11, 12, 16, 17 |
| Líder de configuración, infraestructura y datos | 06, 10, 15, 18 |

Los riesgos 01, 13, 17 y 20 tienen medidas contractuales que pasan a [[08b-Contrato]]. Los riesgos se comunican a la Universidad en el informe de cada hito, en el caso de los que dependen de ella. Las reservas de cronograma y costo salen de este registro (5.2.4).

### 8.4 Gestión de la configuración

El proceso se caracteriza en [[03a-Mapa-Procesos-Caracterizacion]]; aquí se resume el plan. El proyecto usa GitHub como herramienta automatizada de gestión de la configuración.

| Aspecto | Plan |
|---|---|
| Identificación | Se versionan: documentación (wiki), código, *builds* por visor, *assets* 3D y escenarios clínicos con su acta de aprobación, y los registros (issues) |
| Líneas base | Se congelan en H1 (requisitos), H2 (arquitectura y contrato de contenido), H3a (contenido aprobado) y H6 (*release* final) |
| Control de cambios | Después de cada línea base, todo cambio pasa por una solicitud (6.2). Un escenario modificado después de su aprobación clínica vuelve a validación y no puede liberarse sin su acta vigente (RSG-02, RSG-15) |
| Estado y evaluación | El historial de commits, el de la wiki y los hitos del repositorio permiten reconstruir qué cambió, quién y cuándo |
| Liberación | Solo se despliega la versión de H6 aceptada por el cliente |
| Aviso de cambios | Los cambios a una línea base se comunican a los líderes y, si afectan lo pactado, a la Universidad |
| Responsable | Líder de configuración, infraestructura y datos |

Brecha: no hay un comité formal de control de cambios; sus funciones las cumplen el Gerente y los líderes afectados (6.2). La nomenclatura detallada de versiones de *builds* y *assets* se fija en la arquitectura (ACT-05).

### 8.5 Gestión de la información

El proyecto maneja información propia (documentos, métricas) e información personal de los usuarios (estudiantes, instructores, profesionales), sujeta a la Ley 1581 de 2012 (RNF-09, RSG-10).

| Información | Forma | Dónde | Responsable | Protección |
|---|---|---|---|---|
| Documentación del proyecto | Páginas de la wiki | Wiki | Cada líder, con revisión cruzada | Control de acceso del repositorio |
| Registros de requisitos, riesgos y actividades | Issues y Project | GitHub | Gerente y líderes | Idem |
| Métricas y datos de piloto | Archivos versionados | Wiki o repositorio | Líder de calidad | Datos personales anonimizados o con consentimiento |
| Datos de usuarios del sistema | Base de datos | Servidores de la Universidad | Líder de configuración y datos | Roles, cifrado y política de tratamiento; la Universidad es la responsable del tratamiento |
| Información confidencial del cliente | Documentos y accesos | Repositorios y entornos del proyecto | Gerente | Cláusula de confidencialidad del contrato |

#### 8.5.1 Documentación

Los documentos del proyecto son la wiki (los pasos 1 a 8 y los planes de proceso), los registros de issues, los libros de cálculo, y para el cliente, el informe de cada hito, el informe de verificación, los manuales de usuario y el plan de mantenimiento. Cada documento lo prepara el líder del área y lo revisa otro integrante. La plantilla de cada página es la de la wiki; las versiones base se congelan en los hitos. Brecha: no se definió una lista maestra de documentos con fechas de revisión y lista de distribución por documento.

#### 8.5.2 Comunicación y publicidad

Parcial. Hacia dentro: las reuniones semanales, los issues y la wiki. Hacia el cliente: el Gerente es el punto de contacto, y envía el informe de cada hito y atiende las solicitudes de cambio; las aprobaciones se hacen por escrito. Si un tema no se resuelve en el plazo, se escala del líder al Gerente y de este al patrocinador de la Universidad (por ejemplo, en el caso de médicos que no responden, RSG-01). Los términos y siglas están en la sección 3.

Brecha: no hay un plan de publicidad ni de mercadeo. Queda fuera del alcance del proyecto y de la consultora en este contexto: la divulgación del simulador a los estudiantes corresponde a la Universidad.

### 8.6 Aseguramiento de la calidad

El aseguramiento de la calidad verifica que el trabajo cumpla los planes y los estándares: la política de calidad, los criterios de aceptación de 4.5 y la regla de aprobación clínica. Antes de cada hito, el Líder de calidad y otro integrante revisan los productos con una lista de chequeo y deciden si se aprueba la puerta. El aseguramiento se apoya en la revisión cruzada, la verificación (8.9), la medición (8.7) y los registros de la configuración (8.4). Las no conformidades se registran como issues con responsable y plazo.

Con la Entrega 2, el aseguramiento de la calidad revisa también los KPI de proceso (4.2): un KPI en alerta es un hallazgo que el Líder de calidad lleva a la reunión de seguimiento. La lista de salida de cada hito (KPI-3 de [[E2-03b-KPI-Evaluacion-y-Control-del-Proyecto]]) hace parte de la lista de chequeo.

Brecha: la lista de chequeo de aseguramiento de la calidad y los procedimientos de auditoría no están elaborados como documento propio.

### 8.7 Medición

El proceso está en [[07d-Proceso-Medición]]. Las necesidades de información salen de los requisitos no funcionales, del registro de riesgos y de las decisiones de cada hito, ordenadas por riesgo: primero los FPS y el mareo (RSG-05), la corrección clínica (RSG-02), el SUS (RSG-11) y el atraso de la rama A (RSG-07). Cada medida tiene nombre, unidad, umbral, método y frecuencia. Las medidas de producto son FPS, tiempos de carga, SUS, disponibilidad y cobertura de pruebas. Las de proyecto son el avance de las actividades, el esfuerzo, el costo, el SPI y el CPI (6.3). Los datos se capturan sobre un *build* congelado, los toma una persona y los revisa otra, se guardan versionados y se informan antes de las reuniones semanales y de cada hito. Responsable: Líder de calidad y verificación.

**Plan de medición de la calidad (Entrega 2).** Se suman a las medidas anteriores las 13 medidas de producto ([[E2-01a-Seleccion-Caracteristicas]]), las 4 de calidad en uso ([[E2-02a-Calidad-En-Uso]]) y los 9 KPI de proceso ([[E2-03b-KPI-Evaluacion-y-Control-del-Proyecto]], [[E2-03c-KPI-Medicion]] y [[E2-03d-KPI-Verificacion]]). Las medidas de producto se toman por lote (P1 a P5) y completas en H4; las de calidad en uso, en el piloto (H5), salvo la de salud, que se adelanta con sesiones internas en H4; los KPI, cada semana. Ninguna se ha medido todavía: los valores de [[E2-04a-Ciclo-PDCA]] son simulados.

### 8.8 Revisiones y auditorías

| Revisión | Cuándo | Quién |
|---|---|---|
| Seguimiento de la gerencia | Semanal | Gerente y líderes |
| Revisión de puerta | En H1 a H6 | Gerente, líder de calidad y un revisor cruzado; con el cliente en la aceptación |
| Revisión conjunta con el cliente | En H1, H2, H3a, H5 y H6 | Gerente, líder del área y representante de la Universidad |
| Revisión de pares | Documentos críticos (requisitos, arquitectura, planes de prueba) | Otro integrante, con lista de chequeo |
| Revisión clínica | Por lote P1 a P5 y por complicación | Validador del cliente |
| Retrospectiva | Al cerrar cada lote (P1 a P5) y cada hito | Todo el equipo; las acciones quedan como issues (PR-03) |
| Revisión conjunta de H2 | Antes de aprobar H2 | Líderes de ambas ramas |

Brecha: no hay auditorías planificadas de calidad ni auditorías del cliente más allá de las revisiones de hito. No se identificaron agencias externas que aprueben o regulen algún producto, y la certificación oficial está fuera de alcance.

### 8.9 Verificación y validación

La verificación se detalla en [[07e-Proceso-Verificación]]. En resumen:

- **Verificación** (H4): confirma que el sistema integrado cumple lo especificado. Alcance: los 33 RF, los RNF medibles y el contrato de contenido. Técnicas: inspección y revisión para documentos y protocolos, pruebas dinámicas para funciones, desempeño, carga, seguridad y disponibilidad, y demostración con el validador clínico. Se prioriza por riesgo: primero los FPS, la corrección clínica y la seguridad. Las pruebas de desempeño se corren sobre cada lote P1 a P5 a medida que se entrega, para no descubrir un problema al final. Resultado: informe de verificación y matriz de trazabilidad (ACT-46).
- **Validación con usuarios** (H5): confirma que el sistema sirve para su uso previsto. Es un piloto con estudiantes, instructores y administradores de la Universidad, con el cuestionario SUS ≥ 80 (ACT-47 a ACT-49).
- **Validación clínica** (H3a): aprobación de cada escenario por los médicos del cliente.

**Registro de defectos.** Todo defecto se registra con el formulario «Defecto», con requisito, severidad, semilla, visor y SDK, *build*, versión del protocolo, pasos y evidencia. Un reporte incompleto se devuelve antes de asignarse. Los defectos de protocolo clínico (RNF-12) y de FPS (RNF-04) tienen prioridad. Esta regla salió del ciclo PDCA de [[E2-04a-Ciclo-PDCA]] y apoya el KPI-3 de [[E2-03d-KPI-Verificacion]].

La verificación se hace antes de la validación: no se lleva al piloto un sistema que se cae o produce mareo. Independencia: no hay un equipo independiente de verificación; el Líder de calidad y los ingenieros de QA no construyen el producto, y la revisión cruzada compensa la falta de independencia total. Automatización: el perfilador de Unity y las pruebas automatizables donde sea viable; las pruebas de usabilidad, clínicas y de mareo no se automatizan.

---

## 9. Planes adicionales

Brecha: este PMP no incluye el plan de ingeniería de sistemas (SEMP) ni el plan de desarrollo de software (SDP), los planes de nivel inferior que la norma menciona para productos intensivos en software. Los contenidos equivalentes están repartidos: arquitectura y diseño (ACT-05, ACT-27) y verificación (07e).

Otros planes que el proyecto necesita y su estado:

| Plan | Estado |
|---|---|
| Seguridad y privacidad (RNF-09) | Cubierto en el cronograma por ACT-33 y en 8.5; sin plan separado |
| Instalación y despliegue | Actividad ACT-50; el plan detallado se produce en la transición |
| Capacitación de usuarios | Actividad ACT-53; el contenido se define en la transición |
| Mantenimiento del producto (RNF-11) | Entregable ACT-52; se produce al final del proyecto |
| Soporte durante la garantía | Definido en el contrato ([[08b-Contrato]]) |
| Integración y transición de datos | Parcial: carga inicial de cuentas en ACT-50; sin plan de migración |

---

## 10. Cobertura de la norma, brechas y adaptaciones

### 10.1 Matriz de cobertura de la ISO/IEC/IEEE 16326:2009

Estados: **Completa** (hay contenido suficiente en los pasos 1 a 7 o en este plan), **Parcial** (hay contenido, con una brecha declarada) y **Brecha** (no hay contenido que la cubra).

| Cláusula del PMP | Cláusula de la norma | Estado | Fuente principal |
|---|---|---|---|
| Portada, firmas, historial, prefacio, contenido, listas | 5 (elementos previos) | Completa | Esta página |
| 1.1.1 Propósito, alcance y objetivos | 5.1.1.1 | Completa | 04b, 02c |
| 1.1.2 Supuestos y restricciones | 5.1.1.2 | Completa | 04b |
| 1.1.3 Entregables | 5.1.1.3 | Completa | 04b |
| 1.1.4 Resumen del cronograma y del presupuesto | 5.1.1.4 | Completa | 06b |
| 1.2 Evolución del plan | 5.1.2 | Completa | Esta página |
| 2 Referencias | 5.2 | Parcial | Faltan autor, fecha y vía de acceso de cada referencia |
| 3 Definiciones | 5.3 | Completa | Esta página |
| 4.1 Modelo de procesos | 5.4.1 | Completa | 03a, 04c |
| 4.2 Plan de mejora de procesos | 5.4.2 | Parcial | KPI, PDCA y prácticas (E2-03b a E2-05a); las metas y umbrales no tienen datos históricos y se recalibran con P1 |
| 4.3 Plan de infraestructura | 5.4.3 | Parcial | 06b; faltan instalaciones físicas |
| 4.4 Métodos, herramientas y técnicas | 5.4.4 | Completa | 02, 05, 06, 07 |
| 4.5 Plan de aceptación del producto | 5.4.5 | Completa | RNF, contrato |
| 4.6.1 Interfaces externas | 5.4.6.1 | Parcial | Falta organigrama |
| 4.6.2 Interfaces internas | 5.4.6.2 | Parcial | Falta organigrama |
| 4.6.3 Autoridades y responsabilidades | 5.4.6.3 | Completa | 05a, 06a, 07c |
| 5.1.1 Plan de estimación | 5.5.1.1 | Completa | 06a |
| 5.1.2 Plan de dotación de personal | 5.5.1.2 | Completa | 06b |
| 5.1.3 Plan de adquisición de recursos | 5.5.1.3 | Parcial | Faltan tiempos de entrega y liberación |
| 5.1.4 Plan de capacitación del personal | 5.5.1.4 | Parcial | Solo formación en VR |
| 5.2.1 Actividades de trabajo | 5.5.2.1 | Completa | 04b, ACT |
| 5.2.2 Asignación del cronograma | 5.5.2.2 | Completa | 06b, Roadmap |
| 5.2.3 Asignación de recursos | 5.5.2.3 | Completa | Libro del cronograma |
| 5.2.4 Asignación del presupuesto | 5.5.2.4 | Completa | 06b |
| 5.2.5 Plan de adquisiciones | 5.5.2.5 | Parcial | Faltan plazos y documentos |
| 6.1 Gestión de requisitos | 5.6.1 | Completa | Registro de Requisitos, 07e |
| 6.2 Control de cambios de alcance | 5.6.2 | Parcial | Procedimiento definido en este plan, sin ejecutar |
| 6.3 Control del cronograma | 5.6.3 | Parcial | Umbrales del valor ganado no calibrados |
| 6.4 Control del presupuesto | 5.6.4 | Parcial | Idem |
| 6.5 Aseguramiento de la calidad | 5.6.5 | Parcial | Evaluación de proveedores limitada |
| 6.6 Subcontratistas | 5.6.6 | No aplica, justificado | Sin subcontratos en la línea base |
| 6.7 Cierre del proyecto | 5.6.7 | Parcial | Falta plantilla de lecciones aprendidas |
| 7 Entrega del producto | 5.7 | Completa | 04b, cronograma |
| 8.1 Supervisión y entorno de trabajo | 5.8.1 | Parcial | Falta gestión de conflictos |
| 8.2 Gestión de decisiones | 5.8.2 | Parcial | Definida en este plan |
| 8.3 Gestión de riesgos | 5.8.3 | Completa | 05a, Registro de Riesgos |
| 8.4 Gestión de la configuración | 5.8.4 | Parcial | Sin comité formal |
| 8.5 Gestión de la información | 5.8.5 | Parcial | Sin lista maestra de documentos |
| 8.5.1 Documentación | 5.8.5.1 | Parcial | Idem |
| 8.5.2 Comunicación y publicidad | 5.8.5.2 | Parcial | Sin plan de publicidad (fuera de alcance) |
| 8.6 Aseguramiento de la calidad | 5.8.6 | Parcial | Falta lista de chequeo propia |
| 8.7 Medición | 5.8.7 | Completa | 07d |
| 8.8 Revisiones y auditorías | 5.8.8 | Parcial | Sin auditorías |
| 8.9 Verificación y validación | 5.8.9 | Completa | 07e |
| 9 Planes adicionales | 5.9 | **Brecha** | Sin SEMP ni SDP |
| 11 Anexos e índice | 5.10 | Completa | Sección 11 |

### 10.2 Adaptaciones y limitaciones

- **Norma pensada para organizaciones reales.** La ISO/IEC/IEEE 16326:2009 supone una organización con procesos estándar, historial de proyectos y un cliente que firma. Aquí hay un único proyecto simulado: no hay datos históricos, la firma de este plan es un ejercicio y la mayoría de los elementos organizacionales no aplican.
- **Cliente, calendario y equipo simulados.** La Universidad Nacional de Medicina es el cliente del enunciado, pero no ha validado este plan. Las fechas de 2027 son un calendario hipotético que parte del lunes 4 de enero. La dotación de 16 a 25 personas es un modelo de planificación, distinto del grupo de cinco estudiantes que elabora el plan.
- **Estimaciones.** Las tarifas son una propuesta con fuentes públicas; el factor de enfoque de 0,7 es un supuesto. Son insumos, no mediciones, y se recalibran tras el primer procedimiento.
- **Inclusión por referencia.** La norma permite incorporar contenido por referencia; este PMP resume cada sección y enlaza el detalle solo como apoyo, en lugar de copiar las páginas de la wiki.
- **Procesos organizacionales omitidos.** No se aplican las prácticas de política organizacional y de proceso definido de CMMI (GP 2.1, GG 3), porque exigen un conjunto de procesos estándar que un solo proyecto no tiene ([[07c-Proceso-Evaluación-y-Control-del-Proyecto]], [[07d-Proceso-Medición]]).
- **Versión de la norma.** Los numerales de este plan siguen la ISO/IEC/IEEE 16326:2009, y los procesos citados siguen la ISO/IEC/IEEE 12207:2017. La norma 16326 hace referencia a la edición 2008 de la 12207; los nombres y numerales de las cláusulas pueden diferir en algunos procesos.

### 10.3 Brechas y plan para cerrarlas

| Brecha | Se cierra con | Cuándo |
|---|---|---|
| Calibración de metas y umbrales de los KPI (4.2) | Recalibración con los datos reales del lote P1 | Tras ACT-18 |
| Planes adicionales: SEMP y SDP (9) | Se decide con el cliente si el contrato los exige; el contenido de la arquitectura y la verificación los reemplaza parcialmente | H2 |
| Criterios y calibración del valor ganado (6.3, 6.4) | Primera calibración al terminar P1 | Tras ACT-15 y ACT-18 |
| Lista de chequeo de aseguramiento de la calidad y auditorías (8.6, 8.8) | El Líder de calidad la prepara | Antes de H1 |
| Lista maestra de documentos (8.5.1) | El Líder de configuración la prepara | Antes de H1 |
| Plan de capacitación y adquisiciones completos (5.1.3, 5.1.4, 5.2.5) | Gerente y Líder de configuración | Antes de las compras (semana 2) |
| Cierre: sesión de cierre con el equipo (6.7) | El Gerente fija fecha y participantes | Antes de ACT-54 |

---

## 11. Anexos

**Anexo A. Trazabilidad entre los pasos y este plan.**

| Paso | Contenido | Dónde se usa en el PMP |
|---|---|---|
| 1 Extensión del modelo verbal | Complicaciones intraoperatorias, RNF-12 | 1.1.1, 4.5, 8.9 |
| 2 Requisitos | Actores, necesidades, RF, RNF, RI | 1.1, 4.5, 6.1 |
| 3 Mapa de procesos | 20 procesos de la norma, tipos | 4.1 |
| 4 Alcance, EDT y ciclo de vida | Objetivos, exclusiones, modelo paralelo | 1.1, 4.1, 5.2.1 |
| 5 Riesgos | 20 riesgos, escalas, responsables | 8.3, 5.2.4 |
| 6 Estimación | FPA, Poker, cronograma, presupuesto | 5.1 y 5.2, 6.3 y 6.4 |
| 7 Normativa | Evaluación y control, medición, verificación | 6, 8.7, 8.9 |
| 8 Contrato | Cláusulas de alcance, pagos, penalizaciones y garantía | 1.1.4, 4.5, 5.2.5, 6.2, 7 |

**Anexo B. Hitos y fechas.** H1 22-ene-2027, H2 15-feb-2027, H3b 29-jul-2027, H3a 3-ago-2027, H4 14-sep-2027, H5 14-oct-2027, H6 8-nov-2027. Con reservas, 27-dic-2027. Fecha límite contractual: 31-dic-2027.

**Anexo C. Índice.** Por el tamaño de este documento, el índice se reemplaza por las listas del comienzo y por el menú lateral de la wiki.
