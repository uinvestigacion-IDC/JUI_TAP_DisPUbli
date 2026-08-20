# Plan del PAP — Diseño Publicitario · IDC

> **Gía oficial interactiva** para la formulación del Proyecto de Aplicación Profesional (PAP) en el Programa de Estudios de Diseño Publicitario del Instituto de Educación Superior Público Diseño y Comunicación (IDC), Lima, Perú.

---

## Descripción

`index.html` es una **aplicación web de una sola página (SPA)** que integra:

- Documentación institucional completa del PAP (plan, normativa, fichas por línea, apéndices).
- Un **generador de documentos Word (.docx)** que produce el Plan del PAP listo para presentar a la Coordinación del Programa, sin necesidad de instalación ni servidor.
- Contenido visual interactivo: gráficos Chart.js, tarjetas 3D flip, acordeones colapsibles, barra de progreso de lectura y soporte PWA.

El proyecto fue desarrollado bajo los lineamientos del **Memorando Múltiple N° 05-JUI-IDC-2025-II** y articula la **Ley N° 30512**, las Condiciones Básicas de Calidad (CBC) y las cinco líneas de investigación aprobadas para el programa.

---

## Características principales

| Función | Detalle |
|---|---|
| 📋 Marco normativo | Ley N° 30512, D.S. N° 010-2017-MINEDU, R.V.M. N° 103-2022-MINEDU, APA 7.ª ed. |
| 🔬 Líneas de investigación | DP-L1 a DP-L5 con fichas técnicas, objetivos modelo y metodología por fases |
| 🧭 Líneas transversales | 6 ejes institucionales obligatorios en cada proyecto |
| 📝 Formulario PAP | 10 secciones validadas con contadores de palabras y alertas de prospectiva |
| 📄 Generador Word | Exporta `.docx` con portada, cuerpo, tablas, cronograma y apéndices |
| 📊 Gráficos comparativos | Distribución por capítulo (pie) e indicadores de calidad (radar) con Chart.js |
| 🃏 Apéndices flip 3D | Tarjetas A–J con descripción y estado (obligatorio/recomendado) |
| 📱 PWA | Instalable en dispositivos móviles y de escritorio |
| ♿ Accesibilidad | Roles ARIA, `focus-visible`, contraste institucional y soporte para impresión |

---

## Tecnologías utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| HTML5 / CSS3 / JavaScript | — | Base de la aplicación |
| [Bootstrap](https://getbootstrap.com/) | 5.3.3 | Sistema de grillas y componentes responsivos |
| [Chart.js](https://www.chartjs.org/) | 4.4.4 | Gráficos interactivos (pie y radar) |
| [docx.js](https://docx.js.org/) | (CDN) | Generación de archivos Word desde el navegador |
| Google Fonts | — | Bricolage Grotesque, Manrope, JetBrains Mono |

> No requiere Node.js, frameworks ni dependencias adicionales. Toda la lógica corre en el navegador del cliente.

---

## Estructura del documento

```
index.html
├── HEADER sticky         — Logo IDC + navegación por secciones
├── HERO                  — Título, estadísticas clave (5 líneas, 6 transversales, 10 secciones)
├── 01 Presentación       — Diferencia Plan vs. Informe final, modalidades
├── 02 Marco normativo    — 6 instrumentos legales y directrices internas
├── 03 Líneas transversales — 6 ejes institucionales obligatorios
├── 04 Estructura general — 4 secciones del PAP (I–IV)
├── 05 Esquema del Plan   — 10 secciones del documento inicial
├── 06 Taxonomía de Bloom — Verbos sugeridos por nivel cognitivo
├── 07 Justificación      — 4 criterios: trascendencia, magnitud, vulnerabilidad, factibilidad
├── 08 Plan vs. Informe   — Tabla comparativa + gráficos Chart.js
├── 09 Fichas DP (L1–L5)  — Fichas técnicas colapsibles por línea de investigación
├── 10 Normativa APA      — Tablas de citación y jerarquía de encabezados
├── 11 Apéndices (A–J)    — Tarjetas 3D flip obligatorios/recomendados
├── 12 Formulario PAP     — Generador de Word (.docx) con validación en tiempo real
└── FOOTER                — Firmas institucionales (Coordinación + Jefatura de Investigación)
```

---

## Líneas de investigación — Diseño Publicitario

| Código | Línea | Subsector principal |
|---|---|---|
| DP-L1 | Publicidad digital e interactividad | Agencias digitales, e-commerce, redes sociales |
| DP-L2 | Diseño editorial y producción gráfica | Editoriales, imprenta, packaging, revistas |
| DP-L3 | Comunicación visual para el desarrollo social | ONG, campañas sociales, salud pública |
| DP-L4 | Estrategia creativa y diseño de campañas | Agencias ATL/BTL, activaciones de marca |
| DP-L5 | Identidad corporativa y branding | Startups, rebranding, consultoría de marca |

---

## Uso

1. **Abrir** `index.html` directamente en cualquier navegador moderno (Chrome, Firefox, Edge, Safari).
2. Navegar por las secciones usando la barra superior o el scroll.
3. Completar el **formulario PAP** (sección 12) con los datos del proyecto.
4. Hacer clic en **"Generar Plan"** para descargar el documento Word institucional.

> ⚠️ Para que el logotipo aparezca correctamente en el encabezado, los archivos `LogoIDC.png` y `LogoIDC - copia.jpg` deben estar en la misma carpeta que `index.html`.

---

## Estructura de archivos esperada

```
/
├── index.html
├── LogoIDC.png
└── LogoIDC - copia.jpg
```

---

## Generador de documentos Word

El formulario (sección 12) genera un archivo `.docx` con:

- **Portada** con datos institucionales, título, línea de investigación, autores y asesor.
- **10 secciones** del Plan: título, programa, integrantes, formulación del problema, objetivos, justificación, descripción técnica, cronograma, presupuesto y referencias bibliográficas.
- **Tablas** de integrantes, verbos de Bloom, cronograma de Gantt y presupuesto.
- **Nota institucional** y firmas con DNI.
- **Encabezado y pie de página** con nombre del programa y numeración.

### Campos obligatorios del formulario

- Título del trabajo (máx. 25 palabras)
- Año de egreso
- Línea de investigación (DP-L1 a DP-L5)
- Línea transversal institucional
- Al menos un integrante con matrícula, nombre, teléfono y correo
- Asesor del proyecto
- Problema general
- Objetivo general
- Descripción técnica (máx. 300 palabras)

---

## Marco normativo

| Instrumento | Alcance |
|---|---|
| Ley N° 30512 | Investigación aplicada e innovación como modalidad de titulación (Art. 21) |
| D.S. N° 010-2017-MINEDU | Reglamento de la Ley N° 30512 |
| R.V.M. N° 103-2022-MINEDU | Condiciones Básicas de Calidad (CBC) para IES Tecnológicos |
| Lineamientos Académicos Generales | Organización curricular, perfiles de egreso y titulación |
| Normas APA, 7.ª edición | Citación y referencias bibliográficas |
| Memorando Múltiple N° 05-JUI-IDC-2025-II | Aprobación de 20 líneas de investigación institucionales |

---

## Responsables institucionales

| Rol | Nombre |
|---|---|
| Coordinación del Programa de Estudios | Dis. Javier Mendivez Laura |
| Jefatura de la Unidad de Investigación | Mg. Mario Quiroz Martínez |

---

## Licencia y créditos

Documento de uso institucional interno. Todos los derechos reservados.  
**Instituto de Educación Superior Público Diseño y Comunicación (IDC)** — Lima, Perú, 2026.
