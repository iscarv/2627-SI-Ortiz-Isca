---
title: "ENTREGA 01"
subtitle: "Fundamentos, entorno organizacional y gestión de riesgos"
date: "30 de diciembre de 2026"
lang: es-EC
---

**Caso de estudio:** Gobierno Autónomo Descentralizado Municipal del Cantón Manta  
**Asignatura:** Seguridad Informática · UEA-L-UFPTI-015 · Guía de Prácticas 01  
**Período documental:** noviembre de 2026  
**Universidad:** ____________________________________  
**Estudiante / equipo:** ____________________________  
**Docente:** ________________________________________

> **Delimitación académica.** La caracterización institucional usa información publicada. Los componentes internos, controles no documentados, amenazas y vulnerabilidades técnicas son supuestos del escenario; no describen ni auditan la infraestructura real del GAD Manta.

\newpage

## Introducción

Los gobiernos municipales prestan servicios públicos y producen, reciben o custodian información necesaria para su gestión. La seguridad informática debe proteger la confidencialidad, integridad y disponibilidad de esa información y sostener la continuidad de los servicios. El NIST Cybersecurity Framework (CSF) 2.0 organiza la gestión de riesgo mediante las funciones Govern, Identify, Protect, Detect, Respond y Recover (Pascoe et al., 2024). ISO/IEC 27001:2022 establece requisitos para un sistema de gestión de seguridad de la información e ISO/IEC 27002:2022 reúne controles de referencia (International Organization for Standardization [ISO], 2022a, 2022b).

Este trabajo desarrolla las secciones 1, 2 y 3 de la Guía de Prácticas 01 con información pública del GAD Municipal del Cantón Manta y un escenario tecnológico académico. El Portal Nacional de Transparencia identifica a la institución como entidad 936; para el corte documental del 30 de diciembre de 2026, noviembre de 2026 era el último período observado como publicado (Defensoría del Pueblo del Ecuador [DPE], 2026). Los datos divulgados permiten describir unidades y servicios registrados, pero no confirmar sistemas internos, conectividad, custodios, controles o vulnerabilidades.

La investigación es documental. No se escanearon redes ni servidores, no se probaron vulnerabilidades, no se accedió a información restringida y no se recopilaron datos personales de ciudadanos. Las valoraciones y tratamientos son criterios para el modelo, no conclusiones sobre el municipio.

## Objetivos

### Objetivo general

Caracterizar el contexto organizacional y los activos de información del GAD Municipal del Cantón Manta con fuentes públicas, aplicar fundamentos de seguridad y analizar riesgos en un escenario técnico hipotético para desarrollar las secciones 1, 2 y 3 de la Guía de Prácticas 01.

### Objetivos específicos

1. Describir la actividad, estructura, servicios publicados y límites de la información institucional consultada.
2. Identificar activos en las nueve categorías de la guía y proponer una clasificación justificada de confidencialidad, integridad y disponibilidad (CID).
3. Aplicar los ocho principios de seguridad, relacionar estándares y proponer medidas físicas y lógicas para el escenario.
4. Identificar amenazas, perfilar actores hipotéticos, puntuar doce riesgos con una escala 5×5 y justificar su priorización y tratamiento.

## Desarrollo

### Alcance y procedimiento

El caso de estudio es una institución real descrita mediante fuentes abiertas; la arquitectura interna es deliberadamente hipotética. Se revisaron el Portal Nacional de Transparencia para la entidad 936, el sitio institucional y los conjuntos documentales seleccionados para noviembre de 2026. Se examinaron primero los diccionarios y campos y luego los archivos pertinentes. Se excluyeron numerales sobre personal, remuneraciones, licencias, viáticos y acciones afirmativas, así como metadatos que podían contener datos de responsables o contacto (DPE, 2026).

La guía solicita escoger un entorno ficticio o realista, caracterizarlo, inventariar y clasificar activos, diagramar el entorno, aplicar principios, estándares y medidas, relacionar activos con riesgos y priorizar tratamientos. Para mantener la procedencia visible se usan estas marcas:

| Marca | Procedencia |
| :---: | --- |
| 🟢 | Información pública cotejada en una fuente citada; su publicación no implica validación independiente. |
| 🟣 | Elemento generado exclusivamente para el escenario académico. |
| 🟢🟣 | Servicio o función identificable públicamente cuya implementación técnica se modela. |
| ⚪ | Valoración del analista: CID, probabilidad, impacto, criticidad o tratamiento. |

### 1. Caracterización del entorno organizacional y activos de información

#### 1.1 Selección del entorno

Se selecciona como caso documental al Gobierno Autónomo Descentralizado Municipal del Cantón Manta, entidad pública local de Manta, provincia de Manabí, Ecuador. El portal institucional y el de transparencia presentan servicios y documentación de la entidad (GAD Municipal del Cantón Manta, s. f.; DPE, 2026). No se evalúan competencias legales ni cumplimiento institucional; la selección identifica el contexto al que se refiere la evidencia pública.

