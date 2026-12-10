# Plan TAP — Diseño Publicitario · IDC

`index.html` es una aplicación web de una sola página para formular el Plan del Trabajo de Aplicación Profesional (TAP) del Programa de Estudios de Diseño Publicitario del Instituto de Educación Superior Público "Diseño y Comunicación" (IDC), Lima. Base normativa: Ley N.° 30512, D.S. N.° 010-2017-MINEDU, R.V.M. N.° 103-2022-MINEDU y Memorando Múltiple N.° 05/JUI/IDC/2025-II.

## Versión 2027-1 (diciembre de 2026)

| Cambio | Detalle |
|---|---|
| Simulador de casos | 100 casos ficticios, 20 por línea (DP-L1 a DP-L5). Cada caso completa todos los campos. Las cifras llevan la marca «dato simulado». |
| Campos de la matriz TAP | Lugar de portada, ORCID y DNI del asesor, DNI de cada integrante, declaración de uso de IA (nivel AIAS, herramientas, tareas asistidas, declarante, DNI y enlace al reglamento). |
| Cronograma | Editor de Gantt de 5 meses con casillas; el documento imprime ■ en los meses marcados. |
| Presupuesto | Editor de partidas (categoría, descripción, cantidad, costo) con total automático. |
| Ayudas | Botón «?» junto a cada campo. Abre un cuadro de diálogo con: qué es, cómo llenarlo, ejemplo y errores frecuentes (28 entradas). |
| Salida Word | `.docx` con la estructura de la matriz: portada con logotipo, declaración de IA, índice automático (campo TOC), nota institucional, secciones 1–10, tabla de firmas, encabezado y pie institucionales, paleta 0099D0 / DAE9F7 / 7D6608. |
| Salida LaTeX | `.zip` con `plan-tap.tex`, `logo-idc.jpg` y `LEEME.txt`. Reproduce el formato del Word: Times 12 pt, interlineado 1,5, márgenes 35/20/20/20 mm, mismas tablas, colores, encabezado y pie. |
| Matriz en blanco | Botones «Plantilla Word en blanco» y «Plantilla LaTeX en blanco» con los marcadores de la matriz. |
| Logotipo | Si `Logo_IDC.png` o `Logo_IDC - copia.jpg` no están junto a `index.html`, la página usa una copia embebida. |

## Uso

1. Abrir `index.html` en un navegador actual (Chrome, Edge, Firefox, Safari).
2. En la sección 12, completar el formulario o cargar un caso del simulador.
3. Pulsar «Documento Word (.docx)» o «Documento LaTeX (.zip)».
4. Word: al abrir, aceptar la actualización de campos para generar el índice.
5. LaTeX: compilar `plan-tap.tex` con pdfLaTeX dos veces, o subir el `.zip` a Overleaf (New Project › Upload Project).

Campos obligatorios: título, semestre o año de egreso, línea de investigación, línea transversal, asesor, nivel AIAS, problema general, objetivo general, descripción técnica y al menos un integrante.

## Paquetes LaTeX requeridos

babel (spanish), newtxtext o mathptmx, helvet, microtype, amssymb, textcomp, geometry, setspace, graphicx, xcolor (table), tabularx, array, fancyhdr, titlesec, enumitem, ragged2e, hyperref. Si `spanish.ldf` no está instalado, el documento compila sin babel y conserva el título «Contenido».

## Verificación realizada

- Los 100 casos y la plantilla en blanco compilan con pdfLaTeX sin errores.
- Los `.docx` generados abren con python-docx y LibreOffice.
- Sin errores de JavaScript en Chromium (prueba automatizada de carga de caso, ayudas, cuatro descargas y restauración del borrador).

## Archivos

```
/
├── index.html
├── README.md
├── Logo_IDC.png            (opcional)
└── Logo_IDC - copia.jpg    (opcional)
```

## Responsables institucionales

| Rol | Nombre |
|---|---|
| Coordinación del Programa de Estudios | Dis. Javier Mendivez Laura |
| Jefatura de la Unidad de Investigación | Mg. Mario Quiroz Martínez |

Documento de uso institucional interno. Instituto de Educación Superior Público "Diseño y Comunicación" (IDC), Lima, Perú, 2026.
