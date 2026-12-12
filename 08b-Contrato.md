# Contrato de desarrollo de software — SurgicalSim

> **Naturaleza de este documento.** Es un modelo didáctico de contrato de desarrollo de software, con la estructura vista en clase: identificación, qué se entrega, tiempo y dinero, propiedad intelectual, confidencialidad, garantía y soporte, penalizaciones, terminación anticipada, resolución de disputas, ley aplicable y firmas. Las cláusulas están adaptadas a los riesgos y al dominio de SurgicalSim. Un contrato real debe revisarse con un abogado, porque las reglas cambian según el país. Los datos de las partes (nombres, identificaciones, direcciones, representantes, fecha y lugar de firma) son ficticios. El precio, el margen, los porcentajes y los plazos son propuestas del equipo y se negocian (ACT-01 del cronograma).

**Tipo de contrato: precio fijo con pagos ligados a hitos.** Se eligió porque los requisitos del RFP están claros, se congelan en H1 (22 de enero de 2027) y tienen criterios medibles. En un contrato de precio fijo el proveedor asume el riesgo de que el trabajo cueste más de lo previsto; por eso el precio incluye las reservas de contingencia y de gestión del presupuesto ([[06b-Presupuesto-Curva-S]]) y un margen. Lo que el cliente pide fuera de la línea base se trata aparte, por el control de cambios (cláusula 5), a tarifas por rol; así el precio fijo no se convierte en un cheque en blanco para ninguna de las partes. Se descartaron el costo más honorario fijo (hay poca incertidumbre sobre lo que se pide) y el costo más porcentaje del costo (el proveedor ganaría más gastando más).

---

## Cláusula 1. Identificación de las partes

**Lugar y fecha:** Medellín, 4 de enero de 2027.

**EL CLIENTE:** Universidad Nacional de Medicina, identificada con NIT 900.000.001-1, con domicilio en la Calle 10 n.° 20-30, Medellín, representada por Mariana Restrepo Gómez, identificada con cédula de ciudadanía 1.000.000.001, en calidad de Decana de la Facultad de Medicina.

**EL PROVEEDOR:** Consultora Grupo 23 S.A.S., identificada con NIT 900.000.002-2, con domicilio en la Carrera 30 n.° 40-50, Medellín, representada por Camilo Torres Ríos, identificado con cédula de ciudadanía 1.000.000.002, en calidad de Gerente general.

Los datos de las partes, incluidos los nombres, los NIT y las direcciones, son ficticios: el contrato es un modelo para este ejercicio.

**Preámbulo.** La Universidad, en colaboración con hospitales y un grupo multidisciplinario de médicos, educadores y expertos en tecnología, necesita un método de enseñanza que permita a los estudiantes de medicina y a los profesionales en ejercicio adquirir y perfeccionar habilidades quirúrgicas sin poner en riesgo a pacientes reales. Publicó una solicitud de propuesta para un simulador de cirugía en realidad virtual. El Proveedor presentó una propuesta técnica y económica y fue seleccionado. Las partes celebran este contrato bajo las condiciones siguientes.

**Documentos del contrato.** Forman parte de este contrato: el Anexo 1 (especificación del producto), el Anexo 2 (criterios de aceptación), el Anexo 3 (calendario de hitos y pagos), el Anexo 4 (tarifas para cambios) y el Anexo 5 (responsabilidades del Cliente). Si hay contradicción, prevalece el texto de las cláusulas, y después el Anexo 2, el Anexo 1, el Anexo 3 y los demás.

---

## Cláusula 2. Objeto y alcance: qué se entrega

**2.1 Objeto.** El Proveedor desarrollará, entregará, desplegará y dará garantía al software **SurgicalSim**, un simulador de procedimientos quirúrgicos en realidad virtual para la práctica y repetición sin riesgo, según el **Anexo 1**, que es la base para decidir si el producto cumple.

**2.2 Alcance.** El alcance cubre diseño, desarrollo, pruebas, implementación, garantía y soporte, y comprende:

| Componente | Contenido |
|---|---|
| Software | Siete módulos: acceso y cuentas, catálogo y selección de procedimientos, simulación e interacción en realidad virtual, simulación de complicaciones, evaluación y métricas, retroalimentación e instrucción, administración y reportes. Son 33 requisitos funcionales y 12 requisitos no funcionales |
| Contenido clínico y 3D | **Cinco** procedimientos quirúrgicos comunes, con quirófano, anatomía, instrumental y animaciones, más tres escenarios de complicación intraoperatoria (hemorragia, paro cardíaco y reacción adversa a un medicamento) |
| Verificación y validación | Pruebas de todos los requisitos en los visores de referencia y un piloto con usuarios de la Universidad con el cuestionario SUS |
| Transición | Despliegue en la infraestructura de la Universidad, carga inicial de cuentas, capacitación de administradores e instructores, manuales de usuario por rol, plan de mantenimiento y entrega del código fuente con las instrucciones para construirlo |
| Documentación | Documento de arquitectura, informe de verificación con matriz de trazabilidad, actas de aprobación clínica e informes de cada hito |

