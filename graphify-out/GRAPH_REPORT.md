# Graph Report - 2627-SI-Ortiz-Isca  (2026-12-29)

## Corpus Check
- Corpus is ~2,685 words - fits in a single context window. You may not need a graph.

## Summary
- 33 nodes · 64 edges · 6 communities (5 shown, 1 thin omitted)
- Extraction: 70% EXTRACTED · 30% INFERRED · 0% AMBIGUOUS · INFERRED: 19 edges (avg confidence: 0.92)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Estructura Base y Memoria Graphify
- Entrega 01, Ética y Procedencia
- Guía Oficial, Principios CID y Estándares
- Entrega 04, Redes y Cierre UEA
- Seguridad Web, Tráfico y Herramientas
- Seguridad en Bases de Datos

## God Nodes (most connected - your core abstractions)
1. `Sección 2: Fundamentos, estándares y controles físicos y lógicos` - 4 edges
2. `Sección 9: Informe final UEA, anexos y video de 10 a 15 minutos` - 4 edges
3. `Principios CID, trazabilidad, no repudio y continuidad` - 4 edges
4. `Convención de procedencia de datos (🟢 🟣 🟢🟣 ⚪)` - 3 edges
5. `Herramientas recomendadas (Packet Tracer, Wireshark, OWASP ZAP, Juice Shop, DVWA, Wazuh)` - 3 edges
6. `Estructura esperada del repositorio (.agents, guia, entregas, graphify-out)` - 3 edges
7. `Sección 1: Caracterización organizacional, activos CID y diagrama inicial` - 3 edges
8. `Sección 4: Seguridad para sistemas web, OWASP y desarrollo seguro` - 3 edges
9. `Sección 7: Análisis de tráfico (Wireshark), monitoreo (Wazuh) y logs` - 3 edges
10. `Sección 8: Propuesta integral de seguridad y diagrama final` - 3 edges

