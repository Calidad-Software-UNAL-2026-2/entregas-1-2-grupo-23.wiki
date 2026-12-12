# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

> **Contexto.** Esta declaración toma como entrada la línea base de requisitos del Paso 2 (módulos MOD-00 a MOD-07, RF-01 a RF-33, RNF-01 a RNF-12) y el mapa de procesos del Paso 3 ([[03a-Mapa-Procesos-Caracterizacion]]). El EDT sigue el modelo de ciclo de vida paralelo definido en [[04c-Modelo-Ciclo-Vida]].

## 1. Objetivos del proyecto

| Objetivo | Descripción |
|---| :---- |
| **OG** — Objetivo general | Desarrollar e implantar en la Universidad Nacional de Medicina, en un plazo de 12 meses, SurgicalSim: un simulador de procedimientos quirúrgicos en realidad virtual que permita a estudiantes y profesionales en ejercicio practicar y repetir cirugías sin riesgo para pacientes reales. |
| **OE-1** — Procedimientos | Entregar al menos cinco procedimientos quirúrgicos comunes simulados, con contenido clínico aprobado por médicos especialistas del grupo multidisciplinario (MOD-02, MOD-03). |
| **OE-2** — Evaluación | Implementar métricas de rendimiento que evalúen objetivamente la competencia del usuario en cada intento (MOD-05). |
| **OE-3** — Retroalimentación | Integrar retroalimentación en tiempo real durante la simulación y retroalimentación personalizada del instructor después de ella (MOD-06). |
| **OE-4** — Complicaciones *(extensión del equipo, Paso 1)* | Simular complicaciones intraoperatorias (hemorragia, paro cardíaco, reacción adversa a medicamentos), activables por el instructor o de forma automática, con el 100 % de los escenarios validados clínicamente antes de liberarse (MOD-04, RNF-12). |
| **OE-5** — Gestión | Proveer a los administradores las herramientas para gestionar usuarios, contenido y seguimiento del progreso (MOD-01, MOD-07). |
| **OE-6** — Preparación para la meta del cliente | Dejar la plataforma desplegada, con administradores e instructores capacitados y capacidad para atender a más de 500 estudiantes, de modo que la Universidad pueda cumplir su meta de capacitación en el primer año de implementación (RNF-08). |

> **Nota sobre OE-6.** El RFP plantea capacitar a más de 500 estudiantes "en el primer año de implementación", que empieza **después** de los 12 meses de desarrollo. El equipo interpreta que esa meta es del cliente. El compromiso del proyecto es entregar un sistema capaz de soportarla, no capacitar directamente a los 500 estudiantes (ver sección 4).

## 2. Restricciones del proyecto

| Tipo | Restricción |
|---| :---- |
| Tiempo | El desarrollo debe completarse en 12 meses, según el RFP. |
| Tecnológica | La simulación se desarrolla en **Unity** y los entornos y objetos con **herramientas de modelado 3D** (RFP). |
| Tecnológica | El simulador debe funcionar de manera fluida en visores de realidad virtual de uso común, autónomos y conectados a PC. El equipo fija visores de referencia para poder medir RNF-04 a RNF-06 (≥ 72 FPS en el 95 % del tiempo de sesión, carga < 5 s, nuevo procedimiento ≤ 2 s). |
| Tecnológica | La interacción se hace con los controladores estándar de los visores; no se usan dispositivos hápticos especializados. |
| Seguridad del usuario | Las sesiones no pueden superar 2 horas continuas (RNF-03). |
| Normativa | El tratamiento de datos personales de los usuarios debe cumplir la Ley 1581 de 2012 de protección de datos personales (RNF-09). |
| Normativa / inclusión | El simulador debe ofrecer adaptaciones para personas con discapacidad (RNF-07). |
| Dominio | Ningún escenario clínico puede liberarse sin la aprobación de un médico especialista (RF-19, RNF-12). El proyecto depende de la disponibilidad de los médicos del grupo multidisciplinario del cliente. |
| Gestión | El presupuesto no está definido en el RFP; se estima en el Paso 6 (FPA, Planning Poker y PERT) y se fija en el contrato. |
| Gestión | El trabajo se gestiona en GitHub (wiki, Issues, Project y Actions), y su historial es la evidencia del proceso. |

