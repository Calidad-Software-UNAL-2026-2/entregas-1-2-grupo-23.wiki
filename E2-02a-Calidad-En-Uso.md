# Entrega 2 · Paso 2a — Calidad en uso

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 2 se documenta en esta página. La calidad en uso siempre se define para **un usuario, una tarea y un contexto** determinados (ISO/IEC 25010:2011 y medidas de la ISO/IEC 25022:2016).

---

## 1. Escenarios de uso

Cada escenario indica el **actor** (de la Entrega 1, página [[02b-Actores]]), la **tarea** que realiza y las **condiciones** en que la realiza (dispositivo, entorno, restricciones del dominio). Cada medida de la sección 3 se asocia a uno de estos escenarios; un mismo escenario puede servir para varias medidas.

| Escenario | Actor | Tarea | Condiciones |
|---|---|---|---|
| ESC-01 Primera sesión sin experiencia en realidad virtual | Estudiante de medicina (o profesional en ejercicio) que nunca ha usado un visor VR | Completar el tutorial de navegación y seleccionar un procedimiento del catálogo, sin ayuda externa (RF-08, RF-09, RF-04, RF-05) | Sala de práctica de la Universidad, visor Meta Quest 3S (el visor de referencia más débil), primera sesión del usuario, sin instructor al lado |
| ESC-02 Práctica prolongada con una complicación | Estudiante de medicina | Realizar un procedimiento completo, enfrentar una complicación automática (RF-15) y resolverla según el protocolo, en una sesión continua de hasta 2 horas | Meta Quest 3S, aviso a los 105 minutos y corte a los 120 (RF-12); sesiones de 60 y de 90 minutos o más, para distinguir el efecto de la duración |
| ESC-03 Uso con adaptaciones de accesibilidad | Persona con discapacidad visual, auditiva, motriz o cognitiva (cinco por tipo) | Configurar las adaptaciones (RF-13) y completar un procedimiento corto | Meta Quest 3S; uso sentado, subtítulos, alto contraste e instrucciones paso a paso según el tipo; con un observador que registra éxito y problemas |
| ESC-04 Piloto de aceptación | Estudiante de medicina y profesional en ejercicio | Realizar un procedimiento completo con una complicación y responder el cuestionario SUS al final | Grupo piloto de la Universidad de al menos 30 personas, visores de referencia, después de H4 (ACT-47 y ACT-48) |

## 2. Selección de características de calidad en uso

Se seleccionan cuatro de las cinco características (mínimo pedido: tres), a partir de los RNF de la Entrega 1, el modelo verbal y su extensión. Cada inclusión y cada exclusión se justifica.

