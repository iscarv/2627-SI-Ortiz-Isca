# Guion cronometrado — Entrega 01

**Duración objetivo:** 6 minutos 40 segundos · **Ritmo orientativo:** 155–160 palabras por minuto
**Caso:** GAD Municipal del Cantón Manta. La información pública se distingue de los componentes y riesgos simulados.

| Lámina | Tiempo | Apoyo visual |
| :-: | :---: | --- |
| 1 | 0:00–0:30 | Portada y alcance |
| 2 | 0:30–1:05 | Contexto institucional |
| 3 | 1:05–1:40 | Inventario y CID |
| 4 | 1:40–2:15 | Diagrama tecnológico |
| 5 | 2:15–2:50 | Principios y referentes |
| 6 | 2:50–3:35 | Medidas, amenazas y perfiles |
| 7 | 3:35–4:20 | Matriz 5×5 |
| 8 | 4:20–5:05 | Prioridad R-01, R-02, R-05 y R-10 |
| 9 | 5:05–6:00 | Tratamiento de los otros riesgos |
| 10 | 6:00–6:40 | Resultados y límites |

## Lámina 1 · 0:00–0:30

**En pantalla:** Entrega 01: fundamentos, entorno organizacional y gestión de riesgos. GAD Municipal del Cantón Manta.

**Texto para decir:**

Buenos días. Mi nombre es [tu nombre] y en esta presentación expondré el desarrollo de la Entrega 01 de la asignatura Seguridad Informática, correspondiente a fundamentos, entorno organizacional y gestión de riesgos. Para este trabajo se tomó como caso de estudio al Gobierno Autónomo Descentralizado Municipal del Cantón Manta. Se utilizaron fuentes públicas y, cuando no existía información técnica disponible, se planteó un escenario académico. Es importante aclarar que no se realizaron pruebas sobre los sistemas ni la infraestructura del municipio.

## Lámina 2 · 0:30–1:05

**En pantalla:** Entidad 936 · 46 unidades · 116 filas de servicios · 150 cuentas simuladas.

**Texto para decir:**

La fuente principal es el Portal Nacional de Transparencia, entidad 936. Al corte del treinta de diciembre, noviembre de 2026 era el último período observado como publicado. El numeral de estructura registra cuarenta y seis unidades: dos gobernantes, quince de asesoría, seis de apoyo y veintitrés agregadoras de valor. También aparecen ciento dieciséis filas de servicios en los numerales cinco a veintidós. La Dirección de Tecnología de la Información figura como unidad de apoyo, pero eso no revela sus sistemas ni custodias. Para el modelo estimamos ciento cincuenta cuentas genéricas simuladas; no es una cifra real.

## Lámina 3 · 1:05–1:40

**En pantalla:** 12 activos · 9 categorías · escala CID 1–3.

**Texto para decir:**

El inventario identifica doce activos, distribuidos en nueve categorías: equipos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN y Wi-Fi, dispositivos móviles y nube. 
Para valorar su importancia, se consideraron tres principios: confidencialidad, integridad y disponibilidad, con una escala de uno a tres. La suma de estos valores permite estimar su criticidad.
El sitio institucional y los canales digitales tienen respaldo en fuentes públicas, pero su infraestructura interna no está documentada. Los demás componentes se representan mediante elementos simulados y datos abstractos. Por eso, estas valoraciones corresponden al escenario académico y no a un inventario real del municipio.

## Lámina 4 · 1:40–2:15

**En pantalla:** Ciudadanía e Internet; canal público; LAN/Wi-Fi y servicios internos simulados; almacenamiento y recuperación hipotéticos.

**Texto para decir:**

El diagrama conecta a la ciudadanía con Internet y un canal publicado. La parte interna es una composición didáctica: ciento cincuenta cuentas, áreas genéricas, LAN, Wi-Fi, perímetro propuesto, servidor, aplicación, identidad y repositorio lógico. Se representan también copias y almacenamiento externo para hablar de recuperación. No incluimos direcciones, VLAN, marcas ni ubicaciones. Las flechas muestran relaciones hipotéticas; no prueban conectividad, propiedad ni controles reales. Así podemos hablar de dependencias sin dibujar ni atribuir la red del municipio.

## Lámina 5 · 2:15–2:50

**En pantalla:** Ocho principios · ISO 27001/27002 · NIST CSF 2.0 · políticas propuestas.

**Texto para decir:**

Se aplicó confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad. Por ejemplo, los permisos por función protegen expedientes hipotéticos y las bitácoras ayudan a revisar cambios. ISO 27001 orienta la gestión; ISO 27002 aporta temas de controles; y NIST CSF 2.0 organiza las funciones Govern, Identify, Protect, Detect, Respond y Recover. También se proponen políticas internas de acceso, clasificación, cambios, copias, eventos e incidentes. La relación es académica: no declaramos certificación ni cumplimiento, ni asignamos códigos ISO no cotejados.

## Lámina 6 · 2:50–3:35

**En pantalla:** Control físico, inventario, actualizaciones, antivirus/EDR, MFA, cifrado, copias, red, registros y respuesta.