### Supuestos

Lo siguiente no lo dice el RFP, pero el plan depende de ello. Si alguno no se cumple, se trata como riesgo (Paso 5).

| Supuesto | Por qué importa |
|---| :---- |
| El grupo multidisciplinario del cliente asigna médicos especialistas con disponibilidad regular para diseñar y aprobar el contenido clínico. | Sin ellos no avanza la rama A ni se cumple RNF-12. |
| La Universidad provee los visores para los usuarios finales y la infraestructura de servidores donde se instala la plataforma. | Delimita lo que el proyecto adquiere (solo visores de referencia). |
| La Universidad cuenta con un servicio de autenticación institucional al que se puede integrar el inicio de sesión. | RF-01 y RI-03 dependen de él. |
| La Universidad facilita un grupo piloto de estudiantes e instructores para la validación. | Es la única forma de medir el SUS ≥ 80 (RNF-01). |

## 3. Qué entra en el alcance

- **Gestión de usuarios y accesos (MOD-01):** inicio de sesión con credencial institucional, cuentas, roles (estudiante, instructor, administrador, profesional en ejercicio, experto clínico validador) y nivel de experiencia (RF-01 a RF-03).  
- **Catálogo y selección de procedimientos (MOD-02):** catálogo con al menos cinco procedimientos, detalle, selección y repetición ilimitada (RF-04 a RF-07).  
- **Simulación e interacción en realidad virtual (MOD-03):** entorno quirúrgico, controladores VR, tutorial y navegación intuitiva, manipulación de instrumental, pausa, aviso del límite de 2 horas y adaptaciones de accesibilidad (RF-08 a RF-13).  
- **Simulación de complicaciones intraoperatorias (MOD-04), extensión del equipo:** activación manual y automática, tres tipos de complicación, respuesta según protocolo clínico, registro del tiempo de reacción y aprobación clínica previa (RF-14 a RF-19).  
- **Evaluación y métricas de rendimiento (MOD-05):** registro de acciones, métricas, calificación, historial y comparación de intentos (RF-20 a RF-24).  
- **Retroalimentación e instrucción (MOD-06):** retroalimentación en tiempo real, revisión del instructor y comentarios personalizados (RF-25 a RF-28).  
- **Administración de contenido y seguimiento (MOD-07):** alta y actualización de procedimientos, habilitación, monitoreo, reportes y biblioteca de escenarios de complicación (RF-29 a RF-33).  
- **Requisitos transversales (MOD-00):** usabilidad (SUS ≥ 80), desempeño, accesibilidad, escalabilidad, seguridad y privacidad, fiabilidad y mantenibilidad (RNF-01 a RNF-11).  
- **Contenido clínico y 3D** de los cinco procedimientos y de sus escenarios de complicación: guiones clínicos, modelos 3D del quirófano, anatomía e instrumental, animaciones, y actas de aprobación clínica.  
- **Verificación y validación:** pruebas de todos los RF y RNF en los visores de referencia, y una validación piloto con usuarios de la Universidad (cuestionario SUS).  
- **Transición:** instalación en la infraestructura de la Universidad, carga inicial de cuentas, capacitación de administradores e instructores, manuales de usuario y el **plan de mantenimiento** (RNF-11).  
- **Gestión del proyecto:** PMP, contrato, registro de riesgos, cronograma, presupuesto, seguimiento y control de configuración.

## 4. Qué NO entra en el alcance

