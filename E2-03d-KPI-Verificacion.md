# Entrega 2 · Paso 3d — KPI del proceso: Verificación

> **Tipo de documento:** página de KPI de un proceso crítico, creada a partir del molde [[E2-03a-Molde-KPI-Proceso]]. Un KPI mide **el proceso** (cómo trabaja el equipo), no el producto.

---

## 1. Identificación del proceso

- **Proceso:** Verificación (ISO/IEC/IEEE 12207:2017, cláusula 6.4.9)
- **Caracterización en la Entrega 1:** [[07e-Proceso-Verificación]]
- **Por qué fue crítico:** ocupa el #6 del ranking global (18 afectaciones) y es el primero entre los procesos clave que impactan a la vez calidad, riesgos y ruta crítica: 9 RNF medibles, 5 riesgos (RSG-02, RSG-05, RSG-10, RSG-16 y RSG-18) y 4 actividades de ruta crítica con holgura cero (ACT-42, ACT-43, ACT-45 y ACT-46). Es la puerta técnica antes del piloto (H5): si falla, pueden liberarse defectos graves, como mareo por caídas de FPS o incumplimiento de protocolos clínicos (ver [[07a-Aplicacion-Normativa]]).

## 2. Objetivo GQM

> Objetivo: **Analizar** el proceso de Verificación **con el propósito de** controlarlo y mejorarlo **con respecto a** la cobertura de lo que se verifica y la detección temprana y corrección oportuna de defectos, **desde el punto de vista del** Líder de calidad y verificación, **en el contexto del** proyecto SurgicalSim.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Cada requisito que debe verificarse en H4 tiene su prueba ejecutada y su resultado registrado? | Los 33 RF y los 9 RNF verificados en H4 según el Anexo 2 de [[08b-Contrato]]: RNF-03 (#13), RNF-04 (#14), RNF-05 (#15), RNF-06 (#16), RNF-07 (#17), RNF-08 (#18), RNF-09 (#38), RNF-10 (#39) y RNF-12 (#41); ACT-42 (plan y casos) y ACT-46 (matriz de trazabilidad) |
| P2 | ¿Los defectos se encuentran antes de H4 y no en el piloto? | RSG-02 (escenario clínico incorrecto), RSG-05 (< 72 FPS y mareo) y RSG-10 (Ley 1581); el piloto ocurre en ACT-48, con solo 7 días hábiles de ajustes (ACT-49) |
| P3 | ¿Los defectos encontrados se corrigen y se reverifican dentro de la ventana corta entre la integración y H4? | ACT-43, ACT-44 y ACT-45 (10 días hábiles, del 20 de agosto al 2 de septiembre de 2027, con holgura cero); RSG-16 (complicaciones aleatorias impiden pruebas repetibles) |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Cobertura de verificación | P1 | X = A/B.<br>B = requisitos a verificar en H4: 33 RF + 9 RNF = 42.<br>A = requisitos con prueba ejecutada y resultado (aprobado o fallido) en la matriz de trazabilidad de ACT-46.<br>Dato: matriz de trazabilidad requisito-prueba-resultado. Cuándo: cada semana desde ACT-43; el valor de control es el de la última semana antes de H4 (3 de septiembre de 2027). | Razón (0 a 1) | X = 1 en H4 | X < 0,90 al empezar la última semana | Un requisito sin prueba no está verificado y el contrato exige que cada criterio de aceptación esté probado en H4. Con 0,90 faltarían 4 o más requisitos de 42 a una semana de la puerta, y ACT-46 no podría cerrar el informe. |
| KPI-2 Eficacia de eliminación de defectos (DRE) | P2 | X = E / (E + D), la métrica de proceso vista en clase.<br>E = defectos registrados por la verificación (incremental por lote P1 a P5 y la de H4) antes de H4.<br>D = defectos encontrados después, durante el piloto (ACT-48).<br>Dato: issues de defectos con su fecha y la actividad que los encontró. Cuándo: se calcula al cerrar H4 y se actualiza al cerrar el piloto; una versión parcial se calcula al cerrar cada lote. | Razón (0 a 1) | X ≥ 0,90 | X < 0,80 | En el ejemplo visto en clase, 90 % es el nivel de partida de un equipo. Aquí se exige ese nivel porque un defecto que llega al piloto cuesta más: el piloto tiene 7 días hábiles de ajuste (ACT-49) y un defecto de FPS o de protocolo clínico invalidaría la medición del SUS. Con 0,80, 1 de cada 5 defectos escapa. D nunca se conoce del todo (limitación de la métrica). |
| KPI-3 Tiempo de ciclo de corrección | P3 | X = promedio de días hábiles entre el registro de un defecto y su reverificación aprobada.<br>Solo cuentan los defectos que exigen corrección en producción 3D (A2) o en construcción (B2).<br>Dato: fechas de apertura y de cierre de los issues de defectos. Cuándo: cada semana, promedio de los defectos cerrados en las últimas 4 semanas. | Días hábiles | X ≤ 5 | X > 7 | La ventana de ACT-43 a ACT-45 dura 10 días hábiles: con un ciclo de 5 días cabe una vuelta completa de corrección y reverificación dentro de ella. Con más de 7 días no se alcanza a reverificar antes del cierre. Valores derivados del cronograma. |

> **Recuerde:** el DRE y el tiempo de ciclo miden cómo trabaja el equipo al verificar. Que el simulador alcance 72 FPS es una medida de producto ([MED-04] del Paso 1), no un KPI.
