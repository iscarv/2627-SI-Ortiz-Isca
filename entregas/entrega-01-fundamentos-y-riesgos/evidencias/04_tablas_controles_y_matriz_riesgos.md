# Fundamentos, controles y matriz de riesgos

**Caso:** GAD Municipal del Cantón Manta · **Período documental:** noviembre de 2026 · **Corte de revisión:** 30 de diciembre de 2026
**Estado:** análisis académico; escenarios y puntuaciones no son hallazgos de seguridad institucional.

> **Lectura de riesgos:** las vulnerabilidades de la matriz representan oportunidades de mejora asumidas para el escenario académico. No se verificaron como debilidades del GAD ni se afirma que sus controles existan o falten. Los tratamientos son propuestas didácticas para el modelo, no recomendaciones institucionales.

## 1. Fundamentos de seguridad

Los ejemplos describen resultados deseados para el escenario, no controles comprobados en el GAD.

| Principio | Aplicación en el escenario | Procedencia |
| --- | --- | :---: |
| Confidencialidad | Limitar el acceso a un expediente de atención hipotético a funciones autorizadas. | 🟣 |
| Integridad | Evitar cambios no autorizados a una solicitud y mantener una bitácora de modificaciones. | 🟣 |
| Disponibilidad | Recuperar el canal de atención digital tras una interrupción, con procedimiento alternativo. | 🟣 |
| Autenticación | Verificar la identidad de una persona usuaria antes de habilitar una función restringida. | 🟣 |
| Autorización | Asignar permisos por función y conceder solo los necesarios. | 🟣 |
| Trazabilidad | Registrar quién realizó una acción y cuándo, evitando registrar secretos en los logs. | 🟣 |
| No repudio | Conservar evidencia de aprobación institucional con controles de identidad, tiempo e integridad acordes al proceso. | 🟣 |
| Continuidad | Mantener una ruta documentada de recuperación y probarla con datos ficticios. | 🟣 |

## 2. Referentes y alineación

La alineación es temática y académica; no constituye certificación, evaluación de cumplimiento ni declaración de que el GAD adopta estos marcos.

| Referente | Aplicación acotada al trabajo |
| --- | --- |
| ISO/IEC 27001:2022 | Cláusulas 4–10: contexto, liderazgo, planificación, apoyo, operación, evaluación y mejora de un SGSI. |
| ISO/IEC 27002:2022 | Controles de inventario, acceso, seguridad física, configuración, respaldo, registro, redes, capacitación e incidentes. Códigos citados abajo como referencia temática; la ficha pública de ISO no expone el texto íntegro del estándar. |
| NIST CSF 2.0 | Funciones Govern, Identify, Protect, Detect, Respond y Recover; categorías/subcategorías indicadas en la tabla de controles. |
| CIS Controls v8, IG1 | Medidas prioritarias de higiene cibernética para organizaciones pequeñas, relacionadas a nivel de control con los controles 1, 3–6, 8, 11, 12, 14 y 17. No se afirma que esto sea un checklist completo de salvaguardas IG1. |
| Normativa ecuatoriana | Constitución, COOTAD, LOTAIP vigente y LOPDP cuando corresponda a datos personales. La matriz no es un dictamen jurídico. El numeral 1.2 descargado todavía enlaza una LOTAIP de 2014; la vigencia actual se contrasta con la LOTAIP publicada en RO 245 (Segundo Suplemento, 07/02/2023). |

## 3. Diez medidas físicas y lógicas propuestas

No se encontró un presupuesto de seguridad verificable. La columna de coste/esfuerzo es comparativa ⚪, no una estimación monetaria ni una afirmación sobre recursos reales del GAD.

