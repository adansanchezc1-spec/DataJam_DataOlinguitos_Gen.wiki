# 📊 Índices y KPIs — Modelo Analítico y Priorización Territorial
### **Índice de Priorización Territorial (IPT) y Protocolo de Alertas Tempranas**
> **Fase PDCO**: DEVELOPMENT → OPERATIONS | **Estándares**: OECD / JRC Composite Indicators / DAMA-BOK  
> **Versión**: 2.0 Certificada | **Fecha**: 2026-08-25

---

## 1. Marco Metodológico OCDE / JRC

El **Índice de Priorización Territorial (IPT)** es un indicador compuesto sintético diseñado bajo las directrices del *Handbook on Constructing Composite Indicators* de la **OCDE / Joint Research Centre (JRC)**. 

El modelo sintetiza variables heterogéneas (tasas per cápita, densidades espaciales y promedios estandarizados) en un puntaje continuo en la escala `[0, 100]`, donde un mayor puntaje refleja una **mayor urgencia de atención y priorización de inversión pública**.

```mermaid
graph TD
    subgraph DIMENSIONES["7 Dimensiones Canónicas del IPT"]
        D1["Educación (EDU-001)"]
        D2["Salud (SAL-001)"]
        D3["Movilidad (MOV-001)"]
        D4["Ambiente (AMB-001)"]
        D5["Infraestructura (INF-001)"]
        D6["Vulnerabilidad (VUL-001)"]
        D7["Seguridad (SEG-001)"]
    end

    subgraph TRANSFORMACION["Normalización & Polaridad"]
        N1["Min-Max con Inversión de Polaridad"]
        N2["Ajuste No Compensatorio (OCDE)"]
    end

    subgraph MODELO["Motor de Agregación & Robustez"]
        M1["Modelo Base Ponderado"]
        M2["5 Escenarios de Sensibilidad"]
        M3["Bootstrap Dirichlet (B=1.000)"]
    end

    subgraph SALIDA["Resultados Oficiales"]
        S1["Ranking de Consenso Distrital"]
        S2["Intervalos de Confianza IC 95%"]
        S3["Semáforo de Alertas Tempranas"]
    end

    DIMENSIONES --> TRANSFORMACION
    TRANSFORMACION --> MODELO
    MODELO --> SALIDA
```

---

## 2. Catálogo de Indicadores Estructurales del IPT

A continuación se detalla la formulación de cada indicador base integrado en el cálculo del IPT:

| Código | Dimensión | Indicador Base | Fórmula Matemática | Polaridad | Fuente Oficial |
|:---:|---|---|---|:---:|---|
| `EDU-001` | **Educación** | Cupos escolares por 1k hab (5–17 años) | $t_{\text{edu}} = \frac{\text{Cupos Regular SED}}{\text{Población 5-17}} \times 1000$ | Inversa | SED / DANE |
| `SAL-001` | **Salud** | Sedes IPS por 10k habitantes | $t_{\text{ips}} = \frac{\text{Sedes IPS (REPS)}}{\text{Población Total}} \times 10000$ | Inversa | SDS / REPS |
| `MOV-001` | **Movilidad** | Densidad de estaciones y paraderos | $d_{\text{mov}} = \frac{\text{Estaciones TM} + \text{Paraderos SITP}}{\text{Área Localidad (km}^2\text{)}}$ | Inversa | TransMilenio / IDECA |
| `AMB-001` | **Ambiente** | Conflictos ambientales SAC por km² | $d_{\text{sac}} = \frac{\text{Eventos Conflicto SAC}}{\text{Área Localidad (km}^2\text{)}}$ | Directa | SDA / SAC |
| `INF-001` | **Infraestructura** | Parques IDRD por 10k habitantes | $t_{\text{parq}} = \frac{\text{Parques IDRD}}{\text{Población Total}} \times 10000$ | Inversa | IDRD / DANE |
| `VUL-001` | **Vulnerabilidad** | Vendedores informales RIVI por 10k hab | $t_{\text{rivi}} = \frac{\text{Vendedores RIVI}}{\text{Población Total}} \times 10000$ | Directa | IPES / RIVI |
| `SEG-001` | **Seguridad** | Cuadrantes de policía por 10k hab | $t_{\text{cuad}} = \frac{\text{Cuadrantes MEBOG}}{\text{Población Total}} \times 10000$ | Inversa | MEBOG / SCJ |