**2.3 Funcionalidad adicional propuesta por el Proveedor.** La simulación de complicaciones intraoperatorias no figura en el RFP. El Proveedor la propuso como valor agregado y forma parte del objeto, con su requisito de calidad: el 100 % de los escenarios debe contar con aprobación clínica antes de liberarse y su comportamiento debe coincidir con el protocolo en el 100 % de los casos de prueba (RNF-12).

**2.4 Exclusiones.** No forman parte del objeto, y su inclusión es un cambio (cláusula 5):

- La capacitación directa de los más de 500 estudiantes y la operación del simulador durante el primer año de implementación, que corresponden a la Universidad.
- Procedimientos quirúrgicos adicionales a los cinco.
- La compra de visores para los usuarios finales, dispositivos hápticos y cualquier hardware distinto de los visores y controladores de uso común.
- Sesiones multijugador, grabación y reproducción 3D de sesiones, grupos o cursos gestionados por el instructor, gestión de varias instituciones, notificaciones por correo o celular, e integración con sistemas académicos o plataformas de aprendizaje.
- La acreditación o certificación oficial del simulador o de su contenido ante entidades de salud o educación.
- El mantenimiento evolutivo posterior al periodo de garantía.

**2.5 Naturaleza educativa.** SurgicalSim es una herramienta de formación. No es un dispositivo para diagnosticar, tratar ni decidir sobre pacientes reales, y el Cliente no lo usará para esos fines.

**2.6 Contenido clínico.** Los protocolos clínicos los aporta y los valida el grupo multidisciplinario del Cliente. El Proveedor responde por que el simulador reproduzca fielmente el protocolo aprobado; el Cliente responde por la corrección científica del protocolo. Ningún escenario se libera a los estudiantes sin el acta de aprobación de un médico especialista del Cliente, y esa aprobación nunca se entiende dada de forma tácita.

---

## Cláusula 3. Tiempo: plazos y calendario

**3.1 Inicio.** El plazo corre desde la firma del contrato. La fecha prevista de inicio es el 4 de enero de 2027 (el calendario completo es hipotético y parte de ese lunes).

**3.2 Hitos.** El trabajo se divide en las fases siguientes, que terminan en un hito que se aprueba con el procedimiento de aceptación (cláusula 7):

| Hito | Qué se entrega | Fecha prevista |
|---|---|---|
| H1 | Línea base de requisitos aprobada | 22 de enero de 2027 |
| H2 | Arquitectura y contrato de contenido aprobados | 15 de febrero de 2027 |
| H3b | Software construido | 29 de julio de 2027 |
| H3a | Contenido clínicamente aprobado | 3 de agosto de 2027 |
| H4 | Sistema integrado y verificado | 14 de septiembre de 2027 |
| H5 | Aceptación del Cliente tras el piloto | 14 de octubre de 2027 |
| H6 | Entrega final: despliegue, manuales, capacitación, plan de mantenimiento y acta de entrega | 8 de noviembre de 2027 |

**3.3 Plazo máximo.** El Proveedor se obliga a entregar H6 a más tardar el **27 de diciembre de 2027**, que ya incluye las reservas de cronograma del plan (4,4 semanas de contingencia y 2,1 semanas de gestión) y deja 4 días hábiles de margen frente al plazo de 12 meses del RFP (31 de diciembre de 2027). Las fechas de los hitos son fechas previstas: su incumplimiento no causa penalización por sí solo, pero el Proveedor informará al Cliente por escrito en cuanto prevea un atraso de más de cinco días hábiles y presentará un plan de recuperación.

**3.4 Prórroga del plazo.** El plazo se extiende, día por día, por las causas siguientes, sin penalización para el Proveedor:

| Causa | Qué cuenta como atraso |
|---|---|
| Los validadores clínicos no responden una solicitud de validación en 5 días hábiles | Los días hábiles transcurridos después del quinto |
| El Cliente no entrega los servidores, la autenticación institucional o el entorno de despliegue (Anexo 5) en la fecha acordada | Los días hasta la entrega |
| El Cliente no pone a disposición el grupo piloto del tamaño y en las fechas acordadas | Los días hasta que el grupo esté disponible |
| El Cliente no responde o no aprueba una revisión en el plazo de la cláusula 7 | Los días de demora |
| Un cambio aprobado según la cláusula 5 | Los días fijados en el cambio |
| Fuerza mayor o caso fortuito (cláusula 15) | Los días de duración del evento |

**3.5 Suspensión.** Si el atraso del Cliente en una de esas causas supera 30 días calendario seguidos, el Proveedor puede reprogramar su equipo. Los costos de espera y de reactivación del equipo se pagan al Cliente, al precio de las tarifas del Anexo 4, por los días en que el equipo no pudo trabajar en otra cosa.

---

## Cláusula 4. Dinero: precio y forma de pago

**4.1 Precio.** El precio total fijo del contrato es de **mil sesenta millones seiscientos mil pesos colombianos (COP $1.060.600.000)**, más el impuesto sobre las ventas (IVA) que corresponda según la ley, que se factura por separado.

**Cómo se forma el precio.** El presupuesto del proyecto es de $964,2 millones (mano de obra, costos directos, reserva de contingencia y reserva de gestión, [[06b-Presupuesto-Curva-S]]) y el Proveedor aplica un margen del 10 %. Esa estructura es una propuesta del Proveedor, y el margen se negocia.

