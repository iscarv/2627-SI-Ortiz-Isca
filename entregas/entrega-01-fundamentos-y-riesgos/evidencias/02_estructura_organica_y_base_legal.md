# Estructura orgánica y base legal

**Período:** noviembre de 2026 · **Corte de revisión:** 30 de diciembre de 2026
**Procedencia:** 🟢 conjuntos públicos; ⚪ interpretación y análisis.

## Estructura orgánica por procesos

El dataset DPE `1.1` contiene 46 filas de unidad con campos `Nivel superior`, `Unidad` y `Nivel de los Procesos de la Estructura Orgánica Funcional`. El conteo obtenido del archivo local es:

| Nivel publicado | Filas |
| --- | :-: |
| Gobernantes | 2 |
| Habilitantes de asesoría | 15 |
| Habilitantes de apoyo | 6 |
| Agregador de valor | 23 |
| **Total** | **46** |

Algunas unidades relevantes para situar funciones incluyen Concejo Municipal y Alcaldía (gobernantes); Procuraduría Síndica y Planificación (asesoría); Administración, Gestión Financiera, Compras Públicas y Tecnología de la Información (apoyo); y direcciones de acción social, desarrollo económico, ambiente, gestión territorial e infraestructura (agregadoras de valor). Los nombres se transcriben como unidades, no como personas.

**Límite:** el dataset 1.1 lista unidades y nivel de proceso, pero no entrega descripciones funcionales detalladas. No se infieren funciones específicas, propietarios de activos ni jerarquías técnicas más allá de los campos publicados. El organigrama público 2025 se archivó y revisó aparte; no representa la red tecnológica.

## Base legal y regulaciones

El CSV del numeral 1.2 contiene **18 entradas** entre base legal, regulaciones y procedimiento. Incluye referencias a Constitución, COOTAD, Código del Trabajo, LOSEP, contratación pública, Código Legal Municipal y regulaciones/decisiones institucionales.

| Referencia | Relación general con el caso | Cautela |
| --- | --- | --- |
| Constitución de la República | Derechos, deberes y marco de actuación pública | Citar la versión oficial vigente consultada antes del informe. |
| COOTAD | Organización, competencias y autonomía de los GAD | No usarlo para atribuir un servicio concreto sin revisar artículo aplicable. |
| LOTAIP 2023 | Transparencia y acceso a información pública | La fila 1.2 del GAD enlaza un PDF identificado como LOTAIP 2014; se registra la discrepancia. La DPE y el Registro Oficial confirman la publicación de la nueva ley en 2023. |
| LOPDP | Tratamiento de datos personales en caso de que la actividad los involucre | No se almacenaron datos reales. La fuente directa oficial y aplicabilidad normativa deben cotejarse antes de una conclusión jurídica. |
| Normativa municipal | Procedimientos y regulación local publicados en el numeral | La vigencia y aplicabilidad de cada resolución requieren revisión individual. |

La fuente directa para la LOTAIP 2023 es el [comunicado de la DPE](https://www.dpe.gob.ec/nueva-ley-organica-de-transparencia-y-acceso-a-la-informacion-publica-lotaip/) y la ficha oficial del [Segundo Suplemento al Registro Oficial No. 245, de 7/02/2023](https://www.registroficial.gob.ec/segundo-suplemento-al-registro-oficial-no-245/). El dataset del GAD se utiliza como registro de referencias, no como verificación automática de vigencia.

## Gestión tecnológica y asignación de áreas

La unidad “Dirección de Tecnología de la Información” aparece en el dataset 1.1 bajo habilitantes de apoyo. Esto permite identificar una unidad en la estructura publicada, no establecer su mandato, personal, sistemas o control efectivo de activos. La evidencia disponible no identifica custodia técnica de los servicios enlazados ni permite asignar propietarios; por ello, el inventario usa áreas de referencia o deja la asignación sin determinar.

## Fuentes conservadas

- [CSV 1.1 y diccionario](./fuentes-publicas/DPE_1.1_estructura_2026-11.csv) / [diccionario](./fuentes-publicas/DPE_1.1_diccionario_2026-11.csv)
- [CSV 1.2 y diccionario](./fuentes-publicas/DPE_1.2_base-legal_2026-11.csv) / [diccionario](./fuentes-publicas/DPE_1.2_diccionario_2026-11.csv)
- [Organigrama público 2025](./fuentes-publicas/GAD_Manta_organigrama_publico_2025.pdf)
- [Catálogo de fuentes, hashes y límites](./06_catalogo_fuentes_publicas.md)
