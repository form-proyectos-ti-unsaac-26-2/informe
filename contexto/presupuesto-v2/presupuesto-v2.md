# Presupuesto del proyecto V2 — EPIIS UNSAAC (libro de cálculo)

Conversión a Markdown del libro `Presupuesto_V2_EPIIS_UNSAAC.xlsx` (8 hojas). Los valores son los resultados almacenados por Excel; las fórmulas se listan al final. Se omiten gráficos e imágenes; el detalle de formato original está en el archivo fuente.

## Hoja: 01 Datos generales

PRESUPUESTO DEL PROYECTO – V2 (DATOS GENERALES)

UNSAAC / EPIIS – Formulación de Proyectos de Tecnologías de Información

| Campo | Detalle del Proyecto | Observaciones / Alcance | Referencia |
|---|---|---|---|
| Universidad / Facultad | Universidad Nacional de San Antonio Abad del Cusco (UNSAAC) – FIEEIM | Escuela Profesional de Ingeniería Informática y de Sistemas (EPIIS) | Expediente académico |
| Proyecto | Mejora de la conectividad de red en cuatro laboratorios de cómputo (104 puntos de red) | 4 laboratorios (24 PCs por laboratorio + 2 puntos adicionales/AP/uplink = 26 puntos/lab) | Alcance V2 |
| Asignatura / Docente | Formulación de Proyectos de Tecnologías de Información – Ing. Luz Indira Ticona Felix | Entrega Grupal – Segunda Unidad (Presupuesto V2) | Ficha V2 |
| Integrantes del Grupo | Paul Andre Auccacusi Huanca (211355)<br>Jose Carlos Leon Maldonado (215786)<br>David Fernando Prieto Cardoso (210179) | Todos los integrantes sustentan los cálculos y decisiones | Informe Cotización |
| Versión del Presupuesto | Versión 2 (V2) – Escenario Referencial / Estándar + Opcionales (Switches 48P + Bobina) | Integra cotizaciones reales del 10/12/2026, EDT, cronograma y reservas PERT | Cotización_Planeamiento.pdf |
| Fecha de Referencia | 10 de diciembre de 2026 | Vigencia referencial sujeta a confirmación de stock en Lima y flete a Cusco | Tabla 1 Cotización |
| Moneda e Impuestos | Soles peruanos (S/) – Incluye IGV (18%) | En Hoja 02 se desagrega Valor Venta (sin IGV), IGV (18%) y Precio Total con IGV | Normativa tributaria Perú |
| Horizonte de Ejecución | Plazo base Ruta A (pasivos): 11 días hábiles (+6 d.h. reserva)<br>Plazo base Ruta B (switches sin stock): 44 días hábiles (+17 d.h. reserva) | Con stock local de switches en Lima, Ruta B adopta perfil de Ruta A (11 + 6 d.h.) | Sección 7 Cotización |
| Exclusiones Explícitas | No incluye mano de obra de instalación ni certificación en la cotización de materiales (se estima aparte en EDT 1.4/1.5) | Permite auditar por separado suministro de bienes vs. servicios de implementación y O&M | Ficha V2 Sec. 2.2 |

## Hoja: 02 Presupuesto detallado

PRESUPUESTO DESAGREGADO POR EDT Y ACTIVIDAD (V2)

Escenario B (Referencial / Estándar) con desglose de Valor Venta, IGV (18%) y Total (S/)

