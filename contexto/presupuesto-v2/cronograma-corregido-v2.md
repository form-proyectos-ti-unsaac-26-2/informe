# Cronograma corregido V2 — EPIIS UNSAAC (libro de cálculo)

Conversión a Markdown del libro `Cronograma_Corregido_V2_EPIIS_UNSAAC.xlsx` (3 hojas). Las fechas se muestran como dd/mm/aaaa; las fórmulas se listan al final. Se omiten gráficos e imágenes; el detalle de formato original está en el archivo fuente.

## Hoja: 01 Cronograma Corregido V2

CRONOGRAMA CORREGIDO DEL PROYECTO – V2 (ENTREGABLE 03)

UNSAAC / EPIIS – Integración de rutas de abastecimiento (Ruta A y Ruta B), reservas PERT y ejecución en 4 laboratorios

| ID Act. | Código EDT | Actividad / Entregable | Predecesora | Duración Base (d.h.) | Reserva PERT (d.h.) | Duración Total (d.h.) | Fecha Inicio | Fecha Fin Base | Fecha Límite con Reserva | Ruta Crítica / Observación |
|---|---|---|---|---|---|---|---|---|---|---|
| ACT-01 | 1.2 | Levantamiento técnico, metrado de canaletas y validación de gabinetes (4 labs) | Inicio | 3 | 0 | 3 | 14/12/2026 | 16/12/2026 | 16/12/2026 | No crítica (holgura 5 d.h.) – Ejecución paralela al inicio de compras |
| ACT-02 | 1.3.1–1.3.4 | RUTA A: Cotización formal y emisión de OC de materiales pasivos (Ítems 1–12 y 14) | Inicio | 3 | 0 | 3 | 14/12/2026 | 16/12/2026 | 16/12/2026 | Sub-ruta logística materiales pasivos |
| ACT-03 | 1.3.1–1.3.4 | RUTA A: Preparación, despacho en Lima y flete terrestre Lima – Cusco (pasivos) | ACT-02 | 7 | 0 | 7 | 17/12/2026 | 28/12/2026 | 28/12/2026 | Descuenta feriado 25/12/2026 |
| ACT-04 | 1.3.1–1.3.4 | RUTA A: Recepción, conteo y verificación técnica de materiales pasivos en Cusco | ACT-03 | 1 | 0 | 1 | 29/12/2026 | 29/12/2026 | 29/12/2026 | Fin base Ruta A: 29/12/2026 (11 d.h. acumulados) |
| RES-A | 1.3.R1 | Reserva de contingencia Ruta A – Materiales pasivos (lluvias/reposición 5%) | ACT-04 | 0 | 6 | 6 | 30/12/2026 | 29/12/2026 | 07/01/2027 | Margen único Ruta A (T95 = 17 d.h. -> Fecha límite 07/01/2027) |
| ACT-05 | 1.3.5 | RUTA B (CRÍTICA): Cotización y orden con distribuidor autorizado Cisco (4 switches 48P) | Inicio | 3 | 0 | 3 | 14/12/2026 | 16/12/2026 | 16/12/2026 | RUTA CRÍTICA – Arranque paralelo el 14/12/2026 |
| ACT-06 | 1.3.5 | RUTA B (CRÍTICA): Abastecimiento fabricante, importación y nacionalización en Lima | ACT-05 | 34 | 0 | 34 | 17/12/2026 | 04/02/2027 | 04/02/2027 | RUTA CRÍTICA – 30 d.h. importación + 4 d.h. aduanas (descuenta 25/12 y 01/01) |
| ACT-07 | 1.3.5–1.3.6 | RUTA B (CRÍTICA): Transporte terrestre Lima – Cusco, recepción y registro licencias | ACT-06 | 7 | 0 | 7 | 05/02/2027 | 15/02/2027 | 15/02/2027 | RUTA CRÍTICA – Fin base Ruta B: 15/02/2027 (44 d.h. acumulados) |
| RES-B | 1.3.R2 | Reserva de contingencia Ruta B – Switches Cisco (importación y lluvias corredor sur) | ACT-07 | 0 | 17 | 17 | 16/02/2027 | 15/02/2027 | 10/03/2027 | RUTA CRÍTICA – Margen único Ruta B (T95 = 61 d.h. -> Fecha límite 10/03/2027) |
| ACT-08 | 1.4 | Instalación física: montaje 4 gabinetes 9U, 184 m canaleta y cableado 104 puntos | ACT-01, RES-A | 13 | 0 | 13 | 08/01/2027 | 26/01/2027 | 26/01/2027 | No crítica (holgura total 31 d.h. mientras llegan switches) – Turno >20:00 h |
| ACT-09 | 1.5 | Montaje de 4 switches Cisco 48P, configuración VLANs/DHCP y certificación 104 puntos | ACT-08, RES-B | 4 | 0 | 4 | 11/03/2027 | 16/03/2027 | 16/03/2027 | RUTA CRÍTICA – 1 día hábil por laboratorio × 4 laboratorios |
| ACT-10 | 1.6 | Elaboración de planos as-built, capacitación a soporte EPIIS y acta de cierre | ACT-09 | 2 | 0 | 2 | 17/03/2027 | 18/03/2027 | 18/03/2027 | RUTA CRÍTICA – Cierre formal del proyecto (67 d.h. totales con reservas) |
| ACT-11 | 1.1 | Gestión, seguimiento técnico y control de adquisiciones (transversal) | Inicio | 67 | 0 | 67 | 14/12/2026 | 23/02/2027 | 18/03/2027 | Actividad nivel de esfuerzo (24 h-p distribuidas en todo el horizonte) |
| RESUMEN PLAZO TOTAL DEL PROYECTO (RUTA CRÍTICA CON IMPORTACIÓN DE SWITCHES) |  |  |  | 50 | 17 | 67 | 14/12/2026 | 23/02/2027 | 18/03/2027 | 50 d.h. base + 17 d.h. reserva = 67 d.h. (Si switches tienen stock local: 34 d.h. totales, fin 02/02/2027) |

