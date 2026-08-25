# 🎯 Plan Maestro — Fundamentos Estratégicos y Metodológicos
### **Sistema Inteligente de Priorización Territorial y Alertas Tempranas (SIPTA)**
> **Fase PDCO**: PLAN → DEVELOPMENT | **Estándares**: SWEBOK / DAMA-BOK / ISO 25010 / OECD-JRC  
> **Versión**: 2.0 Definitiva y Validada | **Fecha**: 2026-08-25

---

## 1. Visión General y Justificación del Problema

Bogotá D.C., con más de 7.9 millones de habitantes distribuidos en 20 localidades heterogéneas, enfrenta marcadas asimetrías socioeconómicas, de cobertura de servicios y de dotación de equipamientos públicos. Históricamente, la planeación y asignación presupuestal distrital ha operado en silos sectoriales, dificultando una visión holística de las necesidades territoriales.

**SIPTA** nace como una solución analítica de alto impacto en el marco del **DataJam Bogotá 2026**, diseñada para integrar datos abiertos de más de 10 entidades distritales en un modelo unificado de priorización territorial que orienta la inversión pública hacia las zonas con mayores brechas relativas.

```mermaid
graph LR
    subgraph PROBLEMA["Diagnóstico Territorial"]
        P1[Silos de Información Sectorial]
        P2[Asimetrías en Equipamientos]
        P3[Asignación Presupuestal Inercial]
    end

    subgraph SOLUCION["Plataforma SIPTA"]
        S1[Integración DAMA-BOK 25+ Fuentes]
        S2[Índice Compuesto IPT OCDE/JRC]
        S3[Dashboard Web GIS Interactivo]
    end

    subgraph IMPACTO["Acción Pública Focalizada"]
        I1[Reasignación Fondos FDL]
        I2[Protocolo Alertas Tempranas]
        I3[Toma de Decisiones Basada en Datos]
    end

    PROBLEMA ==> SOLUCION ==> IMPACTO
```

---

## 2. Objetivos del Proyecto

### 🎯 Objetivo General
Desarrollar, validar e implementar una plataforma integral de analítica territorial y alertas tempranas basada en datos abiertos del Distrito Capital, que permita calcular el **Índice de Priorización Territorial (IPT)** para las **20 localidades de Bogotá**, facilitando la focalización eficiente y transparente de la inversión pública.

### 📌 Objetivos Específicos

1. **Adquisición, Normalización y Gobierno de Datos (DAMA-BOK)**  
   Consolidar, auditar y estandarizar 25+ fuentes de datos abiertos provenientes de IDECA, DANE, SDS, SED, TransMilenio, IDRD, SDA, IPES, MEBOG, EAAB y Secretaría de Hacienda, generando un repositorio curado y trazable para las 20 localidades.

2. **Modelado Estadístico y Formulación del IPT (OECD / JRC)**  
   Diseñar y evaluar el Índice de Priorización Territorial a partir de 7 dimensiones canónicas (Salud, Educación, Movilidad, Infraestructura, Ambiente, Vulnerabilidad y Seguridad), aplicando agregación no compensatoria y validando su estabilidad mediante 5 escenarios de sensibilidad y remuestreo *Bootstrap* ($B = 1.000$).

3. **Despliegue Geoespacial y Sistema de Alertas Tempranas (ISO 25010)**  
   Implementar un Dashboard Web GIS interactivo standalone en Leaflet.js y Chart.js, complementado con fichas técnicas y reportes ejecutivos por localidad con clasificación cartográfica mediante cortes naturales de Fisher-Jenks.

---

## 3. Pregunta Rectora y Preguntas Estratégicas

### 🧭 Pregunta Rectora
> **¿En qué localidades de Bogotá D.C. la combinación de mayor necesidad social, riesgo ambiental y déficit de equipamientos públicos requiere la focalización urgente de la inversión distrital?**

### 🔍 Preguntas Estratégicas Operativas

