# 👥 Roles y Git Flow — Gobernanza y Flujo de Colaboración
### **Estructura del Equipo, Flujo de Ramas y Estándares de Ingeniería**
> **Fase PDCO**: OPERATIONS | **Estándares**: SWEBOK v3 (Software Engineering Management) / Conventional Commits  
> **Versión**: 2.0 | **Fecha**: 2026-08-25

---

## 1. Equipo de Trabajo y Matriz RACI

El proyecto SIPTA cuenta con un equipo multidisciplinario con roles y responsabilidades formalmente definidos:

```mermaid
graph TD
    subgraph EQUIPO["Estructura Organizacional SIPTA"]
        A["Adan Sánchez<br><b>Scrum Master & Lead Data Engineer</b>"]
        B["Yesid Bello<br><b>Data Scientist & Territorial Analyst</b>"]
        C["Sofía Hidalgo<br><b>Tech Lead & BI Developer</b>"]
    end

    A --- B
    B --- C
    C --- A

    style A fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    style B fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;
    style C fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
```

### Matriz RACI por Componente del Proyecto

* **R** (*Responsible*): Quien ejecuta la tarea.
* **A** (*Accountable*): Quien aprueba y responde por el resultado final.
* **C** (*Consulted*): Quien provee insumos y retroalimentación técnica.
* **I** (*Informed*): Quien es notificado del avance.

| Componente / Actividad | Adan Sánchez | Yesid Bello | Sofía Hidalgo |
|---|:---:|:---:|:---:|
| **Arquitectura de Pipeline y Repositorio** | **A / R** | C | C |
| **Ingesta de Datos y Limpieza Canónica** | **A / R** | C | R |
| **Validación de Calidad ISO 25010** | **A** | C | **R** |
| **Formulación Matemática del IPT** | C | **A / R** | C |
| **Modelado de Sensibilidad y Bootstrap** | I | **A / R** | C |
| **Auditoría Estadística (VIF / Moran's I)** | C | **A / R** | I |
| **Desarrollo Dashboard Web GIS Leaflet** | C | C | **A / R** |
| **Fichas Técnicas y Reportes por Dominio** | R | R | **A / R** |
| **Gestión Git Flow, Releases y CI/CD** | **A / R** | I | I |

---

## 2. Estrategia de Ramas Git Flow

El repositorio opera bajo un modelo **Git Flow** adaptado a ciencia de datos e ingeniería de software:

```mermaid
gitGraph
    commit id: "Initial Commit" tag: "v0.1.0"
    branch develop
    checkout develop
    commit id: "Setup Pipeline"
    branch feature/etl-ingestion
    checkout feature/etl-ingestion
    commit id: "feat: Ingestion Readers"
    commit id: "test: Ingest tests"
    checkout develop
    merge feature/etl-ingestion
    branch feature/etl-validation_integration
    checkout feature/etl-validation_integration
    commit id: "feat: ISO 25010 Validation"
    commit id: "feat: Canonical 20 Loc Mapper"
    checkout develop
    merge feature/etl-validation_integration
    branch feature/feature-territorial-index
    checkout feature/feature-territorial-index
    commit id: "feat: IPT Composite Model"
    commit id: "feat: Bootstrap 95% CI"
    checkout develop
    merge feature/feature-territorial-index
    checkout main
    merge develop tag: "v2.0.0-final"
```

### Descripción de Ramas Principales y de Trabajo:

* 🟢 **`main`**: Rama de producción y entregables oficiales. Solo recibe merges validados desde `develop` o ramas `hotfix/`. Todo commit en `main` cuenta con un tag de versión semántica (ej. `v2.0.0`).
* 🟡 **`develop`**: Rama troncal de integración continua. Concentra los desarrollos probados antes de su congelamiento y auditoría final.
* 🔵 **Ramas Feature / Sprint**:
  - `etl-ingestion`: Ingesta de 25 datasets, lectores polimórficos y manifiestos.
  - `etl-validation_integration`: Validación ISO 25010, homologación canónica de 20 localidades y matriz maestra.
  - `feature-territorial-index`: Modelado matemático del IPT, 5 escenarios y análisis de robustez.
  - `feature/dashboard-gis`: Visualización geoespacial interactiva en Leaflet.js y Chart.js.
* 🔴 **`hotfix/`**: Correcciones críticas urgentes sobre producción.

---

## 3. Convención de Commits (Conventional Commits)

Todos los commits deben seguir la especificación formal:

```
<tipo>(<alcance opcional>): <descripción concisa en imperativo>
```

### Tipos Permitidos:
* `feat`: Nueva funcionalidad o módulo analítico (ej. `feat(modeling): implement non-compensatory geometric IPT aggregation`).
* `fix`: Corrección de un bug o error de cálculo (ej. `fix(cleaning): resolve encoding issues in locality names`).
* `docs`: Modificaciones exclusivas de documentación (ej. `docs(requirements): update data dictionary with EAAB domain`).
* `test`: Adición o refactorización de pruebas unitarias (ej. `test(validation): add AAA test cases for VIF threshold`).
* `refactor`: Refactorización de código sin alterar funcionalidad externa (ej. `refactor(spatial): optimize spatial join performance`).
* `perf`: Mejoras sustanciales en rendimiento de procesamiento.
* `chore`: Mantenimiento de configuración, dependencias o herramientas CI/CD.

---

## 4. Política de Pull Requests (PR) y Code Review

Antes de fusionar cualquier rama hacia `develop` o `main`, se exige el cumplimiento de la siguiente lista de verificación:

```markdown
### Checklist para Aprobación de Pull Request:
- [ ] **Tests Unitarios**: 100% de las pruebas automatizadas pasando (pytest).
- [ ] **Estilo de Código**: Cumplimiento estricto de PEP 8 (Black / Flake8).
- [ ] **Tipado Estático**: Type Hints completos en firmas de funciones y métodos.
- [ ] **Documentación Actualizada**: Docstrings Google Style presentes y Markdown en docs/ sincronizado.
- [ ] **Trazabilidad**: PR vinculado al Issue de GitHub correspondiente (ej. `Closes #12`).
- [ ] **Revisión por Pares**: Aprobación de al menos un revisor técnico del equipo.
```

---

> [!TIP]
> Para verificar el estado de las ramas locales y remotas:
> ```bash
> git status
> git branch -a
> ```
