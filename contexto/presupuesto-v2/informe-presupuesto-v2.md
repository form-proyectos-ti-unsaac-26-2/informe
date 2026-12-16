## **UNIVERSIDAD NACIONAL DE SAN ANTONIO ABAD DEL CUSCO** FACULTAD DE INGENIERÍA ELÉCTRICA, ELECTRÓNICA, INFORMÁTICA Y MECÁNICA

ESCUELA PROFESIONAL DE INGENIERÍA INFORMÁTICA Y DE SISTEMAS

## FORMULACIÓN DE PROYECTOS DE TECNOLOGÍAS DE INFORMACIÓN

# INFORME TÉCNICO: PRESUPUESTO DEL PROYECTO – V2

#### DOCENTE:

Luz Indira Ticona Felix

#### ALUMNOS:

Paul Andre Auccacusi Huanca _|_ 211355 Jose Carlos Leon Maldonado _|_ 215786 David Fernando Prieto Cardoso _|_ 210179

**Cusco, Perú**

## 1 Objetivo y Alcance Técnico-Financiero

El presente informe documenta y sustenta el **Presupuesto Detallado de Ejecución (Ver sión 2)** del proyecto de mejora de conectividad de red en cuatro laboratorios de cómputo de la Escuela Profesional de Ingeniería Informática y de Sistemas (EPIIS) de la UNSAAC, ubicada en la ciudad del Cusco. A diferencia de la estimación preliminar (V1), esta versión articula el alcance físico real levantado en campo, la Estructura de Desglose del Trabajo (EDT), el cronograma de ejecución, las cotizaciones verificables de mercado al 10 de diciembre de 2026 y el modelamiento cuantitativo de reservas de contingencia en tiempo y costo.

El alcance técnico comprende la implementación de **104 puntos de red estructurados en Categoría 6 LSZH** (26 puntos por cada laboratorio), concentrados en **4 gabinetes de pared de 9U** (uno por sala), equipados cada uno con un **switch administrable Capa 2/Capa 3 de 48 puertos Gigabit PoE+** con enlaces ascendentes de 10G, además de los servicios de transporte asegurado Lima–Cusco, canalización, cableado, conectorización, configuración lógica (VLANs, DHCP y PortFast), certificación de enlaces y gestión del proyecto.

## 2 Bases de Estimación, Supuestos y Restricciones

Para garantizar trazabilidad y evitar subestimaciones, cada partida del presupuesto se for muló aplicando métodos de ingeniería de costos acordes a su naturaleza:

- **Estimación ascendente por cotización verificable (EDT 1.2 y 1.3):** Relevamiento directo realizado el 10 de diciembre de 2026 en distribuidores y tiendas especializadas en Perú (ACSA Perú, Arteus Perú, Gabinete y Rack Perú, Montech Perú, Promart, LGNet Perú). Se adoptó el **Escenario B (Referencial/Estándar)** para materiales pasivos más los 4 switches Cisco C9200L-48P-4X-E y una bobina adicional de respaldo.

- **Conteo paramétrico por punto y por sala:** Los 104 puntos derivan de 4 laboratorios _×_ 26 puntos por laboratorio. Las 4 bobinas de 305 m totalizan 1,220 m de cable horizon tal (recorrido promedio de 11.73 m por punto incluyendo reserva de servicio), com plementadas con 1 bobina adicional de 305 m para contingencia de longitud. Para las salidas de usuario se consideran 52 juegos de placas frontales dobles (2 puertos) con cajas sobrepuestas, cubriendo los 104 jacks RJ45.

- **Análisis de Precios Unitarios (APU) y horas-persona (EDT 1.1, 1.4, 1.5 y 1.6):** Las ac tividades de levantamiento técnico, instalación física por punto de red, configuración lógica, certificación y dirección del proyecto se estimaron mediante rendimientos téc nicos por jornada y tarifas profesionales referenciales del mercado local en Cusco.

- **Tratamiento tributario (IGV 18 %):** Todos los precios de bienes publicados en tien das peruanas incluyen el Impuesto General a las Ventas (18 %). En el libro Excel se desagrega explícitamente la **Base Imponible (sin IGV)** , el **IGV (18 %)** y el **Total con IGV** para evitar duplicaciones tributarias.

- **Restricciones operativas y exclusiones:** Los trabajos físicos dentro de los laborato rios deben ejecutarse fuera de horas pico académicas (después de las 20:00 horas o fines de semana). Se excluyen del presupuesto de ejecución los Access Points inalám bricos (tratados en paquete independiente), obras civiles mayores de albañilería y los costos recurrentes posteriores de operación y mantenimiento, los cuales se reportan por separado.