**4.2 Alcance del precio.** El precio cubre todo lo descrito en la cláusula 2, incluidas la adquisición de los visores de referencia, los equipos y las licencias que el Proveedor necesita para desarrollar y probar, y la garantía de la cláusula 10. No hay ajuste por inflación ni por la tasa de cambio. No cubre las licencias de producción que la Universidad necesite por su propia operación (cláusula 9.4) ni los cambios aprobados.

**4.3 Pagos.** El precio se paga por hitos, lo que reduce el riesgo para ambas partes. El detalle está en el Anexo 3.

| Pago | Condición | Porcentaje | Valor (COP, sin IVA) |
|---|---|---|---|
| 1. Anticipo | Firma del contrato | 15 % | 159.090.000 |
| 2. H1 | Aceptación de la línea base de requisitos | 5 % | 53.030.000 |
| 3. H2 | Aceptación de la arquitectura y el contrato de contenido | 10 % | 106.060.000 |
| 4. H3b | Aceptación del software construido | 15 % | 159.090.000 |
| 5. H3a | Aceptación del contenido clínicamente aprobado | 20 % | 212.120.000 |
| 6. H4 | Aceptación del sistema integrado y verificado | 10 % | 106.060.000 |
| 7. H5 | Aceptación tras el piloto | 10 % | 106.060.000 |
| 8. H6 | Aceptación de la entrega final | 10 % | 106.060.000 |
| 9. Retención | Fin del periodo de garantía sin defectos pendientes | 5 % | 53.030.000 |
| **Total** | | **100 %** | **1.060.600.000** |

El anticipo cubre la compra temprana de equipos, visores y licencias, y el arranque del equipo: según la curva S, el proyecto gasta unos $173 millones en las primeras cuatro semanas. Los pagos acumulados hasta la aceptación de H3a (65 %, unos $689 millones) cubren el costo base acumulado en ese punto (unos $674 millones), así que el Proveedor no financia al Cliente.

**4.4 Facturación y plazo de pago.** El Proveedor factura el pago cuando el acta de aceptación del hito está firmada, y el Cliente paga dentro de los 30 días calendario siguientes al recibo de la factura. El pago tardío causa intereses de mora a la tasa máxima legal permitida. Si el atraso en un pago supera 45 días calendario, el Proveedor puede suspender el trabajo hasta que se regularice el pago, con derecho a la prórroga de la cláusula 3.4.

**4.5 Reembolso del anticipo.** Si el contrato termina por incumplimiento del Proveedor antes de H1, este devuelve la parte del anticipo que no corresponda al trabajo y a las compras ya realizadas, que quedan a disposición del Cliente.

---

## Cláusula 5. Control de cambios

**5.1 Línea base.** Los requisitos del Anexo 1 se afinan hasta H1 sin costo, siempre que no agreguen funcionalidades. Desde H1 son una línea base: cualquier cambio de alcance, requisitos, contrato de contenido (después de H2), cronograma o precio se tramita así.

**5.2 Procedimiento.**

1. Cualquiera de las partes presenta una solicitud de cambio por escrito, con descripción, motivo y urgencia.
2. El Proveedor evalúa el impacto en alcance, calidad, plazo, costo y riesgos, y responde en un máximo de **5 días hábiles**.
3. Los cambios que afecten precio o plazo solo se ejecutan cuando ambas partes firman la modificación. Mientras tanto, el Proveedor sigue con el trabajo de la línea base.
4. El costo del cambio se calcula con las tarifas por rol del Anexo 4 y el esfuerzo estimado; una vez acordado, es de precio fijo.
5. El cambio aprobado actualiza el cronograma y los hitos afectados. Nada se sobrescribe: el historial del cambio queda registrado.

**5.3 Escenarios previstos.**

| Escenario | Tratamiento |
|---|---|
| El Cliente pide ampliar el alcance (procedimientos adicionales, nuevas funcionalidades, integración con sistemas académicos) | Cambio pagado, con el trámite de 5.2. Un procedimiento adicional exige además su validación clínica |
| El Cliente cambia un protocolo clínico ya aprobado | Cambio pagado: el escenario vuelve a diseño, producción y validación clínica |
| Cambia el contrato de contenido después de H2 | Cambio pagado si lo pide el Cliente. Si lo pide el Proveedor por una limitación técnica propia, es a su costo |
| Los especialistas del Cliente discrepan sobre un protocolo | El Cliente designa a un coordinador clínico cuya decisión prevalece. El tiempo de espera de la decisión extiende el plazo (3.4) |
| Un escenario es rechazado en la validación clínica | El rechazo exige un comentario. El Proveedor corrige y presenta de nuevo hasta dos veces por escenario sin costo. Una tercera revisión originada en un cambio de criterio del Cliente es un cambio pagado |
| El criterio de accesibilidad (RNF-07) se interpreta de forma distinta | Las partes lo precisan por escrito antes de H1, a partir del Anexo 1. Después de H1, un criterio más exigente es un cambio |
| El Cliente quiere un visor de menor capacidad que los de referencia | Los umbrales de desempeño (RNF-04 a RNF-06) se garantizan solo en los visores de referencia (Anexo 2). Un nuevo visor se prueba como cambio |

---

## Cláusula 6. Obligaciones de las partes

