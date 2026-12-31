# Graph Report - 2627-SI-Ortiz-Isca  (2026-12-31)

## Corpus Check
- 22 files · ~23,092 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 32 file(s) not represented in the graph (top: (none) 18, .csv 12, .drawio 1)
- WARNING: 32 of 60 files seen (53%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 145 nodes · 187 edges · 13 communities
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 19 edges (avg confidence: 0.92)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `c6f05fef`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Guía de Prácticas #01 Oficial UEA (UEA-L-UFPTI-015, 32h)
- INFORME_AVANCE_01.md
- 1. Caracterización del entorno organizacional y activos de información
- Entrega 01
- Fundamentos, controles y matriz de riesgos
- Guion cronometrado — Entrega 01
- Fuentes y contexto institucional — noviembre de 2026
- Registro de procedencia y límites
- Alcance de trabajo — Entrega 01: GAD Municipal del Cantón Manta
- Estructura orgánica y base legal
- Inventario y clasificación CID de activos
- Catálogo y procedencia de fuentes públicas
- Servicios públicos y activos de información potenciales

## God Nodes (most connected - your core abstractions)
1. `Principios CID, trazabilidad, no repudio y continuidad` - 4 edges
2. `Sección 2: Fundamentos, estándares y controles físicos y lógicos` - 4 edges
3. `Sección 9: Informe final UEA, anexos y video de 10 a 15 minutos` - 4 edges
4. `Sección 1: Caracterización organizacional, activos CID y diagrama inicial` - 3 edges
5. `Sección 8: Propuesta integral de seguridad y diagrama final` - 3 edges
6. `Sección 4: Seguridad para sistemas web, OWASP y desarrollo seguro` - 3 edges
7. `Sección 7: Análisis de tráfico (Wireshark), monitoreo (Wazuh) y logs` - 3 edges
8. `Estructura esperada del repositorio (.agents, guia, entregas, graphify-out)` - 3 edges
9. `Convención de procedencia de datos (🟢 🟣 🟢🟣 ⚪)` - 3 edges
10. `Herramientas recomendadas (Packet Tracer, Wireshark, OWASP ZAP, Juice Shop, DVWA, Wazuh)` - 3 edges

## Surprising Connections (you probably didn't know these)
- `Entrega 01: Fundamentos y riesgos (Secciones 1, 2 y 3)` --implements--> `Sección 3: Gestión de riesgos, amenazas, perfiles de atacantes y matriz`  [INFERRED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Hoja de ruta de las nueve secciones de la Guía #01` --conceptually_related_to--> `Guía de Prácticas #01 Oficial UEA (UEA-L-UFPTI-015, 32h)`  [INFERRED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 04: Redes y propuesta final (Acumulado + Secciones 6 a 9)` --implements--> `Sección 6: Seguridad en redes LAN, VLAN, firewall y Wi-Fi WPA2/WPA3`  [INFERRED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 01: Fundamentos y riesgos (Secciones 1, 2 y 3)` --implements--> `Sección 1: Caracterización organizacional, activos CID y diagrama inicial`  [INFERRED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 01: Fundamentos y riesgos (Secciones 1, 2 y 3)` --implements--> `Sección 2: Fundamentos, estándares y controles físicos y lógicos`  [INFERRED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Hyperedges (group relationships)
- **Alcance completo de la Entrega 01 (Secciones 1 a 3)** — entregas_entrega_01_fundamentos_y_riesgos_readme_etapa, guia_guia_practicas_01_seguridad_informatica_seccion_1, guia_guia_practicas_01_seguridad_informatica_seccion_2, guia_guia_practicas_01_seguridad_informatica_seccion_3, guia_instrucciones_entrega_01_estudiantes_guia [EXTRACTED 1.00]
- **Bloque final acumulativo de la Entrega 04 (Secciones 6 a 9)** — entregas_entrega_04_redes_y_propuesta_final_readme_etapa, guia_guia_practicas_01_seguridad_informatica_seccion_6, guia_guia_practicas_01_seguridad_informatica_seccion_7, guia_guia_practicas_01_seguridad_informatica_seccion_8, guia_guia_practicas_01_seguridad_informatica_seccion_9 [EXTRACTED 1.00]
- **Integración de memoria persistente Graphify en el repositorio** — guia_instrucciones_base_estudiantes_graphify, github_copilot_instructions_graphify, guia_instrucciones_base_estudiantes_estructura_esperada [INFERRED 0.95]

## Communities (13 total, 0 thin omitted)

### Community 0 - "Guía de Prácticas #01 Oficial UEA (UEA-L-UFPTI-015, 32h)"
Cohesion: 0.12
Nodes (30): Entrega 01: Fundamentos y riesgos (Secciones 1, 2 y 3), Entrega 02: Seguridad web (Acumulado + Sección 4), Entrega 03: Seguridad en bases de datos (Acumulado + Sección 5), Entrega 04: Redes y propuesta final (Acumulado + Secciones 6 a 9), Estructura general de entregas acumulativas, Instrucciones de Copilot para consultar Graphify, Estándares ISO/IEC 27001, ISO/IEC 27002 y Marco NIST CSF, Guía de Prácticas #01 Oficial UEA (UEA-L-UFPTI-015, 32h) (+22 more)

### Community 1 - "INFORME_AVANCE_01.md"
Cohesion: 0.17
Nodes (10): Anexos y evidencias, Conclusiones parciales, Introducción, Objetivo general, Objetivos, Objetivos específicos, Referencias, Resultados (+2 more)

### Community 2 - "1. Caracterización del entorno organizacional y activos de información"
Cohesion: 0.11
Nodes (18): 1.1 Selección del entorno, 1.2 Contexto general de la organización, 1.3 Inventario de activos de información, 1.4 Clasificación de activos según CID, 1.5 Diagrama general del entorno tecnológico, 1. Caracterización del entorno organizacional y activos de información, 2.1 Principios aplicados al escenario, 2.2 Relación con estándares, gestión del riesgo y políticas internas (+10 more)

### Community 3 - "Entrega 01"
Cohesion: 0.15
Nodes (12): 10 · Resultados y límites, 1 · Contexto institucional, 2 · Activos y clasificación CID, 3 · Entorno tecnológico modelado, 4 · Principios y referentes, 5 · Medidas propuestas, 6 · Amenazas y perfiles, 7 · Matriz de riesgo 5×5 (+4 more)

### Community 4 - "Fundamentos, controles y matriz de riesgos"
Cohesion: 0.17
Nodes (12): 10. Límites de interpretación, 1. Fundamentos de seguridad, 2. Referentes y alineación, 3. Diez medidas físicas y lógicas propuestas, 4. Tabla relacional activo–riesgo–control, 5. Perfiles de amenaza (escenarios, no atribuciones), 6. Escala de riesgos, 7. Matriz de riesgos 5×5 (+4 more)

### Community 5 - "Guion cronometrado — Entrega 01"
Cohesion: 0.17
Nodes (11): Guion cronometrado — Entrega 01, Lámina 10 · 6:00–6:40, Lámina 1 · 0:00–0:30, Lámina 2 · 0:30–1:05, Lámina 3 · 1:05–1:40, Lámina 4 · 1:40–2:15, Lámina 5 · 2:15–2:50, Lámina 6 · 2:50–3:35 (+3 more)

### Community 6 - "Fuentes y contexto institucional — noviembre de 2026"
Cohesion: 0.33
Nodes (6): Contexto de seguridad para el caso académico, Fuentes consultadas, Fuentes y contexto institucional — noviembre de 2026, Hallazgos institucionales públicos, Limitaciones, Período y numerales

### Community 7 - "Registro de procedencia y límites"
Cohesion: 0.33
Nodes (6): Convención de procedencia, Datos generados y razón de plausibilidad, Datos públicos utilizados, Limitaciones, Registro de procedencia y límites, Reglas y exclusiones

### Community 8 - "Alcance de trabajo — Entrega 01: GAD Municipal del Cantón Manta"
Cohesion: 0.33
Nodes (6): Alcance de trabajo — Entrega 01: GAD Municipal del Cantón Manta, Alcance fijado por la guía, Evidencias completadas, Limitaciones a considerar en la revisión, Procedencia, Productos aplazados

### Community 9 - "Estructura orgánica y base legal"
Cohesion: 0.40
Nodes (5): Base legal y regulaciones, Estructura orgánica por procesos, Estructura orgánica y base legal, Fuentes conservadas, Gestión tecnológica y asignación de áreas

### Community 10 - "Inventario y clasificación CID de activos"
Cohesion: 0.40
Nodes (5): Alcance y reglas de lectura, Escala, Inventario y clasificación CID de activos, Trazabilidad de las categorías públicas, Uso posterior en riesgos y diagramas

### Community 11 - "Catálogo y procedencia de fuentes públicas"
Cohesion: 0.40
Nodes (5): Archivos preservados y SHA-256, Catálogo y procedencia de fuentes públicas, Fuentes de publicación, Limitaciones de trazabilidad, Observaciones de contenido y privacidad

### Community 12 - "Servicios públicos y activos de información potenciales"
Cohesion: 0.50
Nodes (4): Activos que el levantamiento permite o no permite afirmar, Límites y privacidad, Servicios publicados, Servicios públicos y activos de información potenciales

## Knowledge Gaps
- **1 isolated node(s):** `Instrucciones de Copilot para consultar Graphify`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 86 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Guía resumida de la Entrega 01` connect `Guía de Prácticas #01 Oficial UEA (UEA-L-UFPTI-015, 32h)` to `INFORME_AVANCE_01.md`?**
  _High betweenness centrality (0.277) - this node is a cross-community bridge._
- **What connects `Instrucciones de Copilot para consultar Graphify` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Guía de Prácticas #01 Oficial UEA (UEA-L-UFPTI-015, 32h)` be split into smaller, more focused modules?**
  _Cohesion score 0.12121212121212122 - nodes in this community are weakly interconnected._
- **Why does `Desarrollo` connect `1. Caracterización del entorno organizacional y activos de información` to `INFORME_AVANCE_01.md`?**
  _High betweenness centrality (0.178) - this node is a cross-community bridge._
- **Should `1. Caracterización del entorno organizacional y activos de información` be split into smaller, more focused modules?**
  _Cohesion score 0.1111111111111111 - nodes in this community are weakly interconnected._
- **Why does `Fundamentos, controles y matriz de riesgos` connect `Fundamentos, controles y matriz de riesgos` to `INFORME_AVANCE_01.md`?**
  _High betweenness centrality (0.121) - this node is a cross-community bridge._