| ID | Medida | Tipo | Aplicación académica | Coste/esfuerzo relativo | ISO/IEC 27002:2022 (tema, sin código) | CIS Controls v8 (tema, sin ID) | NIST CSF 2.0 (función) | Procedencia |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| C-01 | Control físico de acceso y protección ambiental | Física | Restringir acceso a áreas que custodiarían equipos y documentar visitas; definir respuesta ante calor, agua o corte eléctrico. | Medio: procedimientos y adecuaciones dependen del sitio hipotético. | Seguridad física y ambiental | Protección de activos físicos | Protect | 🟣⚪ |
| C-02 | Inventario de activos y software | Administrativa / lógica | Mantener responsable funcional, criticidad, ubicación lógica y ciclo de vida; revisar cambios. | Bajo: principalmente horas de registro y revisión. | Inventario y gestión de activos | Inventario de activos y software | Identify | 🟣⚪ |
| C-03 | Configuración segura y actualización | Lógica | Usar configuraciones aprobadas, retirar software innecesario y priorizar correcciones según riesgo. | Bajo–medio: planificación y mantenimiento periódico. | Configuración segura y gestión de vulnerabilidades | Configuración segura y protección contra malware | Protect / Identify | 🟣⚪ |
| C-04 | Identidad, MFA y mínimo privilegio | Lógica | MFA para accesos administrativos/remotos y revisión periódica de permisos, con proceso de baja de cuentas. | Bajo–medio: depende de capacidades disponibles y administración de cuentas. | Control de acceso e identidad | Gestión de cuentas y control de acceso | Protect | 🟣⚪ |
| C-05 | Copias de recuperación y pruebas | Lógica / continuidad | Copias cifradas, separadas del entorno principal y restauraciones ensayadas con información de prueba. | Medio: almacenamiento, retención y tiempo de pruebas. | Copias de información y continuidad TIC | Recuperación de datos | Protect / Recover | 🟣⚪ |
| C-06 | Clasificación y protección de información | Administrativa / lógica | Separar datos públicos y restringidos; limitar acceso, retención y divulgación de datos personales. | Bajo–medio: análisis de procesos y ajustes de permisos. | Clasificación, privacidad y criptografía | Protección de datos | Protect | 🟣⚪ |
| C-07 | Seguridad de red | Lógica | Administrar cambios, separar servicios públicos de redes de usuario cuando el diseño lo permita y proteger Wi-Fi. | Medio: depende del inventario y capacidades de red simuladas. | Seguridad y segregación de redes | Gestión de infraestructura de red | Protect | 🟣⚪ |
| C-08 | Registro y monitoreo | Lógica | Registrar eventos relevantes, restringir acceso a logs y revisar alertas de forma proporcional. | Medio: almacenamiento y tiempo de revisión. | Registro y monitoreo de actividades | Gestión de registros de auditoría | Detect / Protect | 🟣⚪ |
| C-09 | Concienciación | Administrativa | Instrucción breve sobre phishing, manejo de información y reporte de incidentes; validar con ejercicios no intrusivos. | Bajo: materiales y tiempo de formación. | Concienciación y formación | Concienciación y habilidades | Protect | 🟣⚪ |
| C-10 | Gestión de incidentes y recuperación | Administrativa / continuidad | Definir clasificación, contención, comunicación, recuperación y lecciones aprendidas. | Bajo–medio: principalmente coordinación y ejercicios. | Gestión de incidentes y continuidad TIC | Gestión y respuesta a incidentes | Respond / Recover | 🟣⚪ |

Las relaciones de las columnas ISO/IEC 27002 y CIS son temáticas; no se ofrecen números de control ni identificadores de subcategoría no cotejados con el texto autorizado correspondiente.

## 4. Tabla relacional activo–riesgo–control

Los controles son propuestas. Las amenazas y vulnerabilidades se plantean como supuestos, no como observaciones sobre los sistemas municipales.