**6.1 Del Proveedor.** Ejecutar el proyecto con el plan de gestión del proyecto ([[08a-PMP]]); informar el avance al Cliente en cada hito; mantener personal con los perfiles necesarios; entregar el producto que cumpla los anexos 1 y 2; proteger los datos y la confidencialidad; y avisar con anticipación de los riesgos que detecte y que dependan del Cliente.

**6.2 Del Cliente (detalle en el Anexo 5).** Cooperar con el Proveedor y cumplir las dependencias que el plan supone:

| Obligación del Cliente | Riesgo que cubre | Fecha límite |
|---|---|---|
| Asignar médicos especialistas con disponibilidad regular, **dos por procedimiento** (titular y suplente), y un coordinador clínico | RSG-01, RSG-03 | Antes de H1 |
| Responder cada solicitud de validación clínica en máximo 5 días hábiles | RSG-01 | Durante toda la ejecución |
| Proveer los servidores y la infraestructura de despliegue, y los visores de los usuarios finales | RSG-20 | Antes de ACT-50 (octubre de 2027); la infraestructura de pruebas, a más tardar en la semana 10 |
| Dar acceso al servicio de autenticación institucional, con un contacto técnico | RSG-09 | Antes de ACT-34 (marzo de 2027) |
| Poner a disposición el grupo piloto (con el tamaño mínimo y las fechas del Anexo 5) | RSG-12 | Antes de ACT-47 (septiembre de 2027) |
| Designar un representante con autoridad para aprobar hitos y cambios | RSG-13 | Con la firma |
| Pagar en los plazos de la cláusula 4 | Flujo de caja | Según el Anexo 3 |

**6.3 Obligaciones comunes.** Ambas partes designan un representante para el contrato. Las comunicaciones se envían por escrito a esos representantes, y las decisiones sobre hitos, cambios y pagos solo valen por escrito.

---

## Cláusula 7. Aceptación del producto

**7.1 Criterios.** Un hito se acepta cuando cumple los criterios del Anexo 2. Los criterios son medibles: ≥ 72 FPS en el 95 % del tiempo de sesión en el visor de referencia más débil, carga del entorno menor de 5 segundos, carga de un procedimiento nuevo de 2 segundos o menos, sesiones de máximo 2 horas continuas, disponibilidad de al menos 95 % en periodos de uso intensivo, SUS de 80 o más en el piloto y el 100 % de los escenarios de complicación con aprobación clínica y coincidencia con el protocolo.

**7.2 Procedimiento.**

1. El Proveedor notifica por escrito que el hito está listo y entrega los productos y el informe de verificación correspondiente.
2. El Cliente tiene **10 días hábiles** para revisar y firmar el acta de aceptación, o para entregar por escrito una lista de defectos frente a los anexos 1 y 2.
3. El Proveedor corrige en un máximo de 10 días hábiles y el Cliente tiene 5 días hábiles para la nueva revisión.
4. Si el Cliente no responde en esos plazos, el Proveedor envía una segunda notificación. Pasados 5 días hábiles más sin respuesta, el hito se entiende aceptado para efectos del pago. **Esta aceptación tácita no aplica** a la aprobación clínica de H3a ni a la aceptación tras el piloto de H5, que requieren firma expresa.
5. El Cliente solo puede negar la aceptación si falta un requisito o un criterio de los anexos 1 y 2. No puede negarla por criterios que no estén en ellos.

**7.3 Piloto (H5).** Si el SUS es menor de 80, el Proveedor hace hasta **dos ciclos** de ajuste de usabilidad sin costo adicional y repite la medición con el mismo protocolo. Un tercer ciclo es un cambio pagado, salvo que la causa sea un defecto frente al Anexo 1. Si el grupo piloto no alcanza el tamaño mínimo del Anexo 5, el plazo se extiende (3.4) y el SUS se mide con el grupo disponible, con las observaciones que el acta registre.

---

## Cláusula 8. Calidad y seguridad de los datos

**8.1 Plan de calidad.** El Proveedor aplica el aseguramiento de la calidad, la medición y la verificación descritos en [[08a-PMP]] y entrega al Cliente el plan de verificación y el informe de resultados (H4). El Cliente puede asistir a las pruebas de aceptación y a las revisiones de hito.

**8.2 Datos personales.** El tratamiento de datos personales cumple la Ley 1581 de 2012. El **Cliente es el responsable del tratamiento** (decide sobre la base de datos y la finalidad, y obtiene la autorización de los titulares) y el **Proveedor actúa como encargado** en lo que toque durante el desarrollo, el piloto y el soporte. El Proveedor aplica los controles de seguridad del Anexo 1 (roles, cifrado y registro de accesos), usa datos reales del piloto solo con la autorización del Cliente, y no usa datos personales para otros fines. Un incidente de seguridad se notifica al Cliente en un máximo de 48 horas desde que lo detecta.

**8.3 Reportes.** Los reportes agregados no incluyen datos personales de los usuarios (RNF-09).

---

## Cláusula 9. Propiedad intelectual

**9.1 Cesión.** El Cliente será dueño del software desarrollado para él cuando haya pagado todo lo que se debe hasta la aceptación de H6 (el 95 % del precio). La retención de la cláusula 4.3 se paga al final de la garantía y no afecta la cesión. Con ese pago, el Proveedor cede al Cliente los **derechos patrimoniales** (usar, copiar, modificar, distribuir y explotar la obra) sobre el software, los modelos 3D, los escenarios, los guiones clínicos, la documentación y los datos desarrollados para este contrato.