## Hoja: 02 Escenario Stock Local

ESCENARIO ALTERNATIVO: SWITCHES CISCO CON STOCK LOCAL EN LIMA

Comparación de hitos cuando LGNet Perú o PRON-TI Perú confirman disponibilidad inmediata (Sección 7.5 y 7.6)

| Hito / Fase del Cronograma | Duración Base | Reserva PERT | Escenario A: Sin Stock Local (Importación) | Escenario B: Con Stock Local en Lima | Ahorro de Tiempo | Condición de Activación |
|---|---|---|---|---|---|---|
| Emisión de Orden de Compra (Materiales + Switches) | 3 d.h. | 0 d.h. | 14/12/2026 – 16/12/2026 | 14/12/2026 – 16/12/2026 | 0 d.h. | Confirmación escrita de stock y carta de distribuidor autorizado |
| Abastecimiento y llegada a Cusco – Materiales Pasivos (Ruta A) | 11 d.h. | 6 d.h. | Base: 29/12/2026 \| Límite: 07/01/2027 | Base: 29/12/2026 \| Límite: 07/01/2027 | 0 d.h. | Stock local verificado en ACSA, Arteus, Gabinete y Rack y Promart |
| Abastecimiento y llegada a Cusco – 4 Switches Cisco 48P (Ruta B) | 44 d.h. | 17 d.h. | Base: 15/02/2027 \| Límite: 10/03/2027 | Base: 29/12/2026 \| Límite: 07/01/2027 | 33 d.h. | Ruta B adopta perfil de Ruta A (11 d.h. base + 6 d.h. reserva) |
| Instalación física de cableado estructurado (104 puntos) | 13 d.h. | 0 d.h. | 08/01/2027 – 26/01/2027 | 08/01/2027 – 26/01/2027 | 0 d.h. | Ejecución nocturna (>20:00 h) y fines de semana en 4 laboratorios |
| Configuración de switches, pruebas y cierre del proyecto | 6 d.h. | 0 d.h. | 11/03/2027 – 18/03/2027 | 27/01/2027 – 03/02/2027 | 33 d.h. | Con stock local se adelanta la puesta en marcha en más de 6 semanas |

| Ruta / Componente | Plazo Base (d.h.) | Reserva PERT (d.h.) |
|---|---|---|
| Ruta A: Materiales Pasivos | 11 | 6 |
| Ruta B: Switches (Con Stock Local) | 11 | 6 |
| Ruta B: Switches (Importación) | 44 | 17 |
| Instalación, Config. y Cierre | 19 | 0 |