| Característica | ¿Se incluye? (Sí / No) | Justificación |
|---|---|---|
| Efectividad | Sí | RNF-02 (#12) pide que el 90 % de los usuarios nuevos complete el tutorial y seleccione un procedimiento sin ayuda externa. Esa es una proporción de tareas completadas sin asistencia. |
| Eficiencia | No | Ningún RNF fija un tiempo para una tarea del usuario. En un simulador de entrenamiento, terminar más rápido no es mejor por sí mismo: apurarse ante una complicación sería un mal resultado pedagógico, y el tiempo de reacción ya es una métrica del propio simulador (RF-21). Se reevalúa si el cliente fija tiempos objetivo. |
| Satisfacción | Sí | RNF-01 (#11) exige SUS ≥ 80 y el contrato lo verifica en el piloto (H5). Es el único RNF de la Entrega 1 que mide la opinión del usuario. |
| Ausencia de riesgo | Sí | RNF-03 (#13) limita la sesión a 2 horas para evitar fatiga, y RSG-05 es el riesgo de mareo por baja fluidez. Es la característica propia de la realidad virtual: el producto puede dañar la salud del usuario. Ningún RNF mide el efecto real sobre la salud (necesidad implícita). |
| Cobertura del contexto | Sí | RNF-07 (#17) exige que el simulador sea usable por personas con cuatro tipos de discapacidad. Cada tipo es un contexto de uso distinto del contexto principal. |

## 3. Medidas de calidad en uso

Hay **una medida de la ISO/IEC 25022:2016 por característica seleccionada** (mínimo pedido: 3 en total). El objetivo usa la plantilla de Basili, desde el punto de vista del actor del escenario: *"Analizar [el sistema o módulo] con el propósito de evaluarlo con respecto a [característica], desde el punto de vista de [actor], en el contexto de [escenario]"*.

| ID | Característica | Objetivo (Basili) | Medida 25022 (código y nombre) | Escenario | Métrica y definición operativa | Escala | Umbral y justificación | Características de producto (Paso 1) que la influyen |
|---|---|---|---|---|---|---|---|---|
| QU-01 | Efectividad | Analizar el tutorial y la selección de procedimiento del simulador con el propósito de evaluarlos con respecto a la efectividad, desde el punto de vista del estudiante sin experiencia en VR, en el contexto de ESC-01. | `Ef-1-G` — Tasks completed | ESC-01 | X = A/B.<br>B = usuarios sin experiencia previa en VR que intentan la tarea (completar el tutorial y seleccionar un procedimiento).<br>A = los que la completan sin ayuda externa en su primera sesión; si piden ayuda o abandonan, no cuentan.<br>La norma cuenta tareas únicas; aquí la tarea es única y se cuenta por usuario.<br>Dato: observador con hoja de registro, más el registro de la sesión (RF-20).<br>Cuándo: piloto [ACT-48](#130), con un subgrupo de al menos 20 usuarios sin experiencia en VR, que se confirma en el protocolo del piloto [ACT-47](#131). | Razón (0 a 1) | X ≥ 0,90. Sale de [RNF-02](#12). | [CAR-03](#134) [MED-07, protección contra errores](#144), [CAR-02](#133) [MED-03, tiempos de carga que desorientan al usuario nuevo](#140) y [CAR-01](#132) (funciones RF-08 y RF-09) |
| QU-02 | Satisfacción | Analizar el simulador con el propósito de evaluarlo con respecto a la satisfacción, desde el punto de vista del estudiante y del profesional en ejercicio, en el contexto de ESC-04. | `SUs-1-G` — Overall satisfaction | ESC-04 | X = promedio del puntaje SUS de los participantes.<br>Puntaje SUS de cada participante: cada uno de los 10 ítems se responde de 1 a 5; en los ítems impares se resta 1 a la respuesta, en los pares se resta la respuesta a 5; se suman los 10 valores y se multiplica por 2,5 (0 a 100).<br>Dato: cuestionario SUS en español al terminar el procedimiento.<br>Cuándo: piloto [ACT-48](#130), al menos 30 participantes. | Intervalo (0 a 100) | X ≥ 80. Sale de [RNF-01](#11) y se verifica como criterio de H5 (Anexo 2 del contrato). | [CAR-02](#133) [MED-04, fluidez](#141), [CAR-03](#134) ([MED-06](#143) y [MED-07](#144)) y [CAR-01](#132) [MED-01, realismo de las complicaciones](#138) |
| QU-03 | Ausencia de riesgo | Analizar las sesiones de práctica del simulador con el propósito de evaluarlas con respecto a la ausencia de riesgo para la salud, desde el punto de vista del estudiante, en el contexto de ESC-02. | `RHe-1-G` — User health reporting frequency | ESC-02 | X = A/B.<br>B = usuarios que completan la sesión de prueba.<br>A = usuarios que reportan en el cuestionario posterior a la sesión mareo, náusea, malestar visual, dolor de cabeza o fatiga con intensidad moderada o mayor (2 o más en una escala de 0 a 3).<br>Se informa por separado para sesiones de menos de 60 minutos y de 90 minutos o más (la nota 2 de la medida sugiere ponderar por duración de uso).<br>Dato: cuestionario de síntomas de una página, aplicado justo al terminar.<br>Cuándo: sesiones internas de H4 (señal temprana) y piloto [ACT-48](#130). | Razón (0 a 1) | X ≤ 0,10. **Decisión del equipo**, sin referente externo verificado: [RNF-03](#13) y [RNF-04](#14) buscan evitar fatiga y mareo pero no fijan una tolerancia. El valor se valida con el experto clínico y se recalibra con los datos del piloto. | [CAR-02](#133) [MED-04, fluidez: la caída de cuadros provoca mareo](#141) y [CAR-03](#134) [MED-06, accesibilidad](#143) |
| QU-04 | Cobertura del contexto | Analizar el simulador con el propósito de evaluarlo con respecto a la cobertura del contexto, desde el punto de vista de las personas con discapacidad, en el contexto de ESC-03. | `CCm-1-G` — Context completeness | ESC-03 | X = A/B.<br>B = contextos de uso requeridos: 5 (usuario sin discapacidad y usuarios con discapacidad visual, auditiva, motriz y cognitiva).<br>A = contextos en los que la tarea de ESC-03 alcanza una efectividad (`Ef-1-G`) de al menos 0,80 y ningún participante reporta síntomas graves (3 en la escala de QU-03).<br>Dato: hoja de registro del observador y cuestionario de síntomas, con 5 usuarios por contexto.<br>Cuándo: piloto [ACT-48](#130). | Razón (0 a 1) | X = 1 (los 5 contextos). Sale de [RNF-07](#17), que exige una adaptación para cada tipo con éxito ≥ 80 %. | [CAR-03](#134) [MED-06, accesibilidad](#143) y [CAR-02](#133) [MED-04, comportamiento temporal](#141) |

> **Nota:** el cuestionario SUS se aplica con su cálculo estándar. El umbral de QU-02 no sale de una tabla de interpretación: sale del RNF-01 de la Entrega 1.
>
> **Nota:** la calidad de producto influye en la calidad en uso, pero no la garantiza. En la última columna se enlazan los issues `[CAR-XX]` del Paso 1.

## 4. Conexión con los requisitos y con los riesgos

| RNF o riesgo de la Entrega 1 | Medida en uso que lo cubre |
|---|---|
| RNF-01 (#11) satisfacción | QU-02 |
| RNF-02 (#12) aprendizaje sin experiencia en VR | QU-01 |
| RNF-03 (#13) sesiones de hasta 2 horas | QU-03 (efecto en la salud) y prueba funcional del corte a los 120 minutos (Anexo 2 del contrato) |
| RNF-07 (#17) accesibilidad | QU-04 y [MED-06](#143) del Paso 1 |
| RSG-05 mareo | QU-03 |
| RSG-11 no se alcanza SUS ≥ 80 | QU-02 |

**Límites.** Ningún valor se ha medido: el sistema no está construido. Las medidas se toman en el piloto (H5), cuando ya no queda margen para cambios grandes de diseño, por lo que QU-03 se adelanta con sesiones internas en H4. El tamaño de los grupos (20 usuarios sin experiencia, 5 por tipo de discapacidad, 30 en el piloto) es una propuesta del equipo.
