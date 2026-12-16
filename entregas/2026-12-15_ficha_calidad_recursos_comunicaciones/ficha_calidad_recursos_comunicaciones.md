# ¿Es suficiente instalar los equipos?

**Ficha de lectura y práctica guiada — Sistema de videoconferencia (TDR histórico 2021)**

- **Grupo:** Gatos Conectando
- **Integrantes:** Paul Andre Auccacusi Huanca (211355), Jose Carlos Leon Maldonado (215786), David Fernando Prieto Cardoso (210179)
- **Curso:** IF483BIN Formulación y Proyectos de TI
- **Docente:** Luz Indira Ticona Felix
- **Fecha:** 15/12/2026

## Contexto y decisión técnica

La EPIIS–UNSAAC necesita una sala de videoconferencia para actividades educativas, de investigación y comunicación remota. El TDR histórico de 2021 propone un sistema con pantalla interactiva de 75 pulgadas y 4K, video 1080p, audio y pantalla táctil. La Escuela está a cargo de la supervisión y control de la instalación. El valor de S/ 45 281,56 y el marco normativo del TDR son históricos, así que no se usan como precios ni normas vigentes.

En el escenario simulado, el proveedor dice que ya instaló los equipos y pide la conformidad. La revisión preliminar da los resultados de la tabla siguiente. Los criterios y resultados adicionales son supuestos de la práctica, no hechos históricos ni cláusulas del TDR original.

| Elemento | Condición esperada | Resultado preliminar | Lectura |
|---|---|---|---|
| Pantalla | 75 pulgadas y 4K | Cumple | Cumple la especificación. Falta adjuntar la ficha técnica y el registro de inspección física. |
| Cámara | Video 1080p | Cumple | Cumple la especificación. Registrar modelo, configuración y prueba de imagen. |
| Audio | Voz inteligible en los asientos previstos | Dificultades desde algunos asientos | **No cumple**: afecta la comunicación. Hay que medir por asiento y corregir. |
| Integración | Funcionamiento conjunto | Fallas intermitentes | **No cumple**: hay fallas intermitentes. Repetir la prueba, corregir y volver a verificar. |
| Continuidad | 30 min estables bajo red definida | Dos interrupciones | **No cumple**: se cortó dos veces en 30 min. Hay que precisar la red y registrar las causas. |
| Capacitación | Operadores inician reunión sin ayuda | No comprobada | **Falta comprobar**: se necesita un piloto y su registro. |
| Documentación | Manuales y configuraciones | Incompletos | **No cumple**: completar índice, versiones y entrega formal. |

Para nosotros, la institución no debería otorgar la conformidad todavía. Que los equipos estén instalados no significa que el sistema ya cumpla los requisitos ni que sirva para lo que se necesita. El audio falla en algunos asientos, la integración es intermitente y hubo dos cortes en 30 minutos; además no se ha comprobado la capacitación y la documentación está incompleta. El proveedor dice que lo arreglará después, pero eso no reemplaza la evidencia de que ya funciona. Primero se deben registrar las no conformidades, pedir un plan de corrección y volver a verificar con las mismas condiciones. Recién cuando los criterios obligatorios estén conformes, la autoridad competente puede emitir la aceptación formal.

## 1. Definir cómo verificar la calidad

Los criterios de la tabla siguiente son una propuesta para la práctica; los valores deben acordarse y quedar por escrito antes de probar. Una cosa es lo que dice la especificación del equipo (por ejemplo, «75 pulgadas» o «1080p») y otra lo que se comprueba en la prueba.