| Activo | Amenaza hipotética | Vulnerabilidad hipotética (no observada) | Impacto potencial | Control propuesto | Tema ISO/IEC 27002 / CIS v8 (sin ID) | Función NIST CSF 2.0 | Procedencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| ACT-01 | Abuso de una aplicación pública | Componente de software hipotéticamente sin corregir | Alteración o interrupción de información pública | C-03, C-07 | Configuración segura y seguridad de red | Protect / Identify | 🟣 |
| ACT-02 / ACT-08 | Robo de credenciales | Autenticación hipotéticamente sin MFA o permisos excesivos | Uso no autorizado de una función | C-04 | Identidad y control de acceso | Protect | 🟣 |
| ACT-03 / ACT-07 | Exposición de datos | Permisos o cifrado hipotéticamente insuficientes | Afectación de confidencialidad y obligaciones de privacidad | C-04, C-06 | Clasificación, privacidad y criptografía | Protect | 🟣 |
| ACT-12 | Ransomware o borrado | Copias hipotéticamente conectadas o sin restauración ensayada | Pérdida temporal o permanente de información | C-05, C-08 | Copias, recuperación y monitoreo | Protect / Recover | 🟣 |
| ACT-05 | Malware / phishing | Equipo hipotéticamente desactualizado o usuario sin preparación suficiente | Interrupción y acceso inicial no autorizado | C-03, C-09 | Configuración segura, malware y formación | Protect | 🟣 |
| ACT-09 | Interceptación / movimiento lateral | Configuración inalámbrica o segmentación hipotéticamente débil | Acceso indebido o propagación de incidente | C-07, C-08 | Seguridad de red y monitoreo | Protect / Detect | 🟣 |
| ACT-01 / ACT-02 | Corte eléctrico o del proveedor | Dependencia hipotética sin alternativa o recuperación definida | Indisponibilidad temporal del canal | C-01, C-05, C-10 | Protección física, copias y continuidad | Protect / Recover | 🟣 |
| ACT-11 | Pérdida de dispositivo | Bloqueo, borrado remoto o sesión hipotéticamente no configurados | Exposición de sesión o documentos | C-04, C-06 | Acceso y protección de información | Protect | 🟣 |
| ACT-06 | Daño físico o ambiental | Equipo hipotéticamente sin protección suficiente | Interrupción de aplicaciones | C-01, C-05 | Seguridad física y copias | Protect / Recover | 🟣 |
| ACT-04 | Phishing / publicación alterada | Proceso hipotético de aprobación o revisión insuficiente | Desinformación y pérdida de confianza | C-04, C-08, C-09 | Acceso, registro y formación | Protect / Detect | 🟣 |
| ACT-07 | Error de aplicación / base de datos | Validación de cambios o revisión hipotéticamente insuficiente | Alteración o exposición de registros | C-03, C-06, C-08 | Configuración, privacidad y monitoreo | Protect / Detect | 🟣 |
| ACT-10 | Falla o compromiso de proveedor | Dependencia hipotética sin revisión contractual o copia independiente | Pérdida de acceso o exposición de documentos | C-05, C-06, C-10 | Proveedores, copias y continuidad | Identify / Protect / Recover | 🟣 |

## 5. Perfiles de amenaza (escenarios, no atribuciones)

| Perfil genérico | Ejemplo de motivación/capacidad | Procedencia |
| --- | --- | :---: |
| Usuario interno negligente | Error de destinatario, archivo o permisos | 🟣 |
| Usuario interno malintencionado | Uso indebido de acceso que se le hubiera asignado | 🟣 |
| Atacante externo | Intento de comprometer un servicio expuesto | 🟣 |
| Ciberdelincuente | Extorsión o monetización de acceso | 🟣 |
| Bot automatizado | Prueba automatizada de credenciales o fallas comunes | 🟣 |
| Competidor desleal | Obtención indebida de información competitiva; no se presupone que ocurra | 🟣 |
| Actor oportunista | Aprovechar una exposición o credencial encontrada | 🟣 |

## 6. Escala de riesgos

- **Probabilidad (P) e impacto (I):** 1 muy bajo, 2 bajo, 3 moderado, 4 alto, 5 muy alto.
- **Nivel = P × I:** Crítico 16–25; Alto 10–15; Moderado 5–9; Bajo 1–4.
- Son estimaciones ⚪ de escenario; no derivan de métricas, incidentes conocidos ni pruebas.
- **Tratamientos:** Mitigar, Transferir, Aceptar o Evitar. Todo tratamiento tiene alcance hipotético.
- En la columna Origen, **🟣⚪** significa que el escenario es generado y la puntuación/tratamiento es criterio del analista.

## 7. Matriz de riesgos 5×5