#### 1

## 3 Presupuesto Desagregado por EDT y Actividad

La Tabla 1 resume las partidas agrupadas por paquete de trabajo de la EDT, vinculando cantidades, precios unitarios y montos con y sin IGV, en correspondencia exacta con la hoja _02 Presupuesto detallado_ del archivo Excel.

#### Table 1: Presupuesto desagregado de ejecución por paquete de trabajo de la EDT. **EDT**

##### Paquete / Concepto de Gasto Unidad Cant. Sin IGV (S/) IGV (S/) Total (S/)

**1.1** Levantamiento técnico, re planteo de planos y verifi cación de gabinetes (4 labs) Bobina 1 577.12 103.88 681.00 Unidad 4 62,230.51 **1.2** Materiales pasivos de ca bleado estructurado Cat 6 LSZH y gabinetes 9U (Ítems 1–12, Escenario B) 11,201.49 73,432.00 **1.2.13** Bobina adicional de respaldo Cable UTP Cat 6 LSZH 305 m (Nexxt PC-GUCC6LZGR) **1.3** Equipamiento activo: 4 Switches Cisco C9200L-48P 4X-E (48P PoE+, 4 _×_ 10G) + Servicio 1 1,101.69 198.31 1,300.00 Punto 104 licenciamiento base **1.3.2** Flete interprovincial ase gurado Lima–Cusco y descarga en campus (pa sivos + switches) **1.4** Instalación física, canal ización, montaje de 5,728.81 1,031.19 6,760.00 Lab. 4 2,542.37 457.63 gabinetes y tendido de 104 puntos (ho rario nocturno) **1.5** Configuración lógica (VLANs, DHCP, PortFast), certificación Cat 6 (104 enlaces) y docu mentación 3,000.00 Servicio 1 1,016.95 183.05 1,200.00 Lote 1

14,782.98 2,660.94 17,443.92

**SUBTOTAL COSTOS DIRECTOS DE EJECUCIÓN 87,980.43 15,836.49 103,816.92** Global 1 2,966.10 533.90 3,500.00 **1.6** Costos Indirectos: Gestión, su pervisión técnica, seguridad en obra y gastos administra tivos

##### ESTIMACIÓN BASE ANTES DE RESERVAS 90,946.53 16,370.39 107,316.92

El componente de equipamiento activo (4 switches Cisco Catalyst 9200L-48P-4X-E) con centra el **68.43 %** del presupuesto base antes de reservas (S/ 73,432.00 con IGV) y el **80.20 %** del subtotal de bienes cotizados (S/ 91,556.92 con IGV), constituyendo el principal factor de exposición financiera y logística del proyecto.

## 4 Análisis de Reservas de Tiempo y Costo

En estricto cumplimiento de las directrices metodológicas, se distinguieron los plazos pre visibles de abastecimiento (incluidos en la duración base del cronograma) de los eventos de

incertidumbre externa que justifican reservas de contingencia, evitando toda duplicidad.

#### 2

### 4.1 Reserva de Tiempo mediante Estimación de Tres Valores (PERT)

Dado que el 100 % de los proveedores relevados despacha desde Lima hacia la ciudad del Cusco, el abastecimiento enfrenta riesgos documentados en diciembre de 2026: temporada de lluvias y huaicos en el corredor vial sur andino [1, 2], tiempos de tránsito interprovincial [3], feriados de fin de año (25 de diciembre y 1 de enero), variabilidad de stock en platafor mas y plazos de importación de equipos Cisco [4]. Se aplicó la técnica PERT para un nivel de confianza del 95 % ( _z_ = 1 _._ 645):

Table 2: Cálculo PERT y reserva de tiempo por ruta logística de abastecimiento.

**Ruta Logís tica / Pa quete** 44 d.h. 47.50 d.h. 7.68 d.h. 61 d.h. **17 d.h. (39 %) Ruta A:** Materiales pasivos (EDT 1.2) **Ruta B1:** Switches sin stock local (Im portación) **Ruta B2:** Switches con stock confirmado en Lima 11 d.h. 13.17 d.h. 1.80 d.h. 17 d.h. 6 d.h. (55 %) **Plazo Base (** ~~P~~ _M_ **) Esperado (** ~~P~~ _E_ **) Desv. Est. (** _σ_ **)**

**Plazo** _T_ 95 **Reserva (** _R_ **)** 11 d.h. 13.17 d.h. 1.80 d.h.

17 d.h. **6 d.h. (55 %)**