- **La capacitación directa de los más de 500 estudiantes** y la **operación** del simulador durante el primer año de implementación. Las ejecuta la Universidad; el proyecto entrega el sistema y capacita a quienes lo van a administrar y enseñar (ver nota de OE-6).  
- **El mantenimiento evolutivo después de la entrega**, más allá del periodo de garantía que fije el contrato. El proyecto entrega el plan de mantenimiento, pero no lo ejecuta.  
- **Procedimientos quirúrgicos adicionales a los cinco** del alcance. La plataforma permite agregarlos (RNF-08, RF-29), pero su producción y validación clínica serían un nuevo acuerdo.  
- **La compra de visores de realidad virtual para los usuarios finales.** El proyecto solo adquiere los visores de referencia que necesita para desarrollar y probar.  
- **Dispositivos hápticos** (retroalimentación de fuerza) y cualquier hardware distinto de los visores y controladores de uso común.  
- **Sesiones colaborativas multijugador** (varios estudiantes o estudiante e instructor dentro del mismo entorno). Fue una alternativa evaluada por el equipo en el Paso 1 y no se seleccionó.  
- **Grabación y reproducción en 3D de las sesiones.** Se propuso en el Paso 1, pero la especificación resuelve la revisión del instructor con el registro de acciones, las métricas y los comentarios por marca de tiempo (RF-20, RF-26, RF-27).  
- **Grupos o cursos gestionados por el instructor** (crear grupos, invitar estudiantes, habilitar módulos, fechas de entrega). En la especificación, la asignación estudiante–instructor la hace el administrador (RF-02) y la habilitación de procedimientos también (RF-30).  
- **Gestión de varias instituciones** (registro de instituciones, planes de suscripción, representante institucional). El sistema se entrega para la Universidad Nacional de Medicina.  
- **Notificaciones fuera de la plataforma** (correo, mensajes al celular). Las notificaciones son internas (RF-27).  
- **Integración con sistemas académicos o LMS** de la Universidad (por ejemplo, envío de calificaciones). Solo se integra la autenticación con la credencial institucional.  
- **Acreditación o certificación oficial** del simulador o de sus contenidos ante entidades de salud o educación. La corrección clínica se garantiza con la aprobación de los médicos del grupo multidisciplinario.

> Los criterios de aceptación y las exclusiones no se redactan como secciones separadas: quedan cubiertos implícitamente por los requisitos no funcionales y por lo declarado aquí como fuera de alcance.

## 5. EDT / WBS

El EDT está **orientado a entregables** y organizado según el ciclo de vida paralelo: el primer nivel sigue las etapas del modelo (requisitos, arquitectura, las dos ramas simultáneas, integración y pruebas, transición), más la gestión del proyecto, que es transversal. Los paquetes de trabajo del último nivel serán la base de las actividades del cronograma (Issues `[ACT-XX]`) en el Paso 6.

![EDT de SurgicalSim](imagenes/edt-surgicalsim.png)

