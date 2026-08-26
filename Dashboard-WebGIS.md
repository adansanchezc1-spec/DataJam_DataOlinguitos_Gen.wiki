# 🗺️ Dashboard WebGIS — Visualización Geoespacial Interactiva
### **Arquitectura del Visor Cartográfico, Clasificaciones y Radares Multidimensionales**
> **Fase PDCO**: DEVELOPMENT → OPERATIONS | **Estándares**: RFC 7946 (GeoJSON) / W3C / ISO/IEC 25010  
> **Versión**: 2.0 | **Fecha**: 2026-08-25

---

## 1. Visión General del Sistema de Visualización

El visor interactivo de **SIPTA** (`reports/dashboard_geografico_sipta.html`) es una aplicación analítica **Web GIS Standalone** de alto rendimiento diseñada para la toma de decisiones basada en evidencia territorial. 

La solución funciona directamente en cualquier navegador web moderno sin requerir instalación de servidores, licencias de software GIS comercial (ArcGIS) ni conectividad permanente a bases de datos remotas.

```mermaid
graph TD
    subgraph CAPAS_DATOS["Capas de Datos Geoespaciales"]
        GEOJSON["sipta_localidades_multidominio.geojson<br>(RFC 7946 - 20 Polígonos Curados)"]
        CSV["master_indicadores_territoriales.csv<br>(30+ Métricas y Ratios)"]
    end

    subgraph MOTOR_VIZ["Motor Frontend Autónomo"]
        LEAFLET["Leaflet.js<br>(Mapas Temáticos & Choropleth)"]
        CHART["Chart.js<br>(Radares & Barras de Ranking)"]
        JENKS["Algoritmo Fisher-Jenks<br>(Quiebres Naturales Cartográficos)"]
    end

    subgraph INTERFAZ["Experiencia de Usuario (UI/UX)"]
        UI1["Selector Dinámico de 13 Dominios"]
        UI2["Tooltips con IC 95% Bootstrap"]
        UI3["Tabla de Ranking con Filtros"]
        UI4["Radar Comparativo Multidimensional"]
    end

    CAPAS_DATOS --> MOTOR_VIZ
    MOTOR_VIZ --> INTERFAZ
```

---

## 2. Características y Capacidades Técnicas

### 🎨 1. Clasificación Cartográfica Rigurosa
A diferencia de los visores convencionales con rangos arbitrarios o estáticos, el Dashboard de SIPTA permite alternar dinámicamente entre dos métodos cartográficos científicos:
* **Quiebres Naturales de Fisher-Jenks**: Minimiza la varianza intra-clase y maximiza la varianza inter-clase, identificando agrupaciones territoriales naturales en la distribución del IPT.
* **Cuantiles (Quintiles)**: Asigna un número igual de localidades (4 por estrato) para identificar de forma balanceada las brechas relativas.

### 🧭 2. Radares Comparativos Multidimensionales (Chart.js)
Al hacer clic en cualquier localidad sobre el mapa, el panel lateral despliega un gráfico de radar en tiempo real que compara el perfil de la localidad seleccionada frente al **Promedio Distrital de Bogotá** en las 7 dimensiones clave:
* 🎓 Educación (`EDU-001`)
* 🏥 Salud (`SAL-001`)
* 🚌 Movilidad (`MOV-001`)
* 🌳 Ambiente (`AMB-001`)
* 🏗️ Infraestructura (`INF-001`)
* 🤝 Vulnerabilidad Social (`VUL-001`)
* 👮 Seguridad (`SEG-001`)

### 🔍 3. Rigor Estadístico en Tooltips
Cada localidad presenta un tooltip flotante con:
* Puntaje del IPT Base.
* Rango del Intervalo de Confianza al 95% ($\text{IC}_{95\%}$).
* Ranking de Consenso Distrital (del #1 al #20).
* Semáforo de alerta temprana (Crítico, Medio-Alto, Medio, Controlado).

---

## 3. Instrucciones de Uso y Apertura

Para visualizar el Dashboard interactivo:

1. Navegue al directorio de reportes del proyecto:
   ```
   DataJam_DataOlinguitos_Gen/reports/dashboard_geografico_sipta.html
   ```
2. Abra el archivo `dashboard_geografico_sipta.html` haciendo doble clic o arrastrándolo a su navegador web preferido (Google Chrome, Mozilla Firefox, Microsoft Edge, Safari).
3. Seleccione la dimensión o indicador que desea mapear en el menú desplegable superior.
4. Interactúe con el mapa pasando el cursor o haciendo clic sobre las localidades para explorar los perfiles detallados.

---

> [!TIP]
> La capa espacial curada en formato GeoJSON estándar puede ser importada directamente en herramientas GIS de escritorio como **QGIS** o **ArcGIS Pro** desde:
> [`data/curated/sipta_localidades_multidominio.geojson`](file:///C:/Users/ADAN/DataJam_DataOlinguitos_Gen/data/curated/sipta_localidades_multidominio.geojson)
