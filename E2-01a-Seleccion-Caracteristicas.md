# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Tipo de documento:** página de trabajo del equipo. La selección está en la tabla de la sección 1. La caracterización y las medidas de cada característica seleccionada **no** van aquí: se registran como issues `[CAR-XX]` y `[MED-XX]` (sección 2).

---

## 1. Selección (ISO/IEC 25010:2011)

Se seleccionan seis de las ocho características (mínimo pedido: tres), a partir de los RNF de la Entrega 1, el modelo verbal y su extensión. Cada inclusión y cada exclusión se justifica. Cuando la justificación se apoya en un RNF, se escribe su número precedido de `#`.

| Característica | ¿Se incluye? (Sí / No) | Justificación | Issue `[CAR-XX]` |
|---|---|---|---|
| Adecuación funcional | Sí | Es la razón de ser del simulador: si una complicación responde distinto al protocolo, el estudiante aprende una conducta clínica equivocada. Lo exige RNF-12 (#41). Además hay una necesidad implícita: la calificación por procedimiento (RF-21, RF-22) decide si el estudiante avanza y ningún RNF pide que sea correcta. | [CAR-01] |
| Eficiencia de desempeño | Sí | Cuatro RNF la motivan: fluidez ≥ 72 FPS (#14), carga del entorno < 5 s (#15), carga de un procedimiento ≤ 2 s (#16) y 500 estudiantes registrados sin degradar esos tiempos (#18). En VR, una caída de cuadros produce mareo (RSG-05). | [CAR-02] |
| Compatibilidad | No | El simulador corre solo en el visor y se comunica con el servicio y la autenticación institucional (RI-03, RI-04) por interfaces definidas en la Entrega 1, cuya disponibilidad se trata como riesgo (RSG-09) y cuyo uso se prueba en RF-01. Ningún RNF exige coexistir con otro software ni intercambiar información con otros sistemas. Se revisa si el cliente pide integraciones nuevas. | — |
| Usabilidad | Sí | Accesibilidad (RNF-07, #17) y una necesidad implícita: proteger las acciones que descartan un intento. La satisfacción (RNF-01, #11) y el aprendizaje sin experiencia en VR (RNF-02, #12) dependen del resultado del uso, así que se miden como calidad en uso en [[E2-02a-Calidad-En-Uso]]. | [CAR-03] |
| Fiabilidad | Sí | RNF-10 (#39) exige disponibilidad ≥ 95 % en uso intensivo. Además, una sesión puede durar 2 horas (RNF-03, #13) y un fallo a mitad de un procedimiento hace perder el intento: necesidad implícita de madurez. Riesgo RSG-18. | [CAR-04] |
| Seguridad | Sí | Los datos de estudiantes y profesionales están protegidos por la Ley 1581 de 2012 (RNF-09, #38; RSG-10). El límite de 2 horas (RNF-03) se llama «seguridad del usuario» en la Entrega 1, pero en la ISO/IEC 25010:2011 es riesgo para la salud del usuario, es decir, calidad en uso (ausencia de riesgo). | [CAR-05] |
| Mantenibilidad | Sí | RNF-08 (#18) pide agregar un procedimiento sin modificar el código de los existentes (modularidad), y la verificación necesita poder reproducir defectos (analizabilidad, necesidad implícita). RNF-11 (#40) pide un plan de mantenimiento: es un entregable que se revisa en H6, y la norma ISO/IEC 25023:2016 mide propiedades del producto, no la existencia de un plan, por lo que ese RNF no tiene medida aquí. | [CAR-06] |
| Portabilidad | No | El contrato fija visores de referencia (Meta Quest 3S como el más débil) y garantiza los umbrales solo en ellos; un visor nuevo se prueba como cambio. La fragmentación de visores y SDK se trata como riesgo (RSG-06) con una capa de abstracción del SDK (ACT-29). Se reevalúa si el cliente amplía los visores. | — |

> **Nota sobre los nombres de la Entrega 1:** el formulario de RNF no usaba exactamente los nombres de la norma. Cada RNF se ubicó en la característica de la ISO/IEC 25010:2011 que le corresponde.

## 2. Caracterización y medidas (en Issues)

Por cada característica incluida se registra:

1. Un issue con el formulario **Característica de calidad** (`[CAR-XX]`): definición adaptada al dominio y necesidades o RNF que la motivan, con el integrante responsable asignado.
2. **Como mínimo dos (2)** medidas de la ISO/IEC 25023:2016 con el formulario **Medida de calidad de producto** (`[MED-XX] <Subcaracterística>: <nombre de la medida>`). Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio.
3. Cada medida se asocia a su característica como **sub-issue**. Se hace desde la medida, después de crearla: se abre el issue `[MED-XX]` → en el panel derecho, **Relationships** → **Add parent** → busque el issue `[CAR-XX]` y selecciónelo.
4. A cada medida se le agrega el label `origen:rnf` o `origen:implicita`.

Mínimo esperado: **3 características y 6 medidas en total**. Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1: se registran como tales (con el label `origen:implicita`) y muestran qué faltó en el levantamiento de requisitos.

## 3. Resumen del plan de medición de producto

Detalle completo (objetivo GQM, pregunta, métrica con definición operativa, escala y umbral) en cada issue `[MED-XX]`. Esta tabla permite ver el plan de un vistazo.

| Característica | Medida | Medida ISO/IEC 25023:2016 | Viene de | Umbral |
|---|---|---|---|---|
| Adecuación funcional | [MED-01] Corrección funcional: respuesta de las complicaciones según el protocolo | FCr-1-G (Functional correctness) | #41 | X = 1 |
| Adecuación funcional | [MED-02] Corrección funcional: métricas y calificación por procedimiento | FCr-1-G (Functional correctness) | Necesidad implícita | X = 1 |
| Eficiencia de desempeño | [MED-03] Comportamiento temporal: carga del entorno y del procedimiento | PTb-2-G (Response time adequacy) | #15, #16 | X₁ < 1 (5 s), X₂ ≤ 1 (2 s) |
| Eficiencia de desempeño | [MED-04] Comportamiento temporal: fluidez (cuadros por segundo) | PTb-5-G (Mean throughput) | #14 | Y ≥ 0,95 (72 FPS) |
| Eficiencia de desempeño | [MED-05] Capacidad: acceso simultáneo de usuarios | PCa-2-G (User access capacity) | #18 | X ≥ 100 (supuesto) |
| Usabilidad | [MED-06] Accesibilidad: funciones usables por personas con discapacidad | UAc-1-G (Accessibility for users with disabilities) | #17 | X ≥ 0,80 por tipo |
| Usabilidad | [MED-07] Protección contra errores de usuario: acciones que descartan un intento | UEp-1-G (Avoidance of user operation error) | Necesidad implícita | X = 1 |
| Fiabilidad | [MED-08] Disponibilidad: servicio disponible en uso intensivo | RAv-1-G (System availability) | #39 | X ≥ 0,95 |
| Fiabilidad | [MED-09] Madurez: tasa de fallos por hora de sesión | RMa-3-G (Failure rate) | Necesidad implícita | X ≤ 0,025 fallos/h |
| Seguridad | [MED-10] Confidencialidad: control de acceso a los datos de los usuarios | SCo-1-G (Access controllability) | #38 | X = 1 |
| Seguridad | [MED-11] Confidencialidad: cifrado de datos personales | SCo-2-G (Data encryption correctness) | #38 | X = 1 |
| Mantenibilidad | [MED-12] Modularidad: independencia de los procedimientos | MMo-1-G (Coupling of components) | #18 | X = 1 |
| Mantenibilidad | [MED-13] Analizabilidad: registro suficiente para reproducir un defecto | MAn-1-G (System log completeness) | Necesidad implícita | X = 1 |

Resultado: **6 características y 13 medidas** (mínimo pedido: 3 y 6). Cuatro medidas vienen de necesidades implícitas (MED-02, MED-07, MED-09 y MED-13): muestran qué faltó en el levantamiento de requisitos de la Entrega 1, que no se modifica.

**Límites.** Los umbrales de MED-02, MED-07, MED-09 y MED-13 son decisiones del equipo, sin referente externo. El umbral de MED-05 depende de un supuesto de concurrencia (20 % de los 500 estudiantes) que es un supuesto del equipo. Ninguna medida se ha tomado todavía: el sistema no está construido.