#### 1.2 Contexto general de la organización

La actividad del GAD se relaciona con la administración municipal y la prestación de servicios públicos locales. El numeral 1.1 del portal registra 46 unidades por nivel de proceso: 2 gobernantes, 15 habilitantes de asesoría, 6 habilitantes de apoyo y 23 agregadoras de valor. Entre los nombres publicados constan Concejo Municipal y Alcaldía; Procuraduría Síndica y Planificación; Administración, Gestión Financiera, Compras Públicas y Tecnología de la Información; y unidades vinculadas con acción social, desarrollo económico, ambiente, gestión territorial e infraestructura. El conjunto identifica la Dirección de Tecnología de la Información en el nivel habilitante de apoyo, pero no proporciona una descripción funcional detallada ni asigna custodios de sistemas (DPE, 2026).

El numeral 5–22 contiene 116 filas de servicios y campos sobre denominación, acceso y conteo mensual. Entre las denominaciones observadas figuran solicitudes de acceso a información, gestión documental, participación ciudadana, áreas verdes, cementerios y recolección de desechos. Esos conteos son valores publicados, no métricas verificadas de manera independiente. La presencia de un enlace a un servicio no confirma que la plataforma esté alojada, operada o administrada por el GAD (DPE, 2026; GAD Municipal del Cantón Manta, s. f.).

| Aspecto | Información pública y supuesto académico |
| --- | --- |
| Actividad | **Pública:** gobierno municipal y servicios descritos en el portal. El análisis no determina la competencia jurídica de cada servicio. |
| Áreas | **Públicas:** niveles y unidades incluidos en el numeral 1.1. **Límite:** no se infieren responsables, permisos ni propiedad de activos. |
| Número aproximado de usuarios | **Simulado:** se estiman 150 cuentas internas genéricas para dimensionar el modelo. No es una cifra de empleados, usuarios o cuentas reales, ni se deriva de estadísticas de acceso a servicios. |
| Servicios tecnológicos | **Públicos:** sitio institucional y accesos a canales; el numeral 5–22 describe servicios y formas de acceso. **No verificado:** disponibilidad técnica, operación, proveedor o custodia de cada destino. |
| Sistemas principales | No se encontró un inventario público verificado de sistemas internos. Para el escenario se modelan una aplicación web, un servidor lógico, un repositorio de solicitudes sin datos reales y un servicio de identidad. |
| Conectividad interna y externa | No se documentaron LAN, Wi-Fi, topología ni proveedores. El escenario simula LAN y Wi-Fi de usuarios, un canal web accesible desde Internet y almacenamiento externo. No se atribuye esa arquitectura al GAD. |
| Necesidades de protección | Criterio del analista: resguardar la integridad y disponibilidad de información pública; limitar acceso a información no pública; proteger identidades; y planificar copias, respuesta y continuidad. No constituye una evaluación de controles reales. |

**Escenario de escala:** el modelo considera aproximadamente 150 cuentas internas genéricas distribuidas entre áreas funcionales. Sistemas, identidades, conectividad y almacenamiento internos son simulados. No se incluyen direcciones IP, VLAN, marcas, ubicaciones ni datos personales. El tratamiento de información potencialmente sensible se representa con tipos abstractos, sin registros ciudadanos.

#### 1.3 Inventario de activos de información

El inventario cubre las nueve categorías expresamente indicadas en la guía. Se mantienen los doce IDs del inventario de evidencia. Las áreas o custodios se dejan como referencia hipotética o no determinados, en lugar de atribuir responsabilidades sin respaldo documental.

| ID | Categoría | Activo y alcance | Área / custodia | Origen |
| :-: | --- | --- | --- | :---: |
| ACT-01 | Aplicaciones web | Sitio institucional y contenido público enlazado | GAD Manta; custodia técnica no identificada | 🟢🟣 |
| ACT-02 | Aplicaciones web | Canal digital de turnos/servicios anunciado públicamente | Unidad prestadora no identificada en la evidencia revisada | 🟢🟣 |
| ACT-03 | Información sensible | Expediente de atención con datos personales como tipo abstracto; no se conservan registros | Área custodia no determinada | 🟣 |
| ACT-04 | Información institucional | Normativa, estructura y descripción pública de servicios | Secretaría o unidad custodia no determinada | 🟢 |
| ACT-05 | Equipos | Estación de trabajo genérica del escenario | Función hipotética de soporte TI | 🟣 |
| ACT-06 | Servidores | Servidor de aplicaciones genérico | Función hipotética de soporte TI | 🟣 |
| ACT-07 | Bases de datos | Repositorio lógico de solicitudes, sin datos reales | Área funcional no asignada | 🟣 |
| ACT-08 | Sistemas de autenticación | Servicio genérico de identidades y autenticación | Función hipotética de soporte TI | 🟣 |
| ACT-09 | Redes LAN / Wi-Fi | Conectividad cableada e inalámbrica del escenario | Función hipotética de soporte TI | 🟣 |
| ACT-10 | Nube | Espacio hipotético de almacenamiento de trabajo | Función hipotética de soporte TI | 🟣 |
| ACT-11 | Dispositivos móviles | Dispositivo móvil genérico autorizado en el modelo | Unidad usuaria no determinada | 🟣 |
| ACT-12 | Información / respaldo | Copias de recuperación cifradas y separadas, propuestas para el modelo | Función hipotética de soporte TI | 🟣 |

