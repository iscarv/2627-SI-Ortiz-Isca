# Inventario y clasificación CID de activos

**Caso:** GAD Municipal del Cantón Manta · **Período documental:** noviembre de 2026 · **Corte de revisión:** 30 de diciembre de 2026
**Estado:** inventario académico preliminar; no es un inventario institucional ni una auditoría.

## Alcance y reglas de lectura

La guía pide cubrir nueve categorías y valorar Confidencialidad (C), Integridad (I) y Disponibilidad (D) de 1 a 3. Se incluyen doce activos para cubrirlas sin afirmar que los componentes técnicos simulados existen en el GAD. Los activos 01, 02 y 04 parten de servicios o información pública observada; su implementación interna no está documentada. El activo 03 es un tipo de información hipotético, no contiene datos reales.

**Procedencia:** 🟢 público verificado; 🟣 simulado; 🟢🟣 servicio/función pública con soporte técnico simulado; ⚪ criterio del analista.

| ID | Categoría | Activo / alcance | Propietario / área de referencia (no verificado) | C | I | D | Total | Criticidad | Justificación CID | Origen del dato |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :--- | :--- | :---: |
| ACT-01 | Aplicaciones web | Sitio institucional y contenido público enlazado | GAD Manta; custodia técnica no identificada | 1 | 3 | 3 | 7 | 🟠 Alto | La confidencialidad es baja para contenido público; la integridad y disponibilidad sostienen la comunicación institucional. | 🟢🟣 |
| ACT-02 | Aplicaciones web | Canal digital de turnos/servicios anunciado públicamente | Unidad prestadora no identificada en la evidencia revisada | 2 | 3 | 3 | 8 | 🔴 Crítico | El canal puede involucrar solicitudes y continuidad del servicio; su plataforma y datos internos no se conocen. | 🟢🟣 |
| ACT-03 | Información sensible | Expedientes de atención con datos personales, como tipo abstracto de información | Área custodio no determinada | 3 | 3 | 2 | 8 | 🔴 Crítico | La divulgación sería perjudicial y la exactitud importa; interrupción parcial podría admitir atención alternativa. | 🟣 |
| ACT-04 | Información institucional | Normativa, estructura y descripción pública de servicios | Secretaría/unidad custodio no determinada | 1 | 3 | 2 | 6 | 🟠 Alto | Es información publicable, pero debe mantenerse auténtica y disponible para consulta. | 🟢 |
| ACT-05 | Equipos | Estación de trabajo genérica del escenario | Función hipotética de soporte TI | 2 | 2 | 2 | 6 | 🟠 Alto | Podría acceder a información de trabajo; su pérdida afecta una parte acotada de la operación. | 🟣 |
| ACT-06 | Servidores | Servidor de aplicaciones genérico del modelo | Función hipotética de soporte TI | 2 | 3 | 3 | 8 | 🔴 Crítico | Se supone que presta servicios al escenario; compromiso o indisponibilidad tendría efecto amplio. | 🟣 |
| ACT-07 | Bases de datos | Repositorio lógico de solicitudes del escenario, sin datos reales | Área funcional no asignada | 3 | 3 | 3 | 9 | 🔴 Crítico | Se modela información potencialmente personal y de gestión; exposición, alteración o pérdida tendría impacto alto. | 🟣 |
| ACT-08 | Sistemas de autenticación | Servicio genérico de identidades y autenticación | Función hipotética de soporte TI | 3 | 3 | 3 | 9 | 🔴 Crítico | Una identidad comprometida puede habilitar acceso a varios recursos simulados. | 🟣 |
| ACT-09 | LAN / Wi-Fi | Conectividad interna cableada e inalámbrica del escenario | Función hipotética de soporte TI | 2 | 2 | 3 | 7 | 🟠 Alto | La red facilitaría acceso de usuarios y sistemas; una caída afectaría múltiples funciones. | 🟣 |
| ACT-10 | Nube | Espacio hipotético de almacenamiento de trabajo | Función hipotética de soporte TI | 3 | 3 | 2 | 8 | 🔴 Crítico | La pérdida de control de acceso o de integridad puede exponer o alterar documentos; la disponibilidad podría tener alternativas. | 🟣 |
| ACT-11 | Dispositivos móviles | Dispositivo móvil genérico autorizado en el modelo | Unidad usuaria no determinada | 2 | 2 | 2 | 6 | 🟠 Alto | Su pérdida podría exponer una sesión o información limitada; no se afirma que exista una política real. | 🟣 |
| ACT-12 | Información / respaldo | Copias de recuperación cifradas y separadas, propuestas para el modelo | Función hipotética de soporte TI | 3 | 3 | 3 | 9 | 🔴 Crítico | Las copias contendrían información necesaria para recuperar integridad y disponibilidad; se protegen contra lectura y modificación. | 🟣 |

### Escala

- **C, I, D:** 1 = bajo, 2 = medio, 3 = alto.
- **Total:** `C + I + D`.
- **Criticidad:** 🔴 Crítico 8–9; 🟠 Alto 6–7; 🟡 Medio 4–5; 🟢 Bajo 3.
- **Valores C/I/D y criticidad:** ⚪ estimaciones del analista para el escenario académico, no mediciones del GAD.

## Trazabilidad de las categorías públicas

- El portal institucional publica estructura, base legal, objetivos y servicios. Los archivos revisados están registrados en [catálogo de fuentes](./06_catalogo_fuentes_publicas.md).
- El conjunto 1.1 describe niveles y unidades; identifica a la Dirección de Tecnología de la Información como unidad de apoyo. No atribuye una propiedad técnica concreta sobre un sistema.
- El conjunto 5–22 registra denominaciones de servicios, formas de acceso y campos de conteo mensual. Sus valores publicados son declaraciones del registro, no telemetría ni validación independiente.
- No se encontró documentación pública revisada que determine servidores, bases de datos, identidades, LAN/Wi-Fi, dispositivos o nube internos.
- El numeral 20 registra “NO APLICA” en su respuesta descargada; esto no demuestra que la institución carezca de activos. Se conserva esa lectura limitada en las evidencias.

## Uso posterior en riesgos y diagramas

Los activos 05–12 y las capacidades internas atribuidas a los activos 01–02 se usan exclusivamente como componentes del modelo. Las amenazas y vulnerabilidades de la matriz son escenarios hipotéticos; ninguna se afirma observada en la institución. Los dueños y custodios no se deducen de la estructura orgánica: quedan sin asignar donde el portal no los determina. Los propietarios son áreas de referencia o constan como no determinados, nunca como asignaciones verificadas.
