# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3 ([[03a-Mapa-Procesos-Caracterizacion]] y `docs/mapa-procesos.md`)._

## Modelo seleccionado

**Modelo paralelo** (híbrido secuencial – paralelo – secuencial), con hitos de control entre etapas y retroalimentación correctiva acotada.

- **Tramo común inicial, secuencial:** Requisitos de los interesados → Requisitos de sistema/software → Arquitectura.
- **Tramo paralelo, dos ramas simultáneas:**
  - **Rama A — Contenido clínico y 3D:** Diseño clínico → Producción de contenido 3D → Validación clínica.
  - **Rama B — Software:** Diseño del software → Construcción del software.
- **Tramo común final, secuencial:** Integración (une las dos ramas) → Verificación → Validación con usuarios → Transición.

Es el modelo que representa el workflow `.github/workflows/mapa-procesos-paralelo.yml`.

![Modelo de ciclo de vida paralelo de SurgicalSim](imagenes/ciclo-vida-surgicalsim.png)

## Orden y relación entre los procesos seleccionados

### Etapas, hitos y dependencias

Cada etapa termina en un **hito** que actúa como puerta de control: la siguiente etapa solo empieza cuando el hito se aprueba. Estos hitos serán los Milestones del repositorio en el Paso 6.

| # | Proceso (12207:2017) | Tramo | Depende de | Entrega a | Hito al terminar |
|---|---|---|---|---|---|
| 1 | Definición de necesidades y requisitos de los interesados (6.4.2) | Común inicial | Contrato firmado (Suministro) | 2 | — |
| 2 | Definición de requisitos de sistema/software (6.4.3) | Común inicial | 1 | 3 | **H1. Línea base de requisitos aprobada** |
| 3 | Definición de la arquitectura (6.4.4) | Común inicial | 2 | 4 y 7 | **H2. Arquitectura y contrato de contenido aprobados** |
| 4 | A1. Diseño clínico de procedimientos y complicaciones (6.4.5) | Rama A | 3 | 5 | — |
| 5 | A2. Producción de contenido 3D (6.4.7) | Rama A | 4 | 6 | — |
| 6 | A3. Validación clínica del contenido (6.4.11) | Rama A | 5 | 9 | **H3a. Contenido clínicamente aprobado** |
| 7 | B1. Diseño del software (6.4.5) | Rama B | 3 | 8 | — |
| 8 | B2. Construcción del software (6.4.7) | Rama B | 7 | 9 | **H3b. Software construido** |
| 9 | Integración (6.4.8) | Común final | 6 **y** 8 | 10 | — |
| 10 | Verificación (6.4.9) | Común final | 9 | 11 | **H4. Sistema integrado y verificado** |
| 11 | Validación con usuarios (6.4.11) | Común final | 10 | 12 | **H5. Aceptación del cliente** |
| 12 | Transición (6.4.10) | Común final | 11 | Universidad | **H6. Entrega final** |

### Por qué este orden

1. **Los requisitos van primero y son compartidos.** Las dos ramas necesitan la misma línea base: la rama A, para saber qué procedimientos, métricas y complicaciones debe diseñar; la rama B, para saber qué módulos construir. Por eso el tramo inicial es secuencial y termina en H1.
2. **La arquitectura es el punto de bifurcación.** Este proceso define el **contrato de contenido**: el formato en que cada procedimiento y cada escenario de complicación se carga en el motor, y el presupuesto de polígonos y texturas que garantiza 72 FPS. Con ese acuerdo (H2), cada rama trabaja contra la misma interfaz sin esperar a la otra. Sin H2 no habría paralelismo: el software no sabría qué contenido va a recibir y los modeladores no sabrían qué límites respetar.
3. **Las ramas son independientes entre sí, pero no aisladas.** Ninguna rama necesita los resultados de la otra para avanzar. La rama B usa **contenido de prueba** en el formato del contrato de contenido mientras la rama A produce el real. Los equipos sí se coordinan (por ejemplo, si un procedimiento necesita un tipo de interacción nueva con el instrumental), pero eso es una decisión de diseño acordada, no una dependencia de orden.
4. **Las ramas no tienen la misma longitud.** La rama A tiene un proceso más, la validación clínica, porque la extensión del Paso 1 obliga a que el 100 % de los escenarios tenga aprobación médica antes de liberarse (RF-19, RNF-12). En la práctica, la rama A es la candidata a ruta crítica; esto se confirmará con el PERT del Paso 6.
5. **La integración espera a las dos ramas.** Solo se integra contenido **ya aprobado** clínicamente (H3a) en un software **ya construido** (H3b). Integrar contenido sin aprobar haría que el sistema verificado contuviera escenarios que luego podrían cambiar.
6. **Verificar antes de validar.** Primero se comprueba que el sistema cumple lo especificado (Verificación: RF, ≥ 72 FPS, tiempos de carga, límite de 2 horas, disponibilidad, seguridad). Después se comprueba que sirve a sus usuarios reales (Validación: piloto con SUS ≥ 80). Llevar a estudiantes a un piloto con un sistema que se cae o produce mareo invalidaría el resultado del SUS.
7. **La transición cierra el ciclo.** Solo se despliega lo que el cliente aceptó (H5). La operación y el mantenimiento quedan fuera del ciclo del proyecto (ver [[04b-Declaracion-Alcance]]).