#### 1.4 Clasificación de activos según CID

La escala de cada dimensión es 1 (baja), 2 (media) y 3 (alta). La suma C + I + D se interpreta como criticidad: 8–9 Crítico, 6–7 Alto, 4–5 Medio y 3 Bajo. Son valoraciones del escenario, no mediciones institucionales.

| ID | C | I | D | Total | Criticidad | Justificación de la valoración CID |
| :-: | :-: | :-: | :-: | :-: | --- | --- |
| ACT-01 | 1 | 3 | 3 | 7 | Alto | El contenido es público; su autenticidad y disponibilidad sostienen la comunicación institucional. |
| ACT-02 | 2 | 3 | 3 | 8 | Crítico | El canal puede involucrar solicitudes y continuidad del servicio; la plataforma y los datos internos no se conocen. |
| ACT-03 | 3 | 3 | 2 | 8 | Crítico | La divulgación de expedientes hipotéticos sería perjudicial; exactitud importa y una interrupción parcial podría admitir alternativa. |
| ACT-04 | 1 | 3 | 2 | 6 | Alto | La información es publicable, pero debe mantenerse auténtica y disponible para consulta. |
| ACT-05 | 2 | 2 | 2 | 6 | Alto | El equipo podría acceder a información de trabajo; su pérdida afecta una parte acotada de la operación modelada. |
| ACT-06 | 2 | 3 | 3 | 8 | Crítico | Se supone que presta servicios al escenario; compromiso o indisponibilidad tendría efecto amplio en el modelo. |
| ACT-07 | 3 | 3 | 3 | 9 | Crítico | Se modela información potencialmente personal y de gestión; exposición, alteración o pérdida tendría impacto alto. |
| ACT-08 | 3 | 3 | 3 | 9 | Crítico | Una identidad comprometida podría habilitar acceso a varios recursos simulados. |
| ACT-09 | 2 | 2 | 3 | 7 | Alto | La red facilita acceso a usuarios y sistemas; una caída afectaría varias funciones del escenario. |
| ACT-10 | 3 | 3 | 2 | 8 | Crítico | Una pérdida de control de acceso o integridad puede exponer o alterar documentos; la disponibilidad podría tener alternativas. |
| ACT-11 | 2 | 2 | 2 | 6 | Alto | La pérdida podría exponer una sesión o información limitada; no se afirma que exista una política real. |
| ACT-12 | 3 | 3 | 3 | 9 | Crítico | Las copias serían necesarias para recuperar integridad y disponibilidad; deben protegerse contra lectura y modificación. |

La presencia de sistemas internos no queda demostrada por la publicación de servicios. El numeral 20 descargado reporta “NO APLICA”; ese valor no permite concluir que el GAD carezca de activos. La base legal publicada contiene 18 entradas y la fila institucional que menciona la LOTAIP enlaza una versión de 2014; esta evidencia no se usa como prueba de vigencia legal (DPE, 2026).

#### 1.5 Diagrama general del entorno tecnológico

El diagrama incluye ciudadanía y usuarios por áreas, canal e Internet, LAN, Wi-Fi, perímetro lógico propuesto, servidor, aplicación, identidad, repositorio, almacenamiento y respaldo. Los nodos públicos representan información publicada; los componentes internos y relaciones técnicas son simulados. El estado de controles no se infiere como presente ni ausente.

![Diagrama del escenario académico; no representa la red real del GAD Manta](../evidencias/diagrama_entorno_manta_academico.png){width=6.4in}

El archivo editable Draw.io y la fuente Mermaid están en [evidencias de diagrama](../evidencias/03_diagrama_general_entorno_inicial.md) y [diagrama Draw.io](../evidencias/diagrama_entorno_manta_academico.drawio). El esquema no es una topología levantada.

### 2. Fundamentos, modelos y estándares de seguridad informática

#### 2.1 Principios aplicados al escenario