| ID | Activo | Amenaza | Vulnerabilidad hipotética | P | I | Nivel (P×I) | Clasificación | Justificación P / I (escenario) | Tratamiento académico | Plazo propuesto | Origen |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :--- | :--- | :--- | :---: | :---: |
| R-01 | ACT-01 | Abuso de aplicación pública | Componente hipotético sin correcciones oportunas | 4 | 5 | 20 | 🔴 Crítico | P4: el modelo supone un canal público expuesto; I5: alteración/caída afectaría información y atención públicas. | Mitigar: inventario de componentes, revisión de cambios y ciclo de actualización | 0–30 días | 🟣⚪ |
| R-02 | ACT-08 / ACT-02 | Robo de credenciales | MFA y revisión de permisos hipotéticamente ausentes | 4 | 5 | 20 | 🔴 Crítico | P4: robo de credenciales es plausible en el escenario; I5: una identidad privilegiada podría alcanzar varios recursos simulados. | Mitigar: MFA en accesos privilegiados, mínimo privilegio y revisión de cuentas | 0–30 días | 🟣⚪ |
| R-03 | ACT-03 / ACT-07 | Acceso no autorizado a registros | Permisos o cifrado hipotéticamente insuficientes | 3 | 5 | 15 | 🟠 Alto | P3: el acceso requiere superar controles hipotéticos; I5: el tipo de información modelado es personal y de gestión. | Mitigar: clasificación, permisos por rol, cifrado y trazabilidad | 1–3 meses | 🟣⚪ |
| R-04 | ACT-12 | Ransomware / borrado de copias | Copia hipotéticamente accesible desde el entorno comprometido | 3 | 5 | 15 | 🟠 Alto | P3: el efecto sobre copias depende de que el incidente alcance el respaldo; I5: perder la recuperación prolongaría la interrupción. | Mitigar: copia separada, cifrada y restauración probada | 0–30 días | 🟣⚪ |
| R-05 | ACT-05 | Malware en estación | Parcheo o defensa de endpoint hipotéticamente insuficientes | 4 | 4 | 16 | 🔴 Crítico | P4: un equipo de usuario puede recibir archivos o enlaces en el escenario; I4: su compromiso interrumpiría una función y podría iniciar propagación. | Mitigar: actualización priorizada, protección de endpoint y cuentas no administrativas | 0–30 días | 🟣⚪ |
| R-06 | ACT-09 | Interceptación / propagación | Segmentación y administración Wi-Fi hipotéticamente débiles | 3 | 4 | 12 | 🟠 Alto | P3: depende de acceso al segmento inalámbrico simulado; I4: una propagación afectaría más de un activo del modelo. | Mitigar: diseño seguro, credenciales robustas y cambios documentados | 1–3 meses | 🟣⚪ |
| R-07 | ACT-01 / ACT-02 | Interrupción de energía o conectividad | Dependencia hipotética sin procedimiento alternativo | 3 | 4 | 12 | 🟠 Alto | P3: cortes externos son posibles, pero no se midieron; I4: el canal modelado perdería disponibilidad temporal. | Mitigar: priorizar servicios, definir continuidad y probar recuperación | 1–3 meses | 🟣⚪ |
| R-08 | ACT-11 | Pérdida/robo de dispositivo | Sesión o documentos hipotéticamente accesibles sin bloqueo adecuado | 3 | 3 | 9 | 🟡 Moderado | P3: se supone posible extravío del equipo; I3: el efecto se limita al dispositivo si no contiene datos amplios. | Mitigar: bloqueo, cifrado y revocación de sesión; limitar datos locales | 1–3 meses | 🟣⚪ |
| R-09 | ACT-06 | Incendio, agua o acceso físico no autorizado | Protección ambiental o acceso hipotéticamente insuficientes | 2 | 5 | 10 | 🟠 Alto | P2: el evento se considera menos frecuente que amenazas remotas en el escenario; I5: afectaría el servidor central modelado. | Mitigar: revisión de riesgo físico, acceso controlado y recuperación fuera del sitio | 3–6 meses | 🟣⚪ |
| R-10 | ACT-04 / ACT-05 | Phishing / ingeniería social | Verificación de solicitudes y formación hipotéticamente insuficientes | 4 | 4 | 16 | 🔴 Crítico | P4: mensajes engañosos son plausibles para usuarios; I4: una acción inducida podría exponer o alterar información de trabajo. | Mitigar: capacitación breve, canal de reporte y validación de cambios sensibles | 0–30 días | 🟣⚪ |
| R-11 | ACT-07 | Error de cambio o falla de aplicación | Cambios hipotéticamente sin revisión y pruebas controladas | 3 | 4 | 12 | 🟠 Alto | P3: depende de un error en el ciclo de cambio; I4: una modificación fallida afectaría la integridad del repositorio simulado. | Mitigar: separación de funciones y revisión/pruebas previas a producción | 1–3 meses | 🟣⚪ |
| R-12 | ACT-10 | Falla o compromiso de proveedor | Dependencia hipotética sin revisión de riesgo ni copia independiente | 3 | 4 | 12 | 🟠 Alto | P3: depende de incidente en proveedor externo hipotético; I4: podría interrumpir o exponer documentos del escenario. | Mitigar: evaluar proveedor, limitar acceso y mantener exportación/copia recuperable | 3–6 meses | 🟣⚪ |

## 8. Mapa de calor

La posición es `P × I`. Las puntuaciones y ubicaciones son ⚪; cada riesgo representa un escenario 🟣.

| P \ I | 1 | 2 | 3 | 4 | 5 |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **5** | — | — | — | — | — |
| **4** | — | — | — | R-05, R-10 (16) | R-01, R-02 (20) |
| **3** | — | — | R-08 (9) | R-06, R-07, R-11, R-12 (12) | R-03, R-04 (15) |
| **2** | — | — | — | — | R-09 (10) |
| **1** | — | — | — | — | — |

