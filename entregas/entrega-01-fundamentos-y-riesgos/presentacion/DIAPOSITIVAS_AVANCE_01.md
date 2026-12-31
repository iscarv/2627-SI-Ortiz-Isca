# Entrega 01
## Fundamentos, entorno organizacional y gestión de riesgos

**Caso:** GAD Municipal del Cantón Manta · **Período documental:** noviembre de 2026  
Seguridad Informática · UEA-L-UFPTI-015

> Hechos institucionales: fuentes públicas. Sistemas internos y riesgos técnicos: modelo académico; no se auditó el GAD.

---

## 1 · Contexto institucional

- **46 unidades** en la estructura publicada: 2 gobernantes, 15 de asesoría, 6 de apoyo y 23 agregadoras de valor.
- **116 filas** de servicios en los numerales públicos 5–22.
- Dirección de Tecnología de la Información: unidad publicada de apoyo; sus sistemas y custodias no se deducen de ese registro.
- **150 cuentas simuladas** para dimensionar el escenario; no es cifra real de empleados ni de usuarios.
- Internet y canales públicos: observados; LAN, Wi-Fi, servidores y conectividad interna: no documentados.

---

## 2 · Activos y clasificación CID

- **12 activos · 9 categorías** de la guía.
- Equipos, servidores, bases, aplicaciones web, autenticación, información sensible, LAN/Wi-Fi, móviles y nube.
- **C + I + D**: cada dimensión 1–3; total 3–9.
- Criticidad: Bajo 3 · Medio 4–5 · Alto 6–7 · Crítico 8–9.
- Clasificación y áreas responsables son criterios académicos cuando no están publicados.

**Ejemplos:** ACT-01 canal público · ACT-03 información abstracta · ACT-08 identidad simulada · ACT-12 respaldo propuesto.

---

## 3 · Entorno tecnológico modelado

Representación lógica editable de:

**Ciudadanía → Internet → canal publicado**

**150 cuentas simuladas → LAN / Wi-Fi → perímetro propuesto → servidor → aplicación → identidad / repositorio**

**Repositorio → copia separada → almacenamiento externo hipotético**

Componentes y relaciones internas simulados; no representa la red real, sus controles ni la ubicación de servicios.

---

## 4 · Principios y referentes

**Confidencialidad · Integridad · Disponibilidad · Autenticación · Autorización · Trazabilidad · No repudio · Continuidad**

- **ISO/IEC 27001:2022:** gestión, contexto, planificación, operación, evaluación y mejora.
- **ISO/IEC 27002:2022:** temas de activos, acceso, seguridad física, configuración, copias, redes, registros y respuesta.
- **NIST CSF 2.0:** Govern · Identify · Protect · Detect · Respond · Recover.
- **Políticas propuestas:** uso, acceso, clasificación, cambios, copias, eventos, incidentes y proveedores.

La relación es temática; no se declara certificación ni cumplimiento. No se asignan códigos ISO individuales sin cotejo del estándar.

---

## 5 · Medidas propuestas

**Físicas**
- Control de acceso a áreas y protección ambiental.
- Inventario y protección de equipos.

**Lógicas y administrativas**
- Configuración segura, actualizaciones y antivirus/EDR según capacidad.
- Identidad, contraseñas, MFA y mínimo privilegio.
- Clasificación, cifrado, copias y restauración probada.
- Segmentación, Wi-Fi, registros, capacitación e incidentes.

**Ejemplo relacional:** ACT-01 · abuso hipotético de aplicación · componente sin correcciones supuesto · interrupción/alteración · inventario, revisión de cambios y ciclo de actualizaciones.

---

## 6 · Amenazas y perfiles

**Internas / accidentales:** error humano, cambios mal revisados, divulgación, pérdida de equipo.  
**Internas / deliberadas:** abuso hipotético de acceso asignado.  
**Externas:** malware, phishing, robo de credenciales, accesos no autorizados, ataques web/BD, interceptación Wi-Fi, fallas de proveedor o daño físico.

**Siete perfiles genéricos:** usuario negligente · usuario malintencionado · atacante externo · ciberdelincuente · bot automatizado · competidor desleal · actor oportunista.

---

## 7 · Matriz de riesgo 5×5

**Nivel = P × I**  
Bajo 1–4 · Moderado 5–9 · Alto 10–15 · Crítico 16–25

| P \ I | 1 | 2 | 3 | 4 | 5 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| **5** | — | — | — | — | — |
| **4** | — | — | — | R-05, R-10 · 16 | R-01, R-02 · 20 |
| **3** | — | — | R-08 · 9 | R-06, R-07, R-11, R-12 · 12 | R-03, R-04 · 15 |
| **2** | — | — | — | — | R-09 · 10 |
| **1** | — | — | — | — | — |

Doce registros con activo, amenaza, vulnerabilidad supuesta, P, I, puntaje, nivel y tratamiento en el informe.

---

## 8 · Prioridad inmediata del escenario

| Riesgo | Puntaje | Tratamiento inicial |
| --- | :-: | --- |
| R-01 · abuso de aplicación | **20 · Crítico** | Inventario, revisión de cambios y actualizaciones. |
| R-02 · robo de credenciales | **20 · Crítico** | MFA privilegiado, mínimo privilegio y revisión de cuentas. |
| R-05 · malware en estación | **16 · Crítico** | Actualización, protección de endpoint y cuentas no administrativas. |
| R-10 · phishing / ingeniería social | **16 · Crítico** | Capacitación, canal de reporte y validación de cambios. |

Priorización basada en puntaje, impacto en continuidad/confidencialidad y esfuerzo relativo; no en incidentes reales.

---

## 9 · Tratamiento del resto de riesgos

- **R-03 · 15:** clasificar, aplicar permisos por rol, cifrar y registrar.
- **R-04 · 15:** separar copias, cifrar y probar restauración.
- **R-06 · 12:** diseño seguro de Wi-Fi/red y cambios documentados.
- **R-07 · 12:** priorizar servicios, definir continuidad y probar recuperación.
- **R-08 · 9:** bloqueo, cifrado, revocación y menos datos locales.
- **R-09 · 10:** revisar riesgo físico, controlar acceso y recuperar fuera del sitio.
- **R-11 · 12:** separar funciones y revisar/probar cambios.
- **R-12 · 12:** evaluar proveedor, limitar acceso y mantener copia recuperable.

**Horizontes académicos:** 0–30 días · 1–3 meses · 3–6 meses. Son etapas de modelado, no compromisos del GAD.

---

## 10 · Resultados y límites

- Fuentes públicas describen unidades y servicios, no una arquitectura interna.
- Doce activos y doce riesgos; las nueve categorías están representadas.
- Las vulnerabilidades son supuestos y oportunidades del escenario, no fallas comprobadas.
- No hubo escaneos, pruebas ni acceso a infraestructura real.

**Referencias:** DPE (2024, 2026) · ISO/IEC 27001 y 27002 (2022) · Pascoe, Quinn y Scarfone (2024), NIST CSF 2.0.  
Fuentes completas y metodología en el informe.