| Entregable | Requisito | Criterio de aceptación | Prueba | Evidencia |
|---|---|---|---|---|
| Pantalla | Pantalla interactiva de 75 pulgadas, 4K y táctil (TDR histórico, §7.2). | Medir 75 pulgadas de diagonal y verificar resolución nativa 4K (3840 × 2160). La pantalla táctil debe responder en 10 de 10 toques de prueba. | Revisar la ficha técnica y hacer una prueba táctil con la configuración final. | Ficha técnica, foto o medición y protocolo firmado. |
| Audio | Voz inteligible en los asientos previstos, sin eco ni cortes. | En cada asiento se deben entender al menos 9 de 10 frases a volumen normal, sin eco ni cortes. (Valor de práctica a fijar antes de probar). | Probar asiento por asiento con un interlocutor remoto o una fuente de voz, puertas cerradas y configuración final. | Protocolo con mapa de asientos y resultados por asiento; registro de audio y video. |
| Sistema integrado | Pantalla, cámara, audio, táctil y cliente de videoconferencia funcionando juntos. | Completar 10 de 10 ciclos de inicio, conexión, audio y video, cambio de fuente o pantalla compartida y cierre, sin fallas ni reinicios inesperados. | Hacer una prueba de integración con un equipo remoto simulando una reunión real. | Lista de verificación por ciclo, registro de eventos y capturas. |
| Capacitación | Los operadores designados deben iniciar, conectar y cerrar una reunión sin ayuda. | Todos los operadores designados completan el flujo sin ayuda y responden bien la lista de verificación. | Piloto individual con un guion de inicio, conexión y cierre; máximo dos intentos. | Lista de asistencia, ficha de evaluación firmada y manual entregado. |

### ¿Qué condición de prueba necesitaría precisarse?

Antes de probar falta definir por escrito la red de prueba (enlace, ancho de banda, latencia, jitter, pérdida de paquetes y horario), las condiciones del ambiente (mapa de asientos, fuente y volumen de voz, puertas), la secuencia de integración y las versiones de firmware, software y equipo remoto, cuánto durará cada prueba, cuántas veces se repetirá y qué se considerará una falla. También hay que indicar quién responde, en qué fecha y cómo se entrega la evidencia. Expresiones como «voz inteligible» o «funcionamiento conjunto» son muy generales si no se define cómo se van a medir y con qué criterio se declaran conformes o no conformes.

## 2. Recursos y responsabilidades

| Actividad | Recurso humano | Recurso físico / tecnológico | Justificación |
|---|---|---|---|
| Audio | Especialista TI o QA (verifica) y proveedor (corrige); un oyente por asiento. | Sala, micrófonos, parlantes, laptop con cliente de videoconferencia, red de prueba, sonómetro o aplicación de medición y mapa de asientos. | Sirve para probar la inteligibilidad en cada asiento y ajustar volumen o ubicación antes de volver a verificar. |
| Integración | Especialista TI o QA, representante técnico del proveedor y un operador de la EPIIS. | Equipo completo, laptops, cliente de videoconferencia, equipo remoto, red de prueba, lista de verificación y versiones anotadas. | Permite reproducir las fallas y ver si el problema está en los equipos, la red o la configuración. |
| Comunicación | Director del proyecto, supervisor de la EPIIS y especialista TI. | Correo institucional, plantillas de acta y protocolo, carpeta compartida y calendario de hitos. | Deja avisos, plazos y acuses por escrito para seguir las observaciones y decisiones. |
| Capacitación | Instructor del proveedor, especialista TI y operadores designados de la EPIIS. | Sala equipada, manuales actualizados, lista de verificación de inicio y cierre y formato de evaluación. | Comprueba que los operadores usen el sistema sin ayuda y deja registro de la capacitación. |

### Matriz RACI

R: ejecuta; A: responde por el resultado; C: consultado; I: informado. Una sola A por actividad.

| Actividad | Director | Proveedor | Especialista TI | Supervisor | Autoridad |
|---|---|---|---|---|---|
| Instalación | A | R | C | I | I |
| Pruebas | A | C | R | C | I |
| Correcciones | A | R | C | I | I |
| Reverificación | A | C | R | C | I |
| Conformidad | R | I | C | C | A |

El especialista TI verifica y vuelve a verificar (R en Pruebas y Reverificación) usando los criterios y las evidencias. Quien instala o corrige, o sea el proveedor, no debería verificar su propio trabajo. El director responde por el proceso, el supervisor vigila el cumplimiento del contrato y la autoridad competente revisa el expediente y firma el acta de conformidad. La matriz no da autoridad por sí sola: los roles se designan según las normas vigentes de la institución. El TDR de 2021 se usa como caso histórico, no como marco normativo actual.

## 3. Comunicación y decisión

