# presupuesto-v2/ — contexto del Presupuesto V2 y cronograma corregido

Contexto de trabajo elaborado por el equipo **Gatos Conectando** (Paul Andre
Auccacusi Huanca, Jose Carlos Leon Maldonado y David Fernando Prieto Cardoso)
para la **segunda unidad** de IF483BIN, docente Luz Indira Ticona Felix. Se
recibió el **16/12/2026**: cuatro archivos por correo de José Carlos León
Maldonado (reenvío del mensaje del 10/12/2026 20:21, asunto «PRESUPUESTO V2 -
GATOS CONECTANDO») y tres archivos enviados por David a `deybitsds1@gmail.com`
a las 15:44. Uno de estos últimos, `Presupuesto_V2_UNSAAC_of.pdf`, es en
realidad material de la profesora y se capturó en el repositorio hermano:
`../../../material/slides/2026-12-16_ficha_actividad_presupuesto_v2_unsaac.md`.

## Archivos y conversión

| Markdown versionado | Binario original local (`fuentes/`, no versionado) | Conversión | Estado |
| --- | --- | --- | --- |
| `cotizacion-planeamiento.md` | `Cotización_Planeamiento.pdf` (10 pp., LaTeX) | `pdfmd` de `~/dotagents` | `mdlint` limpio; tablas GFM. |
| `informe-presupuesto-v2.md` | `Informe - Presupuesto del Proyecto V2 (EPIIS - UNSAAC).pdf` (8 pp., Google Docs) | `pdfmd` de `~/dotagents` | `mdlint` advierte línea 89: número de página suelto `3`. No se parcheó; revisar el PDF si se cita esa sección. Tablas complejas aplanadas. |
| `presupuesto-v2.md` | `Presupuesto_V2_EPIIS_UNSAAC.xlsx` (8 hojas) | Script de lectura XLSX → Markdown conservando valores mostrados, fechas y fórmulas al final | `mdlint` limpio; se omiten gráficos/imágenes; no reemplaza al Excel para editar fórmulas. |
| `cronograma-corregido-v2.md` | `Cronograma_Corregido_V2_EPIIS_UNSAAC.xlsx` (3 hojas) | Igual que el anterior; fechas como `dd/mm/aaaa` | `mdlint` limpio; se omiten gráficos/imágenes. |
| `solicitud-cotizacion-materiales.md` | `Solicitud de cotización – Materiales de cableado estructurado-2.pdf` (10 pp.) y `Solicitud de cotización – Materiales de cableado estructurado(1).docx` | `pdfmd` de `~/dotagents` sobre el PDF | `mdlint` limpio. El DOCX es la versión editable de la misma solicitud (mismo contenido; solo difieren formato/paginación). |

Los originales binarios están en `fuentes/`, que tiene un `.gitignore` local
para no versionarlos. En un clon nuevo solo estarán los `.md`.

## Qué contiene el entregable V2

- **Alcance técnico**: mejora de conectividad en 4 laboratorios de cómputo de la
  EPIIS–UNSAAC, **104 puntos de red Cat 6 LSZH** (26 por laboratorio) con 4
  gabinetes de pared 9U, 4 switches Cisco C9200L-48P-4X-E (48 puertos PoE+,
  4×10G), canalización, instalación, configuración lógica, certificación y
  gestión. Referencia de precios: relevamiento del **10/12/2026**.
- **Cotización comparativa** (`cotizacion-planeamiento.md`): escenario A
  económico **S/ 13 372,56**; escenario B referencial/estándar **S/ 17 443,92**
  (ítems 1–12, IGV incluido); con 4 switches Cisco (LGNet, S/ 73 432,00) y
  bobina adicional Nexxt (S/ 681,00) → **S/ 91 556,92**.
  Reservas PERT de tiempo: ruta A **6 d.h.** (T95 17 d.h.), ruta B con
  importación **17 d.h.** (T95 61 d.h.), ruta B con stock local **6 d.h.**
- **Presupuesto V2 (Excel, versión de `presupuesto-v2.md`)**:
  directos S/ 100 826,92 + indirectos S/ 450,00 = **S/ 101 276,92** antes de
  reservas; contingencia S/ 1 200,00; línea base **S/ 102 476,92**; reserva de
  gestión 3 % S/ 3 038,31; total **S/ 105 515,23**; O&M a 24 meses S/ 6 600
  fuera de línea base.
