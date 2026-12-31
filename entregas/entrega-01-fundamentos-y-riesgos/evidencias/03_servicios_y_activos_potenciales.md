# Servicios públicos y activos de información potenciales

**Período:** noviembre de 2026 · **Corte:** 30 de diciembre de 2026
**Uso:** evidenciar servicios e información pública sin atribuir infraestructura interna real.

## Servicios publicados

El dataset 5–22 del Portal Nacional de Transparencia contiene 116 filas de servicios. Los campos describen denominación, enlaces de reporte/formulario, acceso por internet, número mensual publicado y satisfacción. Entre los ejemplos visibles están solicitud de acceso a información, gestión documental, participación ciudadana, áreas verdes, cementerios y recolección de desechos.

En el dataset consultado aparecen descripciones como “No existe servicio de atención por internet” o “NO APLICA” para algunos registros. Son valores de ese registro y período; no se generalizan a todos los canales ni se interpretan como evidencia de una falla técnica. El campo de satisfacción incluye respuestas de información no disponible. Las cifras mensuales son reportes publicados, no métricas comprobadas independientemente.

El sitio institucional presenta accesos a canales digitales. La publicación de un acceso no acredita que el GAD administre el dominio destino, su alojamiento, base de datos o controles. No se probaron servicios.

## Activos que el levantamiento permite o no permite afirmar

| Clase | Evidencia | Interpretación responsable |
| --- | --- | --- |
| Unidades de estructura | 46 registros en numeral 1.1; se incluye la Dirección de Tecnología de la Información como habilitante de apoyo | 🟢 unidad publicada; funciones detalladas/custodia de activos no determinadas. |
| Servicios de atención | 116 filas en 5–22, con nombres/canales/campos de acceso | 🟢 servicios documentados; sus plataformas internas no se identifican. |
| Información institucional pública | Base legal, estructura, objetivos, planes y descripciones de servicio | 🟢 contenido publicado; repositorios y flujos internos desconocidos. |
| Expedientes y datos personales | No se revisaron registros ni formularios diligenciados | El tipo de información puede aparecer como ejemplo abstracto en el modelo, pero se marca 🟣 y no se conserva dato real. |
| Equipos, servidores y bases | No documentados en los archivos públicos revisados | Solo componentes genéricos 🟣 para el escenario académico. |
| Identidad, LAN/Wi-Fi y nube | No documentados con detalle técnico | No se atribuyen productos, segmentación, direcciones, controles ni configuración al GAD. |
| Registro numeral 20 | Respuesta descargada “NO APLICA” | Es un valor publicado; no prueba inexistencia de activos. |

## Límites y privacidad

- Se excluyeron datasets de personal, remuneraciones, licencias, viáticos y acciones afirmativas.
- No se descargaron metadatos que podían contener responsables o contactos.
- La revisión automatizada de `DPE_5-22_servicios_2026-11.csv` encontró cero signos `@` y cero secuencias de diez dígitos; no se inspeccionaron ni conservaron datos personales de ciudadanos.
- Los activos candidatos finales, su procedencia y CID se presentan en [inventario](./02_inventario_y_clasificacion_activos_cid.md).
- Las fuentes descargadas, hashes y limitaciones quedan en [catálogo](./06_catalogo_fuentes_publicas.md).