Considerando la emisión de la orden de compra el 14 de diciembre de 2026 y descontando feriados nacionales, la Ruta A tiene fecha límite con reserva al **07/01/2027** . Como el tendido de cableado y montaje de gabinetes (EDT 1.4) inicia con la Ruta A y posee holgura respecto a la llegada de los switches (Ruta B1, fecha límite **10/03/2027** ), las reservas se administran como márgenes concentrados al final de cada ruta y no fragmentados por actividad.

### 4.2 Reserva de Contingencia Económica y Reserva de Gestión

Las contingencias monetarias se calcularon mediante Valor Monetario Esperado (EMV = Probabilidad _×_ Impacto) sobre riesgos específicos no incluidos en los precios unitarios base: Adicionalmente, se propone una **Reserva de Gestión de S/ 5,365.85** (equivalente al 5.0 % de la estimación base antes de reservas) para cubrir riesgos no identificados o cambios de alcance autorizados por el patrocinador (Rectorado/DIGA UNSAAC), manteniéndose **fuera de la Línea Base de Costos** .

## 5 Consolidación Presupuestal y Distribución Temporal

La Tabla 4 integra los componentes financieros del proyecto conforme a la estructura están dar de formulación, diferenciando claramente el presupuesto de inversión del costo recur

3

Table 3: Determinación de la Reserva de Contingencia Económica mediante Valor Monetario Esperado (EMV).

##### ID Riesgo / Incertidumbre Identificada EDT Prob. Impacto (S/) EMV (S/)

**R-01** Adición de 52 cajas sobrepuestas 2<sup>_00_</sup> _×_ 4<sup>_00_</sup> no incluidas en enlace de placa frontal (Nota 1 cotización)

**R-02** Excedente del 5 % en jacks y patch cords por mermas o unidades defectuosas en campo **R-03** Sobrecosto de flete asegurado o transbordo por bloqueos viales en temporada de lluvias (dic–mar)

**R-04** Variación de tipo de cambio o actualización de stock en switches importados entre coti zación y OC

**R-05** Jornadas nocturnas adicionales de reprogra mación por cruce con actividades académi cas en salas

1.2 60 % 350.00 210.00 1.3.2 45 % 800.00

360.00

1.3 30 % 3,670.00 1,101.00 1.4 / 1.5 35 %

900.00 315.00

1.2 100 % 260.00 260.00

##### TOTAL RESERVA DE CONTINGENCIA ECONÓMICA (INCLUIDA EN LÍNEA BASE) 2,246.00

rente de operación y mantenimiento posterior.

Table 4: Consolidación de la Línea Base de Costos y Presupuesto Total del Proyecto.

##### Componente Presupuestal Sin IGV (S/) IGV (S/) Total (S/)

1. Costos Directos de Ejecución (EDT 1.1 a 1.5) 87,980.43 15,836.49 103,816.92 2. Costos Indirectos de Gestión y Supervisión (EDT 1.6) 2,966.10 533.90 3,500.00

**3. Estimación Base antes de Reservas (1 + 2) 90,946.53 16,370.39 107,316.92** 4. Reserva de Contingencia Económica (Riesgos 1,903.39 342.61 2,246.00 conocidos R-01 a R-05)

**5. LÍNEA BASE DE COSTOS PROPUESTA (3 + 4) 92,849.92 16,713.00 109,562.92**

6. Reserva de Gestión (5 % sobre estimación base 4,547.33 818.52 5,365.85 – Fuera de Línea Base)

**7. PRESUPUESTO TOTAL DEL PROYECTO (5 + 6) 97,397.25 17,531.52 114,928.77**

**Separación de Costos de Operación y Mantenimiento (Post-Proyecto):** Los costos recur rentes posteriores a la recepción conforme —estimados en **S/ 4,800.00 anuales** (manten imiento preventivo semestral, limpieza de gabinetes, verificación de enlaces y renovación de soporte técnico base)— no forman parte de la Línea Base de Inversión ni del Presupuesto Total de Ejecución, imputándose al presupuesto operativo ordinario de la EPIIS / Oficina de Tecnologías de Información de la UNSAAC.

En la distribución temporal (hoja _06 Distribución temporal_ del Excel), el desembolso se programa en **4 quincenas (8 semanas de ejecución efectiva)** coherentes con el crono grama: los **Periodos 1–2** concentran la adquisición de materiales pasivos, inicio de canal ización y

