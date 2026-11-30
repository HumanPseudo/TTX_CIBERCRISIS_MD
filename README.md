# Challenge 6 — Repo espejo en Markdown

Repo git paralelo con los documentos del Challenge 6 convertidos a `.md`, organizados
como espejo de las carpetas de origen. Solo contiene documentos (texto); **no incluye
la evidencia** (`04_ANEXOS_EVIDENCIA`) ni los PDF originales.

- Origen: `../` (carpetas `00_GUIAS_UNAD` a `06_REFERENCIAS_VERIFICADAS`).
- Generado: 30 de noviembre de 2026.
- Conversión: `pdftotext -layout` + postprocesado (encabezados, viñetas, corrección de
  codificación CP1252 de los PDF impresos desde web).

## Estructura

| Carpeta | Contenido |
|---|---|
| `00_GUIAS_UNAD/` | Guía del Challenge 6, Reto 5 y boletín CSIRT UNAD |
| `01_NORMATIVA_COLOMBIA/` | MinTIC Guía 21, Fiscalía cadena de custodia, Leyes 1581 y 1273 |
| `02_PRINCIPIOS_INTERNACIONALES/` | CII, ISO/IEC 27037 y 27042, NIST (SP 800-86, 800-61r3, CSF 2.0, 800-207, 800-218), ENFSI, ENISA, SLSA, MITRE y fichas ISO 27035-1 / 22301 |
| `03_LITERATURA_ACADEMICA/` | Capítulos de Springer (Tudorica & Mifsud Bonnici; Meng et al.) y fichas |
| `06_REFERENCIAS_VERIFICADAS/` | Texto ISO/IEC 27037 y `references_Test2.bib` |
| `INDICE_y_REFERENCIAS_APA.md` | Índice documental y referencias APA del challenge |

## Notas

- Los `.md` generados desde PDF son una extracción de texto: pueden conservar
  numeración de página, cabeceras repetidas y tablas alineadas en texto plano.
- Las fuentes y anexos originales no se modifican; este repo es de solo lectura
  respecto al material de origen.