**9.2 Derechos morales.** Los derechos morales, que reconocen la autoría y protegen la obra, se mantienen en sus autores según el Convenio de Berna (art. 6 bis) y la ley aplicable. Por eso lo que se cede son los derechos patrimoniales.

**9.3 Materiales previos y de terceros.** Las herramientas, bibliotecas y conocimientos que el Proveedor tenía antes de este contrato o que desarrolla para varios clientes siguen siendo suyos; el Cliente recibe una licencia no exclusiva, perpetua y sin costo para usarlos como parte del producto. Los componentes de terceros (el motor Unity, Blender, los SDK de los visores y otras licencias) se rigen por sus propias licencias, que el Proveedor entrega al Cliente con la lista de componentes. Los protocolos clínicos, las marcas y los materiales que aporta el Cliente siguen siendo del Cliente.

**9.4 Licencias de producción.** El presupuesto del Proveedor cubre las licencias que necesita para desarrollar. Si el motor o los SDK exigen una licencia de producción o un cargo por uso para la operación del Cliente (por ejemplo, un plan comercial distinto o un cargo de despliegue), ese costo lo asume el Cliente, y el Proveedor lo avisa antes de H2 para que las partes decidan.

**9.5 Código fuente.** En H6 el Proveedor entrega el código fuente, los *assets* y las instrucciones de construcción, de modo que el Cliente pueda mantener el producto sin depender del Proveedor.

---

## Cláusula 10. Garantía y soporte

**10.1 Garantía.** El Proveedor garantiza que el software funcionará según el Anexo 1 y el Anexo 2, sin defectos importantes, durante **6 meses** contados desde la firma del acta de entrega final de H6.

**10.2 Soporte sin costo adicional.** Durante la garantía el Proveedor corrige sin costo los defectos frente a los anexos y atiende las consultas de los administradores. Los reportes se hacen por escrito en el canal acordado, en horario hábil.

| Severidad | Ejemplo | Respuesta | Corrección |
|---|---|---|---|
| Crítica | Un escenario se comporta distinto del protocolo aprobado; falla de seguridad o de datos personales; el sistema no inicia | 1 día hábil | 5 días hábiles; si es una conducta clínica incorrecta, se retira el escenario de uso mientras se corrige |
| Alta | Un requisito funcional no opera; se pierde el desempeño de 72 FPS en un visor de referencia | 2 días hábiles | 10 días hábiles |
| Menor | Defecto sin efecto en la formación | 5 días hábiles | En la siguiente versión de mantenimiento, dentro de la garantía |

**10.3 Exclusiones.** La garantía no cubre defectos por modificaciones hechas por el Cliente o por terceros sin acuerdo, uso de visores o servidores distintos de los de referencia y los del Anexo 5, cambios de sistemas o SDK posteriores a la entrega que no estaban previstos, ni nuevas funcionalidades.

**10.4 Después de la garantía.** El Proveedor entrega el plan de mantenimiento (RNF-11). El mantenimiento posterior y la incorporación de nuevas funcionalidades se acuerdan en un contrato aparte.

---

## Cláusula 11. Penalizaciones por retraso

**11.1 Regla.** Si el Proveedor no entrega H6 antes del plazo máximo de la cláusula 3.3 (después de aplicar las prórrogas de 3.4), paga una penalización del **0,5 % del precio total por cada semana completa de retraso**.

**11.2 Tope.** La penalización total no excede el **10 % del precio total** (unos $106 millones, equivalente a 20 semanas). Se calcula sobre el precio total y no solo sobre la fase retrasada, porque el retraso de la fase final retrasa el beneficio de todo el simulador. El tope protege al Proveedor de una penalización sin límite y es coherente con las reservas del presupuesto, que ya cubren los retrasos previsibles.

**11.3 Reglas adicionales.**

- La penalización se descuenta del pago pendiente. Es la única compensación por el retraso mientras el contrato siga en vigor, sin perjuicio de la terminación de la cláusula 12.
- No hay penalización cuando el retraso se deba a las causas de la cláusula 3.4.
- Para cobrar la penalización, el Cliente la reclama por escrito dentro de los 30 días calendario siguientes a la aceptación de H6.
- Un retraso de más de 10 días hábiles en un hito intermedio obliga al Proveedor a presentar un plan de recuperación y activa una revisión conjunta, pero no genera penalización.
- Si la causa del retraso es que el Cliente pagó tarde, el Proveedor puede reclamar el trabajo de reprogramación (3.5) y esos días no cuentan para la penalización.

**11.4 Desempeño y calidad.** El incumplimiento de un criterio de aceptación no se penaliza con multa: el hito no se acepta ni se paga hasta que se corrija. El Cliente puede reclamar el cumplimiento y la terminación (cláusula 12).

---

## Cláusula 12. Terminación anticipada

**12.1 Por incumplimiento grave.** Cualquiera de las partes puede terminar el contrato si la otra incumple una obligación importante y no la corrige dentro de los 30 días calendario siguientes a una notificación escrita. Son incumplimientos importantes, entre otros: del Proveedor, abandonar el trabajo o entregar un producto que incumple de forma grave los criterios del Anexo 2 sin corregirlo en dos ciclos; del Cliente, no pagar en más de 60 días calendario o no cumplir de forma persistente las obligaciones del Anexo 5 que impiden avanzar.