| Código EDT | Paquete / Actividad | N.º Ítem | Recurso / Descripción Técnica | Tipo Costo | Unidad | Cantidad | P. Unit. con IGV (S/) | Valor Venta sin IGV (S/) | IGV 18% (S/) | Total con IGV (S/) | Fuente y Fecha (10/12/2026) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1.1 | Gestión y coordinación del proyecto | G-01 | Coordinación y seguimiento técnico del proyecto (equipo formulador / supervisión) | Directo - Gestión | Hora-persona | 24 | 35 | 711.86 | 128.14 | 840 | Supuesto técnico académico (3 fases × 8 h) – Tarifa referencial EPIIS |
| 1.2 | Levantamiento técnico y validación de diseño | D-01 | Inspección de 4 laboratorios, metrado de canaletas, validación de gabinetes y planos | Directo - Personal | Hora-persona | 16 | 45 | 610.17 | 109.83 | 720 | Supuesto técnico académico (4 labs × 4 h) – Especialista redes |
| 1.3.1 | Adquisición cableado horizontal | Ítem 1 | Cable UTP Cat 6 LSZH, bobina de 305 m – Nexxt Solutions PCGUCC6LZGR | Directo - Material | Bobina | 4 | 681 | 2308.47 | 415.53 | 2724 | Arteus Perú (10/12/2026) – Escenario B |
| 1.3.1 | Adquisición cableado horizontal (reserva metrado) | Ítem 14 | Bobina adicional Cable UTP Cat 6 LSZH 305 m – Nexxt Solutions PCGUCC6LZGR | Directo - Material | Bobina | 1 | 681 | 577.12 | 103.88 | 681 | Arteus Perú (10/12/2026) – Opcional incluido en Escenario B+ |
| 1.3.2 | Adquisición conectividad de rack y usuario | Ítem 2 | Patch panel Cat 6 de 48 puertos, 2U – Nexxt Solutions armado | Directo - Material | Unidad | 4 | 335 | 1135.59 | 204.41 | 1340 | Mercado Libre Perú (10/12/2026) – Escenario B |
| 1.3.2 | Adquisición conectividad de rack y usuario | Ítem 3 | Jack Cat 6 RJ45 hembra UTP – Satra 0102010001 / 0102010004 | Directo - Material | Unidad | 104 | 17.25 | 1520.34 | 273.66 | 1794 | Arteus vía Mercado Libre Perú (10/12/2026) – Escenario B |
| 1.3.2 | Adquisición conectividad de rack y usuario | Ítem 4 | Caja sobrepuesta + placa frontal (faceplate) de 2 puertos – Dixon JE317A-V2/WH | Directo - Material | Juego | 52 | 6 | 264.41 | 47.59 | 312 | Mercado Libre Perú (10/12/2026) – Escenario B (52 juegos = 104 puertos) |
| 1.3.2 | Adquisición conectividad de rack y usuario | Ítem 5 | Patch cord Cat 6 LSZH UTP de usuario (2.0–2.1 m) – Legrand 051859 | Directo - Material | Unidad | 104 | 21 | 1850.85 | 333.15 | 2184 | Arteus Perú (10/12/2026) – Escenario B |
| 1.3.2 | Adquisición conectividad de rack y usuario | Ítem 6 | Patch cord Cat 6 LSZH UTP de rack (0.5–1 m) – Dixon URT46F4U#01M4B6 LSZH 1 m | Directo - Material | Unidad | 104 | 9 | 793.22 | 142.78 | 936 | Arteus Perú (10/12/2026) – Escenario B |
| 1.3.3 | Adquisición canalización y accesorios | Ítem 7 | Canaleta PVC 40×25 mm con división, tramo de 2 m – Dexson DXN10161 | Directo - Material | Tramo 2 m | 92 | 36.46 | 2842.64 | 511.68 | 3354.32 | ACSA Perú (10/12/2026) – 92 tramos = 184 m |
| 1.3.3 | Adquisición canalización y accesorios | Ítem 8 | Accesorios de canaleta 40×25 mm (60 uniones, 32 ángulos, 16 tapas finales) | Directo - Material | Lote | 1 | 486 | 411.86 | 74.14 | 486 | Promart Perú (10/12/2026) – Estimado 108 piezas |
| 1.3.3 | Adquisición canalización y accesorios | Ítem 12 | Accesorios de instalación (velcro 31086, amarras Werken, tarugos Standers, etiquetas) | Directo - Material | Lote | 1 | 513.6 | 435.25 | 78.35 | 513.6 | Arteus / Promart Perú (10/12/2026) – Escenario B |
| 1.3.4 | Adquisición gabinetes y energía en rack | Ítem 9 | Organizador de cables horizontal 1U – Linkbasic 1RU horizontal | Directo - Material | Unidad | 8 | 90 | 610.17 | 109.83 | 720 | Gabinete y Rack Perú (10/12/2026) – 2 por laboratorio |
| 1.3.4 | Adquisición gabinetes y energía en rack | Ítem 10 | Gabinete de pared 19" 9U abatible, prof. 55 cm – Finen WMG6509 | Directo - Material | Unidad | 4 | 580 | 1966.1 | 353.9 | 2320 | Gabinete y Rack Perú (10/12/2026) – Profundidad apta para switch 48P |
| 1.3.4 | Adquisición gabinetes y energía en rack | Ítem 11 | Regleta de energía (PDU) 1U, 8 tomas, 220 V, 15 A – Nexxt Solutions PDU | Directo - Material | Unidad | 4 | 190 | 644.07 | 115.93 | 760 | Mercado Libre Perú (10/12/2026) – Escenario B |
| 1.3.5 | Adquisición equipos activos de conmutación | Ítem 13 | Switch 48P Gigabit PoE+, 4×10G – Cisco C9200L-48P-4X-E (Full PoE+) | Directo - Equipo | Unidad | 4 | 18358 | 62230.51 | 11201.49 | 73432 | LGNet Perú (10/12/2026) – Opcional integrado en Escenario B+ |
| 1.3.6 | Transporte y flete asegurado Lima – Cusco | LOG-01 | Flete terrestre asegurado Lima – Cusco y descarga en campus Perayoc (materiales + switches) | Directo - Logística | Servicio | 1 | 950 | 805.08 | 144.92 | 950 | Supuesto técnico logístico (referencia tarifas carga interprovincial Lima-Cusco) |
| 1.4 | Instalación de gabinetes, canaletas y cableado (104 pts) | INS-01 | Cuadrilla técnica: montaje de 4 gabinetes, 184 m canaleta, tendido y ponchado de 104 puntos | Directo - Mano Obra | Punto instalado | 104 | 45 | 3966.1 | 713.9 | 4680 | Supuesto técnico APU (S/ 45.00/punto en horario fuera de pico >20:00 o fin de semana) |
| 1.5 | Configuración de switches (VLANs, DHCP, PortFast) y pruebas | CFG-01 | Configuración lógica en 4 switches Cisco y certificación/pruebas de 104 puntos de red | Directo - Personal | Hora-persona | 32 | 50 | 1355.93 | 244.07 | 1600 | Supuesto técnico (8 h por laboratorio × 4 labs) |
| 1.6 | Capacitación técnica, manuales y acta de conformidad | CIE-01 | Elaboración de planos as-built, memoria descriptiva y capacitación a soporte EPIIS | Directo - Personal | Hora-persona | 12 | 40 | 406.78 | 73.22 | 480 | Supuesto técnico académico (8 h documentación + 4 h capacitación) |
| IND | Costos indirectos asignables al proyecto | IND-01 | Insumos de oficina, impresiones de planos, comunicación y gastos administrativos menores | Indirecto | Global | 1 | 450 | 381.36 | 68.64 | 450 | Supuesto técnico asignable a la ejecución del proyecto |
| Subtotal Materiales Pasivos (Ítems 1 al 12 – Escenario B Cotización) |  |  |  |  |  |  |  | 14782.97 | 2660.95 | 17443.92 | Coincide con Tabla 2 Cotización (S/ 17,443.92) |
| Subtotal Bienes Cotizados (Escenario B + 4 Switches Cisco + Bobina Adicional) |  |  |  |  |  |  |  | 77590.6 | 13966.32 | 91556.92 | Coincide con Tabla 2 Cotización (S/ 91,556.92) |
| TOTAL ESTIMACIÓN DE EJECUCIÓN ANTES DE RESERVAS (DIRECTOS + INDIRECTOS) |  |  |  |  |  |  |  | 85827.88 | 15449.04 | 101276.92 | Base para Línea Base de Costos |

## Hoja: 03 Bases de estimación

BASES DE ESTIMACIÓN, RENDIMIENTOS Y SUPUESTOS TÉCNICOS

Sustento metodológico de cantidades, tarifas, horarios e impuestos (Sección 2.1 Ficha V2)