| Información | Emisor | Destinatario | Momento | Evidencia |
|---|---|---|---|---|
| Pruebas | Especialista TI (QA) | Director y supervisor; copia al proveedor | Al terminar cada protocolo de prueba | Protocolo firmado y reporte de resultados con las condiciones. |
| Observaciones | Especialista TI o supervisor | Director y proveedor; copia a autoridad | Al detectar la desviación o al terminar la revisión preliminar | Registro de no conformidad o acta de observaciones con acuse. |
| Subsanación | Proveedor | Director y especialista TI; copia al supervisor | Según el plan de corrección y antes del plazo acordado | Plan de acción, informe de subsanación y evidencia de cierre. |
| Reverificación | Especialista TI | Director, supervisor y proveedor; copia a autoridad | Después de cada corrección y antes de pedir la conformidad | Protocolo de reverificación con las mismas condiciones y resultados. |
| Conformidad | Autoridad competente | Proveedor, director, supervisor y especialista TI | Solo cuando la verificación esté conforme y el expediente esté completo | Acta de conformidad firmada. |

Todo lo importante debería quedar por escrito en un solo registro (actas, correos con acuse o carpeta compartida), con fecha y responsable. Las pruebas se informan al cerrar cada protocolo. Si aparece una no conformidad, se registra de inmediato y se avisa al director si retrasa un hito. La conformidad se comunica recién después de que la reverificación salga conforme.

## Justificación de la decisión técnica

1. **¿La instalación demuestra que la solución cumple su finalidad?** No. Para nosotros, la finalidad es que la sala sirva para clases, investigación y comunicación a distancia, y eso no se demuestra solo con que los equipos estén instalados. La pantalla y la cámara cumplen la especificación, pero el audio falla en algunos asientos, hay fallas intermitentes de integración y hubo dos cortes en 30 minutos. Esos son problemas críticos porque afectan directamente el uso y la continuidad del servicio. Además, la capacitación no está comprobada y la documentación está incompleta. Faltan pruebas como medir la inteligibilidad en cada asiento, repetir la prueba de 30 minutos con una red y métricas definidas, hacer varios ciclos de integración (inicio, conexión, audio y video, pantalla compartida y cierre), probar si los operadores pueden iniciar la reunión sin ayuda y revisar que los manuales y configuraciones estén completos. Todo debe quedar con evidencia.

2. **¿Quién corrige y quién verifica? ¿Corresponde otorgar conformidad final si los criterios incumplidos son obligatorios?** El proveedor corrige (R en Correcciones) y asume el retrabajo. El especialista TI verifica y vuelve a verificar (R en Pruebas y Reverificación) con los criterios definidos. El director responde por el proceso, el supervisor controla el cumplimiento del contrato y la autoridad competente firma la aceptación (A en Conformidad). El proveedor no puede verificar su propia corrección. No corresponde dar conformidad final si los criterios obligatorios siguen incumplidos: primero se registra la no conformidad, se pide un plan de corrección con plazo y evidencia, se corrige y se vuelve a verificar. Si el contrato permite una recepción provisional, tiene que quedar expresa y con reservas, pero no reemplaza a la conformidad final.

3. **¿Qué efectos tienen las subsanaciones en cronograma y costos?** Las correcciones y la reverificación consumen tiempo. Si la actividad está en la ruta crítica o ya no queda holgura, se mueve la fecha de aceptación y cierre, y hay que actualizar el cronograma. No se deberían quitar pruebas necesarias solo para recuperar plazo. En costos aparecen retrabajo del proveedor, pruebas adicionales, horas de especialistas y supervisión, y posibles penalidades o costos por no tener el servicio disponible. Prevenir y evaluar cuesta menos que una falla externa. Además, según el TDR histórico de 2021, el contratista da mantenimiento preventivo y correctivo durante dos años después de la conformidad, así que si se retrasa la aceptación también se retrasan esos hitos.

> **Nota:** el TDR de 2021 se usa como caso histórico; el valor de S/ 45 281,56 es histórico. El escenario de revisión preliminar y los umbrales son supuestos de la práctica; no son hechos históricos, cláusulas del TDR ni normativa vigente.