| Principio | Aplicación concreta en el escenario | Procedencia |
| --- | --- | :---: |
| Confidencialidad | Permitir que solo funciones autorizadas consulten un expediente de atención hipotético. | 🟣 |
| Integridad | Revisar cambios a una solicitud y mantener una bitácora que permita detectar alteraciones no autorizadas. | 🟣 |
| Disponibilidad | Recuperar el canal de atención digital tras una interrupción y definir una alternativa operativa. | 🟣 |
| Autenticación | Verificar la identidad de una cuenta antes de permitir una función restringida. | 🟣 |
| Autorización | Asignar permisos por función y conceder solo los necesarios para la tarea. | 🟣 |
| Trazabilidad | Registrar quién realizó una acción y cuándo, protegiendo los registros y evitando guardar secretos en ellos. | 🟣 |
| No repudio | Conservar evidencia de una aprobación institucional con controles de identidad, tiempo e integridad acordes al proceso simulado. | 🟣 |
| Continuidad de servicios | Mantener una ruta documentada de recuperación y ensayarla con información ficticia. | 🟣 |

#### 2.2 Relación con estándares, gestión del riesgo y políticas internas

La relación normativa es temática. No es certificación, auditoría, evaluación de cumplimiento ni afirmación de que el GAD adopte estos marcos.

| Referente | Aplicación al trabajo |
| --- | --- |
| ISO/IEC 27001:2022 | Se usa el ciclo de gestión y sus cláusulas 4–10 como referencia para contexto, liderazgo, planificación, apoyo, operación, evaluación y mejora (ISO, 2022b). No se declara conformidad. |
| ISO/IEC 27002:2022 | Se relacionan los temas de activos, acceso, seguridad física, configuración, copias, redes, registros, capacitación e incidentes. No se asignan números de controles individuales: el texto completo no fue verificable en una fuente pública accesible durante esta revisión. |
| NIST CSF 2.0 | Las seis funciones Govern, Identify, Protect, Detect, Respond y Recover sirven para ordenar gobierno, inventario, protección, monitoreo, respuesta y recuperación (Pascoe et al., 2024). Se citan funciones, no subcategorías cuyo mapeo no se verificó aquí. |
| Gestión del riesgo | Se define el alcance; se identifican activos, amenazas y vulnerabilidades hipotéticas; se estima P e I; se prioriza y se elige tratamiento; se revisa el modelo si aparece nueva evidencia. Las puntuaciones son cualitativas y no estadísticas. |
| Políticas internas propuestas | Para este escenario se proponen reglas de uso aceptable, acceso y altas/bajas, clasificación y retención, gestión de cambios, actualizaciones, copias y restauración, registro de eventos, acceso físico, reporte de incidentes y evaluación de proveedores. Son propuestas académicas, no políticas vigentes del GAD. |
| Normativa ecuatoriana | La LOTAIP 2023 se contrasta con la publicación de la DPE y el Registro Oficial. La evidencia del portal conserva referencias institucionales; este trabajo no emite dictamen jurídico ni determina obligaciones aplicables a sistemas no documentados (DPE, 2024; Registro Oficial del Ecuador, 2023). |

#### 2.3 Medidas de seguridad física y lógica

Las medidas se proponen para un entorno de recursos limitados. “Bajo”, “medio” y “alto” describen esfuerzo relativo, no costos monetarios ni presupuesto del municipio.

| ID | Dominio | Medida recomendada para el escenario | Esfuerzo relativo |
| :-: | --- | --- | --- |
| C-01 | Física | Controlar acceso a áreas que custodiarían equipos, registrar visitas y considerar riesgos ambientales como agua, calor y energía. | Medio |
| C-02 | Administrativa / lógica | Mantener inventario de activos y software, responsable funcional, criticidad y ciclo de vida; revisar cambios. | Bajo |
| C-03 | Lógica | Configurar de forma segura, retirar software innecesario, priorizar actualizaciones y proteger endpoints con antivirus o EDR acorde a capacidad. | Bajo–medio |
| C-04 | Lógica | Administrar identidades y contraseñas, habilitar MFA para accesos privilegiados o remotos, revisar permisos y retirar cuentas oportunamente. | Bajo–medio |
| C-05 | Lógica / continuidad | Mantener copias cifradas y separadas del entorno principal y probar restauraciones con datos ficticios. | Medio |
| C-06 | Administrativa / lógica | Clasificar la información; separar la pública de la restringida; limitar acceso, retención y divulgación; cifrar cuando corresponda. | Bajo–medio |
| C-07 | Lógica | Documentar cambios de red y, cuando el diseño lo permita, separar servicios públicos de redes de usuario y administrar Wi-Fi de forma segura. | Medio |
| C-08 | Lógica | Registrar eventos relevantes, restringir acceso a logs y revisar alertas de forma proporcional. | Medio |
| C-09 | Administrativa | Capacitar sobre phishing, manejo de información y reporte de incidentes con ejercicios no intrusivos. | Bajo |
| C-10 | Administrativa / continuidad | Definir clasificación, contención, comunicación, recuperación y lecciones aprendidas para incidentes. | Bajo–medio |