**12.2 Por conveniencia del Cliente.** El Cliente puede terminar el contrato con aviso escrito de 30 días calendario. En ese caso, paga los servicios ya prestados, las compras no recuperables, los compromisos con terceros que el Proveedor no pueda cancelar y el 5 % del valor de los pagos pendientes como compensación por la planificación de los recursos.

**12.3 Valoración de lo prestado.** Para cualquier terminación, el trabajo realizado se valora según el costo de las actividades cerradas del cronograma, medido con la curva S del presupuesto, más el margen proporcional. Los pagos ya recibidos se descuentan.

**12.4 Efectos.** Al terminar, el Proveedor entrega al Cliente el trabajo realizado hasta esa fecha, con el código fuente y los *assets*, y los derechos de la cláusula 9 sobre lo pagado. Se mantienen las cláusulas de confidencialidad, propiedad intelectual y resolución de disputas.

**12.5 Inviabilidad clínica o legal.** Si un cambio normativo o una decisión de la autoridad hace inviable el objeto, las partes se reúnen para modificar el contrato antes de terminarlo, y se aplica la cláusula 12.2.

---

## Cláusula 13. Confidencialidad

El Proveedor no divulgará la información del Cliente, incluidos los protocolos clínicos, los datos de los usuarios y la información de la institución, ni durante el contrato ni durante **cinco años** después. El Cliente tampoco divulgará la información confidencial del Proveedor (su metodología, sus tarifas y su plan de proyecto). No es confidencial la información que sea pública, que la otra parte ya tuviera o que deba revelarse por orden de una autoridad. El Proveedor puede mostrar la existencia del proyecto como referencia solo con la autorización escrita del Cliente.

---

## Cláusula 14. Limitación de responsabilidad

**14.1 Tope.** La responsabilidad total del Proveedor frente al Cliente por este contrato, incluidas las penalizaciones, no supera el precio total pagado.

**14.2 Daños excluidos.** Ninguna parte responde por lucro cesante ni daños indirectos, salvo dolo o culpa grave. El Proveedor no responde por la decisión de uso del simulador que tome el Cliente, ni por el uso del simulador como sustituto de la formación o la supervisión clínica real.

**14.3 Excepciones.** El tope no aplica a la violación de la confidencialidad, a la violación grave de la protección de datos por culpa del Proveedor ni a los daños causados por dolo.

---

## Cláusula 15. Fuerza mayor

Ninguna parte incumple por un hecho que no pudo prever ni resistir (desastre natural, orden de autoridad, falla general de los servicios de comunicaciones o de energía). La parte afectada avisa por escrito en 5 días hábiles, hace lo posible por reducir los efectos y el plazo se extiende por la duración del evento. Si el evento dura más de 90 días calendario, cualquiera de las partes puede terminar el contrato con la valoración de la cláusula 12.3.

---

## Cláusula 16. Resolución de disputas

1. **Negociación.** Las diferencias se tratan primero entre los representantes de las partes, que se reúnen dentro de los 10 días hábiles siguientes al aviso escrito.
2. **Mediación.** Si no hay acuerdo, las partes acuden a una **mediación**, en la que un tercero neutral las ayuda a llegar a un acuerdo, en un centro de conciliación que escojan de común acuerdo, durante un máximo de 30 días calendario.
3. **Arbitraje.** Si la mediación no resuelve, la disputa se resuelve por **arbitraje**, en el que un tercero decide de forma obligatoria: un tribunal de un (1) árbitro, en derecho, con sede en Medellín, ante el centro de arbitraje de la cámara de comercio de esa ciudad, con el reglamento de ese centro. El laudo obliga a las partes.

Mientras haya una disputa, las partes siguen cumpliendo lo que no es objeto de ella, y el Cliente sigue pagando lo no discutido.

---

## Cláusula 17. Ley aplicable y disposiciones generales

**17.1 Ley aplicable.** Este contrato se rige por las leyes de la República de Colombia.

**17.2 Modificaciones.** Todo cambio al contrato se hace por escrito firmado por ambas partes. Los cambios de alcance siguen la cláusula 5.

**17.3 Validez parcial.** Si una cláusula resulta inválida, las demás siguen vigentes.

**17.4 Cesión y subcontratación.** Ninguna parte cede el contrato sin la autorización escrita de la otra. El Proveedor puede subcontratar parte del modelado 3D si lo necesita para cumplir el plazo (el plan lo prevé como contingencia), con aviso previo al Cliente, sin cambio de precio, y sigue siendo el único responsable ante el Cliente. El subcontratista queda sujeto a las cláusulas de confidencialidad y propiedad intelectual.

**17.5 Acuerdo completo.** Este contrato y sus anexos reemplazan cualquier acuerdo anterior sobre el mismo objeto.

**17.6 Notificaciones.** Se envían por escrito a los representantes y direcciones de la cláusula 1.

**17.7 Vigencia.** El contrato rige desde la firma hasta el fin del periodo de garantía y el pago de la retención.

---

## Cláusula 18. Firmas