| Rubro / Paquete | Método de Estimación | Fórmula / Rendimiento Aplicado | Fuente y Fecha | Impuestos | Supuestos y Restricciones |
|---|---|---|---|---|---|
| Cable UTP Cat 6 LSZH (Ítems 1 y 14) | Estimación ascendente por metrado de puntos | 104 puntos × 11.73 m promedio = 1,220 m (4 bobinas × 305 m) + 1 bobina adicional de 305 m | Cotización Arteus Perú (10/12/2026) – Nexxt Solutions | Precio publicado incluye IGV 18% | Recorrido promedio calculado sobre 4 laboratorios con gabinete de pared 9U; bobina extra cubre mermas y tramos largos |
| Conectividad pasiva (Ítems 2 al 6) | Conteo exacto por punto de red (104 puntos) | 4 patch panels 48P; 104 jacks; 52 placas dobles (2 puertos); 104 patch cords usuario (2 m) + 104 rack (1 m) | Cotizaciones Arteus / Mercado Libre Perú (10/12/2026) | Precios publicados incluyen IGV 18% | Coherencia técnica de componentes Cat 6 LSZH; placas de 2 puertos optimizan puntos dobles por estación (confirmar cajas 2×4") |
| Canalización y gabinetes (Ítems 7 al 12) | Medición lineal y equipamiento por laboratorio | 184 m canaleta (92 tramos × 2 m) + 108 accesorios; 4 gabinetes 9U (prof. 55 cm); 8 organizadores 1U; 4 PDU 1U | ACSA / Promart / Gabinete y Rack / ML Perú (10/12/2026) | Precios publicados incluyen IGV 18% | Profundidad útil >= 500-550 mm requerida para alojar switches Cisco de 48 puertos PoE+ |
| Switches de acceso (Ítem 13) | Cotización directa de distribuidor TI | 1 switch Cisco C9200L-48P-4X-E por laboratorio × 4 laboratorios = 4 unidades | LGNet Perú (10/12/2026) – S/ 18,358.00 c/u | Precio unitario incluye IGV 18% | 48 puertos cubren los 26 puntos por laboratorio dejando 22 puertos libres para uplinks, APs y crecimiento futuro |
| Flete terrestre Lima – Cusco (LOG-01) | Estimación paramétrica / analogía logística | 1 servicio consolidado de carga asegurada Lima – Cusco + descarga en campus Perayoc | Supuesto técnico logístico (10/12/2026) | Incluye IGV 18% | Todos los proveedores cotizados despachan desde Lima; requiere seguro de carga terrestre en temporada de lluvias |
| Instalación física (INS-01) | Análisis de Precios Unitarios (APU) | 104 puntos × S/ 45.00/punto (rendimiento: 8 puntos/jornada nocturna de 4 h por cuadrilla de 2 técnicos) | Supuesto técnico APU (10/12/2026) | Monto final con impuestos incluidos | Restricción operativa: trabajos físicos solo fuera de horas pico (>20:00 o fines de semana) para no interrumpir clases |
| Configuración, pruebas y cierre (D-01, CFG-01, CIE-01, G-01) | Estimación por esfuerzo (horas-persona) | Diagnóstico: 16 h × S/ 45; Config/pruebas: 32 h × S/ 50; Doc/capacit.: 12 h × S/ 40; Gestión: 24 h × S/ 35 | Supuesto técnico académico EPIIS (10/12/2026) | Tarifas brutas referenciales | El esfuerzo en horas-persona se separa de la duración calendario según disponibilidad de ventanas horarias |

## Hoja: 04 Reservas

ANÁLISIS DE RIESGOS Y RESERVAS DE CONTINGENCIA (TIEMPO Y COSTO)

Metodología PERT (95% confianza) y Valor Monetario Esperado / Cobertura Discreta (Sección 2.4 Ficha V2)

| A. RESERVA DE TIEMPO – RUTA A: MATERIALES PASIVOS (Ítems 1 al 12 y 14, con stock en Lima) |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|
| Código | Actividad de Abastecimiento | Optimista O (d.h.) | Más Probable M (d.h.) | Pesimista P (d.h.) | Esperado E (d.h.) | Varianza σ² | Factor Riesgo / Evidencia | Respuesta Prevista |
| A1 | Cotización formal y emisión de orden de compra | 2 | 3 | 5 | 3.166666667 | 0.25 | Demora administrativa y cierre de año | Confirmar vigencia y emitir OC prioritaria |
| A2 | Preparación y despacho en Lima | 1 | 2 | 4 | 2.166666667 | 0.25 | Congestión logística navideña / fin de año | Validar stock físico antes de girar OC |
| A3 | Transporte terrestre Lima – Cusco y reparto | 3 | 5 | 10 | 5.5 | 1.361111111 | Lluvias/huaicos en sierra sur (dic–mar) y bloqueos viales | Contratar flete asegurado con seguimiento GPS |
| A4 | Recepción, conteo y verificación técnica en Cusco | 1 | 1 | 2 | 1.166666667 | 0.02777777778 | Volumen alto de piezas pequeñas (104 jacks, 208 patch cords) | Checklist de recepción por laboratorio |
| A5 | Reposición por faltantes o defectos (condicional) | 0 | 0 | 7 | 1.166666667 | 1.361111111 | Plazo estándar de reposición en provincias (hasta 7 d.h.) | Comprar ~5% excedente en jacks/patch cords |
| TOTAL A | Suma Ruta A (Pasivos) | 7 | 11 | 28 | 13.16666667 | 3.25 | T95 = ROUNDUP(F11 + 1.645*SQRT(G11), 0) = 17 d.h. | 6 |

| B. RESERVA DE TIEMPO – RUTA B: SWITCHES CISCO (Ítem 13, escenario sin stock local / importación) |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|
| Código | Actividad de Abastecimiento | Optimista O (d.h.) | Más Probable M (d.h.) | Pesimista P (d.h.) | Esperado E (d.h.) | Varianza σ² | Factor Riesgo / Evidencia | Respuesta Prevista |
| B1 | Cotización y orden con distribuidor autorizado | 2 | 3 | 5 | 3.166666667 | 0.25 | Validación de número de parte y carta distribuidor | Exigir carta de distribuidor autorizado Cisco |
| B2 | Abastecimiento del fabricante e importación | 15 | 30 | 60 | 32.5 | 56.25 | Lead time extendido Catalyst 9200 por demanda chips 2026 | Verificar stock en Lima (LGNet/PRON-TI) antes de OC |
| B3 | Desaduanaje y nacionalización en Callao/Lima | 2 | 4 | 8 | 4.333333333 | 1 | Inspección aduanera y feriados fin de año | Gestión anticipada de documentación de importación |
| B4 | Transporte terrestre Lima – Cusco | 3 | 5 | 10 | 5.5 | 1.361111111 | Interrupciones viales por lluvias en corredor sur | Flete asegurado directo o aéreo alternativo |
| B5 | Recepción, verificación y registro de licencias | 1 | 2 | 3 | 2 | 0.1111111111 | Activación de Smart Licensing y verificación física | Pruebas de encendido y validación de serie |
| TOTAL B | Suma Ruta B (Switches importación) | 23 | 44 | 86 | 47.5 | 58.97222222 | T95 = ROUNDUP(F20 + 1.645*SQRT(G20), 0) = 61 d.h. (Con stock: 6 d.h.) | 17 |

| C. RESERVA DE CONTINGENCIA ECONÓMICA (Riesgos de costo vinculados a EDT) |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|
| Riesgo | Actividad / EDT Afectada | Evidencia y Causa | Probabilidad | Impacto Condicional (S/) | VME = P × I (S/) | Reserva Seleccionada (S/) | Criterio de Selección | Plan de Respuesta |
| RC-01 | EDT 1.3.2 – Cajas sobrepuestas 2"×4" (52 und.) | Nota 1 Cotización: enlace cubre placa 2P, falta confirmar caja sobrepuesta | 80.0 % | 260 | 208 | 260 | Cobertura 100% (evento casi seguro: 52 cajas × S/ 5.00) | Incluir cajas en orden formal de compra |
| RC-02 | EDT 1.3.6 – Sobrecosto flete / ruta alterna por lluvias | Bloqueos viales en sierra sur (dic–mar) obligan transbordo o vía alterna | 30.0 % | 600 | 180 | 600 | Cobertura discreta completa del evento de transporte | Pactar flete cerrado con seguro todo riesgo |
| RC-03 | EDT 1.3.2 / 1.4 – Excedente 5% jacks y patch cords + reposición | Sec. 7.7 Cotización: 5% margen en piezas pequeñas por fallas de fábrica | 40.0 % | 220 | 88 | 220 | Cobertura preventiva (~6 jacks + 6 patch cords extra) | Adquirir lote de respaldo junto con pedido principal |
| RC-04 | EDT 1.4 – Adecuación menor en gabinetes / canalización | Inspección física puede requerir accesorios adicionales de fijación en pared | 25.0 % | 480 | 120 | 120 | Valor Monetario Esperado (VME) para ajustes menores | Revisión previa en EDT 1.2 antes de instalar |
| TOTAL RESERVA DE CONTINGENCIA ECONÓMICA (IGV INCLUIDO) |  |  |  | 1560 | 596 | 1200 | Se incorpora a la Línea Base de Costos | Uso sujeto a evento verificado |

## Hoja: 05 Consolidado

CONSOLIDADO PRESUPUESTAL Y ESTRUCTURA DE LÍNEA BASE (V2)

Integración de Costos Directos, Indirectos, Contingencia, Línea Base, Reserva de Gestión y O&M

| Nivel / Componente Presupuestal | Valor Venta sin IGV (S/) | IGV 18% (S/) | Total con IGV (S/) | % sobre Línea Base | Tratamiento y Autorización (Sección 2.5) |
|---|---|---|---|---|---|
| 1. Costos Directos de Ejecución (EDT 1.1 a 1.6) | 85446.52 | 15380.4 | 100826.92 | 98.4 % | Materiales pasivos, 4 switches Cisco, flete, instalación, config. y gestión |
| 2. Costos Indirectos Asignables (IND) | 381.36 | 68.64 | 450 | 0.4 % | Gastos administrativos y soporte documental asignables al proyecto |
| 3. ESTIMACIÓN ANTES DE RESERVAS (1 + 2) | 85827.88 | 15449.04 | 101276.92 | 98.8 % | Costo base determinista de ejecución sin reservas |
| 4. Reserva de Contingencia Aprobada (Riesgos RC-01 a RC-04) | 1016.95 | 183.05 | 1200 | 1.2 % | Cubre riesgos identificados (cajas 2×4", flete lluvias, excedente 5%, ajustes) |
| 5. LÍNEA BASE DE COSTOS PROPUESTA (3 + 4) | 86844.83 | 15632.09 | 102476.92 | 100.0 % | Presupuesto aprobado para control de desempeño (Curva S / Valor Ganado) |
| 6. Reserva de Gestión (Opcional – 3% sobre estimación base) | 2574.84 | 463.47 | 3038.31 | 3.0 % | Fuera de la Línea Base; requiere autorización expresa del Patrocinador |
| 7. PRESUPUESTO TOTAL CON RESERVA DE GESTIÓN (5 + 6) | 89419.67 | 16095.56 | 105515.23 | 103.0 % | Techo máximo financiero si se autoriza la reserva de gestión |

| COSTOS POSTERIORES DE OPERACIÓN Y MANTENIMIENTO (FUERA DE LÍNEA BASE DE EJECUCIÓN – HORIZONTE 24 MESES) |  |  |  |  |  |
|---|---|---|---|---|---|
| Concepto de Operación y Mantenimiento | Cantidad / Frecuencia | Costo Unitario (S/) | Total 24 Meses (S/) | Responsable | Justificación (Sección 2.6) |
| Mantenimiento preventivo de cableado, gabinetes y limpieza de switches | 4 visitas semestrales (2 años) | 450 | 1800 | UNSAAC / Soporte EPIIS | Asegura continuidad operativa y limpieza de polvo en gabinetes 9U |
| Renovación de soporte / licencias Cisco DNA Essentials (año 2 en adelante) | 4 switches × 1 año adicional | 1200 | 4800 | UNSAAC / DIGA | El precio inicial cubre el primer período; renovaciones van a gasto corriente |
| TOTAL OPERACIÓN Y MANTENIMIENTO (24 MESES – PRESUPUESTO OPERATIVO UNSAAC) |  |  | 6600 | Gasto Corriente | No se suma a la inversión de ejecución |

## Hoja: 06 Distribución temporal

DISTRIBUCIÓN TEMPORAL DE COSTOS Y CURVA S (LÍNEA BASE)

Programación por periodos de ejecución (S/ con IGV) y convención de contingencia al cierre

| Periodo / Fase | Ventana Referencial | Actividades EDT Ejecutadas | Costo Planificado del Periodo (S/) | Contingencia Disponible (S/) | Planificado Acumulado PV (S/) | Línea Base Acumulada con Contingencia (S/) | % Avance Financiero |
|---|---|---|---|---|---|---|---|
| Periodo 1 (Semana 1) | 14/12/2026 – 18/12/2026 | EDT 1.2 Diagnóstico + inicio EDT 1.1 Gestión y 25% Indirectos | 1042.5 | 0 | 1042.5 | 1042.5 | 1.0 % |
| Periodo 2 (Semanas 2–3) | 21/12/2026 – 07/01/2027 | EDT 1.3.1–1.3.4 Adquisición materiales pasivos + 25% Gestión/Indirectos | 18447.42 | 0 | 19489.92 | 19489.92 | 19.0 % |
| Periodo 3 (Semanas 4–9) | 08/01/2027 – 15/02/2027 | EDT 1.3.5–1.3.6 Switches Cisco + Flete Lima-Cusco + 25% Gestión/Indirectos | 74704.5 | 0 | 94194.42 | 94194.42 | 91.9 % |
| Periodo 4 (Semanas 10–11) | 16/02/2027 – 26/02/2027 | EDT 1.4 Instalación 104 pts + EDT 1.5 Config/Pruebas + EDT 1.6 Cierre + 25% Gestión/Ind. | 7082.5 | 0 | 101276.92 | 101276.92 | 98.8 % |
| Periodo 5 (Reserva Tiempo) | 27/02/2027 – 10/03/2027 | Margen de contingencia (6 d.h. Ruta A / 17 d.h. Ruta B) – Convención gráfica | 0 | 1200 | 101276.92 | 102476.92 | 100.0 % |
| TOTAL DISTRIBUIDO (LÍNEA BASE DE COSTOS) |  |  | 101276.92 | 1200 | 101276.92 | 102476.92 | 100.0 % |

## Hoja: 07 Comparación V1-V2

COMPARACIÓN DE VERSIONES: PRESUPUESTO V1 VS. PRESUPUESTO V2

Trazabilidad de modificaciones en alcance, cantidades, precios unitarios y reservas (Sección 2.7)

| Componente / Partida | Estado del Cambio | Monto V1 Preliminar (S/) | Monto V2 Actualizado (S/) | Variación Absoluta (S/) | Variación % | Justificación Técnica y Documental |
|---|---|---|---|---|---|---|
| Switches de acceso (4 unidades) | Modificado (24P → 48P PoE+) | 36000 | 73432 | 37432 | 104.0 % | Se confirmó 26 puntos/lab (104 total); 24P era insuficiente. Se cotizó Cisco C9200L-48P-4X-E (LGNet Perú) |
| Access Points HP Aruba AP-505 (4 unidades) | Eliminado / Excluido de V2 | 8800 | 0 | -8800 | -100.0 % | Alcance V2 se focaliza exclusivamente en los 104 puntos de cableado estructurado y conmutación LAN |
| Licenciamiento y soporte separado | Modificado / Integrado | 4500 | 0 | -4500 | -100.0 % | Soporte base incluido en el paquete del switch; renovaciones de año 2+ movidas a O&M (Hoja 05) |
| Materiales pasivos cableado Cat 6 LSZH + Gabinetes 9U | Modificado y Desagregado (12 ítems + 1 bobina) | 1200 | 91556.92 | 90356.92 | 7529.7 % | V1 solo consideraba 1 bobina genérica; V2 dimensiona 5 bobinas, 4 gabinetes 9U, 104 jacks, 208 patch cords y 184 m canaleta |
| Flete terrestre asegurado Lima – Cusco | Nuevo | 0 | 950 | 950 | 0 | Todos los proveedores cotizados despachan desde Lima; se incorpora flete asegurado y descarga en Cusco |
| Mano de obra instalación, configuración, gestión e indirectos | Modificado (APU y horas-persona) | 3500 | 8770 | 5270 | 150.6 % | Desagregado por EDT (1.1, 1.2, 1.4, 1.5, 1.6 e indirectos) según rendimientos en horario fuera de pico |
| Reserva de contingencia económica | Nuevo (Sustentado con riesgos) | 0 | 1200 | 1200 | 0 | Incorpora cobertura para cajas 2×4" (RC-01), flete lluvias (RC-02), excedente 5% (RC-03) y ajustes menores (RC-04) |
| TOTAL LÍNEA BASE DE COSTOS (V1 VS. V2) |  | 54000 | 175908.92 | 121908.92 | 225.8 % | Incremento sustentado en cotizaciones reales de 104 puntos y 4 switches de 48 puertos |

## Hoja: 08 Evidencias

REGISTRO DE EVIDENCIAS, PROVEEDORES Y FUENTES DE SUSTENTO

Trazabilidad de cotizaciones relevadas el 10/12/2026 y fuentes de riesgo logístico (Sección 2.3)

| ID Evidencia | Ítem / Concepto Vinculado | Proveedor / Fuente | Marca y Modelo Seleccionado | Precio Unit. Ref. (S/) | Fecha y Condición de Verificación |
|---|---|---|---|---|---|
| EV-01 | Ítem 1 y 14 – Cable UTP Cat 6 LSZH 305 m | ACSA Perú / Arteus Perú | Nexxt Solutions PCGUCC6LZGR (Esc. B) / Panduit NUL6C04BU-FE (Esc. A) | 681 | 10/12/2026 – Tienda en línea Perú, incluye IGV 18%, despacho Lima |
| EV-02 | Ítem 2 – Patch panel Cat 6 48 puertos 2U | Montech / Mercado Libre / Gabinete y Rack Perú | Nexxt Solutions 48P Cat 6 armado (Esc. B) / CommScope 760237041 | 335 | 10/12/2026 – Publicación verificada en línea, incluye IGV 18% |
| EV-03 | Ítem 3 – Jack Cat 6 RJ45 hembra UTP | Arteus vía Mercado Libre Perú / Maia Importaciones | Satra 0102010001 / 0102010004 (Esc. B) / Panduit NK6TM | 17.25 | 10/12/2026 – Precio unitario con IGV 18% (104 unidades) |
| EV-04 | Ítem 4 – Caja sobrepuesta + placa frontal 2P | Arteus Perú / Mercado Libre Perú | Dixon JE317A-V2/WH (Esc. B) + reserva RC-01 para caja 2×4" | 6 | 10/12/2026 – Placa 2 puertos (52 juegos = 104 puntos), incluye IGV |
| EV-05 | Ítem 5 y 6 – Patch cords Cat 6 LSZH (2 m y 1 m) | Arteus Perú / ACSA Perú | Legrand 051859 (2 m, S/ 21.00) y Dixon LSZH (1 m, S/ 9.00) | 21 | 10/12/2026 – Cubierta LSZH certificada, incluye IGV 18% |
| EV-06 | Ítem 7 y 8 – Canaleta PVC 40×25 mm y accesorios | ACSA Perú / Promart Perú | Dexson DXN10161 con división (92 tramos × 2 m) + 108 accesorios | 36.46 | 10/12/2026 – Precio por tramo de 2 m con IGV 18% |
| EV-07 | Ítem 9, 10 y 11 – Gabinete 9U, Organizador y PDU | Gabinete y Rack Perú / Mercado Libre Perú | Gabinete Finen WMG6509 (prof. 55 cm), Linkbasic 1RU, Nexxt PDU 8 tomas | 580 | 10/12/2026 – Profundidad 550 mm validada para switch 48P PoE+ |
| EV-08 | Ítem 12 – Accesorios de instalación | Arteus / Promart Perú | Lote 2: velcro 31086, amarras Werken, tarugos Standers, etiquetas | 513.6 | 10/12/2026 – Lote consolidado para 4 laboratorios, incluye IGV |
| EV-09 | Ítem 13 – Switch 48P Gigabit PoE+ 4×10G | LGNet Perú / PRON-TI Perú / VData Perú | Cisco Catalyst C9200L-48P-4X-E (Full PoE+) | 18358 | 10/12/2026 – Referencia LGNet Perú (S/ 18,358.00 c/u con IGV) |
| EV-10 | Reservas de tiempo (Ruta A y Ruta B) | La República (dic 2026), Olva Courier, Promart, Router-switch.com | Modelo PERT T95 (6 d.h. Ruta A; 17 d.h. Ruta B importación) | N/A | 10/12/2026 – Sustentado en lluvias Cusco/VRAEM, feriados y lead times Cisco |

## Fórmulas del libro

| Hoja | Celda | Fórmula | Valor mostrado |
|---|---|---|---|
| 02 Presupuesto detallado | I5 | `=ROUND(K5/1.18, 2)` | 711.86 |
| 02 Presupuesto detallado | J5 | `=K5-I5` | 128.14 |
| 02 Presupuesto detallado | K5 | `=ROUND(G5*H5, 2)` | 840 |
| 02 Presupuesto detallado | I6 | `=None` | 610.17 |
| 02 Presupuesto detallado | J6 | `=None` | 109.83 |
| 02 Presupuesto detallado | K6 | `=None` | 720 |
| 02 Presupuesto detallado | I7 | `=None` | 2308.47 |
| 02 Presupuesto detallado | J7 | `=None` | 415.53 |
| 02 Presupuesto detallado | K7 | `=None` | 2724 |
| 02 Presupuesto detallado | I8 | `=None` | 577.12 |
| 02 Presupuesto detallado | J8 | `=None` | 103.88 |
| 02 Presupuesto detallado | K8 | `=None` | 681 |
| 02 Presupuesto detallado | I9 | `=None` | 1135.59 |
| 02 Presupuesto detallado | J9 | `=None` | 204.41 |
| 02 Presupuesto detallado | K9 | `=None` | 1340 |
| 02 Presupuesto detallado | I10 | `=None` | 1520.34 |
| 02 Presupuesto detallado | J10 | `=None` | 273.66 |
| 02 Presupuesto detallado | K10 | `=None` | 1794 |
| 02 Presupuesto detallado | I11 | `=None` | 264.41 |
| 02 Presupuesto detallado | J11 | `=None` | 47.59 |
| 02 Presupuesto detallado | K11 | `=None` | 312 |
| 02 Presupuesto detallado | I12 | `=None` | 1850.85 |
| 02 Presupuesto detallado | J12 | `=None` | 333.15 |
| 02 Presupuesto detallado | K12 | `=None` | 2184 |
| 02 Presupuesto detallado | I13 | `=None` | 793.22 |
| 02 Presupuesto detallado | J13 | `=None` | 142.78 |
| 02 Presupuesto detallado | K13 | `=None` | 936 |
| 02 Presupuesto detallado | I14 | `=None` | 2842.64 |
| 02 Presupuesto detallado | J14 | `=None` | 511.68 |
| 02 Presupuesto detallado | K14 | `=None` | 3354.32 |
| 02 Presupuesto detallado | I15 | `=None` | 411.86 |
| 02 Presupuesto detallado | J15 | `=None` | 74.14 |
| 02 Presupuesto detallado | K15 | `=None` | 486 |
| 02 Presupuesto detallado | I16 | `=None` | 435.25 |
| 02 Presupuesto detallado | J16 | `=None` | 78.35 |
| 02 Presupuesto detallado | K16 | `=None` | 513.6 |
| 02 Presupuesto detallado | I17 | `=None` | 610.17 |
| 02 Presupuesto detallado | J17 | `=None` | 109.83 |
| 02 Presupuesto detallado | K17 | `=None` | 720 |
| 02 Presupuesto detallado | I18 | `=None` | 1966.1 |
| 02 Presupuesto detallado | J18 | `=None` | 353.9 |
| 02 Presupuesto detallado | K18 | `=None` | 2320 |
| 02 Presupuesto detallado | I19 | `=None` | 644.07 |
| 02 Presupuesto detallado | J19 | `=None` | 115.93 |
| 02 Presupuesto detallado | K19 | `=None` | 760 |
| 02 Presupuesto detallado | I20 | `=None` | 62230.51 |
| 02 Presupuesto detallado | J20 | `=None` | 11201.49 |
| 02 Presupuesto detallado | K20 | `=None` | 73432 |
| 02 Presupuesto detallado | I21 | `=None` | 805.08 |
| 02 Presupuesto detallado | J21 | `=None` | 144.92 |
| 02 Presupuesto detallado | K21 | `=None` | 950 |
| 02 Presupuesto detallado | I22 | `=None` | 3966.1 |
| 02 Presupuesto detallado | J22 | `=None` | 713.9 |
| 02 Presupuesto detallado | K22 | `=None` | 4680 |
| 02 Presupuesto detallado | I23 | `=None` | 1355.93 |
| 02 Presupuesto detallado | J23 | `=None` | 244.07 |
| 02 Presupuesto detallado | K23 | `=None` | 1600 |
| 02 Presupuesto detallado | I24 | `=None` | 406.78 |
| 02 Presupuesto detallado | J24 | `=None` | 73.22 |
| 02 Presupuesto detallado | K24 | `=None` | 480 |
| 02 Presupuesto detallado | I25 | `=None` | 381.36 |
| 02 Presupuesto detallado | J25 | `=None` | 68.64 |
| 02 Presupuesto detallado | K25 | `=None` | 450 |
| 02 Presupuesto detallado | I26 | `=SUM(I7)+SUM(I9:I19)` | 14782.97 |
| 02 Presupuesto detallado | J26 | `=None` | 2660.95 |
| 02 Presupuesto detallado | K26 | `=None` | 17443.92 |
| 02 Presupuesto detallado | I27 | `=SUM(I7:I20)` | 77590.6 |
| 02 Presupuesto detallado | J27 | `=None` | 13966.32 |
| 02 Presupuesto detallado | K27 | `=None` | 91556.92 |
| 02 Presupuesto detallado | I28 | `=SUM(I5:I25)` | 85827.88 |
| 02 Presupuesto detallado | J28 | `=None` | 15449.04 |
| 02 Presupuesto detallado | K28 | `=None` | 101276.92 |
| 04 Reservas | F6 | `=(C6+4*D6+E6)/6` | 3.166666667 |
| 04 Reservas | G6 | `=((E6-C6)/6)^2` | 0.25 |
| 04 Reservas | F7 | `=None` | 2.166666667 |
| 04 Reservas | G7 | `=None` | 0.25 |
| 04 Reservas | F8 | `=None` | 5.5 |
| 04 Reservas | G8 | `=None` | 1.361111111 |
| 04 Reservas | F9 | `=None` | 1.166666667 |
| 04 Reservas | G9 | `=None` | 0.02777777778 |
| 04 Reservas | F10 | `=None` | 1.166666667 |
| 04 Reservas | G10 | `=None` | 1.361111111 |
| 04 Reservas | C11 | `=SUM(C6:C10)` | 7 |
| 04 Reservas | D11 | `=None` | 11 |
| 04 Reservas | E11 | `=None` | 28 |
| 04 Reservas | F11 | `=None` | 13.16666667 |
| 04 Reservas | G11 | `=None` | 3.25 |
| 04 Reservas | I11 | `=ROUNDUP(F11+1.645*SQRT(G11),0)-D11` | 6 |
| 04 Reservas | F15 | `=(C15+4*D15+E15)/6` | 3.166666667 |
| 04 Reservas | G15 | `=((E15-C15)/6)^2` | 0.25 |
| 04 Reservas | F16 | `=None` | 32.5 |
| 04 Reservas | G16 | `=None` | 56.25 |
| 04 Reservas | F17 | `=None` | 4.333333333 |
| 04 Reservas | G17 | `=None` | 1 |
| 04 Reservas | F18 | `=None` | 5.5 |
| 04 Reservas | G18 | `=None` | 1.361111111 |
| 04 Reservas | F19 | `=None` | 2 |
| 04 Reservas | G19 | `=None` | 0.1111111111 |
| 04 Reservas | C20 | `=SUM(C15:C19)` | 23 |
| 04 Reservas | D20 | `=None` | 44 |
| 04 Reservas | E20 | `=None` | 86 |
| 04 Reservas | F20 | `=None` | 47.5 |
| 04 Reservas | G20 | `=None` | 58.97222222 |
| 04 Reservas | I20 | `=ROUNDUP(F20+1.645*SQRT(G20),0)-D20` | 17 |
| 04 Reservas | F24 | `=ROUND(D24*E24, 2)` | 208 |
| 04 Reservas | F25 | `=None` | 180 |
| 04 Reservas | F26 | `=None` | 88 |
| 04 Reservas | F27 | `=None` | 120 |
| 04 Reservas | E28 | `=SUM(E24:E27)` | 1560 |
| 04 Reservas | F28 | `=None` | 596 |
| 04 Reservas | G28 | `=None` | 1200 |
| 05 Consolidado | B5 | `=SUM('02 Presupuesto detallado'!I5:I24)` | 85446.52 |
| 05 Consolidado | C5 | `=SUM('02 Presupuesto detallado'!J5:J24)` | 15380.4 |
| 05 Consolidado | D5 | `=SUM('02 Presupuesto detallado'!K5:K24)` | 100826.92 |
| 05 Consolidado | E5 | `=D5/$D$9` | 98.4 % |
| 05 Consolidado | B6 | `='02 Presupuesto detallado'!I25` | 381.36 |
| 05 Consolidado | C6 | `='02 Presupuesto detallado'!J25` | 68.64 |
| 05 Consolidado | D6 | `='02 Presupuesto detallado'!K25` | 450 |
| 05 Consolidado | E6 | `=None` | 0.4 % |
| 05 Consolidado | B7 | `=D7-C7` | 85827.88 |
| 05 Consolidado | C7 | `=C5+C6` | 15449.04 |
| 05 Consolidado | D7 | `=None` | 101276.92 |
| 05 Consolidado | E7 | `=None` | 98.8 % |
| 05 Consolidado | B8 | `=ROUND(D8/1.18,2)` | 1016.95 |
| 05 Consolidado | C8 | `=D8-B8` | 183.05 |
| 05 Consolidado | D8 | `='04 Reservas'!G28` | 1200 |
| 05 Consolidado | E8 | `=None` | 1.2 % |
| 05 Consolidado | B9 | `=B7+B8` | 86844.83 |
| 05 Consolidado | C9 | `=None` | 15632.09 |
| 05 Consolidado | D9 | `=None` | 102476.92 |
| 05 Consolidado | E9 | `=None` | 100.0 % |
| 05 Consolidado | B10 | `=ROUND(D10/1.18,2)` | 2574.84 |
| 05 Consolidado | C10 | `=D10-B10` | 463.47 |
| 05 Consolidado | D10 | `=ROUND(D7*0.03,2)` | 3038.31 |
| 05 Consolidado | E10 | `=None` | 3.0 % |
| 05 Consolidado | B11 | `=B9+B10` | 89419.67 |
| 05 Consolidado | C11 | `=None` | 16095.56 |
| 05 Consolidado | D11 | `=None` | 105515.23 |
| 05 Consolidado | E11 | `=None` | 103.0 % |
| 05 Consolidado | D15 | `=4*C15` | 1800 |
| 05 Consolidado | D16 | `=None` | 4800 |
| 05 Consolidado | D17 | `=SUM(D15:D16)` | 6600 |
| 06 Distribución temporal | D5 | `='02 Presupuesto detallado'!K6 + ('02 Presupuesto detallado'!K5 + '02 Presupuesto detallado'!K25)*0.25` | 1042.5 |
| 06 Distribución temporal | F5 | `=D5` | 1042.5 |
| 06 Distribución temporal | G5 | `=F5+E5` | 1042.5 |
| 06 Distribución temporal | H5 | `=G5/$G$9` | 1.0 % |
| 06 Distribución temporal | D6 | `=SUM('02 Presupuesto detallado'!K7:K19) + ('02 Presupuesto detallado'!K5 + '02 Presupuesto detallado'!K25)*0.25` | 18447.42 |
| 06 Distribución temporal | F6 | `=F5+D6` | 19489.92 |
| 06 Distribución temporal | G6 | `=G5+D6+E6` | 19489.92 |
| 06 Distribución temporal | H6 | `=None` | 19.0 % |
| 06 Distribución temporal | D7 | `='02 Presupuesto detallado'!K20 + '02 Presupuesto detallado'!K21 + ('02 Presupuesto detallado'!K5 + '02 Presupuesto detallado'!K25)*0.25` | 74704.5 |
| 06 Distribución temporal | F7 | `=None` | 94194.42 |
| 06 Distribución temporal | G7 | `=None` | 94194.42 |
| 06 Distribución temporal | H7 | `=None` | 91.9 % |
| 06 Distribución temporal | D8 | `=SUM('02 Presupuesto detallado'!K22:K24) + ('02 Presupuesto detallado'!K5 + '02 Presupuesto detallado'!K25)*0.25` | 7082.5 |
| 06 Distribución temporal | F8 | `=None` | 101276.92 |
| 06 Distribución temporal | G8 | `=None` | 101276.92 |
| 06 Distribución temporal | H8 | `=None` | 98.8 % |
| 06 Distribución temporal | E9 | `='05 Consolidado'!D8` | 1200 |
| 06 Distribución temporal | F9 | `=None` | 101276.92 |
| 06 Distribución temporal | G9 | `=None` | 102476.92 |
| 06 Distribución temporal | H9 | `=None` | 100.0 % |
| 06 Distribución temporal | D10 | `=SUM(D5:D9)` | 101276.92 |
| 06 Distribución temporal | E10 | `=None` | 1200 |
| 06 Distribución temporal | F10 | `=F9` | 101276.92 |
| 06 Distribución temporal | G10 | `=None` | 102476.92 |
| 06 Distribución temporal | H10 | `=None` | 100.0 % |
| 07 Comparación V1-V2 | D5 | `='02 Presupuesto detallado'!K20` | 73432 |
| 07 Comparación V1-V2 | E5 | `=D5-C5` | 37432 |
| 07 Comparación V1-V2 | F5 | `=E5/C5` | 104.0 % |
| 07 Comparación V1-V2 | E6 | `=None` | -8800 |
| 07 Comparación V1-V2 | F6 | `=None` | -100.0 % |
| 07 Comparación V1-V2 | E7 | `=None` | -4500 |
| 07 Comparación V1-V2 | F7 | `=None` | -100.0 % |
| 07 Comparación V1-V2 | D8 | `='02 Presupuesto detallado'!K27` | 91556.92 |
| 07 Comparación V1-V2 | E8 | `=None` | 90356.92 |
| 07 Comparación V1-V2 | F8 | `=None` | 7529.7 % |
| 07 Comparación V1-V2 | D9 | `='02 Presupuesto detallado'!K21` | 950 |
| 07 Comparación V1-V2 | E9 | `=None` | 950 |
| 07 Comparación V1-V2 | D10 | `='02 Presupuesto detallado'!K5+'02 Presupuesto detallado'!K6+SUM('02 Presupuesto detallado'!K22:K25)` | 8770 |
| 07 Comparación V1-V2 | E10 | `=None` | 5270 |
| 07 Comparación V1-V2 | F10 | `=E10/C10` | 150.6 % |
| 07 Comparación V1-V2 | D11 | `='05 Consolidado'!D8` | 1200 |
| 07 Comparación V1-V2 | E11 | `=None` | 1200 |
| 07 Comparación V1-V2 | C12 | `=SUM(C5:C11)` | 54000 |
| 07 Comparación V1-V2 | D12 | `=None` | 175908.92 |
| 07 Comparación V1-V2 | E12 | `=None` | 121908.92 |
| 07 Comparación V1-V2 | F12 | `=E12/C12` | 225.8 % |