adelanto/orden de switches; el **Periodo 3** absorbe la recepción de switches, mon taje activo e instalación integral; y el **Periodo 4** consolida la configuración lógica, certifi cación de los 104 puntos, entrega documental y liberación de la reserva de contingencia no consumida, conformando la **Curva S** de valor planificado acumulado (PV).

#### 4

## 6 Comparación Técnica y Financiera V1 vs. V2

La evolución respecto al presupuesto preliminar (V1) responde a correcciones estructurales derivadas del levantamiento físico en los cuatro laboratorios y del estudio de mercado real izado en diciembre de 2026:

Table 5: Comparación de alcance técnico, cantidades y estructura financiera entre V1 y V2.

|**Aspecto / Partida Ve**|**rsión**|**Preliminar (V1)Versión Actualizada (V2)**|**Justificación Técnica**|
|---|---|---|---|
|||00 |did   en |
|**Capacidad de**||L |ad   cia|
| **puntos y switches**||24 T-4|de rac s **104puntosreales**|
|||X (24|k (26/sala) y 4 switches Cisco|
|||pu|Si C9200L-48P-4X-E (48|
|**Infraestructura**||ert os)|n pa puertos PoE+)|
|**pasiva y gabi** |||rtid|
|**netes**|||a Desagregación en 12|
|||Est|es partidas + 1 bobina|
|**Loísticain**||im|pe  adicional; gabinetes 9U |
|**g**     ||aci|cífi prof. 500–550 mm|
|**terprovincialy** ||ón|ca|
|**reservas**|Et|glo|de Flete asegurado Lima–|
||s i|bal|flet Cusco + Reserva|
||m i|sin|e PERT (6 d.h. / 17 d.h.)|
||ac ó|de|Li y EMV (S/ 2,246.00)|
||n ii|sgl|ma Un switch de 24P re|
||nc il|os|–C sulta insuficiente para 26|
||a d|e|us puntos más uplinks; 1|
||e 24|de|co equipo de 48P ocupa 1U|
|| |ac|ni y evita cascadas in|
||pu nto|ce|cál ternas.|
||/|sor|cul Asegura alojamiento|
||ss l|ios|o físico de switches de|
||aa |ni|est 48P PoE+, radios de|
||co |ver|adí curvatura Cat 6 LSZH y|
||n i|ific|sti coherencia de marca.|
||sw th|aci|co Mitiga riesgos reales de|
||c |ón|de temporada de lluvias en|
||es Ci|de|co Cusco (dic–mar) y|
||s |pro|nti tiempos de importación|
||co 92|fun|ng de switches.|

## 7 Conclusiones y Evidencias Verificables

- El presupuesto detallado V2 alcanza una **Línea Base de Costos de S/ 109,562.92 (IGV incluido)** y un **Presupuesto Total de S/ 114,928.77** incorporando la reserva de gestión, con trazabilidad completa entre EDT, precios de mercado y reservas.

- La adquisición oportuna de los switches Cisco C9200L-48P-4X-E y la confirmación es crita de stock local o plazo de importación constituyen el principal punto de control para evitar desviaciones sobre el cronograma.

- Se recomienda ejecutar la compra bajo coherencia de fabricante (línea Panduit NetKey / Nexxt Solutions) para respaldar la certificación de los 104 enlaces permanentes y exigir carta de distribuidor autorizado [5].

# References

- [1] La República (2026, 8 de diciembre). _Huaico bloquea vía Cusco-Quillabamba y afecta a cientos de transportistas de carga y pasajeros_ . Evidencia de riesgo vial en corredor sur andino.

- [2] La República (2026, 5 y 7 de diciembre). _Fuertes lluvias golpean Cusco y crecida del río Sirenachayocc restringe tránsito en vía nacional del VRAEM_ . Sustento de temporada de lluvias diciembre–marzo.

- [3] Olva Courier / Promart Perú (2026). _Términos y condiciones de despacho a provincias y tiempos de tránsito Lima–Cusco_ . Base para plazos base y pesimistas de transporte ter restre.

5

- [4] Router-switch.com (2026). _2026 ready-to-ship Cisco, Dell and Fortinet inventory & Cisco Catalyst 9200 lead time factors_ . Evidencia de plazos de importación para switches em presariales.

- [5] Equipo Formulador EPIIS-UNSAAC (2026, 10 de diciembre). _Informe de Cotización Com parativa (Cotización_Planeamiento.pdf ) y Libro de Cálculo (Presupuesto_V2_EPIIS_UN SAAC.xlsx)_ . Registro de cotizaciones en ACSA Perú, Arteus Perú, Gabinete y Rack Perú, Montech Perú, Promart y LGNet Perú.