Las partes firman dos ejemplares del mismo tenor en Medellín, el 4 de enero de 2027.

| Por el Cliente | Por el Proveedor |
|---|---|
| Nombre: Mariana Restrepo Gómez | Nombre: Camilo Torres Ríos |
| Cargo: Decana de la Facultad de Medicina | Cargo: Gerente general |
| Fecha: 4 de enero de 2027 | Fecha: 4 de enero de 2027 |
| Firma: | Firma: |

---

## Anexo 1. Especificación del producto

El Anexo 1 es el modelo verbal del RFP, ampliado con la propuesta técnica del Proveedor, y define qué es el producto:

- Los **7 módulos**, **33 requisitos funcionales** y **12 requisitos no funcionales** del Registro de Requisitos del proyecto, con el criterio de aceptación de cada uno, congelados en H1.
- Los **requisitos de interfaz**: dispositivos de realidad virtual, runtime de Unity y SDK, autenticación institucional, base de datos y repositorio de protocolos clínicos ([[02e-Requisitos-Interfaz]]).
- La **extensión del Proveedor** sobre complicaciones intraoperatorias ([[01-Extension-Modelo-Verbal]]).
- Las necesidades y los actores de [[02b-Actores]] a [[02d-Necesidades-Interesados]].

Si un requisito del Registro y el modelo verbal difieren, vale lo acordado por escrito en H1.

## Anexo 2. Criterios de aceptación

| Criterio | Umbral | Dónde se mide | Hito |
|---|---|---|---|
| Funcionalidad (RF-01 a RF-33) | Cada criterio de aceptación probado; matriz de trazabilidad completa | Entorno integrado | H4 |
| Fluidez (RNF-04) | ≥ 72 FPS en el 95 % del tiempo de sesión | Visor de referencia más débil (Meta Quest 3S) | H4 |
| Carga del entorno (RNF-05) | Menos de 5 s | Visores de referencia | H4 |
| Carga de un procedimiento (RNF-06) | 2 s o menos | Visores de referencia | H4 |
| Duración de sesión (RNF-03) | Aviso y corte a las 2 horas continuas | Prueba funcional | H4 |
| Disponibilidad (RNF-10) | ≥ 95 % en periodos de uso intensivo | Prueba de carga | H4 |
| Seguridad y privacidad (RNF-09) | Roles, cifrado y registro de accesos; cumplimiento de la Ley 1581 de 2012 | Pruebas y revisión | H4 |
| Escalabilidad (RNF-08) | 500 estudiantes registrados sin degradar RNF-05 y RNF-06; un procedimiento nuevo no modifica los existentes | Prueba de carga y revisión | H4 |
| Accesibilidad (RNF-07) | Adaptaciones definidas por escrito antes de H1 | Prueba de usuario | H4 y H5 |
| Corrección clínica (RNF-12) | 100 % de los escenarios con acta de aprobación; 100 % de coincidencia con el protocolo en los casos de prueba | Revisión del validador y casos de prueba | H3a y H4 |
| Usabilidad (RNF-01, RNF-02) | SUS ≥ 80; uso sin experiencia previa en realidad virtual | Piloto con el grupo del Anexo 5 | H5 |
| Mantenibilidad (RNF-11) | Plan de mantenimiento entregado y aprobado | Revisión | H6 |
| Entrega | Sistema en producción, usuarios clave capacitados, manuales, código fuente | Demostración e inspección | H6 |

Los visores de referencia son el Meta Quest 3S y el Meta Quest 3. Los umbrales de desempeño se garantizan solo en ellos.

## Anexo 3. Calendario de hitos y pagos

Los hitos son los de la cláusula 3.2 y los pagos los de la cláusula 4.3. Resumen del calendario de pagos:

| Fecha prevista del hito | Hito | Pago acumulado | % acumulado |
|---|---|---|---|
| Firma (inicio previsto 4-ene-2027) | Anticipo | 159.090.000 | 15 % |
| 22-ene-2027 | H1 | 212.120.000 | 20 % |
| 15-feb-2027 | H2 | 318.180.000 | 30 % |
| 29-jul-2027 | H3b | 477.270.000 | 45 % |
| 3-ago-2027 | H3a | 689.390.000 | 65 % |
| 14-sep-2027 | H4 | 795.450.000 | 75 % |
| 14-oct-2027 | H5 | 901.510.000 | 85 % |
| 8-nov-2027 | H6 | 1.007.570.000 | 95 % |
| Fin de la garantía | Retención | 1.060.600.000 | 100 % |

## Anexo 4. Tarifas para cambios

Las tarifas por día-persona de esfuerzo salen del costo por rol del presupuesto del proyecto más el margen del 10 %. Se aplican a los cambios aprobados y a los costos de espera (cláusula 3.5), en COP sin IVA, con precios de noviembre de 2026. Se ajustan por escrito cada vez que se firma una modificación.

| Rol | Tarifa por día |
|---|---|
| Gerente de proyecto | 918.000 |
| Líder de software y arquitectura | 918.000 |
| Líder de calidad y verificación | 746.000 |
| Líder de configuración, infraestructura y datos | 746.000 |
| Líder de contenido clínico y 3D | 803.000 |
| Desarrollador Unity/VR | 689.000 |
| Artista técnico (animación y efectos) | 689.000 |
| Analista clínico | 631.000 |
| Desarrollador de plataforma (backend y web) | 574.000 |
| Artista 3D (modelado) | 517.000 |
| Ingeniero de QA | 517.000 |

