# entregas/ — trabajos y fichas del curso

Entregables de actividades de **IF483BIN Formulación y Proyectos de TI** que no
son secciones del informe principal ni su compilación. Cada entrega vive en una
carpeta fechada con su fuente LaTeX y, si corresponde, su PDF compilado local
(los `.pdf` están ignorados por git en este repositorio).

## Reglas duras

1. **No se enlaza desde `main.tex`.** El informe compila sin esta carpeta.
2. **Una carpeta por entrega**, con fecha de la sesión/actividad y nombre corto.
3. Si se reutiliza una plantilla de `~/tex-documents/`, se copian solo los
   archivos necesarios para que la entrega compile por sí sola y se indica la
   plantilla base en el encabezado de `main.tex`.
4. Los PDF compilados quedan locales (`*.pdf` ignorado); si se necesita
   recompilar: `pdflatex -interaction=nonstopmode main.tex` dos veces.

## Entregas

| Carpeta | Actividad | Estado |
| --- | --- | --- |
| `2026-12-15_ficha_calidad_recursos_comunicaciones/` | Ficha de lectura y práctica guiada «¿Es suficiente instalar los equipos?» (caso TDR videoconferencia 2021, sesión del 15/12/2026). Base `Template-Reporte` de `~/tex-documents/templates/reporte`. | Resuelta y entregada en Classroom; fuente LaTeX y versión Markdown versionadas, PDF local. |