- **Informe PDF V2 (versión de `informe-presupuesto-v2.md`)**: directos
  S/ 103 816,92 + indirectos S/ 3 500,00 = **S/ 107 316,92** antes de reservas;
  contingencia S/ 2 246,00 (riesgos R-01 a R-05); línea base **S/ 109 562,92**;
  reserva de gestión 5 % S/ 5 365,85; total **S/ 114 928,77**; O&M S/ 4 800
  anuales. Describe la distribución en 4 quincenas / 8 semanas.
- **Cronograma corregido V2 (Excel)**: esquema de dos rutas (A pasivos, B
  switches); **50 d.h. base + 17 d.h. reserva = 67 d.h.** con importación de
  switches, del 14/12/2026 al 18/03/2027; con stock local en Lima, 34 d.h.
  totales. Hitos: ruta A base 29/12/2026 y límite 07/01/2027; ruta B base
  15/02/2027 y límite 10/03/2027. Asume orden de compra el 14/12/2026 y
  descuenta feriados 25/12/2026 y 01/01/2027.

## Discrepancias y advertencias (leer antes de citar)

1. **El Excel de presupuesto y el Informe PDF no son la misma versión.** Difieren
   en línea base (S/ 102 476,92 vs. S/ 109 562,92), contingencia (S/ 1 200 vs.
   S/ 2 246), reserva de gestión (3 % vs. 5 %), indirectos (S/ 450 vs. S/ 3 500),
   O&M (S/ 6 600 a 24 meses vs. S/ 4 800 anuales) y distribución temporal
   (5 periodos hasta marzo vs. 4 quincenas / 8 semanas). No presentar una cifra
   como definitiva sin reconciliar ambos documentos con el equipo.
2. **Error de doble conteo en la hoja 07 del Excel (`presupuesto-v2.md`)**:
   la fila de «materiales pasivos» usa el subtotal de bienes cotizados
   S/ 91 556,92 —que ya incluye los 4 switches (S/ 73 432,00)— y además suma
   aparte la fila de switches. El total V2 de **S/ 175 908,92** está inflado; la
   línea base del propio libro es S/ 102 476,92. No citar S/ 175 908,92 como
   línea base V2.
3. **Desalineación de plazos**: la hoja 06 del presupuesto llega al 10/03/2027;
   el cronograma corregido termina el 18/03/2027; el informe habla de 4
   quincenas / 8 semanas. El cronograma asume OC emitida el 14/12/2026; si la
   fecha real cambia, recalcular hitos.
4. **Supuestos que no son cotizaciones formales**: el flete S/ 950,00, la
   instalación S/ 45,00/punto, las tarifas de horas-persona, la reserva de
   fletes y otros valores están declarados como supuestos técnicos. La
   cotización además señala pendiente confirmar la caja sobrepuesta 2×4" del
   ítem 4 y que los switches/bobina adicional son opcionales. Verificar stock,
   vigencia y proveedor antes de usar como precio firme.
5. **Riesgos con criterios distintos**: el Excel usa RC-01 a RC-04 (reserva
   seleccionada S/ 1 200) y el informe R-01 a R-05 (EMV total S/ 2 246). No
   mezclar ambos conjuntos sin explicitar la versión.
6. **Las capturas no sustituyen al binario** para tablas complejas o fórmulas:
   `pdfmd` aplana celdas combinadas y el XLSX convertido omite gráficos. Si se
   requiere una cifra exacta de una tabla, contrastar con el PDF/XLSX en
   `fuentes/` (solo local).

## Cómo usar este contexto en el informe

- Para costos, presupuesto y cronograma, leer este archivo primero y luego la
  captura concreta. Si se traslada una cifra a `src/main/sections/7.costos.tex`
  o `6.viabilidad.tex`, citar documento y hoja/sección de origen.
- Mantener la distinción entre **cotizado**, **supuesto** y **pendiente**.
- Si el equipo entrega una versión corregida, agregar una captura nueva fechada
  (no reescribir la existente) y actualizar esta tabla de discrepancias.