#### 2.4 Relación entre activos, amenazas, vulnerabilidades, impactos y controles

Los supuestos técnicos de la tabla son oportunidades de mejora del modelo, no hallazgos del GAD.

| Activo | Amenaza hipotética | Vulnerabilidad supuesta | Impacto potencial | Control recomendado |
| --- | --- | --- | --- | --- |
| ACT-01 | Abuso de aplicación pública | Componente sin correcciones oportunas | Alteración o interrupción de información pública | C-02 y C-03: inventario, configuración segura y ciclo de actualizaciones. |
| ACT-02 / ACT-08 | Robo de credenciales | Autenticación hipotéticamente sin MFA o permisos excesivos | Uso no autorizado de una función | C-04: MFA, mínimo privilegio y revisión de cuentas. |
| ACT-03 / ACT-07 | Exposición de datos | Permisos o cifrado hipotéticamente insuficientes | Afectación de confidencialidad y privacidad | C-04 y C-06: permisos por función, clasificación y cifrado. |
| ACT-12 | Ransomware o borrado | Copias conectadas al entorno o sin restauración ensayada | Pérdida temporal o permanente de información | C-05 y C-08: copia separada, cifrada, restauración probada y monitoreo. |
| ACT-05 | Malware o phishing | Equipo hipotéticamente desactualizado o usuario sin preparación suficiente | Interrupción y acceso inicial no autorizado | C-03 y C-09: actualización, antivirus/EDR según capacidad y capacitación. |
| ACT-09 | Interceptación o movimiento lateral | Configuración inalámbrica o segmentación hipotéticamente débil | Acceso indebido o propagación de incidente | C-07 y C-08: diseño seguro, cambios documentados y revisión de eventos. |
| ACT-01 / ACT-02 | Corte eléctrico o del proveedor | Dependencia hipotética sin alternativa o recuperación definida | Indisponibilidad temporal del canal | C-01, C-05 y C-10: revisión física, copias y continuidad. |
| ACT-11 | Pérdida de dispositivo | Bloqueo, borrado o sesión hipotéticamente no configurados | Exposición de sesión o documentos | C-04 y C-06: control de acceso, cifrado y limitación de datos locales. |
| ACT-06 | Daño físico o ambiental | Equipo hipotéticamente sin protección suficiente | Interrupción de aplicaciones | C-01 y C-05: protección física y recuperación. |
| ACT-04 | Phishing o publicación alterada | Aprobación o revisión hipotéticamente insuficiente | Desinformación y pérdida de confianza | C-04, C-08 y C-09: aprobación, registros y capacitación. |
| ACT-07 | Error de aplicación o base de datos | Cambios hipotéticamente sin revisión o pruebas controladas | Alteración o exposición de registros | C-02, C-03 y C-08: cambios controlados y registros. |
| ACT-10 | Falla o compromiso de proveedor | Dependencia hipotética sin revisión de riesgo o copia independiente | Pérdida de acceso o exposición de documentos | C-05, C-06 y C-10: evaluar dependencia, limitar acceso y conservar recuperación. |

### 3. Gestión del riesgo, amenazas y vulnerabilidades

#### 3.1 Amenazas internas y externas

La guía menciona las amenazas de la tabla siguiente. Se mapean a activos del escenario; la clasificación “interna/externa” indica origen posible, no una atribución de incidentes al GAD.

| Amenaza | Origen posible | Activos relacionados | Efecto que se modela |
| --- | --- | --- | --- |
| Malware | Externo o introducido mediante actividad interna | ACT-05, ACT-06, ACT-07, ACT-12 | Interrupción, alteración o pérdida de información. |
| Phishing e ingeniería social | Externo; puede inducir una acción interna | ACT-04, ACT-05, ACT-08 | Robo de credenciales o cambios engañosos. |
| Acceso no autorizado | Interno o externo | ACT-02, ACT-03, ACT-07, ACT-08 | Consulta, cambio o uso de funciones sin autorización. |
| Robo de credenciales | Externo o por manejo interno negligente | ACT-02, ACT-08 | Uso de identidad comprometida. |
| Pérdida de información | Error interno, falla técnica, daño o acción externa | ACT-03, ACT-07, ACT-10, ACT-12 | Pérdida de confidencialidad, integridad o capacidad de recuperación. |
| Errores humanos | Interno accidental | ACT-04, ACT-05, ACT-07 | Envío, publicación o modificación incorrecta. |
| Fallas de configuración | Cambio interno o dependencia externa | ACT-01, ACT-07, ACT-09, ACT-10 | Exposición, alteración o interrupción. |
| Ataques a servicios web | Externo | ACT-01, ACT-02 | Alteración o indisponibilidad del canal público modelado. |
| Ataques a bases de datos | Externo o interno | ACT-03, ACT-07 | Lectura, modificación o borrado de registros simulados. |
| Interceptación en red inalámbrica | Externo o interno con acceso al entorno hipotético | ACT-09, ACT-11 | Captura de sesión o propagación. |
| Pérdida o daño físico | Accidental, ambiental o acción deliberada | ACT-05, ACT-06, ACT-11 | Interrupción o exposición de información. |