| Código | Elemento del EDT | Entregable / criterio de terminado |
|---| :---- |---|
| **1** | **SurgicalSim** | Simulador desplegado y aceptado por la Universidad |
| **1.1** | **Gestión del proyecto** |  |
| 1.1.1 | Plan de gestión del proyecto (PMP) | PMP aprobado según ISO/IEC/IEEE 16326 |
| 1.1.2 | Contrato | Contrato firmado con la Universidad |
| 1.1.3 | Gestión de riesgos | Registro de riesgos actualizado |
| 1.1.4 | Seguimiento y control | Informes de avance por hito |
| 1.1.5 | Gestión de calidad y configuración | Plan de calidad, líneas base y registro de liberaciones |
| **1.2** | **Requisitos** |  |
| 1.2.1 | Necesidades de negocio e interesados | Páginas 02b–02d aprobadas |
| 1.2.2 | Especificación de requisitos (RF, RNF, interfaz) | Línea base de requisitos aprobada |
| **1.3** | **Arquitectura** |  |
| 1.3.1 | Documento de arquitectura | Arquitectura aprobada |
| 1.3.2 | Contrato de contenido | Formato de contenido y presupuesto de desempeño aprobados |
| **1.4** | **Contenido clínico y 3D** (rama A) |  |
| 1.4.1 | Guiones clínicos de los 5 procedimientos | Guiones revisados por especialistas |
| 1.4.2 | Escenarios de complicación | Especificación de hemorragia, paro cardíaco y reacción adversa |
| 1.4.3 | Modelos y animaciones 3D | Quirófano, anatomía e instrumental dentro del presupuesto de desempeño |
| 1.4.4 | Paquetes de contenido validados | Actas de aprobación clínica (100 % de escenarios) |
| **1.5** | **Software** (rama B) |  |
| 1.5.1 | Diseño del software | Especificación de diseño y modelo de datos |
| 1.5.2 | Cliente VR | Catálogo, simulación, complicaciones y retroalimentación en tiempo real (MOD-02, MOD-03, MOD-04, MOD-06) |
| 1.5.3 | Plataforma de gestión | Usuarios, evaluación e historial, revisión del instructor y administración (MOD-01, MOD-05, MOD-06, MOD-07) |
| 1.5.4 | Base de datos y servicios | Datos de usuarios, sesiones y resultados protegidos (RNF-09) |
| **1.6** | **Integración y pruebas** |  |
| 1.6.1 | Sistema integrado | 5 procedimientos cargados y funcionando en los visores de referencia |
| 1.6.2 | Informe de verificación | Todos los RF y RNF probados, con matriz de trazabilidad |
| 1.6.3 | Informe de validación con usuarios | Piloto con SUS ≥ 80 y aceptación del cliente |
| **1.7** | **Transición** |  |
| 1.7.1 | Despliegue en la Universidad | Sistema en producción |
| 1.7.2 | Capacitación de administradores e instructores | Usuarios clave capacitados |
| 1.7.3 | Manuales de usuario | Manuales entregados |
| 1.7.4 | Plan de mantenimiento | Plan aprobado (RNF-11) |
| 1.7.5 | Cierre | Acta de entrega final |

## 6. Índice de entregables del proyecto

A continuación se enumeran todos los artefactos que componen este proyecto, dónde viven y qué contienen, a modo de índice rápido de todo el repositorio.