### Retroalimentación permitida

El modelo no es rígido: admite tres ciclos de corrección, todos acotados y controlados por Gestión de la configuración.

| Desde | Hacia | Cuándo |
|---|---|---|
| A3. Validación clínica | A1. Diseño clínico | El médico rechaza un escenario (el rechazo exige comentario, RF-19). Vuelve solo ese escenario, no toda la rama. |
| Verificación | A2. Producción de contenido o B2. Construcción | Una prueba falla (por ejemplo, una escena baja de 72 FPS o un RF no se cumple). |
| Validación con usuarios | B2. Construcción | El piloto pide ajustes de usabilidad para alcanzar SUS ≥ 80. |

Un cambio en los requisitos después de H1 no reinicia el ciclo: entra como solicitud de cambio, se evalúa en Evaluación y control del proyecto y, si se aprueba, actualiza la línea base.

### Trabajo por lotes dentro de la rama A

Dentro de la rama A, los cinco procedimientos no avanzan como un solo bloque. Mientras el procedimiento 1 está en validación clínica, el procedimiento 2 puede estar en producción 3D y el 3 en diseño clínico. Esto aprovecha mejor a los médicos validadores (que no tienen dedicación completa) y permite que un rechazo afecte solo a un procedimiento. No cambia el modelo: la rama sigue terminando en un único hito (H3a), cuando los cinco están aprobados.

### Relación con los procesos estratégicos y de apoyo

Los procesos estratégicos y de apoyo **no son etapas** del ciclo: acompañan a todas las etapas durante los 12 meses.

- **Planificación** y **Evaluación y control** revisan cada hito (H1 a H6) antes de abrir la etapa siguiente. **Gestión de riesgos** revisa el perfil de riesgos en cada hito.
- **Gestión de la calidad** fija los criterios que usan Verificación y las dos validaciones; **Aseguramiento de la calidad** revisa los productos antes de cada hito.
- **Gestión de la configuración** congela una línea base en H1 (requisitos), H2 (arquitectura), H3a (contenido aprobado) y H6 (*release* final).
- **Medición** aporta los datos de FPS, tiempos de carga, SUS y disponibilidad a Verificación y Validación.
- **Gestión de la infraestructura** y **Gestión de recursos humanos** garantizan que cada rama tenga sus visores de referencia y sus especialistas antes de empezar.

## Justificación

El RFP no impone un modelo de ciclo de vida, así que elegirlo le corresponde a la consultora como proveedor, dentro de la planificación del suministro (6.1.2) y de la tarea de definir el modelo de ciclo de vida del proyecto (6.3.1). El equipo lo eligió por cuatro razones del dominio:

**1. El dominio tiene dos tipos de trabajo distintos que pueden avanzar al mismo tiempo.** Un simulador quirúrgico en VR no es solo software. Una parte del esfuerzo es contenido: guiones clínicos, modelos 3D de anatomía e instrumental, animaciones de las complicaciones. Lo hacen médicos y modeladores 3D, no programadores, y tiene su propio criterio de aceptación (la aprobación clínica). La otra parte es el motor y la plataforma, que hacen los desarrolladores. Hacerlas en secuencia dejaría a un equipo parado mientras el otro trabaja.

**2. El plazo de 12 meses favorece el paralelismo.** Con un modelo en cascada, la producción de contenido 3D (la tarea más larga) tendría que esperar a que terminara el diseño del software, o al revés. El modelo paralelo reduce la duración total a la longitud de la rama más larga, no a la suma de ambas.

**3. La validación clínica necesita su propio espacio.** La extensión del Paso 1 hace de la corrección clínica un requisito de calidad obligatorio (RNF-12). En una rama propia, la validación tiene tiempo asignado, responsables propios (los médicos) y un hito explícito (H3a). En un modelo de un solo flujo quedaría mezclada con las pruebas generales del software.

**4. El riesgo de integración está controlado.** El riesgo típico de los modelos paralelos es que las ramas no encajen al final. Este modelo lo reduce con dos decisiones: el contrato de contenido acordado en H2, y el uso de contenido de prueba en la rama B desde el principio.

**Alternativas consideradas y descartadas:**

| Modelo | Por qué no se eligió |
|---|---|
| Cascada | Obliga a hacer contenido y software uno después del otro; no cabe en 12 meses y deja la validación clínica al final, cuando corregir es más caro. |
| Incremental (por procedimiento) | Es una alternativa razonable por la escalabilidad del RFP. Se descartó porque cada incremento repetiría todo el ciclo para un solo procedimiento, cuando el motor, la plataforma y la evaluación son comunes a los cinco y conviene construirlos una vez. Su ventaja principal (no esperar a terminar todo el contenido) se recoge con el trabajo por lotes dentro de la rama A. |
| Espiral | Pensado para proyectos con alta incertidumbre técnica y análisis de riesgo formal en cada vuelta. Es demasiado pesado para el tamaño y el contexto de este proyecto. |

**Limitación reconocida.** El modelo depende de que la arquitectura (H2) quede bien definida. Si el contrato de contenido cambia después de H2, las dos ramas tendrían que rehacer trabajo. Por eso el equipo registra este punto como riesgo en el Paso 5 y le asigna a la arquitectura una revisión conjunta con los responsables de ambas ramas antes de aprobar H2.
