# Paso 1 — Extensión del Modelo Verbal

## Funcionalidad adicional propuesta por el equipo

**Decisión del equipo: simulación de complicaciones intraoperatorias (no forma parte del enunciado original).**

El modelo verbal plantea la práctica y repetición de procedimientos sin riesgo para el paciente. Sobre esa base, el equipo añade que, durante un procedimiento, se presenten eventos imprevistos como hemorragia, paro cardíaco o reacción adversa a un medicamento. Para activar la complicación, el instructor podrá observar en modo espectador la sesión activa de sus estudiantes asignados y activarla en el momento que considere pedagógicamente útil. El sistema también podrá activarla de forma aleatoria según el nivel de experiencia del usuario. El estudiante debe reconocer la complicación y tomar decisiones para controlarla, y el sistema registra sus acciones y el tiempo de reacción para incluirlos en la evaluación.

## Requisito de calidad asociado

**Adecuación funcional — corrección funcional (ISO/IEC 25010:2011).**

Cada complicación simulada debe comportarse según un protocolo clínico validado por un médico especialista. El 100 % de los escenarios de complicaciones debe contar con la aprobación de revisión clínica antes de liberarse a los estudiantes, y el comportamiento del simulador ante cada decisión del usuario debe coincidir con el protocolo en el 100 % de los casos de prueba definidos (RNF-12).

## Justificación de la decisión

El enunciado habla de adquirir habilidades prácticas sin riesgo, pero en cirugía real una parte crítica de la competencia es manejar lo inesperado. Una complicación mal simulada puede enseñar una conducta clínica incorrecta; por eso la extensión se centra en la corrección clínica y exige validación médica y coincidencia total con el protocolo antes de liberar cada escenario.