## 9. Priorización de oportunidades de mejora y hoja de ruta

**Criterios:** primero nivel Crítico, luego impacto en confidencialidad/continuidad de servicios modelados y finalmente viabilidad/costo relativo. P e I se justifican cualitativamente por escenario; no proceden de datos estadísticos ni se está afirmando que la institución tenga estas brechas.

| Riesgo crítico | Control preferido y brecha que atiende | Por qué esta opción y no otra | Esfuerzo relativo |
| --- | --- | --- | --- |
| R-01 — abuso de aplicación | C-03: inventario, configuración segura y actualizaciones | Atiende primero la exposición hipotética y el ciclo de corrección. Se prefiere a adquirir un producto perimetral específico antes de conocer arquitectura, licencias o superficie real. | Bajo–medio |
| R-02 — credenciales | C-04: MFA y mínimo privilegio | Reduce el riesgo de uso de credenciales robadas y el alcance de una cuenta. Es más directo y proporcional que rediseñar toda la red para este supuesto. | Bajo–medio |
| R-05 — malware en estación | C-03 y C-09: actualización y concienciación | Medidas repetibles de bajo costo relativo que reducen exposición común; se evita prescribir una plataforma de endpoint de pago sin conocer recursos existentes. | Bajo–medio |
| R-10 — phishing / ingeniería social | C-09 y C-10: formación, reporte y validación de cambios | Refuerza detección y respuesta del usuario ante el vector hipotético; es más viable inicialmente que controles automatizados costosos o simulaciones invasivas. | Bajo |

- **R-03 y R-04 (15):** alto impacto sobre privacidad/recuperación; la clasificación y pruebas de restauración reducen consecuencias. No se afirma que datos reales estén expuestos o que falten copias.
- El resto se mantiene en el plan por su relación con continuidad y dependencia de servicios; las puntuaciones deben revisarse cuando exista evidencia o cambie el escenario.

| Horizonte | Acciones del escenario |
| --- | --- |
| 0–30 días | Definir alcance y responsables funcionales; inventariar activos; MFA para accesos privilegiados; ciclo de actualizaciones; definir una copia separada; capacitación y canal de reporte. |
| 1–3 meses | Clasificar información; revisar permisos; probar recuperación con datos ficticios; documentar red de referencia; plan de continuidad y cambios controlados. |
| 3–6 meses | Revisar riesgo de proveedores; repetir ejercicios de recuperación; revisar indicadores de tratamiento y ajustar la matriz. |

## 10. Límites de interpretación

- Esta matriz **no identifica vulnerabilidades reales** y no se basa en escaneo, prueba o acceso a redes, aplicaciones o servidores municipales.
- Los plazos son prioridades didácticas relativas, no compromisos ni recomendaciones emitidas al GAD.
- Los controles recomendados no se describen como presentes o ausentes.
- El escenario puede cambiar si se incorporan fuentes públicas nuevas, con registro de fecha y procedencia.
- Las “brechas” y vulnerabilidades de las filas son supuestos del modelo para plantear oportunidades de mejora; no describen defectos observados en la institución.

## Referencias oficiales consultadas

- CIS. [CIS Critical Security Controls Version 8](https://www.cisecurity.org/controls/v8).
- Defensoría del Pueblo. [Nueva LOTAIP](https://www.dpe.gob.ec/nueva-ley-organica-de-transparencia-y-acceso-a-la-informacion-publica-lotaip/).
- ISO. [ISO/IEC 27002:2022](https://www.iso.org/standard/75652.html) y [ISO/IEC 27001](https://www.iso.org/standard/27001).
- NIST. [Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework), documento CSWP 29.
- Registro Oficial. [Segundo Suplemento al Registro Oficial No. 245, 7 de febrero de 2023](https://www.registroficial.gob.ec/segundo-suplemento-al-registro-oficial-no-245/).

**Nota de alcance normativo:** las páginas oficiales consultadas de ISO no fueron accesibles para cotejar el texto del estándar. Por ello, esta evidencia y el informe describen temas de ISO/IEC 27002 sin atribuirles códigos individuales ni reproducir controles. Las funciones generales del NIST CSF 2.0 se relacionan temáticamente; no se afirma una correspondencia subcategoría por subcategoría. La LOTAIP 2023 se corroboró en la DPE y el Registro Oficial. No se emite una conclusión jurídica sobre aplicabilidad de la LOPDP.
