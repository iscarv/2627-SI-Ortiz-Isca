# Fuentes y contexto institucional — noviembre de 2026

**Corte de revisión:** 30 de diciembre de 2026 · **Institución:** Gobierno Autónomo Descentralizado Municipal del Cantón Manta
**Estado:** investigación documental; no es una auditoría institucional.

## Fuentes consultadas

| Fuente | Uso | Resultado / límite |
| --- | --- | --- |
| [Portal Nacional de Transparencia — entidad 936](https://transparencia.dpe.gob.ec/entidades/936) | Período y numerales públicos | Noviembre de 2026 aparece publicado el 16/12/2026; diciembre aparece como no publicado. |
| [API de Transparencia activa — entidad 936, noviembre 2026](https://transparencia.dpe.gob.ec/backend/v1/transparency/transparency/active/public?establishment_id=936&year=2026&month=11&format=json) | Localizar datasets | Se usaron numerales seleccionados; la respuesta JSON original no se archivó. Los CSV y hashes se registran en [catálogo de fuentes](./06_catalogo_fuentes_publicas.md). |
| [Sitio institucional GAD Manta](https://manta.gob.ec/) | Servicios y referencias institucionales | Se registra la existencia de accesos publicados; no se infiere operación, arquitectura ni titularidad técnica de destinos externos. |
| [Guía de la Entrega 01](../../../guia/INSTRUCCIONES_ENTREGA_01_ESTUDIANTES.md) y [PDF oficial de prácticas](../../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf) | Requisitos | No se modificaron. |
| [DPE: nueva LOTAIP](https://www.dpe.gob.ec/nueva-ley-organica-de-transparencia-y-acceso-a-la-informacion-publica-lotaip/) y [Registro Oficial No. 245, Segundo Suplemento](https://www.registroficial.gob.ec/segundo-suplemento-al-registro-oficial-no-245/) | Contrastar vigencia de la LOTAIP | La publicación de la LOTAIP 2023 consta el 07/02/2023. |

## Período y numerales

La vista consultada el 30/12/2026 muestra noviembre de 2026 publicado el 16/12/2026 y diciembre no publicado. Se conservaron conjuntos/diccionarios seleccionados de `1.1`, `1.2`, `1.3`, `5–22`, `10` y `20`, además del organigrama público 2025. El índice incluye también numerales como 6, 7, 8, 12, 16 y 24; no se descargaron todos porque no eran necesarios para esta evidencia.

Se revisaron primero los diccionarios y campos disponibles, y luego los contenidos. Los numerales de personal, remuneraciones, licencias, viáticos y acciones afirmativas quedaron excluidos. No se guardaron los CSV de metadatos que podían incluir responsables o datos de contacto.

## Hallazgos institucionales públicos

- El dataset 1.1 contiene 46 filas de unidades, organizadas por nivel de proceso: 2 gobernantes, 15 habilitantes de asesoría, 6 habilitantes de apoyo y 23 agregadoras de valor. El archivo incluye la Dirección de Tecnología de la Información dentro de habilitantes de apoyo. No ofrece funciones detalladas por unidad.
- El dataset 1.2 contiene 18 entradas entre bases legales, regulaciones y procedimiento. Su fila de LOTAIP enlaza una versión de 2014; esa referencia no se trata como legislación vigente. La LOTAIP 2023 se contrasta con DPE y Registro Oficial.
- El dataset 1.3 tiene campos de unidad, objetivo, indicador y meta cuantificable. Valores y enlaces publicados no prueban resultados alcanzados ni características técnicas.
- El dataset 5–22 contiene 116 filas de servicios y campos sobre denominación, acceso y conteo mensual. Los conteos son datos publicados por la entidad, no métricas verificadas de forma independiente.
- El dataset 10 incluye referencias a planes; se observó un posible desajuste entre el nombre/año de una entrada y el destino del enlace. No se usa un enlace dudoso para validar ejecución.
- El numeral 20 descargado indica “NO APLICA”. Esto describe la respuesta publicada en ese numeral; no prueba que el GAD carezca de activos internos.
- El organigrama público se revisó visualmente como un documento de una página, sin nombres personales visibles.
- El portal institucional presenta accesos públicos a servicios. Un vínculo no demuestra que la infraestructura del servicio sea propia o administrada por el GAD.

## Contexto de seguridad para el caso académico

El GAD Municipal del Cantón Manta es la institución pública seleccionada para el caso; el portal DPE identifica la entidad 936 y publica información de estructura, base legal, objetivos y servicios. La estructura consultada agrupa unidades gobernantes, habilitantes y agregadoras de valor; entre las unidades listadas figura la Dirección de Tecnología de la Información. El alcance de sus funciones no se detalla en el conjunto 1.1.

| Aspecto del contexto pedido por la guía | Evidencia y tratamiento |
| --- | --- |
| Actividad institucional | Gobierno autónomo descentralizado municipal. El análisis se limita a la información institucional y servicios publicados; no se evalúa el cumplimiento de competencias legales. |
| Áreas | Se usan los niveles y nombres de unidades listados en 1.1. No se infieren responsables ni funciones más allá de esos campos. |
| Número aproximado de usuarios | No hay un dato público verificable. Para dimensionar solo el escenario se adopta una estimación de 150 cuentas internas genéricas, dato 🟣 simulado; no representa empleados, cuentas o usuarios reales y no se deriva de los conteos de acceso a servicios. |
| Servicios tecnológicos | El sitio presenta accesos públicos a servicios/canales, y el numeral 5–22 describe servicios y formas de acceso. La publicación no confirma que todos estén operativos ni quién administra su infraestructura. |
| Sistemas principales | No hay un inventario público verificado de sistemas internos. Sitio/canales publicados se describen por su presencia, no como prueba de componentes técnicos. |
| Conectividad interna y externa | No se encontraron datos públicos revisados sobre LAN, Wi-Fi, topología o enlaces del GAD. La accesibilidad de una página pública solo permite hablar de un canal disponible en Internet; no prueba conectividad interna ni proveedor. |
| Necesidades de protección | Criterio del analista: proteger confidencialidad de la información no pública, integridad de registros y continuidad de servicios públicos. No es una evaluación de controles reales. |

No se dispone de evidencia pública revisada que describa servidores, bases de datos, identidades, LAN/Wi-Fi, dispositivos, nube, direcciones o controles internos. El diagrama y los activos técnicos se modelan como hipótesis; no se atribuyen al municipio.

No se recopilaron expedientes ciudadanos, formularios diligenciados, datos personales ni información reservada. Se analizaron exclusivamente fuentes institucionales públicas seleccionadas.

## Limitaciones

1. La API JSON y los enlaces individuales `url_download` no se archivaron, aunque los archivos locales tienen nombre, uso y SHA-256 registrados.
2. El enlace directo de origen del organigrama no quedó preservado; el sitio institucional queda documentado como origen.
3. Algunos CSV presentan problemas de codificación al ser leídos como UTF-8. Se conservó su copia descargada sin reescribirla.
4. Publicación de un dato no significa que se haya validado su exactitud, vigencia o método de cálculo.
5. Se desconoce la arquitectura interna. No se ejecutaron pruebas ni se consultó infraestructura real.
