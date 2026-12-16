# contexto/ — insumos y avances del equipo (no compila)

Esta carpeta conserva documentos de contexto producidos por el equipo durante
**IF483BIN Formulación y Proyectos de TI (EPIIS–UNSAAC)**, convertidos a
Markdown para consulta humana y de agentes. No forma parte del PDF del informe ni
se enlaza desde `main.tex`.

El corpus de la profesora (diapositivas, fichas, consignas y caso TDR 2021)
**no vive aquí**: vive en el repositorio hermano
`form-proyectos-ti-unsaac-26-2/material`. Esta carpeta es solo para avances y
evidencias elaborados por el equipo.

## Reglas duras

1. **No se enlaza desde `main.tex`.** El informe compila sin esta carpeta.
2. **No se copia literal al informe.** Se parafrasea; si una cifra o afirmación
   pasa a `src/main/sections/*.tex`, se indica su archivo y sección de origen.
3. **Distinguir origen y estado.** No todo lo que está aquí es cotización real:
   hay supuestos, criterios ilustrativos y versiones de trabajo. Cada archivo
   debe leerse con su `AGENTS.md` y con la advertencia de discrepancias que
   corresponda.
4. **No se edita una captura para tapar inconsistencias.** Si se corrige un
   documento fuente, se regenera la captura con fecha nueva o se documenta la
   diferencia en una nota fechada.
5. **Las fuentes binarias no se versionan.** Los PDF, XLSX y DOCX originales se
   guardan localmente en `*/fuentes/` (ignorados por git); lo versionado es su
   conversión a Markdown. En un clon nuevo no existen esos binarios.
6. **La consigna manda.** Para el formato del Presupuesto V2 rige la ficha de
   la profesora capturada en
   `../../material/slides/2026-12-16_ficha_actividad_presupuesto_v2_unsaac.md`.

## Contenido

| Ruta | Qué es | Entrada recomendada |
| --- | --- | --- |
| `presupuesto-v2/AGENTS.md` | Contexto del Presupuesto V2 y del cronograma corregido: procedencia, archivos, cifras clave, discrepancias y reglas de uso. | Leer primero si se va a tocar `7.costos.tex`, `6.viabilidad.tex` o el presupuesto/cronograma. |
| `presupuesto-v2/cotizacion-planeamiento.md` | Informe de cotización comparativa de materiales Cat 6 LSZH (104 puntos), escenarios A/B, opcionales y reservas PERT. | Fuente de precios referenciales al 10/12/2026. |
| `presupuesto-v2/informe-presupuesto-v2.md` | Informe técnico narrativo del Presupuesto V2. | Contiene una versión de cifras que **no coincide** con el Excel; ver discrepancias. |
| `presupuesto-v2/presupuesto-v2.md` | Libro Excel `Presupuesto_V2_EPIIS_UNSAAC.xlsx` convertido a tablas Markdown (8 hojas + fórmulas). | Fuente de cálculo más detallada; revisar la hoja 07 antes de citarla. |
| `presupuesto-v2/cronograma-corregido-v2.md` | Libro Excel `Cronograma_Corregido_V2_EPIIS_UNSAAC.xlsx` convertido a tablas Markdown (3 hojas). | Cronograma V2 con rutas A/B y reservas PERT. |
| `presupuesto-v2/solicitud-cotizacion-materiales.md` | Solicitud de cotización enviada a proveedores (104 puntos, 14 ítems, condiciones comerciales y formato de respuesta). | Soporte del alcance y de las especificaciones del pedido. |
| `presupuesto-v2/fuentes/` | Binarios originales locales (PDF/XLSX/DOCX), no versionados. | Solo existe en esta máquina. |
