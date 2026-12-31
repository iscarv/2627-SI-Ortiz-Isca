# Catálogo y procedencia de fuentes públicas

**Institución:** GAD Municipal del Cantón Manta · **Período:** noviembre de 2026 · **Fecha de revisión:** 30 de diciembre de 2026
**Propósito:** trazabilidad de archivos seleccionados y preservados para las evidencias de Entrega 01.

## Fuentes de publicación

| Fuente | URL / identificador | Uso y alcance |
| --- | --- | --- |
| Portal Nacional de Transparencia, DPE | https://transparencia.dpe.gob.ec/entidades/936 | Entidad 936; la interfaz consultada muestra noviembre de 2026 publicado el 16/12/2026 y diciembre no publicado. |
| API pública de Transparencia activa | `https://transparencia.dpe.gob.ec/backend/v1/transparency/transparency/active/public?establishment_id=936&year=2026&month=11&format=json` | Índice de publicaciones para seleccionar numerales. El acceso a sus descargas usa el prefijo `https://transparencia.dpe.gob.ec/backend/v1/transparency` y los `url_download` devueltos por la respuesta. |
| Sitio institucional GAD Manta | https://manta.gob.ec/ | Referencias públicas a servicios. La presencia de un enlace no prueba operación ni titularidad técnica de infraestructura. |
| Guía oficial GAD Manta | Organigrama público 2025, archivo local en esta carpeta | Se revisó visualmente como documento de una página; no se observaron nombres personales. No se conservó el URL individual del PDF en el momento de descarga; el origen se localizó desde el sitio institucional. |
| DPE / Registro Oficial | https://www.dpe.gob.ec/nueva-ley-organica-de-transparencia-y-acceso-a-la-informacion-publica-lotaip/ y https://www.registroficial.gob.ec/segundo-suplemento-al-registro-oficial-no-245/ | Corroborar LOTAIP 2023 y publicación en RO 245, Segundo Suplemento, 07/02/2023. |
| NIST / CIS / ISO | Enlaces en `04_tablas_controles_y_matriz_riesgos.md` | Referentes académicos. CIS v8 y NIST CSF 2.0 fueron accesibles; páginas ISO devolvieron 403. |

## Archivos preservados y SHA-256

Los CSV se descargaron de numerales públicos no seleccionados por su contenido personal. Primero se revisaron sus diccionarios; luego se inspeccionaron los campos y valores antes de conservar cada conjunto. SHA-256 permite confirmar que la copia local no cambió desde el cálculo del 30/12/2026.

No se hizo una evaluación jurídica de licencias de reutilización. Se mantienen los archivos en su formato publicado, se citan sus fuentes y no se presume una licencia abierta específica.