## Surprising Connections (you probably didn't know these)
- `Hoja de ruta de las nueve secciones de la Guía #01` --conceptually_related_to--> `Guía de Prácticas #01 Oficial UEA (UEA-L-UFPTI-015, 32h)`  [INFERRED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 01: Fundamentos y riesgos (Secciones 1, 2 y 3)` --implements--> `Sección 1: Caracterización organizacional, activos CID y diagrama inicial`  [INFERRED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 01: Fundamentos y riesgos (Secciones 1, 2 y 3)` --implements--> `Sección 2: Fundamentos, estándares y controles físicos y lógicos`  [INFERRED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 01: Fundamentos y riesgos (Secciones 1, 2 y 3)` --implements--> `Sección 3: Gestión de riesgos, amenazas, perfiles de atacantes y matriz`  [INFERRED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 04: Redes y propuesta final (Acumulado + Secciones 6 a 9)` --implements--> `Sección 6: Seguridad en redes LAN, VLAN, firewall y Wi-Fi WPA2/WPA3`  [INFERRED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Hyperedges (group relationships)
- **Alcance completo de la Entrega 01 (Secciones 1 a 3)** — entregas_entrega_01_fundamentos_y_riesgos_readme_etapa, guia_guia_practicas_01_seguridad_informatica_seccion_1, guia_guia_practicas_01_seguridad_informatica_seccion_2, guia_guia_practicas_01_seguridad_informatica_seccion_3, guia_instrucciones_entrega_01_estudiantes_guia [EXTRACTED 1.00]
- **Bloque final acumulativo de la Entrega 04 (Secciones 6 a 9)** — entregas_entrega_04_redes_y_propuesta_final_readme_etapa, guia_guia_practicas_01_seguridad_informatica_seccion_6, guia_guia_practicas_01_seguridad_informatica_seccion_7, guia_guia_practicas_01_seguridad_informatica_seccion_8, guia_guia_practicas_01_seguridad_informatica_seccion_9 [EXTRACTED 1.00]
- **Integración de memoria persistente Graphify en el repositorio** — guia_instrucciones_base_estudiantes_graphify, github_copilot_instructions_graphify, guia_instrucciones_base_estudiantes_estructura_esperada [INFERRED 0.95]

## Communities (6 total, 1 thin omitted)

### Community 0 - "Estructura Base y Memoria Graphify"
Cohesion: 0.29
Nodes (7): Estructura general de entregas acumulativas, Instrucciones de Copilot para consultar Graphify, Estructura esperada del repositorio (.agents, guia, entregas, graphify-out), Memoria persistente Graphify (Paso 5 de configuración base), Guía base paso a paso de configuración del proyecto, Índice de carpeta guia/ (PDF e instructivos), Fase de preparación sin organización ni casos técnicos definidos

### Community 1 - "Entrega 01, Ética y Procedencia"
Cohesion: 0.48
Nodes (6): Entrega 01: Fundamentos y riesgos (Secciones 1, 2 y 3), Sección 3: Gestión de riesgos, amenazas, perfiles de atacantes y matriz, Guía resumida de la Entrega 01, Reglas de Entrega 01 (repo público, enlace EVA, sin pruebas reales), Convención de procedencia de datos (🟢 🟣 🟢🟣 ⚪), Repositorio Seguridad Informática UEA-L-UFPTI-015

### Community 2 - "Guía Oficial, Principios CID y Estándares"
Cohesion: 0.43
Nodes (7): Estándares ISO/IEC 27001, ISO/IEC 27002 y Marco NIST CSF, Guía de Prácticas #01 Oficial UEA (UEA-L-UFPTI-015, 32h), Principios CID, trazabilidad, no repudio y continuidad, Sección 1: Caracterización organizacional, activos CID y diagrama inicial, Sección 2: Fundamentos, estándares y controles físicos y lógicos, Sección 8: Propuesta integral de seguridad y diagrama final, Hoja de ruta de las nueve secciones de la Guía #01

### Community 3 - "Entrega 04, Redes y Cierre UEA"
Cohesion: 0.40
Nodes (4): Entrega 04: Redes y propuesta final (Acumulado + Secciones 6 a 9), Sección 6: Seguridad en redes LAN, VLAN, firewall y Wi-Fi WPA2/WPA3, Sección 9: Informe final UEA, anexos y video de 10 a 15 minutos, Video de 5 a 7 minutos de la Entrega 01

### Community 4 - "Seguridad Web, Tráfico y Herramientas"
Cohesion: 0.50
Nodes (4): Entrega 02: Seguridad web (Acumulado + Sección 4), Sección 4: Seguridad para sistemas web, OWASP y desarrollo seguro, Sección 7: Análisis de tráfico (Wireshark), monitoreo (Wazuh) y logs, Herramientas recomendadas (Packet Tracer, Wireshark, OWASP ZAP, Juice Shop, DVWA, Wazuh)

## Knowledge Gaps
- **1 isolated node(s):** `Instrucciones de Copilot para consultar Graphify`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Repositorio Seguridad Informática UEA-L-UFPTI-015` connect `Entrega 01, Ética y Procedencia` to `Estructura Base y Memoria Graphify`, `Guía Oficial, Principios CID y Estándares`, `Entrega 04, Redes y Cierre UEA`, `Seguridad Web, Tráfico y Herramientas`, `Seguridad en Bases de Datos`?**
  _High betweenness centrality (0.374) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `Entrega 01: Fundamentos y riesgos (Secciones 1, 2 y 3)` (e.g. with `Sección 1: Caracterización organizacional, activos CID y diagrama inicial` and `Sección 2: Fundamentos, estándares y controles físicos y lógicos`) actually correct?**
  _`Entrega 01: Fundamentos y riesgos (Secciones 1, 2 y 3)` has 3 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Instrucciones de Copilot para consultar Graphify` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Guía de Prácticas #01 Oficial UEA (UEA-L-UFPTI-015, 32h)` connect `Guía Oficial, Principios CID y Estándares` to `Estructura Base y Memoria Graphify`, `Entrega 01, Ética y Procedencia`, `Entrega 04, Redes y Cierre UEA`, `Seguridad Web, Tráfico y Herramientas`, `Seguridad en Bases de Datos`?**
  _High betweenness centrality (0.337) - this node is a cross-community bridge._
- **Why does `Guía base paso a paso de configuración del proyecto` connect `Estructura Base y Memoria Graphify` to `Entrega 01, Ética y Procedencia`?**
  _High betweenness centrality (0.165) - this node is a cross-community bridge._