| Artefacto | Ubicación | Contenido, según la rúbrica |
|---| :---- |---|
| Extensión del modelo verbal | Wiki: `01-Extension-Modelo-Verbal` | Funcionalidad adicional no contemplada explícitamente en el enunciado, junto con el requisito de calidad asociado, señaladas como decisión del equipo. |
| Tailoring de requisitos (referencia) | Wiki: `02a-Tailoring-Normativo-Requisitos` | Ejemplo resuelto de *tailoring* de ISO/IEC/IEEE 12207 y CMMI, articulado con BABOK v3, para el proceso de requisitos. Material de referencia, no es un entregable evaluable por sí mismo. |
| Actores | Wiki: `02b-Actores` | Actores y roles mencionados o inferibles del modelo verbal y de su extensión. |
| Necesidades del negocio | Wiki: `02c-Necesidades-Negocio` | El porqué de alto nivel del proyecto: qué problema de negocio resuelve. |
| Necesidades de los interesados | Wiki: `02d-Necesidades-Interesados` | Necesidades derivadas de los actores y de las necesidades de negocio: qué requiere cada actor para que la necesidad de negocio se satisfaga. |
| Requisitos de interfaz | Wiki: `02e-Requisitos-Interfaz` | Interacciones con otros sistemas o servicios mencionados o inferidos (APIs, pasarelas de pago, notificaciones, etc.). |
| Requisitos funcionales/no funcionales | Issues: módulos (`tipo:modulo`, issues padre) y requisitos (`tipo:funcional` / `tipo:no-funcional`, sub-issues) + Project, vista **Registro de Requisitos** | Requisitos de solución: funcionales, agrupados por módulo del sistema, y no funcionales. |
| Mapa de procesos (completo) | Wiki: `03a-Mapa-Procesos-Caracterizacion` | Selección justificada de los procesos del ciclo de vida (estratégicos, de apoyo y clave), con su desglose de Entradas, Actividades, Salidas y Recursos, y el diagrama del mapa de procesos resultante. |
| Mapa de procesos (clave, generado) | `docs/mapa-procesos.md` | Representación interactiva, generada por el workflow de GitHub Actions, de las Entradas, Actividades, Salidas y Recursos de los procesos clave seleccionados. |
| Tailoring de planificación (referencia) | Wiki: `04a-Tailoring-Normativo-Planificacion-Proyecto` | Ejemplo resuelto de *tailoring* de ISO/IEC/IEEE 12207 y CMMI para el proceso de planificación del proyecto. Material de referencia, no es un entregable evaluable por sí mismo. |
| Alcance, EDT y entregables | Wiki: `04b-Declaracion-Alcance` | Objetivos, restricciones, declaración de alcance (qué entra y qué no entra en el proyecto) y Estructura de Desglose del Trabajo (EDT/WBS), con su diagrama correspondiente. |
| Modelo de ciclo de vida | Wiki: `04c-Modelo-Ciclo-Vida` | Definición formal y justificada del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3, con su representación gráfica. |
| Introducción a gestión de riesgos | Wiki: `05a-Intro-Gestion-Riesgos` | *Tailoring* de ISO/IEC/IEEE 12207 y CMMI aplicado a la gestión de riesgos, con cita textual de las cláusulas seleccionadas, e introducción de cómo el equipo la abordará. |
| Registro de riesgos | Issues (label `riesgo`) + Project, vista **Registro de Riesgos** | Riesgos identificados, documentados con causa, efecto, responsable, análisis cualitativo (probabilidad × impacto) y plan de acción, consolidados como línea base de riesgos del proyecto. |
| Introducción a estimación + FPA/Planning Poker | Wiki: `06a-Intro-Estimacion` | *Tailoring* de ISO/IEC/IEEE 12207 y CMMI aplicado a la estimación, el cronograma y el presupuesto, con cita textual de las cláusulas seleccionadas; estimación de esfuerzos mediante Análisis de Puntos de Función (FPA) y Planning Poker. |
| Cronograma, PERT y ruta crítica | Issues (label `actividad`) + Project, vista **Roadmap** | Cronograma por hitos y actividades, con estimación PERT (optimista, más probable, pesimista), análisis de ruta crítica y diagrama de Gantt. |
| Presupuesto y curva S | Wiki: `06b-Presupuesto-Curva-S` | Presupuesto con reservas de contingencia y de gestión, integrado en una tabla o gráfico de curva S. |
| Aplicación normativa (identificación y selección) | Wiki: `07a-Aplicacion-Normativa` | Identificación de los procesos involucrados en la gestión de calidad, riesgos y ruta crítica, y selección justificada de un mínimo de tres procesos críticos, siguiendo el principio de Pareto. |
| Caracterización de procesos (una por proceso) | Wiki: `07b-Molde-Caracterizacion-Proceso` (molde, no se modifica) y una página por proceso (`07c-Proceso-<Nombre>`, `07d-Proceso-<Nombre>`, ...) | Caracterización de cada proceso seleccionado según ISO/IEC/IEEE 12207 y CMMI, con cita textual de cada cláusula, y narrativa de implementación que integra explícitamente todos los elementos seleccionados. |
| PMP | Wiki: `08a-PMP` | Estructura del Plan de Gestión del Proyecto según la ISO 16326:2009, con la cobertura explícita de cada sección de la norma a partir de lo desarrollado en los Pasos 1 a 7. |
| Contrato | Wiki: `08b-Contrato` | Contrato del proyecto, según la forma y estructura explicada en clase. |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto (por ejemplo, al duplicar el molde de caracterización del Paso 7 para procesos adicionales) debe añadirse **tanto a este índice como a la barra de navegación** (`_Sidebar.md`). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