## Hoja: 03 Cambios Cronograma V1-V2

SUSTENTO DE MODIFICACIONES AL CRONOGRAMA (V1 VS. V2 – SECCIÓN 2.7)

Justificación técnica de nuevas actividades, dependencias, reservas PERT y calendarios no laborables

| Aspecto Modificado | Cronograma Preliminar (V1) | Cronograma Corregido (V2) | Impacto en Plazo | Justificación Técnica y Evidencia |
|---|---|---|---|---|
| Desglose de adquisiciones en dos rutas paralelas (Ruta A y Ruta B) | Una sola tarea genérica de compra de equipos y materiales | Separación explícita en Ruta A (pasivos) y Ruta B (4 switches Cisco C9200L-48P-4X-E) | Permite iniciar instalación física apenas llega Ruta A sin esperar switches | Los materiales pasivos tienen stock en Lima (11 d.h.), mientras los switches de 48P pueden requerir importación (44 d.h.) |
| Incorporación de reservas de contingencia PERT al final de cada ruta | Duraciones deterministas sin margen formal de contingencia | Reserva única de 6 d.h. para Ruta A (T95=17 d.h.) y 17 d.h. para Ruta B (T95=61 d.h.) | +6 d.h. en Ruta A y +17 d.h. en Ruta B (administradas como búfer único) | Sustentado en temporada de lluvias sierra sur (dic–mar), bloques viales Cusco/VRAEM, plazos de reposición (7 d.h.) y lead time Cisco 2026 |
| Descuento explícito de feriados nacionales de fin de año | Cálculo continuo sin descontar feriados de diciembre y enero | Exclusión de días no laborables: 25/12/2026 (Navidad) y 01/01/2027 (Año Nuevo) | Desplaza los hitos de entrega exactamente según calendario hábil peruano | La orden de compra se emite el lunes 14/12/2026, atravesando el cierre calendario de fin de año |
| Ajuste de duración de instalación física para 104 puntos (4 labs) | Estimación global sin rendimientos por laboratorio ni restricción horaria | 13 días hábiles basados en rendimiento de 8 puntos/jornada nocturna (>20:00 h) | Actividad no crítica (cuenta con 31 d.h. de holgura frente a Ruta B) | Restricción operativa de la EPIIS: los trabajos físicos no deben interrumpir el dictado regular de clases |
| Inclusión de actividades de flete asegurado y recepción técnica | No contemplaba tiempo específico de tránsito Lima–Cusco ni conteo | 5 d.h. (más probable) de tránsito Lima–Cusco + 1 d.h. de conteo de 104 jacks y 208 patch cords | Evita demoras ocultas en el arranque de la instalación | Todos los proveedores cotizados despachan desde Lima y el alto volumen de piezas requiere verificación previa |

## Fórmulas del libro

| Hoja | Celda | Fórmula | Valor mostrado |
|---|---|---|---|
| 01 Cronograma Corregido V2 | G5 | `=E5+F5` | 3 |
| 01 Cronograma Corregido V2 | G6 | `=None` | 3 |
| 01 Cronograma Corregido V2 | G7 | `=None` | 7 |
| 01 Cronograma Corregido V2 | G8 | `=None` | 1 |
| 01 Cronograma Corregido V2 | G9 | `=None` | 6 |
| 01 Cronograma Corregido V2 | G10 | `=None` | 3 |
| 01 Cronograma Corregido V2 | G11 | `=None` | 34 |
| 01 Cronograma Corregido V2 | G12 | `=None` | 7 |
| 01 Cronograma Corregido V2 | G13 | `=None` | 17 |
| 01 Cronograma Corregido V2 | G14 | `=None` | 13 |
| 01 Cronograma Corregido V2 | G15 | `=None` | 4 |
| 01 Cronograma Corregido V2 | G16 | `=None` | 2 |
| 01 Cronograma Corregido V2 | G17 | `=None` | 67 |
| 01 Cronograma Corregido V2 | E18 | `=E10+E11+E12+E15+E16` | 50 |
| 01 Cronograma Corregido V2 | F18 | `=F13` | 17 |
| 01 Cronograma Corregido V2 | G18 | `=None` | 67 |
