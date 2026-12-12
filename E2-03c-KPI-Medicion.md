# Entrega 2 · Paso 3c — KPI del proceso: Medición

> **Tipo de documento:** página de KPI de un proceso crítico, creada a partir del molde [[E2-03a-Molde-KPI-Proceso]]. Un KPI mide **el proceso** (cómo trabaja el equipo), no el producto.

---

## 1. Identificación del proceso

- **Proceso:** Medición (ISO/IEC/IEEE 12207:2017, cláusula 6.3.7)
- **Caracterización en la Entrega 1:** [[07d-Proceso-Medición]]
- **Por qué fue crítico:** ocupa el #3 del ranking global (31 afectaciones: 11 RNF medibles y los disparadores de los 20 riesgos). Casi todos los requisitos de SurgicalSim tienen un umbral numérico, y sin un proceso formal de medición no se puede comprobar que se cumplan ni activar a tiempo las contingencias (ver [[07a-Aplicacion-Normativa]]).

## 2. Objetivo GQM

> Objetivo: **Analizar** el proceso de Medición **con el propósito de** controlarlo **con respecto a** la cobertura, la confiabilidad y la oportunidad de las medidas del proyecto, **desde el punto de vista del** Líder de calidad y verificación, **en el contexto del** proyecto SurgicalSim.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Se toman todas las medidas del plan de medición con la frecuencia definida? | RNF-04 (#14), RNF-05 (#15), RNF-06 (#16), RNF-10 (#39) y RNF-01 (#11), que tienen umbral numérico; las necesidades de información ordenadas por riesgo en 07d |
| P2 | ¿Los datos son confiables: tomados sobre un *build* congelado y revisados por una segunda persona antes de guardarse? | RSG-05 (desempeño < 72 FPS), RSG-18 (disponibilidad ≥ 95 % no demostrable) y RSG-11 (SUS ≥ 80), cuya decisión depende de datos creíbles |
| P3 | ¿Los informes de medición llegan a tiempo para decidir en la reunión semanal y en cada hito? | RSG-07 y RSG-14 (sus disparadores se alimentan con datos de avance y esfuerzo); ACT-56 (seguimiento y control) y las revisiones de H1 a H6 |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Cobertura del plan de medición | P1 | X = A/B.<br>B = mediciones programadas en el periodo: cada medida del plan con su frecuencia (por ejemplo, FPS por lote, avance semanal de actividades).<br>A = mediciones realizadas en la semana prevista.<br>Dato: calendario del plan de medición y archivos de datos versionados en la wiki. Cuándo: cada semana, acumulado móvil de 8 semanas. | Razón (0 a 1) | X ≥ 0,95 | X < 0,85 | El plan de 07d fija nombre, método y frecuencia de cada medida, así que lo programado debe cumplirse. Con 0,85, 3 de cada 20 mediciones se omiten y alguna decisión de hito quedaría sin dato. Valores definidos por el equipo. |
| KPI-2 Datos con doble revisión | P2 | X = A/B.<br>B = mediciones registradas en el periodo.<br>A = las que tienen constancia de que un segundo integrante las revisó antes de guardarlas (aprobación en el commit o en el archivo versionado) y se tomaron sobre un *build* congelado identificado.<br>Dato: historial de la wiki. Cuándo: cada semana. | Razón (0 a 1) | X = 1 | X < 0,95 | Es una regla de 07d: un integrante toma el dato y otro lo revisa. No hay razón para tolerar excepciones, pero la alerta se fija en 0,95 porque una medición sin revisar por semana, de unas 20, aún se corrige antes de la reunión. |
| KPI-3 Informes entregados a tiempo | P3 | X = A/B.<br>B = reuniones semanales de seguimiento y revisiones de hito del periodo.<br>A = las que tuvieron el informe de métricas publicado en la wiki antes de empezar.<br>Dato: fecha de la última edición del informe y hora de la reunión. Cuándo: cada semana, acumulado móvil de 8 semanas. | Razón (0 a 1) | X ≥ 0,90 | X < 0,75 | 07d exige comunicar los resultados antes de cada reunión semanal y de cada hito para que Evaluación y control decida con datos. Si menos de 3 de cada 4 informes llegan a tiempo, la decisión se toma con datos viejos. Valores definidos por el equipo. |
