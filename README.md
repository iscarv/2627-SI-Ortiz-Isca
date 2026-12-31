# Seguridad Informática - Guía de Prácticas #01

Repositorio base de la asignatura **Seguridad Informática (UEA-L-UFPTI-015)**.

## Estado del proyecto

- [x] Caso de estudio propuesto y aprobado por el estudiante: GAD Municipal del Cantón Manta (aceptación docente por confirmar)
- [ ] Entregas técnicas posteriores aún no desarrolladas
- [x] Evidencias académicas de las secciones 1–3 de la Entrega 01 preparadas para revisión
- [x] Repositorio estructurado
- [x] PDF oficial incorporado en `guia/`
- [x] Memoria Graphify instalada

> El caso de estudio es una institución real analizada mediante fuentes públicas. La aceptación del docente está pendiente. No se han realizado pruebas ni actividades sobre infraestructura real; los componentes internos y riesgos de la Entrega 01 son hipotéticos.

## Ficha de la asignatura

| Dato | Información |
| --- | --- |
| Asignatura | Seguridad Informática |
| Código | UEA-L-UFPTI-015 |
| Unidad | Unidad N.º 4 - Seguridad en Redes LAN e Inalámbricas |
| Práctica | Guía de Prácticas #01 |
| Duración | 32 horas |
| Tipo | Prácticas experimentales de escritorio |
| Modalidad | Individual o equipos de hasta 3 personas |
| Periodo académico | 2026 |

## Propósito

Desarrollar de forma acumulativa un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado.

Todo el trabajo debe mantenerse dentro de escenarios ficticios, simulados o autorizados. No se deben ejecutar escaneos, pruebas ni intervenciones sobre sistemas reales sin autorización expresa.

## Restricciones éticas y legales

- No usar contraseñas, claves API, tokens o datos personales reales.
- No incluir RUC, correos personales, sueldos individuales o información reservada.
- No reproducir diagramas internos reales de una organización.
- Limitar laboratorios y herramientas a entornos propios o autorizados.
- Etiquetar datos públicos, generados, mixtos y juicios del analista.
- Verificar todos los estándares y referencias antes de usarlos.

## Convención de procedencia

| Etiqueta | Significado |
| :---: | --- |
| 🟢 | Dato público verificable |
| 🟣 | Dato generado para el caso ficticio |
| 🟢🟣 | Dato mixto: existencia pública y configuración generada |
| ⚪ | Juicio del analista |

## Estructura del proyecto

```text
guia/
entregas/
  entrega-01-fundamentos-y-riesgos/
  entrega-02-seguridad-web/
  entrega-03-seguridad-bases-datos/
  entrega-04-redes-y-propuesta-final/
.agents/
graphify-out/
```

## Hoja de ruta de las nueve secciones

| Sección | Contenido | Entrega |
| :---: | --- | --- |
| 1 | Contexto organizacional, activos CID y diagrama inicial | Entrega 01 |
| 2 | Fundamentos, estándares, controles físicos y lógicos | Entrega 01 |
| 3 | Amenazas, vulnerabilidades, matriz y priorización de riesgos | Entrega 01 |
| 4 | Seguridad de sistemas web, OWASP y pruebas controladas | Entrega 02 |
| 5 | Seguridad de bases de datos, privilegios y prevención SQLi | Entrega 03 |
| 6 | Seguridad en redes LAN, VLAN, firewall y Wi-Fi | Entrega 04 |
| 7 | Análisis de tráfico, monitoreo y evidencias técnicas | Entrega 04 |
| 8 | Propuesta integral y diagrama final de seguridad | Entrega 04 |
| 9 | Informe final y presentación de 10 a 15 minutos | Entrega 04 |

## Entregas incrementales

- [Entrega 01 - Fundamentos y riesgos](./entregas/entrega-01-fundamentos-y-riesgos/)
- [Entrega 02 - Seguridad web](./entregas/entrega-02-seguridad-web/)
- [Entrega 03 - Seguridad en bases de datos](./entregas/entrega-03-seguridad-bases-datos/)
- [Entrega 04 - Redes y propuesta final](./entregas/entrega-04-redes-y-propuesta-final/)

## Guías del proyecto

- [Instrucciones base](./guia/INSTRUCCIONES_BASE_ESTUDIANTES.md)
- [Instrucciones de la Entrega 01](./guia/INSTRUCCIONES_ENTREGA_01_ESTUDIANTES.md)
- [Guía oficial de prácticas](./guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

## Herramientas recomendadas

Draw.io, Lucidchart, Visio, PowerPoint, Canva, Cisco Packet Tracer, GNS3, EVE-NG, Wireshark, OWASP ZAP, Burp Suite Community, OWASP Juice Shop, DVWA, MySQL, PostgreSQL, phpMyAdmin, Wazuh y Kali Linux o equivalentes. Todas deben usarse solo en entornos controlados y autorizados.

## Próximo paso

Revisar el informe y las diapositivas exportados, sus fuentes Markdown y el guion; confirmar con el docente que acepta la institución real bajo la Opción C. El enlace al video está incluido en el README de la Entrega 01; comprobar que el repositorio público abra sin iniciar sesión antes de enviar.