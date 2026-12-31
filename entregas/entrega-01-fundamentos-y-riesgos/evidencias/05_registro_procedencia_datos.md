# Registro de procedencia y límites

**Corte:** 30 de diciembre de 2026 · **Período de referencia:** noviembre de 2026
**Caso:** GAD Municipal del Cantón Manta.

## Convención de procedencia

| Marca | Significado |
| :---: | --- |
| 🟢 | Información pública verificable en una fuente abierta citada. |
| 🟣 | Elemento generado para el escenario; no describe infraestructura real. |
| 🟢🟣 | Servicio/función pública cuya implementación interna se modela. |
| ⚪ | Juicio del analista: valor CID, probabilidad, impacto, criticidad o priorización. |

## Datos públicos utilizados

| Dato | Fuente | Uso / cautela |
| --- | --- | --- |
| Entidad y código 936; noviembre de 2026 publicado el 16/12/2026 y diciembre no publicado | [Portal DPE](https://transparencia.dpe.gob.ec/entidades/936), consulta 30/12/2026 | Identificación y período; la portada no valida los campos de los CSV. |
| 46 unidades y niveles de proceso; Dirección de Tecnología de la Información | Dataset/diccionario 1.1 en `fuentes-publicas/` | No prueba funciones detalladas ni titularidad/custodia de sistemas. |
| 18 entradas de base legal, regulaciones y procedimiento | Dataset/diccionario 1.2 | Incluye un enlace a LOTAIP 2014; la vigencia actual se contrasta por separado con LOTAIP 2023. |
| Objetivos, indicadores y metas | Dataset/diccionario 1.3 | Datos publicados, no resultados de auditoría ni características técnicas. |
| 116 filas de servicios y campos de acceso/conteo mensual | Dataset/diccionario 5–22 | Conteos reportados; no son telemetría ni medición independiente. |
| Referencias a planes y respuesta “NO APLICA” en numeral 20 | Datasets/diccionarios 10 y 20 | Se advirtió un enlace posiblemente inconsistente en 10; “NO APLICA” no prueba ausencia de activos. |
| Estructura por procesos en el organigrama público 2025 | PDF institucional archivado en `fuentes-publicas/` | Revisión visual; no se observaron nombres personales. No representa red ni infraestructura. |
| Accesos a servicios | [Sitio institucional](https://manta.gob.ec/) | Existencia de enlaces, no prueba operación ni titularidad técnica de los destinos. |

## Datos generados y razón de plausibilidad

| Elemento | Razón de plausibilidad en el escenario académico | Límite |
| --- | --- | --- |
| 150 cuentas internas genéricas | Estimación de escala para modelar roles y accesos en el ejercicio. | Cifra simulada, no equivale a empleados o usuarios reales del GAD y no se infiere de estadísticas públicas de servicios. |
| Estaciones, servidor, base de datos e identidad genéricos | La guía requiere categorías tecnológicas; los servicios documentados podrían analizarse mediante componentes abstractos. | No se afirma que esos componentes concretos existan en el GAD. |
| LAN/Wi-Fi, almacenamiento en nube y respaldos | Sirven para evaluar continuidad y protección dentro del caso de práctica. | Topología, productos, proveedor, controles y configuración son ficticios. |
| Expediente de atención con datos personales como tipo de información | Permite analizar confidencialidad sin usar expedientes ni datos de personas reales. | Solo etiqueta el tipo de información; no se almacenan registros reales. |
| Amenazas, vulnerabilidades, medidas y tratamientos | La matriz académica pide evaluar riesgos y formular tratamientos. | Son escenarios; no hallazgos, incidentes, controles presentes/ausentes ni recomendaciones emitidas al municipio. |
| Valores CID, P/I, criticidad, coste relativo y prioridades | Necesarios para completar las escalas solicitadas por la guía. | Juicio del analista; no estadística ni presupuesto observado. |

## Reglas y exclusiones

- Se revisaron diccionarios antes de conservar los conjuntos de datos seleccionados.
- No se conservaron los CSV de metadatos que podían incluir nombres y datos de contacto.
- No se descargaron datos de personal, remuneraciones, licencias, viáticos o acciones afirmativas.
- No se guardaron datos personales, correos personales, identificaciones, salarios individuales ni formularios diligenciados.
- No se realizaron escaneos, pruebas, acceso a recursos restringidos ni cambios en sistemas institucionales.
- No se afirmará que un control exista o falte ni que una amenaza haya ocurrido.
- El diagrama se marca como modelo académico; no se dibujan topología, IP, VLAN o arquitectura real.
- Se genera únicamente aquello que no está documentado; los componentes son genéricos y conservadores. No se asignan nombres, direcciones ni configuraciones reales.

## Limitaciones

1. La respuesta JSON de la API y las URLs individuales de descarga no se conservaron; sí se registran nombres de archivo, usos y SHA-256 en el [catálogo de fuentes](./06_catalogo_fuentes_publicas.md).
2. No se retuvo el URL directo original del PDF del organigrama.
3. Algunos CSV presentan problemas de codificación cuando se interpretan como UTF-8; se conservaron intactos y no se normalizaron.
4. La verificación pública del contenido no establece completitud, vigencia ni exactitud independiente.
5. La fuente directa de la LOPDP no se confirmó en esta sesión. Las cuestiones jurídicas deben cotejarse antes de un informe formal.
6. La ficha de ISO devolvió 403; por tanto, se usan referencias temáticas y no se reproduce texto del estándar.