| Código | Pregunta Estratégica | Dimensión Analítica | Respuesta del Modelo SIPTA |
|:---:|---|---|---|
| **PE-01** | ¿Qué localidades registran el mayor déficit acumulado de equipamientos de salud y educación por habitante? | Demografía, Salud, Educación | **Usme, San Cristóbal y Bosa** presentan la menor dotación per cápita de sedes IPS y cupos escolares regulares. |
| **PE-02** | ¿Existe autocorrelación espacial o aglutinamiento de vulnerabilidad territorial en el Distrito? | Econometría Espacial | Se confirmó un clúster espacial significativo en el borde suroriental mediante el Índice de Moran ($I = +0.1530$). |
| **PE-03** | ¿Las variables seleccionadas presentan redundancia de información (multicolinealidad)? | Rigor Estadístico | Auditoría VIF arrojó un promedio de $3.21 < 10.0$, demostrando que cada dimensión aporta variabilidad única. |
| **PE-04** | ¿Cómo deben jerarquizarse los recursos de los Fondos de Desarrollo Local (FDL)? | Finanzas e Inversión | Se estableció un ranking de consenso donde las 5 localidades de borde sur deben recibir prioridad presupuestal inmediata. |

---

## 4. Marco Normativo y Estándares Rectores

El ciclo de desarrollo de SIPTA adopta formalmente los estándares de ingeniería de software y ciencia de datos más rigurosos:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        ESTÁNDARES INTERNACIONALES APLICADOS                            │
├─────────────────────┬──────────────────────────────────────────────────────────────────┤
│ SWEBOK v3           │ Gestión formal del ciclo de vida del software (SDLC) y diseño.   │
│ IEEE 830 / ISO 29148│ Especificación formal de requerimientos funcionales y no func.   │
│ DAMA-BOK            │ Gestión de calidad, linaje, metadatos y gobierno de datos.       │
│ OECD / JRC          │ Handbook on Constructing Composite Indicators (10 etapas OCDE).  │
│ ISO/IEC 25010       │ Modelo de calidad de producto de software y usabilidad.          │
│ Clean Code & PEP 8  │ Tipado estático, modularidad, bajo acoplamiento y tests AAA.     │
└─────────────────────┴──────────────────────────────────────────────────────────────────┘
```

---

## 5. Delimitación Territorial y Alcance

* **Unidad Territorial Primaria**: Las **20 Localidades Oficiales de Bogotá D.C.** (Usaquén, Chapinero, Santa Fe, San Cristóbal, Usme, Tunjuelito, Bosa, Kennedy, Fontibón, Engativá, Suba, Barrios Unidos, Teusaquillo, Los Mártires, Antonio Nariño, Puente Aranda, La Candelaria, Rafael Uribe Uribe, Ciudad Bolívar y Sumapaz).
* **Integración Multiescala**:
  - Homologación canónica de nombres y códigos DANE/IDECA.
  - Intersección espacial (*Spatial Joins*) de 112 Unidades de Planeamiento Local (UPL), Zonas de Análisis de Transporte (ZAT) y Cuadrantes Policiales.
  - Adaptación rural para Sumapaz mediante técnicas de suavizamiento bayesiano empírico.

---

## 6. Requerimientos No Funcionales (RNF)

* **RNF-001 (Rendimiento del Pipeline)**: El pipeline completo de ingesta, validación, integración y cálculo del IPT se ejecuta en $< 60$ segundos.
* **RNF-002 (Portabilidad y Cero Dependencias Comerciales)**: El Dashboard Web GIS se distribuye como un archivo HTML autónomo sin requerir licenciamiento ArcGIS o servidores backend dedicados.
* **RNF-003 (Rigor Estadístico Certificado)**: Cumplimiento de umbrales VIF $< 10.0$, no compensatoriedad y estimación de intervalos de confianza al 95% $$\text{IC}_{95\%}$$

mediante remuestreo Bootstrap.
* **RNF-004 (Calidad de Código y Cobertura)**: 100% de pruebas unitarias aprobadas (193/193 tests) bajo el framework `pytest`.

---

> [!NOTE]
> Para profundizar en el detalle matemático de los índices, consulte [[Índices y KPIs|Indices-y-KPIs]]. Para la arquitectura técnica y módulos de software, consulte [[Estructura del Repositorio|Estructura-del-Repositorio]].
