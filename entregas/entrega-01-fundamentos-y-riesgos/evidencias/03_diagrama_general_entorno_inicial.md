# Diagrama general inicial del entorno (modelo académico)

> **MODELO ACADÉMICO, NO REPRESENTA LA RED REAL DEL GAD MUNICIPAL DEL CANTÓN MANTA.**<br>
> Las funciones públicas enlazadas son 🟢; los componentes y relaciones internas son 🟣. No se incluyen IP, VLAN, productos, ubicaciones ni controles reales.

```mermaid
flowchart LR
    pub["🟢 Ciudadanía / navegador"]
    staff["🟣 Usuarios y áreas funcionales<br/>150 cuentas simuladas"]
    mobile["🟣 Dispositivo móvil del escenario"]
    internet["🟢 Internet público"]
    web["🟢🟣 Sitio / canal público anunciado<br/>soporte interno simulado"]
    edge["🟣 Perímetro lógico propuesto<br/>filtrado y administración"]
    lan["🟣 LAN del escenario"]
    wifi["🟣 Wi-Fi del escenario"]
    idp["🟣 Identidad y autenticación"]
    server["🟣 Servidor de aplicaciones"]
    app["🟣 Servicio de aplicaciones"]
    db[("🟣 Repositorio de solicitudes<br/>datos abstractos, no reales")]
    docs["🟢 Información pública institucional<br/>estructura, normas, servicios"]
    status["🟢 Estado de controles reales<br/>no confirmado / no evaluado"]
    cloud["🟣 Almacenamiento externo hipotético"]
    backup["🟣 Copia de recuperación cifrada"]

    pub --> internet --> web
    web --> edge
    staff --> lan
    mobile --> wifi
    wifi --> edge
    lan --> edge
    edge --> server --> app
    app --> idp
    app --> db
    app --> docs
    db -. respaldo propuesto .-> backup
    docs -. copia propuesta .-> cloud
    backup -. réplica opcional .-> cloud
    status -. nota de alcance .- web

    classDef public fill:#e7f4e4,stroke:#39833e,color:#183a1b;
    classDef mixed fill:#fff4d8,stroke:#a77b00,color:#4b3900;
    classDef simulated fill:#eee8fa,stroke:#7052a2,color:#30204d;
    class pub,internet,docs,status public;
    class web mixed;
    class staff,mobile,edge,lan,wifi,idp,app,db,cloud,backup simulated;
```

## Leyenda y límites

- 🟢 **Público verificado:** el sitio institucional presenta accesos/servicios; el portal DPE publica información de estructura, normativa y servicios.
- 🟣 **Generado:** usuarios de ejemplo, red, perímetro, identidad, aplicaciones, repositorios, nube y copias. Las conexiones son una propuesta de modelado.
- 🟢🟣 **Mixto:** existe una referencia pública al canal; el soporte e integración dibujados son hipotéticos.
- Las flechas no prueban conectividad, titularidad ni arquitectura real.
- Los controles del esquema son propuestas de tratamiento; no representan controles que el GAD tenga o no tenga.
- Las fuentes consultadas no permiten indicar qué controles reales existen o no existen; ese estado queda “no determinado”, no se inventa.
- No se hizo escaneo, prueba, solicitud de acceso ni interacción con infraestructura municipal.

**Archivo editable equivalente:** [diagrama_entorno_manta_academico.drawio](./diagrama_entorno_manta_academico.drawio).