#### 3.2 Perfiles genéricos de posibles atacantes

Los perfiles son categorías didácticas; no describen personas, grupos conocidos ni actividades observadas en Manta.

| Perfil | Caracterización del escenario |
| --- | --- |
| Usuario interno negligente | Puede equivocarse al enviar, almacenar o compartir información o al aplicar permisos. |
| Usuario interno malintencionado | Podría abusar deliberadamente de un acceso que el modelo le atribuye; no se afirma que exista tal conducta. |
| Atacante externo | Puede intentar afectar un servicio accesible desde Internet en el escenario. |
| Ciberdelincuente | Busca monetizar un acceso o causar extorsión; su presencia no está constatada. |
| Bot automatizado | Puede generar intentos automatizados contra credenciales o servicios comunes; es una capacidad hipotética. |
| Competidor desleal | Perfil teórico que buscaría información para obtener ventaja; no se atribuye a un actor real. |
| Actor oportunista | Puede aprovechar una exposición o credencial encontrada sin planificación específica. |

#### 3.3 Matriz de riesgos 5×5

La probabilidad (P) y el impacto (I) se valoran de 1 a 5 y el puntaje es P × I. Se conserva la matriz documentada, sin alterar los doce registros, sus valores ni sus tratamientos. El mapa ubica todos los IDs.

| ID | Activo | Amenaza | Vulnerabilidad hipotética | P | I | Puntaje | Nivel | Tratamiento |
| :-: | --- | --- | --- | :-: | :-: | :-: | --- | --- |
| R-01 | ACT-01 | Abuso de aplicación pública | Componente hipotético sin correcciones oportunas | 4 | 5 | 20 | Crítico | Mitigar: inventario de componentes, revisión de cambios y ciclo de actualización (0–30 días). |
| R-02 | ACT-08 / ACT-02 | Robo de credenciales | MFA y revisión de permisos hipotéticamente ausentes | 4 | 5 | 20 | Crítico | Mitigar: MFA en accesos privilegiados, mínimo privilegio y revisión de cuentas (0–30 días). |
| R-03 | ACT-03 / ACT-07 | Acceso no autorizado a registros | Permisos o cifrado hipotéticamente insuficientes | 3 | 5 | 15 | Alto | Mitigar: clasificación, permisos por rol, cifrado y trazabilidad (1–3 meses). |
| R-04 | ACT-12 | Ransomware / borrado de copias | Copia hipotéticamente accesible desde el entorno comprometido | 3 | 5 | 15 | Alto | Mitigar: copia separada, cifrada y restauración probada (0–30 días). |
| R-05 | ACT-05 | Malware en estación | Parcheo o defensa de endpoint hipotéticamente insuficientes | 4 | 4 | 16 | Crítico | Mitigar: actualización priorizada, protección de endpoint y cuentas no administrativas (0–30 días). |
| R-06 | ACT-09 | Interceptación / propagación | Segmentación y administración Wi-Fi hipotéticamente débiles | 3 | 4 | 12 | Alto | Mitigar: diseño seguro, credenciales robustas y cambios documentados (1–3 meses). |
| R-07 | ACT-01 / ACT-02 | Interrupción de energía o conectividad | Dependencia hipotética sin procedimiento alternativo | 3 | 4 | 12 | Alto | Mitigar: priorizar servicios, definir continuidad y probar recuperación (1–3 meses). |
| R-08 | ACT-11 | Pérdida / robo de dispositivo | Sesión o documentos hipotéticamente accesibles sin bloqueo adecuado | 3 | 3 | 9 | Moderado | Mitigar: bloqueo, cifrado y revocación de sesión; limitar datos locales (1–3 meses). |
| R-09 | ACT-06 | Incendio, agua o acceso físico no autorizado | Protección ambiental o acceso hipotéticamente insuficientes | 2 | 5 | 10 | Alto | Mitigar: revisar riesgo físico, controlar acceso y mantener recuperación fuera del sitio (3–6 meses). |
| R-10 | ACT-04 / ACT-05 | Phishing / ingeniería social | Verificación de solicitudes y formación hipotéticamente insuficientes | 4 | 4 | 16 | Crítico | Mitigar: capacitación breve, canal de reporte y validación de cambios sensibles (0–30 días). |
| R-11 | ACT-07 | Error de cambio o falla de aplicación | Cambios hipotéticamente sin revisión y pruebas controladas | 3 | 4 | 12 | Alto | Mitigar: separación de funciones y revisión/pruebas previas a producción (1–3 meses). |
| R-12 | ACT-10 | Falla o compromiso de proveedor | Dependencia hipotética sin revisión de riesgo ni copia independiente | 3 | 4 | 12 | Alto | Mitigar: evaluar proveedor, limitar acceso y mantener exportación/copia recuperable (3–6 meses). |