> [!NOTE]
> **Definición de Polaridad**:
> - **Directa (+)**: A mayor valor del indicador, mayor es la carencia/riesgo (ej. conflictos ambientales o informalidad).
> - **Inversa (-)**: A mayor valor del indicador, mayor es la dotación/bienestar; por tanto, se invierte para que su déficit incremente la prioridad (ej. cupos escolares, camas hospitalarias, parques).

---

## 3. Formulación Matemática del Modelo

### 3.1. Normalización Min-Max con Tratamiento de Polaridad

Para cada localidad $i \in \{1, \dots, 20\}$ y cada dimensión $j \in \{1, \dots, 7\}$:

**Para polaridad Directa (+)**:

$$
z_{i,j} = \frac{x_{i,j} - \min_{k}(x_{k,j})}{\max_{k}(x_{k,j}) - \min_{k}(x_{k,j})}
$$

**Para polaridad Inversa (-)**:

$$
z_{i,j} = \frac{\max_{k}(x_{k,j}) - x_{i,j}}{\max_{k}(x_{k,j}) - \min_{k}(x_{k,j})}
$$

Donde $z_{i,j} \in [0, 1]$, siendo $1$ la representación de la máxima carencia relativa en el Distrito.

### 3.2. Agregación Lineal Ponderada (Modelo Base)

$$
\text{IPT}_i^{\text{base}} = 100 \times \sum_{j=1}^7 w_j \cdot z_{i,j}, \quad \text{donde } \sum_{j=1}^7 w_j = 1
$$

### 3.3. Agregación No Compensatoria (Maziotta-Pareto / Media Geométrica)

Para evitar que una excelente dotación en una dimensión enmascare un déficit crítico en otra (compensación perfecta), se implementa la agregación no compensatoria:

$$
\text{IPT}_i^{\text{geom}} = 100 \times \left( \prod_{j=1}^7 (z_{i,j} + \epsilon)^{w_j} \right)
$$

Donde $\epsilon = 10^{-4}$ es una constante de estabilidad numérica que evita indeterminaciones ante privaciones nulas.

---

## 4. Escenarios de Sensibilidad y Remuestreo Bootstrap

Para evaluar la robustez frente a decisiones metodológicas, se compararon 5 escenarios de modelado:

1. **Escenario 1 (Base Equiponderado)**: Ponderación uniforme ($w_j = 1/7 \approx 0.1428$).
2. **Escenario 2 (Rangos y Percentiles)**: Normalización basada en la función de distribución empírica.
3. **Escenario 3 (Sin Infraestructura de Parques)**: Exclusión de la variable de recreación pasiva.
4. **Escenario 4 (Sin Informalidad RIVI)**: Evaluación sin el componente de economía informal.
5. **Escenario 5 (Core Esencial de Equipamientos)**: Modelo minimalista de servicios básicos indispensables.

### Remuestreo Bootstrap Dirichlet ($B = 1000$ réplicas)
Se generaron $1000$ conjuntos de ponderaciones aleatorias extraídas de una distribución Dirichlet:

$$
\{w^{(b)}\}_{b=1}^{1000} \sim \text{Dirichlet}(\alpha_1, \dots, \alpha_7), \quad \alpha_j = 1
$$

Con ello se calcularon los intervalos de confianza empíricos al 95% ($\text{IC}_{95\%}$) y el **Ranking de Consenso Distrital**.

---

## 5. Matriz Oficial de Priorización Territorial (20 Localidades)

A continuación se presentan los resultados certificados del modelo para el Distrito Capital:

