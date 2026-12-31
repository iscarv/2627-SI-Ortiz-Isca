# Alcance de trabajo — Entrega 01: GAD Municipal del Cantón Manta

> **Estado:** se completó el levantamiento documental, las evidencias académicas de las secciones 1, 2 y 3, el informe Markdown/DOCX/PDF, las diapositivas fuente Marp/PPTX/PDF y el guion cronometrado. Las exportaciones son borradores para revisión del estudiante; falta confirmar con el docente la aceptación del caso real (Opción C). El video no se grabó.
>
> **Período de referencia:** noviembre de 2026, observado como el último período publicado al 30/12/2026.

## Alcance fijado por la guía

1. **Sección 1:** contexto organizacional; inventario con al menos 12 activos que cubre nueve categorías; clasificación C/I/D 1–3 y diagrama inicial.
2. **Sección 2:** ocho principios de seguridad, relación con ISO/IEC 27001/27002, NIST CSF 2.0 y CIS Controls v8 IG1, y diez medidas físicas/lógicas.
3. **Sección 3:** amenazas y vulnerabilidades hipotéticas, perfiles genéricos, matriz de riesgos 5×5 con al menos 12 registros, mapa de calor y priorización justificada.

La práctica es documental para esta etapa. No se escanearon redes, no se probaron vulnerabilidades y no se accedió a sistemas internos.

## Procedencia

| Marca | Uso |
| :---: | --- |
| 🟢 | Información pública cotejada en el portal DPE, sitio institucional o documento oficial. |
| 🟣 | Elemento generado solo para el modelo académico; no describe un sistema real. |
| 🟢🟣 | Servicio o función pública enlazada, con soporte interno hipotético. |
| ⚪ | Valoración del analista: clasificación CID, puntuación, criticidad o tratamiento. |

No se almacenan datos personales innecesarios, nombres de funcionarios, correos personales, identificaciones ni remuneraciones individuales. Los metadatos de transparencia con campos de responsables/contacto se omitieron. La infraestructura interna, controles y vulnerabilidades no documentados se tratan como hipótesis.

## Evidencias completadas

| Archivo | Contenido |
| --- | --- |
| [01_fuentes_contexto_manta_2026_11.md](./evidencias/01_fuentes_contexto_manta_2026_11.md) | Publicación del período, contexto, fuentes y límites. |
| [02_estructura_organica_y_base_legal.md](./evidencias/02_estructura_organica_y_base_legal.md) | Estructura por procesos, áreas, base legal y discrepancias en registros. |
| [03_servicios_y_activos_potenciales.md](./evidencias/03_servicios_y_activos_potenciales.md) | Servicios públicos, campos revisados y separación de activos potenciales. |
| [02_inventario_y_clasificacion_activos_cid.md](./evidencias/02_inventario_y_clasificacion_activos_cid.md) | Inventario de 12 activos, nueve categorías, CID y procedencia. |
| [03_diagrama_general_entorno_inicial.md](./evidencias/03_diagrama_general_entorno_inicial.md) | Diagrama Mermaid rotulado como modelo académico. |
| [diagrama_entorno_manta_academico.drawio](./evidencias/diagrama_entorno_manta_academico.drawio) | Diagrama editable Draw.io. |
| [04_tablas_controles_y_matriz_riesgos.md](./evidencias/04_tablas_controles_y_matriz_riesgos.md) | Principios, estándares, diez controles, amenazas, matriz y mapa de calor. |
| [05_registro_procedencia_datos.md](./evidencias/05_registro_procedencia_datos.md) | Convención, exclusiones y limitaciones. |
| [06_catalogo_fuentes_publicas.md](./evidencias/06_catalogo_fuentes_publicas.md) | Fuentes, archivos, hashes y revisión de privacidad. |

Los archivos CSV y el organigrama revisado se conservan en `evidencias/fuentes-publicas/`. No se archivaron los metadatos que podían contener datos de responsables o contacto.

## Limitaciones a considerar en la revisión

- La respuesta JSON original de la API y las URLs individuales de descarga no se preservaron. Los archivos locales, endpoint de listado y SHA-256 sí quedaron registrados.
- El URL directo del organigrama no quedó registrado; su origen institucional sí se identifica.
- El registro 1.2 enlaza una LOTAIP de 2014. La vigencia actual se cotejó con la LOTAIP 2023 en DPE y Registro Oficial.
- La fuente directa oficial de LOPDP no se confirmó en esta sesión; la evidencia la menciona como marco pertinente sin emitir conclusión jurídica.
- ISO devolvió 403 en la consulta del catálogo. La alineación se formula como referencia temática; no se cita texto protegido.
- Los datos técnicos, controles, vulnerabilidades, puntuaciones y tratamientos son simulados o criterio académico, no hallazgos del municipio.

## Productos aplazados

Los tres Markdown y sus exportaciones DOCX/PDF/PPTX están disponibles para revisión. El Anexo 2 mencionado en la guía no se encontró dentro del repositorio. No se grabó el video ni se realizaron commit o push.