**Justificación de P e I:** R-01, P4/I5, supone un canal público expuesto en el modelo y un impacto alto si se altera o interrumpe. R-02, P4/I5, considera plausible el robo de credenciales y el alcance potencial de una identidad privilegiada. R-03, P3/I5, requiere superar controles supuestos, pero afectaría información modelada como personal y de gestión. R-04, P3/I5, depende de que el incidente alcance las copias; perder recuperación prolongaría la interrupción. R-05, P4/I4, modela recepción plausible de archivos o enlaces por un usuario y posible propagación. R-06, P3/I4, requiere acceso a la red inalámbrica simulada y podría afectar más de un activo. R-07, P3/I4, trata cortes posibles no medidos y la pérdida temporal del canal. R-08, P3/I3, supone extravío con efecto acotado al dispositivo si no almacena información amplia. R-09, P2/I5, considera menos frecuente el evento físico que las amenazas remotas, pero con impacto alto sobre el servidor modelado. R-10, P4/I4, considera plausible el engaño a usuarios y la exposición o alteración de información. R-11, P3/I4, depende de un error en el ciclo de cambios y afectaría la integridad del repositorio. R-12, P3/I4, depende de un incidente en un proveedor hipotético y podría afectar acceso o confidencialidad.

| P \ I | 1 | 2 | 3 | 4 | 5 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| **5** | — | — | — | — | — |
| **4** | — | — | — | R-05, R-10 (16) | R-01, R-02 (20) |
| **3** | — | — | R-08 (9) | R-06, R-07, R-11, R-12 (12) | R-03, R-04 (15) |
| **2** | — | — | — | — | R-09 (10) |
| **1** | — | — | — | — | — |

**Escala de interpretación:** Bajo 1–4; Moderado 5–9; Alto 10–15; Crítico 16–25. En este conjunto, R-01 y R-02 = 20 en P4/I5; R-05 y R-10 = 16 en P4/I4; R-03 y R-04 = 15 en P3/I5; R-06, R-07, R-11 y R-12 = 12 en P3/I4; R-08 = 9 en P3/I3; R-09 = 10 en P2/I5.

#### 3.4 Priorización y tratamiento de riesgos

Se priorizan R-01, R-02, R-05 y R-10 por ser los cuatro riesgos críticos del escenario. R-01 y R-02 tienen el puntaje máximo (20) y sus efectos modelados alcanzan el canal público o varias identidades. R-05 y R-10 obtienen 16 y combinan exposición de estaciones con errores inducidos a usuarios. La decisión considera nivel, impacto en continuidad o confidencialidad y esfuerzo relativo; no depende de incidentes o mediciones reales.

| Prioridad | Tratamiento y razón |
| --- | --- |
| R-01 — 20, Crítico | Inventariar componentes, revisar cambios y definir actualizaciones. Atiende primero la exposición hipotética y el ciclo de corrección; se prefiere a adquirir un producto perimetral antes de conocer arquitectura o superficie real. |
| R-02 — 20, Crítico | Aplicar MFA a accesos privilegiados, mínimo privilegio y revisión de cuentas. Es más directo y proporcional al supuesto que rediseñar toda la red. |
| R-05 — 16, Crítico | Priorizar actualizaciones, protección de endpoint y cuentas no administrativas. Reduce exposición común sin prescribir una plataforma de pago. |
| R-10 — 16, Crítico | Capacitación breve, canal de reporte y validación de cambios sensibles. Refuerza detección y respuesta del usuario con esfuerzo relativo bajo. |

Los otros ocho riesgos también tienen tratamiento definido en la matriz. R-03 (15) requiere clasificación, permisos por rol, cifrado y trazabilidad; R-04 (15) prioriza una copia separada y restauración probada. Ambos son altos por el posible efecto sobre privacidad y recuperación, aun cuando los cuatro críticos encabecen la atención. R-06 (12) usa diseño seguro y cambios documentados en la red simulada; R-07 (12) define continuidad y prueba recuperación; R-08 (9) propone bloqueo, cifrado y revocación de sesión; R-09 (10) considera control físico y recuperación fuera del sitio; R-11 (12) propone separación de funciones y revisión de cambios; R-12 (12) plantea evaluación de proveedor, acceso limitado y copia independiente. Son tratamientos preventivos, correctivos o de monitoreo acordes al tipo de escenario; no representan una instrucción operativa para el GAD.