**Texto para decir:**

Las medidas propuestas se organizan en tres grupos: controles físicos, lógicos y administrativos. Los físicos incluyen el control de acceso a instalaciones y la protección ambiental. Los lógicos y administrativos abarcan la configuración segura, las actualizaciones, la protección de dispositivos, la autenticación multifactor, el mínimo privilegio, el cifrado, las copias de seguridad probadas, la segmentación de red, los registros, la capacitación y la respuesta ante incidentes. También consideramos amenazas internas, como errores humanos o uso indebido, y externas, como malware, phishing, ataques web y a bases de datos, o fallas de proveedores. Se identificaron siete perfiles genéricos son interno negligente, interno malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal y actor oportunista; ninguno se atribuye al GAD.

## Lámina 7 · 3:35–4:20

**En pantalla:** Matriz de probabilidad por impacto 5×5 con los 12 IDs.

**Texto para decir:**

La matriz conecta activo, amenaza, vulnerabilidad supuesta, probabilidad, impacto, puntaje, nivel y tratamiento. Multiplicamos P por I, en una escala de uno a cinco. Los rangos son: bajo, de uno a cuatro; moderado, de cinco a nueve; alto, de diez a quince; y crítico, de dieciséis a veinticinco.
R-cero-uno y R-cero-dos tienen veinte puntos; R-cero-cinco y R-diez, dieciséis. R-cero-tres y R-cero-cuatro tienen quince; R-cero-seis, R-cero-siete, R-once y R-doce, doce; R-ocho tiene nueve y R-nueve, diez.
El mapa de calor representa estos niveles con colores: verde para bajo, amarillo para moderado, naranja para alto y rojo para crítico. No se registraron riesgos bajos; uno es moderado, siete son altos y cuatro son críticos. Todas las cifras corresponden a supuestos académicos.

## Lámina 8 · 4:20–5:05

**En pantalla:** Cuatro prioridades críticas: R-01 20, R-02 20, R-05 16 y R-10 16.

**Texto para decir:**

Los cuatro riesgos críticos identificados son R-cero-uno y R-cero-dos, con veinte puntos cada uno, y R-cero-cinco y R-diez, con dieciséis puntos. Para el horizonte inicial, de cero a treinta días, se propone atender estas prioridades.
El primero contempla el posible abuso de una aplicación pública; por ello, se plantea revisar los cambios, mantener un inventario y establecer actualizaciones. El segundo considera el robo de credenciales, frente al cual se propone MFA para accesos privilegiados, mínimo privilegio y revisión de cuentas. El tercero aborda el malware en estaciones de trabajo, mediante actualizaciones y protección de dispositivos. El cuarto se centra en el phishing, con capacitación, canales para reportar mensajes sospechosos y validación de cambios. Estas prioridades responden a la valoración académica, no a incidentes comprobados en el municipio.

## Lámina 9 · 5:05–6:00

**En pantalla:** Tratamientos R-03, R-04, R-06–R-09, R-11 y R-12; horizontes 0–30 días, 1–3 meses y 3–6 meses.

**Texto para decir:**

Los otros ocho riesgos también tienen medidas de tratamiento. R-cero-tres contempla el acceso indebido a información, por lo que se propone clasificar los datos, controlar los permisos, aplicar cifrado y mantener trazabilidad. Para R-cero-cuatro, relacionado con ransomware y pérdida de copias, se plantea separar los respaldos y comprobar que puedan restaurarse.  Por su parte, R-cero-seis propone mejorar el diseño de seguridad de la red Wi-Fi, mientras que R-cero-siete se enfoca en la continuidad de los servicios. R-cero-ocho contempla el bloqueo, cifrado y revocación de accesos en dispositivos móviles, y R-cero-nueve plantea reforzar la protección física y la recuperación fuera del sitio.
Finalmente, R-once considera la revisión de cambios en las aplicaciones y R-doce propone evaluar la dependencia de proveedores y mantener copias recuperables. 
Estas medidas se organizan en tres horizontes académicos: de cero a treinta días, de uno a tres meses y de tres a seis meses. La planificación es referencial y puede reordenarse si aparece nueva evidencia verificable.

## Lámina 10 · 6:00–6:40

**En pantalla:** Resultados, límites y fuentes: DPE · ISO/IEC · NIST CSF 2.0.

**Texto para decir:**

Como resultado, la revisión documental permitió caracterizar el entorno institucional e identificar 46 unidades y 116 filas de servicios publicados por el municipio. A partir de esta información se elaboró un modelo académico con doce activos distribuidos en nueve categorías y doce escenarios de riesgo, valorados mediante una matriz y un mapa de calor de 5×5. También se aplicaron principios y referentes de seguridad informática para proponer controles, establecer prioridades y organizar los tratamientos. Estas propuestas responden a supuestos académicos, ya que no se verificaron sistemas, configuraciones ni controles reales, ni se realizaron escaneos o pruebas de vulnerabilidad. Por tanto, no representan deficiencias comprobadas del municipio. El informe contiene la metodología, las puntuaciones, las referencias y las evidencias que respaldan el análisis. Gracias.