## Anexo 5. Responsabilidades del Cliente

| Responsabilidad | Detalle | Fecha límite |
|---|---|---|
| Equipo clínico | Un coordinador clínico y dos médicos especialistas por procedimiento (titular y suplente), con respuesta a solicitudes de validación en 5 días hábiles | Antes de H1 |
| Procedimientos | Acordar con el Proveedor los cinco procedimientos | H1 |
| Protocolos | Entregar los protocolos clínicos aprobados de cada procedimiento y de las tres complicaciones | Antes de ACT-07 (16 de febrero de 2027) |
| Infraestructura de pruebas | Un entorno de servidores de prueba y un contacto de TI | Semana 10 del proyecto |
| Autenticación institucional | Acceso al servicio y a un entorno de pruebas | Antes de ACT-34 |
| Infraestructura de producción | Servidores y base de datos donde se instala la plataforma, con las licencias de producción que correspondan (9.4) | Antes de ACT-50 |
| Visores | Los visores para los usuarios finales, de los modelos de referencia o equivalentes aprobados | Antes de ACT-50 |
| Grupo piloto | Estudiantes, instructores y administradores en el tamaño mínimo acordado en H1 (se propone no menos de 30 participantes) y en las fechas de ACT-48 | Antes de ACT-47 |
| Representante | Un representante con autoridad para firmar actas de aceptación y cambios | Con la firma |
| Datos personales | Autorización de los titulares y política de tratamiento | Antes del piloto |

---

## Verificación del contrato frente a la lista de control

La verificación del contrato es una actividad de la norma. Esta tabla confirma que el contrato responde a cada punto.

| Punto de control | Dónde se cubre |
|---|---|
| El proveedor tiene la capacidad de cumplir los requisitos | Cláusula 6.1, plan de dotación y reservas del [[08a-PMP]] |
| Los requisitos son coherentes y cubren las necesidades del usuario | Anexo 1 y las páginas de requisitos (pasos 1 y 2) |
| Hay procedimientos para manejar cambios y para escalar problemas | Cláusulas 5 y 16 |
| Cooperación entre las partes | Cláusula 6 y Anexo 5 |
| Propiedad, derechos de autor y confidencialidad | Cláusulas 9 y 13 |
| Garantía | Cláusula 10 |
| Criterios y procedimientos de aceptación | Cláusula 7 y Anexo 2 |

## De los riesgos del proyecto a las cláusulas

| Riesgo ([[05a-Intro-Gestion-Riesgos]]) | Cláusula que lo trata |
|---|---|
| RSG-01 Médicos validadores sin disponibilidad | 3.4, 6.2, Anexo 5 |
| RSG-02 Escenario clínico incorrecto | 2.6, 7.1, 10.2 |
| RSG-03 Desacuerdo entre especialistas | 5.3 |
| RSG-04 Cambia el contrato de contenido | 5.1, 5.3 |
| RSG-05 Desempeño menor de 72 FPS | 7.1, Anexo 2 (visores de referencia) |
| RSG-06 Fragmentación de visores y SDK | 5.3, 10.3 |
| RSG-07 Atraso de la rama A | 3.3, 3.4, 11 |
| RSG-08 Perfiles escasos y rotación | 6.1, 17.4 |
| RSG-09 Autenticación institucional no disponible | 3.4, 6.2 |
| RSG-10 Incumplimiento de la Ley 1581 | 8.2 |
| RSG-11 No se alcanza SUS ≥ 80 | 7.3 |
| RSG-12 Grupo piloto no disponible | 3.4, 7.3, Anexo 5 |
| RSG-13 Ampliación del alcance | 5 |
| RSG-14 Esfuerzo del contenido 3D subestimado | Precio fijo con reservas (4.1) |
| RSG-15 Pérdida o mezcla de versiones | 9.5 y la gestión de la configuración del PMP |
| RSG-16 Complicaciones aleatorias impiden pruebas repetibles | 7.1 y Anexo 2 (casos de prueba con semilla fija) |
| RSG-17 Criterio de accesibilidad ambiguo | 5.3, Anexo 2 |
| RSG-18 Disponibilidad no demostrable | Anexo 2 (prueba de carga) |
| RSG-19 Cambia el licenciamiento de Unity | 9.3, 9.4 |
| RSG-20 La Universidad no provee visores ni infraestructura | 3.4, 3.5, 6.2, Anexo 5 |

## Limitaciones de este modelo

- Es un ejercicio académico: ni el Cliente ni el Proveedor son personas jurídicas reales, y ningún abogado lo ha revisado.
- El margen del 10 %, los porcentajes de pago, la penalización de 0,5 % por semana, el tope del 10 %, la garantía de 6 meses, la retención del 5 % y el tamaño mínimo del grupo piloto son propuestas del equipo, sin datos del mercado.
- Se omiten impuestos y retenciones, pólizas y garantías bancarias, las reglas de contratación pública que podrían aplicar a una universidad estatal y los detalles de propiedad intelectual de la legislación colombiana. Un contrato real los necesitaría.
- Las fechas son las del calendario hipotético del cronograma.
