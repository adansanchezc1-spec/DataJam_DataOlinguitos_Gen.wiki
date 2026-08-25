# 🏛️ SIPTA — Wiki Oficial del Proyecto
### **Sistema Inteligente de Priorización Territorial y Alertas Tempranas**
> **DataJam Bogotá 2026** — *De los Datos Abiertos a la Acción Pública Focalizada*

---

[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Tests Passing](https://img.shields.io/badge/tests-193%2F193%20passing-brightgreen.svg?logo=pytest&logoColor=white)](file:///C:/Users/ADAN/DataJam_DataOlinguitos_Gen/tests/)
[![Coverage](https://img.shields.io/badge/coverage-%E2%89%A595%25-success.svg)](file:///C:/Users/ADAN/DataJam_DataOlinguitos_Gen/tests/)
[![Standards](https://img.shields.io/badge/standards-SWEBOK%20%7C%20DAMA--BOK%20%7C%20ISO%2025010%20%7C%20OECD%20JRC-orange.svg)](file:///C:/Users/ADAN/DataJam_DataOlinguitos_Gen/docs/)
[![Statistical Audit](https://img.shields.io/badge/statistical%20audit-CERTIFIED%20%26%20APPROVED-success.svg)](file:///C:/Users/ADAN/DataJam_DataOlinguitos_Gen/reports/00_auditoria_estadistica_formal.md)
[![Territorial Scope](https://img.shields.io/badge/territorio-20%20Localidades%20(100%25)-purple.svg)](file:///C:/Users/ADAN/DataJam_DataOlinguitos_Gen/data/curated/)

---

## 🌟 Bienvenidos a la Wiki de SIPTA

Bienvenido/a al portal central de documentación y base de conocimiento de **SIPTA** (*Sistema Inteligente de Priorización Territorial y Alertas Tempranas*), la plataforma analítica geoespacial y de toma de decisiones desarrollada para el Distrito Capital de Bogotá.

SIPTA integra más de **25 fuentes de datos abiertos oficiales** de la administración distrital (IDECA, DANE, SDS, SED, TransMilenio, IDRD, SDA, IPES, MEBOG, EAAB, Secretaría de Hacienda) para construir el **Índice de Priorización Territorial (IPT)**: un modelo analítico multidimensional no compensatorio que identifica objetivamente las localidades con mayores brechas de equipamientos, vulnerabilidad social y déficit de inversión pública.

```mermaid
graph TB
    subgraph INGESTA["1. Adquisición & Ingesta"]
        D1[(25+ Datasets Distritales)] --> R[Readers Polimórficos]
        R --> V[Validación ISO 25010]
    end

    subgraph INTEGRACION["2. Integración Territorial"]
        V --> MAP[Canonical Territorial Mapper]
        MAP --> MASTER[(Master Table 20 Localidades)]
    end

    subgraph MODELADO["3. Modelado Multicriterio"]
        MASTER --> SCALER[Normalización MinMax & Cuantiles]
        SCALER --> IPT[Cálculo IPT - 7 Dimensiones]
        IPT --> AUDIT[Auditoría OCDE: VIF / Moran / Bootstrap]
    end

    subgraph SALIDAS["4. Visualización & Alertas"]
        AUDIT --> DASH[Dashboard Web GIS Leaflet / Chart.js]
        AUDIT --> ALERT[Protocolo Alertas Tempranas]
        AUDIT --> REP[13 Reportes Sectoriales]
    end

    style INGESTA fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    style INTEGRACION fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;
    style MODELADO fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    style SALIDAS fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
```

---

## 📚 Índice Maestro de la Wiki

Navegue por las distintas secciones metodológicas, técnicas y operativas del proyecto:

| Sección | Descripción | Acceso Directo |
|---|---|:---:|
| 🎯 **Plan Maestro** | Objetivos estratégicos, marco normativo, pregunta rectora y justificación distrital. | [[Plan Maestro\|Plan-Maestro]] |
| 📊 **Índices y KPIs** | Formulación matemática del IPT, 7 dimensiones, 5 escenarios de sensibilidad, ranking de las 20 localidades y alertas. | [[Índices y KPIs\|Indices-y-KPIs]] |
| 🔄 **Flujo de Trabajo** | Pipeline modular end-to-end bajo marco PDCO (Plan, Development, Control, Operations). | [[Flujo de Trabajo\|Flujo-de-Trabajo]] |
| 👥 **Roles y Git Flow** | Equipo de trabajo, gobernanza Git Flow, ramas, convenciones de commit y PRs. | [[Roles y Git Flow\|Roles-y-Git-Flow]] |
| 📂 **Estructura del Repo** | Organización modular del código fuente `src/`, notebooks reproducibles y capas de datos. | [[Estructura del Repositorio\|Estructura-del-Repositorio]] |
| 📖 **Documentación** | Mapa de artefactos documentales formalizados bajo IEEE 830, ISO 29148 y DAMA-BOK. | [[Documentación del Proyecto\|Documentacion]] |
| 🔬 **Auditoría Estadística** | Validación econométrica: VIF (< 10), Moran's I, remuestreo Bootstrap 95% y marco OCDE/JRC. | [[Auditoría y Rigor Estadístico\|Auditoria-y-Rigor-Estadistico]] |
| 🗺️ **Dashboard WebGIS** | Aplicación web interactiva standalone (Leaflet, Chart.js, Fisher-Jenks, radares multidimensionales). | [[Dashboard WebGIS\|Dashboard-WebGIS]] |
| 📖 **Glosario** | Definiciones de términos técnicos, territoriales y matemáticos del proyecto. | [[Glosario\|Glosario]] |
| ✅ **Checklist y Sprints** | Cronograma de ejecución por sprints (0 al 4), entregables oficiales y métricas de calidad. | [[Checklist y Sprints\|Checklist-y-Sprints]] |

---

## 👥 Equipo de Ingeniería y Ciencia de Datos

El desarrollo de SIPTA se rige por una división clara de responsabilidades bajo metodología ágil:

* 👷 **Persona A — Adan Sánchez**: *Scrum Master & Lead Data Engineer*  
  Arquitectura del pipeline modular, gobierno de datos, homologación territorial canónica, infraestructura CI/CD y control de calidad ISO 25010.
* 🔬 **Persona B — Yesid Bello**: *Data Scientist & Territorial Analyst*  
  Modelado matemático del IPT, formulación multicriterio, análisis de autocorrelación espacial (Moran's I) y certificación estadística OCDE/JRC.
* 💻 **Persona C — Sofía Hidalgo**: *Tech Lead & BI Developer*  
  Ingesta y QA sectorial (Ambiente, Finanzas RIVI, Seguridad), desarrollo del Dashboard Web GIS interactivo y generación de reportes multi-dominio.

---

## 🎯 Resumen Ejecutivo de Resultados Clave

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                 MÉTRICAS CLAVE DEL SISTEMA                             │
├─────────────────────┬──────────────────────┬────────────────────┬──────────────────────┤
│    COBERTURA        │    PRUEBAS UNITARIAS │     DATASETS       │      CALIDAD         │
│ 20/20 Localidades   │   193 / 193 Pasando  │   31 Catalogados   │  0 Deuda Técnica     │
│  (100% Distrito)    │    (100% Cobertura)  │    (13 Dominios)   │  VIF Avg: 3.21 < 10  │
└─────────────────────┴──────────────────────┴────────────────────┴──────────────────────┘
```

### Top 5 Localidades Prioritarias (Consenso Multicriterio):
1. 🔴 **Usme** (IPT Consenso: 65.59 — Prioridad Alta)
2. 🔴 **Rafael Uribe Uribe** (IPT Consenso: 70.36 — Prioridad Alta)
3. 🔴 **Suba** (IPT Consenso: 64.72 — Prioridad Alta)
4. 🔴 **San Cristóbal** (IPT Consenso: 64.57 — Prioridad Alta)
5. 🔴 **Ciudad Bolívar** (IPT Consenso: 64.46 — Prioridad Alta)

> [!TIP]
> Para explorar visualmente los resultados en un mapa interactivo sin requerir instalación de servidores, abra el archivo [`reports/dashboard_geografico_sipta.html`](file:///C:/Users/ADAN/DataJam_DataOlinguitos_Gen/reports/dashboard_geografico_sipta.html) directamente en cualquier navegador web moderno.
