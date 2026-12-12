# Entrega 2 · Paso 3b — KPI del proceso: Evaluación y control del proyecto

> **Tipo de documento:** página de KPI de un proceso crítico, creada a partir del molde [[E2-03a-Molde-KPI-Proceso]]. Un KPI mide **el proceso** (cómo trabaja el equipo), no el producto.

---

## 1. Identificación del proceso

- **Proceso:** Evaluación y control del proyecto (ISO/IEC/IEEE 12207:2017, cláusula 6.3.2)
- **Caracterización en la Entrega 1:** [[07c-Proceso-Evaluación-y-Control-del-Proyecto]]
- **Por qué fue crítico:** ocupa el #1 del análisis de Pareto (32 afectaciones: 12 RNF y 20 riesgos) y toca calidad, riesgos y ruta crítica. Con dos ramas paralelas, y la Rama B a solo 3 días de la ruta crítica, una falla aquí sería la causa raíz de detectar tarde los desvíos en las puertas H1 a H6 y de no activar a tiempo las contingencias (ver [[07a-Aplicacion-Normativa]]).

## 2. Objetivo GQM

> Objetivo: **Analizar** el proceso de Evaluación y control del proyecto **con el propósito de** controlarlo **con respecto a** la detección oportuna de desvíos y al cierre de las acciones correctivas, **desde el punto de vista del** Gerente de proyecto, **en el contexto del** proyecto SurgicalSim (12 meses, dos ramas paralelas, siete hitos).

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Los desvíos de cronograma en las actividades críticas o casi críticas se detectan y registran antes de consumir la holgura? | RSG-07 (atraso de la Rama A bloquea la integración; su disparador es un lote con más de una semana de atraso), RSG-14 (esfuerzo 3D subestimado) y las 26 actividades de la ruta crítica; la Rama B tiene 3 días de holgura ([[06b-Presupuesto-Curva-S]]) |
| P2 | ¿Las acciones correctivas que se abren se cierran en el plazo acordado? | RSG-05 (desempeño < 72 FPS y mareo) y RSG-07: sus planes de contingencia dependen de que la acción correctiva se ejecute rápido; ACT-56 (seguimiento y control continuo) |
| P3 | ¿Cada hito se aprueba con la evidencia objetiva exigida por sus criterios de salida? | RNF-04 (#14), RNF-05 (#15), RNF-06 (#16), RNF-10 (#39), RNF-12 (#41) y RNF-01 (#11): los umbrales que se revisan en H3a, H4 y H5; Anexo 2 de [[08b-Contrato]] |

## 4. KPI

La **meta** es el valor que se espera alcanzar; el **umbral de alerta** es el valor a partir del cual el proceso se considera desviado y debe analizarse.

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Oportunidad de detección de desvíos | P1 | X = A/B.<br>B = desvíos del periodo: actividades `[ACT-XX]` críticas o casi críticas cuya fecha de fin proyectada supera la planeada en 3 o más días hábiles.<br>A = desvíos que quedan registrados en el issue de la actividad y en el acta de la reunión de seguimiento de la misma semana en que se cruzó ese valor.<br>Dato: issues `[ACT-XX]` y actas semanales en la wiki. Cuándo: cada semana, acumulado móvil de 8 semanas. | Razón (0 a 1) | X ≥ 0,95 | X < 0,85 | Tres días es la holgura de la Rama B: un atraso de esa magnitud ya consume toda la holgura. La reunión semanal garantiza detectarlo en cinco días hábiles como máximo, por eso se espera casi el 100 %. Por debajo de 0,85, 3 de cada 20 desvíos se detectan tarde. |
| KPI-2 Cierre a tiempo de acciones correctivas | P2 | X = A/B.<br>B = acciones correctivas (issues con responsable y plazo, según 07c) cuyo plazo venció en el periodo.<br>A = las que se cerraron dentro del plazo y con su efecto verificado.<br>Dato: issues de acciones correctivas. Cuándo: cada semana, acumulado móvil de 8 semanas. | Razón (0 a 1) | X ≥ 0,90 | X < 0,75 | Los planes de contingencia de RSG-05 y RSG-07 (reordenar lotes, optimizar escenas) se miden en semanas. Dejar vencer más de una cuarta parte de las acciones indica que el equipo acumula pendientes. Valores definidos por el equipo, sin referente externo. |
| KPI-3 Criterios de salida de hito con evidencia | P3 | X = A/B.<br>B = criterios de salida del hito (Anexo 2 del contrato y 04c).<br>A = criterios con evidencia objetiva registrada (informe de Medición o de Verificación, acta o resultado) en la fecha de la revisión de puerta.<br>Dato: lista de salida del hito en la wiki. Cuándo: en cada revisión de puerta (H1 a H6). | Razón (0 a 1) | X = 1 | X < 0,90 | Un hito no se cierra con criterios sin evidencia, salvo una decisión explícita del Gerente registrada en el acta. Con unos 10 criterios por hito, 0,90 equivale a un criterio sin evidencia, y es el límite de lo que se puede dejar pasar sin analizarlo. |

> Estos KPI miden cómo trabaja el equipo (oportunidad, cumplimiento), no el estado del producto. Los índices de valor ganado (SPI y CPI del [[08a-PMP]]) miden el avance del proyecto y se usan como entrada de este proceso, no como su KPI.