| Archivo | Numeral/uso | SHA-256 |
| --- | --- | --- |
| `DPE_1.1_estructura_2026-11.csv` | Unidades y niveles de proceso | `199f49c37807eb66e31c6c9c7f2ebb35c077d811834693a20dd3a761d22d6cbd` |
| `DPE_1.1_diccionario_2026-11.csv` | Diccionario de estructura | `a79c6219979de7bb60ee7b5309c858d28d0449ad23ad9228b1cbc02ffe323716` |
| `DPE_1.2_base-legal_2026-11.csv` | Base legal, regulaciones y procedimientos | `f190752533441cb73561d0a8881776b332bb77e7aebf7f9c4201dd9d92eba947` |
| `DPE_1.2_diccionario_2026-11.csv` | Diccionario de base legal | `ac179c6704537573955fb0c3588db43f20506a16253921d4e15363fa87b29c89` |
| `DPE_1.3_metas-objetivos_2026-11.csv` | Objetivos, indicadores y metas | `fc80ab0831f41d75d6047e87dc396d42b50fe31253de1ebd0594493036ec526f` |
| `DPE_1.3_diccionario_2026-11.csv` | Diccionario de objetivos | `dca7547c25cb124b2abc828098b3c2635fae8136303ca9b96d89a0c171491e7b` |
| `DPE_5-22_servicios_2026-11.csv` | Servicios y forma de acceso | `115bdd2a4654ae8c5ccef6c84d63aaa67361c5b69d771519947bddebc455a663` |
| `DPE_5-22_diccionario_2026-11.csv` | Diccionario de servicios | `bb7d2781c8b4d33acaeb5b63b2c9176ebfceff9c9fe2276f499e9ac10601994f` |
| `DPE_10_planes_2026-11.csv` | Planes y programas | `14f6ffe928ea79c999a35acc2781c5af6587f765a453e51ea87d6f7e4db6eb79` |
| `DPE_10_diccionario_2026-11.csv` | Diccionario de planes | `f5a7244ef80518ce63475e778442ac5fbed62222d2f8f74fd6e3dd6e769390d8` |
| `DPE_20_registro-frecuente_2026-11.csv` | Registro de información solicitada frecuentemente; respuesta publicada “NO APLICA” | `edf8609b07247bbdcf7fdf051d0a9d516d7e3535ed1635f00efc64e34da3fb87` |
| `DPE_20_diccionario_2026-11.csv` | Diccionario del numeral 20 | `85adbab0320a4c30285811eefcd5157b56a42ef840098bda10e3f7735c0c0dc1` |
| `GAD_Manta_organigrama_publico_2025.pdf` | Organigrama público descargado desde el sitio institucional; una página revisada | `38a200769fa0c6c0c94966f97d7f29e4ac4557f65d362e4194169671795edd5d` |

## Observaciones de contenido y privacidad

- **1.1:** 46 filas de unidad; 2 gobernantes, 15 habilitantes de asesoría, 6 habilitantes de apoyo y 23 agregadoras de valor. El CSV identifica una Dirección de Tecnología de la Información como habilitante de apoyo. No incluye una descripción funcional por unidad.
- **1.2:** 18 entradas entre base legal, regulaciones y procedimiento. El registro de LOTAIP enlaza una versión de 2014; no se usa como referencia vigente. La LOTAIP 2023 se contrasta con fuentes oficiales actuales citadas arriba.
- **1.3:** contiene campos de unidad, objetivo, indicador y meta cuantificable; hay valores `NO APLICA` y enlaces. No se interpreta una meta como resultado medido ni como condición técnica.
- **5–22:** 116 filas de servicios; se revisaron nombres de campos y contenido antes de conservar. El análisis local encontró cero signos `@` y cero secuencias de diez dígitos en el archivo; no se copian formularios diligenciados ni datos individuales.
- **10:** contiene referencias a planes; se observó al menos un posible desajuste entre el nombre/año registrado y el destino del enlace. No se usa un enlace dudoso para validar el estado de ejecución.
- **20:** devuelve “NO APLICA”; es el valor reportado en ese numeral, no una demostración de que no existan activos internos.
- **Metadatos:** no se conservaron los CSV de metadatos porque los campos podían incluir responsables y datos de contacto. No se copian nombres, correos personales, identificaciones ni remuneraciones.
- **Organigrama:** se inspeccionó visualmente el PDF; no se observó información personal. El archivo conserva el original descargado.

## Limitaciones de trazabilidad

1. La respuesta JSON original y los `url_download` individuales no fueron archivados. El catálogo conserva el endpoint de listado, nombres locales, usos y hashes, pero no permite reconstruir de forma exacta cada URL de descarga.
2. No se conservó el URL directo original del PDF del organigrama; se registra el sitio institucional como origen.
3. Las codificaciones de algunos CSV producen caracteres de reemplazo en lectores que asumen UTF-8. Se conservan sin reescritura para no alterar la copia fuente; la lectura visual permite identificar el contenido, pero una futura conversión requeriría documentar la codificación.
4. La revisión de un conjunto publicado no certifica que los datos estén completos, actualizados o independientemente medidos.