| Horizonte académico | Tratamientos del escenario |
| --- | --- |
| 0–30 días | Acordar alcance y responsables funcionales; inventariar; priorizar actualizaciones; revisar acceso privilegiado; definir copia separada; capacitación y canal de reporte. |
| 1–3 meses | Clasificar información; revisar permisos; probar recuperación con datos ficticios; documentar red de referencia; planificar continuidad y cambios controlados. |
| 3–6 meses | Revisar dependencias de proveedores; repetir ejercicios de recuperación; revisar indicadores del ejercicio y ajustar la matriz si aparece evidencia nueva. |

## Resultados

La revisión documental identificó 46 unidades en el numeral 1.1, entre ellas la Dirección de Tecnología de la Información como unidad habilitante de apoyo, y 116 filas de servicios en los numerales 5–22. El portal no aporta un inventario de sistemas internos ni información verificable sobre LAN, Wi-Fi, servidores, bases de datos, custodios o controles. El modelo cubre las nueve categorías de activos, clasifica doce activos y puntúa doce escenarios. El mapa 5×5 conserva los IDs y puntajes de la matriz. Las medidas y prioridades se presentan como propuestas didácticas.

## Conclusiones parciales

1. La información pública consultada permite describir niveles organizacionales y servicios publicados, pero no determinar la arquitectura tecnológica interna ni la custodia técnica de los servicios enlazados.
2. El inventario cubre las nueve categorías requeridas con doce activos y justificaciones CID explícitas; los componentes técnicos internos se distinguen de los datos publicados.
3. Los ocho principios, los referentes ISO/NIST y las medidas físicas y lógicas se aplican al escenario sin declarar certificación ni cumplimiento.
4. La matriz conserva doce riesgos con P, I, puntaje, nivel y tratamiento; R-01, R-02, R-05 y R-10 se priorizan, sin omitir el tratamiento del resto.
5. Ninguna vulnerabilidad, configuración o deficiencia técnica se presenta como hallazgo del GAD. Las calificaciones dependen de supuestos académicos.

## Referencias

Center for Internet Security. (s. f.). *CIS Critical Security Controls Version 8*. Recuperado el 30 de diciembre de 2026, de https://www.cisecurity.org/controls/v8

Defensoría del Pueblo del Ecuador. (2024, 7 de febrero). *Nueva Ley Orgánica de Transparencia y Acceso a la Información Pública (LOTAIP).* https://www.dpe.gob.ec/nueva-ley-organica-de-transparencia-y-acceso-a-la-informacion-publica-lotaip/

Defensoría del Pueblo del Ecuador. (2026, 16 de diciembre). *Transparencia activa: Gobierno Autónomo Descentralizado Municipal del Cantón Manta, entidad 936, noviembre de 2026* [Conjuntos de datos seleccionados]. Portal Nacional de Transparencia. Recuperado el 30 de diciembre de 2026, de https://transparencia.dpe.gob.ec/entidades/936

Gobierno Autónomo Descentralizado Municipal del Cantón Manta. (s. f.). *Sitio institucional.* Recuperado el 30 de diciembre de 2026, de https://manta.gob.ec/

International Organization for Standardization. (2022a). *Information security, cybersecurity and privacy protection—Information security controls* (ISO/IEC Standard No. 27002:2022). https://www.iso.org/standard/75652.html

International Organization for Standardization. (2022b). *Information security, cybersecurity and privacy protection—Information security management systems—Requirements* (ISO/IEC Standard No. 27001:2022). https://www.iso.org/standard/27001

Pascoe, C., Quinn, S., & Scarfone, K. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.CSWP.29

Registro Oficial del Ecuador. (2023, 7 de febrero). *Segundo Suplemento al Registro Oficial No. 245.* https://www.registroficial.gob.ec/segundo-suplemento-al-registro-oficial-no-245/

## Anexos y evidencias

1. [Fuentes y contexto institucional](../evidencias/01_fuentes_contexto_manta_2026_11.md).
2. [Estructura orgánica y base legal](../evidencias/02_estructura_organica_y_base_legal.md).
3. [Servicios y activos potenciales](../evidencias/03_servicios_y_activos_potenciales.md).
4. [Inventario y clasificación CID](../evidencias/02_inventario_y_clasificacion_activos_cid.md).
5. [Diagrama general Mermaid](../evidencias/03_diagrama_general_entorno_inicial.md) y [archivo editable Draw.io](../evidencias/diagrama_entorno_manta_academico.drawio).
6. [Fundamentos, controles, tabla relacional y matriz 5×5](../evidencias/04_tablas_controles_y_matriz_riesgos.md).
7. [Registro de procedencia](../evidencias/05_registro_procedencia_datos.md) y [catálogo de fuentes y hashes](../evidencias/06_catalogo_fuentes_publicas.md).