| Código | Localidad | IPT Base | IC 95% Inf. | IC 95% Sup. | Ranking Base | Ranking Consenso | Nivel de Prioridad | Nivel de Confianza |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `05` | **USME** | **65.59** | 32.1 | 87.3 | #3 | **#1** | 🔴 **Alta** | Alta |
| `18` | **RAFAEL URIBE URIBE** | **70.36** | 41.7 | 88.0 | #1 | **#2** | 🔴 **Alta** | Alta |
| `11` | **SUBA** | **64.72** | 29.5 | 86.7 | #4 | **#3** | 🔴 **Alta** | Alta |
| `04` | **SAN CRISTÓBAL** | **64.57** | 31.5 | 85.6 | #5 | **#4** | 🔴 **Alta** | Alta |
| `19` | **CIUDAD BOLÍVAR** | **64.46** | 30.0 | 85.8 | #6 | **#5** | 🔴 **Alta** | Media |
| `09` | **FONTIBÓN** | 63.15 | 29.4 | 84.2 | #7 | #6 | 🟠 Media-alta | Baja |
| `06` | **TUNJUELITO** | 62.86 | 37.9 | 81.9 | #8 | #7 | 🟠 Media-alta | Baja |
| `03` | **SANTA FE** | 66.69 | 46.0 | 82.5 | #2 | #8 | 🟠 Media-alta | Media |
| `07` | **BOSA** | 61.05 | 30.4 | 83.7 | #10 | #9 | 🟠 Media-alta | Baja |
| `08` | **KENNEDY** | 60.50 | 30.4 | 83.7 | #12 | #10 | 🟠 Media-alta | Baja |
| `01` | **USAQUÉN** | 61.50 | 29.4 | 82.5 | #9 | #11 | 🟡 Media | Baja |
| `15` | **ANTONIO NARIÑO** | 60.78 | 39.8 | 74.2 | #11 | #12 | 🟡 Media | Baja |
| `10` | **ENGATIVÁ** | 59.83 | 29.2 | 83.0 | #13 | #13 | 🟡 Media | Baja |
| `16` | **PUENTE ARANDA** | 55.14 | 28.0 | 78.8 | #14 | #14 | 🟡 Media | Baja |
| `20` | **SUMAPAZ** | 54.01 | 21.2 | 83.2 | #15 | #15 | 🟡 Media | Baja |
| `13` | **TEUSAQUILLO** | 52.75 | 30.2 | 74.8 | #16 | #16 | 🟢 Baja | Baja |
| `02` | **CHAPINERO** | 51.85 | 25.0 | 76.2 | #17 | #17 | 🟢 Baja | Baja |
| `17` | **LA CANDELARIA** | 51.59 | 25.2 | 75.5 | #18 | #18 | 🟢 Baja | Baja |
| `14` | **LOS MÁRTIRES** | 50.05 | 26.2 | 71.2 | #19 | #19 | 🟢 Baja | Baja |
| `12` | **BARRIOS UNIDOS** | 43.71 | 23.4 | 64.0 | #20 | #20 | 🟢 Baja | Baja |

---

## 6. Protocolo de Semaforización y Alertas Tempranas

Para operatividad en el sector público, el sistema clasifica las localidades en 4 niveles de alerta:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        PROTOCOLO DE ALERTAS TEMPRANAS SIPTA                            │
├──────────────┬──────────────────┬───────────────────────┬──────────────────────────────┤
│ NIVEL ALERTA │ RANGO IPT        │ COLOR SEMÁFORO        │ ACCIÓN RECOMENDADA           │
├──────────────┼──────────────────┼───────────────────────┼──────────────────────────────┤
│ CRÍTICO      │ IPT >= 64.0      │ 🔴 Rojo (Prioridad 1) │ Asignación inmediata FDL /   │
│              │                  │                       │ Plan de Choque Equipamientos │
├──────────────┼──────────────────┼───────────────────────┼──────────────────────────────┤
│ MEDIO-ALTO   │ 60.0 <= IPT < 64 │ 🟠 Naranja            │ Monitoreo bimensual de obras │
│              │                  │                       │ y cobertura asistencial      │
├──────────────┼──────────────────┼───────────────────────┼──────────────────────────────┤
│ MEDIO        │ 53.0 <= IPT < 60 │ 🟡 Amarillo           │ Mantenimiento preventivo de  │
│              │                  │                       │ equipamientos urbanos        │
├──────────────┼──────────────────┼───────────────────────┼──────────────────────────────┤
│ CONTROLADO   │ IPT < 53.0       │ 🟢 Verde              │ Seguimiento anual de metas y │
│              │                  │                       │ optimización de servicios    │
└──────────────┴──────────────────┴───────────────────────┴──────────────────────────────┘
```

> [!IMPORTANT]
> **Recomendación Estratégica Distrital**: Las localidades de **Usme, Rafael Uribe Uribe, Suba, San Cristóbal y Ciudad Bolívar** requieren que al menos el **65% del presupuesto de inversión de los Fondos de Desarrollo Local (FDL)** para el periodo 2026-2029 sea focalizado en infraestructura en salud básica (CAPS) y dotación escolar.
