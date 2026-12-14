# OpenL Tablets: Arquitectura de un motor de reglas de negocio

> Laboratorio práctico para **desarrolladores en camino a ser arquitectos**.
> Usamos [OpenL Tablets](https://github.com/openl-tablets/openl-tablets) (motor de reglas de negocio open source) como caso de estudio para practicar cómo se piensa, se documenta y se decide una arquitectura.

---

## Tabla de contenido

1. [¿Por qué este repositorio?](#1-por-qué-este-repositorio)
2. [El problema de negocio: reglas que cambian más rápido que el código](#2-el-problema-de-negocio-reglas-que-cambian-más-rápido-que-el-código)
3. [Arquitectura de referencia de OpenL Tablets](#3-arquitectura-de-referencia-de-openl-tablets)
4. [Estado actual del repositorio (as-is)](#4-estado-actual-del-repositorio-as-is)
5. [Diagnóstico arquitectónico](#5-diagnóstico-arquitectónico)
6. [Arquitectura objetivo (to-be)](#6-arquitectura-objetivo-to-be)
7. [Atributos de calidad y requisitos significativos (ASR)](#7-atributos-de-calidad-y-requisitos-significativos-asr)
8. [Registro de decisiones (ADR)](#8-registro-de-decisiones-adr)
9. [Trade-offs: ¿cuándo SÍ y cuándo NO un motor de reglas?](#9-trade-offs-cuándo-sí-y-cuándo-no-un-motor-de-reglas)
10. [Ruta de aprendizaje y ejercicios](#10-ruta-de-aprendizaje-y-ejercicios)
11. [Estructura del repositorio](#11-estructura-del-repositorio)
12. [Cómo ejecutarlo](#12-cómo-ejecutarlo)
13. [Roadmap](#13-roadmap)

---

## 1. ¿Por qué este repositorio?

Pasar de desarrollador a arquitecto no consiste en aprender más frameworks. Consiste en **cambiar de preguntas**:

| Un desarrollador pregunta... | Un arquitecto pregunta... |
|---|---|
| ¿Cómo implemento esta regla? | ¿Quién debe poder cambiar esta regla, y con qué frecuencia? |
| ¿Qué librería uso? | ¿Qué atributo de calidad estoy optimizando y cuál estoy sacrificando? |
| ¿Funciona en mi máquina? | ¿Cómo se despliega, se versiona, se audita y se revierte? |
| ¿Está bien el código? | ¿Está bien documentada la *decisión*, para quien venga después? |

Este repositorio es honesto a propósito: muestra **un primer intento real** de montar OpenL en Docker, **lo diagnostica** como lo haría un arquitecto y propone **una arquitectura objetivo** con sus decisiones justificadas. Los errores del estado actual se conservan porque son material de aprendizaje.

---

## 2. El problema de negocio: reglas que cambian más rápido que el código

Imagina una aseguradora, un banco o un e-commerce. Tienen reglas como:

- "Si el monto es menor a 1.000, la tasa es 0,5 %".
- "Si el cliente es premium y lleva más de 3 años, aplica 10 % de descuento".

Estas reglas:

- **Pertenecen al negocio**, no a TI.
- **Cambian con frecuencia** (regulación, campañas, mercado).
- **Necesitan auditoría**: ¿qué regla se aplicó, en qué versión, cuándo?

Si viven como `if/else` dentro del código, cada cambio exige pasar por el ciclo completo de desarrollo, pruebas y despliegue. El costo del cambio es alto y el negocio depende de TI para algo que entiende mejor que TI.

**Patrón arquitectónico**: *externalizar las reglas de negocio* en un **BRMS** (Business Rules Management System). OpenL Tablets lo resuelve con un enfoque particular: **las reglas se escriben como tablas en Excel**, un formato que el negocio ya domina.

---

## 3. Arquitectura de referencia de OpenL Tablets

Antes de diseñar hay que entender el producto. OpenL Tablets **no es un único servicio**: tiene componentes separados según el momento del ciclo de vida de la regla (diseño o ejecución).

### 3.1 Diagrama de contexto (C4 - Nivel 1)

```mermaid
flowchart LR
    BA["👤 Analista de negocio<br/>(escribe y prueba reglas)"]
    DEV["👤 Desarrollador<br/>(integra sistemas)"]
    SYS["🖥️ Sistemas consumidores<br/>(core bancario, e-commerce, CRM)"]

    OPENL[["OpenL Tablets<br/>Sistema de gestión de reglas"]]

    BA -- "Edita reglas en Excel / WebStudio" --> OPENL
    DEV -- "Configura despliegues y contratos" --> OPENL
    SYS -- "Invoca reglas vía REST (JSON)" --> OPENL
```

### 3.2 Diagrama de contenedores (C4 - Nivel 2)

```mermaid
flowchart TB
    subgraph DESIGN["⏱️ Tiempo de diseño"]
        WS["OpenL WebStudio<br/>(app web Java)<br/>Editar, probar, versionar"]
        DREPO[("Design Repository<br/>Git / JDBC / FS<br/>reglas en edición")]
    end

    subgraph RUNTIME["⚡ Tiempo de ejecución"]
        PREPO[("Production / Deployment<br/>Repository<br/>reglas aprobadas")]
        RS["OpenL Rule Services<br/>(app web Java)<br/>Publica reglas como REST"]
    end

    CLIENT["Sistemas consumidores"]

    WS -- "guarda versiones" --> DREPO
    WS -- "despliega (deploy)" --> PREPO
    RS -- "lee y carga proyectos" --> PREPO
    CLIENT -- "HTTP / JSON" --> RS
```

**La idea clave que debe interiorizar un arquitecto:** WebStudio y Rule Services **no se hablan directamente**. Se desacoplan a través de un **repositorio de despliegue**. Esto permite:

- Escalar el runtime (Rule Services) de forma independiente al editor.
- Que una caída de WebStudio **no afecte** a producción.
- Tener un punto único de versionado y auditoría de lo que está en producción.

### 3.3 Flujo de vida de una regla

```mermaid
sequenceDiagram
    actor BA as Analista
    participant WS as WebStudio
    participant DR as Design Repo
    participant PR as Production Repo
    participant RS as Rule Services
    participant C as Sistema cliente

    BA->>WS: Edita tabla de decisión (Excel)
    WS->>WS: Compila y ejecuta tests de la tabla
    WS->>DR: Guarda nueva versión
    BA->>WS: Aprueba y despliega
    WS->>PR: Publica proyecto desplegable
    RS->>PR: Detecta cambio y recarga
    C->>RS: POST /PricingService/getRate {amount: 500}
    RS-->>C: 0.005
```

---

## 4. Estado actual del repositorio (as-is)

Lo que existe hoy, tal cual:

```mermaid
flowchart LR
    subgraph COMPOSE["docker-compose.yml (red openl-net)"]
        E["openl-engine<br/>:8080<br/>⚠️ sin Dockerfile"]
        W["openl-webstudio<br/>:8081<br/>WebStudio 5.22.1 en Tomcat 9"]
    end
    W -. "OPENL_ENGINE_URL<br/>⚠️ variable que OpenL no usa" .-> E

    X["openl/rules/PricingRules/pricing.xlsx<br/>openl/shared/conf/*.xml<br/>⚠️ no montados en ningún contenedor"]
```

| Componente | Qué hace realmente |
|---|---|
| `docker-compose.yml` | Define dos servicios en una red bridge: `openl-engine` (:8080) y `openl-webstudio` (:8081). |
| `docker/openl-webstudio/Dockerfile` | Descarga el WAR de WebStudio **5.22.1** desde Maven Central y lo despliega como `ROOT.war` en Tomcat 9 / JDK 17. No compila código. |
| `docker/openl-engine/` | Contiene **un clon completo** del repo oficial `openl-tablets` (6.0.0-SNAPSHOT), pero **no hay `Dockerfile`** en esa carpeta, que es el contexto de build del compose. |
| `openl/rules/PricingRules/pricing.xlsx` | Un borrador de tabla de decisión `getRate`: si `amount < 1000` entonces `rate = 0.005`. |
| `openl/rules/PricingRules/rules-deploy.xml` y `openl/shared/conf/rules-deploy.xml` | Intentos de exponer el proyecto como `PricingService`. |
| `openl/shared/{repository,logs,temp}` | Carpetas vacías pensadas como volúmenes persistentes. |

---

## 5. Diagnóstico arquitectónico

Este es el ejercicio central del repositorio: **leer una solución existente y encontrar sus brechas**. Cada hallazgo indica qué atributo de calidad afecta.

| # | Hallazgo | Impacto | Atributo afectado |
|---|---|---|---|
| H1 | `docker/openl-engine` no tiene `Dockerfile`; `docker-compose build` falla. | El sistema no arranca. | Desplegabilidad |
| H2 | El "motor" se modela como un servicio que WebStudio consume vía `OPENL_ENGINE_URL`. OpenL no funciona así: WebStudio y Rule Services se desacoplan por un **repositorio**, no por HTTP. | El modelo mental es incorrecto, así que cualquier evolución también lo será. | Integridad conceptual |
| H3 | Las reglas (`pricing.xlsx`) y la configuración no se montan en ningún contenedor. | Las reglas nunca llegan al runtime. | Funcionalidad |
| H4 | No hay volúmenes: todo el estado de WebStudio vive dentro del contenedor. | Se pierde el trabajo al recrear el contenedor. | Durabilidad / Recuperabilidad |
| H5 | WebStudio 5.22.1 frente al código fuente 6.0.0-SNAPSHOT del clon. | Versiones incompatibles; un SNAPSHOT no es apto para un entorno estable. | Mantenibilidad / Seguridad |
| H6 | Se vendoriza todo el repo oficial (~16 MB) cuando existen imágenes oficiales (`openltablets/webstudio`, `openltablets/ws`). | Builds lentos, más superficie de ataque, más que mantener. | Mantenibilidad / Costo |
| H7 | `rules-deploy.xml` usa etiquetas inexistentes (`<service>`, `<name>`, `<publish>`, `<interface>`). El formato real usa `<serviceName>`, `<publishers>`, etc. Además hay dos archivos contradictorios. | El servicio no se publica como se espera. | Corrección / Configurabilidad |
| H8 | La tabla en `pricing.xlsx` no tiene el encabezado con firma que OpenL espera (p. ej. `Rules Double getRate(Double amount)`). | OpenL no la reconoce como regla. | Corrección |
| H9 | Sin healthchecks, límites de recursos, autenticación ni observabilidad. | No apto más allá de una demo local. | Operabilidad / Seguridad |

> 💡 **Lección para arquitectos:** H2 es el hallazgo más importante, aunque no sea el que hace fallar el build. Un error de build se corrige en minutos. **Un modelo mental equivocado del sistema** contamina cada decisión posterior. Antes de dibujar cajas, lee la documentación del producto.

### Ejemplo de corrección (H7)

```xml
<!-- openl/rules/PricingRules/rules-deploy.xml -->
<rules-deploy>
    <serviceName>PricingService</serviceName>
    <isProvideRuntimeContext>false</isProvideRuntimeContext>
    <publishers>
        <publisher>RESTFUL</publisher>
    </publishers>
</rules-deploy>
```

---

## 6. Arquitectura objetivo (to-be)

```mermaid
flowchart TB
    subgraph host["Docker Compose - entorno local de laboratorio"]
        direction TB
        WS["webstudio<br/>imagen oficial openltablets/webstudio<br/>:8080"]
        RS["rule-services<br/>imagen oficial openltablets/ws<br/>:8081"]
        DB[("postgres<br/>design + production repository")]
        VOL[["volumen: openl-home"]]
    end

    RULES["./openl/rules/<br/>proyectos Excel versionados en Git"]

    RULES -- "import inicial" --> WS
    WS --> VOL
    WS -- "design repo" --> DB
    WS -- "deploy" --> DB
    RS -- "production repo" --> DB
    CLIENT["curl / Postman / sistema cliente"] -- "REST" --> RS
```

Principios del diseño objetivo:

1. **Separar diseño y ejecución** en contenedores distintos, como lo plantea el producto.
2. **Desacoplar por repositorio compartido** (PostgreSQL), no por llamadas HTTP entre servicios.
3. **Imágenes oficiales con versión fija** (nunca `latest` ni `SNAPSHOT`).
4. **Estado fuera del contenedor**: volúmenes y base de datos.
5. **Reglas como código**: los `.xlsx` versionados en Git, con revisión por pull request.

---

## 7. Atributos de calidad y requisitos significativos (ASR)

Un arquitecto prioriza. No todos los atributos importan igual en todos los contextos.

| Prioridad | Atributo | Escenario medible (estímulo → respuesta) |
|---|---|---|
| 🔴 Alta | **Modificabilidad** | Un analista cambia una tasa en Excel y la ve en producción en **< 15 min sin intervención de desarrollo**. |
| 🔴 Alta | **Auditabilidad** | Ante un reclamo, se puede saber **qué versión exacta de la regla** calculó un resultado. |
| 🟠 Media | **Disponibilidad** | Si WebStudio cae, Rule Services **sigue respondiendo** con la última versión desplegada. |
| 🟠 Media | **Rendimiento** | p95 de una evaluación de regla **< 50 ms** con 100 peticiones concurrentes. |
| 🟡 Baja (lab) | **Seguridad** | Solo usuarios autenticados editan reglas; el runtime no expone la UI de edición. |

> Ejercicio: ¿qué cambia en esta tabla si el contexto fuera un banco regulado en lugar de un laboratorio local?

---

## 8. Registro de decisiones (ADR)

Las ADR (*Architecture Decision Records*) documentan **por qué** se tomó una decisión, no solo qué se hizo. Formato breve: Contexto → Decisión → Consecuencias.

### ADR-001: Externalizar reglas de precios en un BRMS
- **Contexto:** las reglas de precios cambian varias veces al mes y las define el área comercial.
- **Decisión:** usar OpenL Tablets con reglas en Excel.
- **Consecuencias:** ➕ autonomía del negocio y menor *lead time*. ➖ nueva pieza de infraestructura y la necesidad de gobernar quién publica.

### ADR-002: Usar imágenes oficiales en lugar de compilar desde el código fuente
- **Contexto:** el clon del repo oficial ocupa ~16 MB, su versión es SNAPSHOT y no aporta personalización.
- **Decisión:** usar `openltablets/webstudio` y `openltablets/ws` con un tag de versión estable.
- **Consecuencias:** ➕ builds en segundos y parches de seguridad del proveedor. ➖ menos control sobre el binario.

### ADR-003: Desacoplar WebStudio y Rule Services mediante un repositorio JDBC
- **Contexto:** se necesita que producción no dependa de la herramienta de edición.
- **Decisión:** usar PostgreSQL como *design* y *production repository*.
- **Consecuencias:** ➕ independencia operativa y punto de auditoría. ➖ hay que operar una base de datos.

> Propuesta: mover cada ADR a `docs/adr/NNN-titulo.md` a medida que el repositorio crezca.

---

## 9. Trade-offs: ¿cuándo SÍ y cuándo NO un motor de reglas?

| ✅ Úsalo cuando... | ❌ Evítalo cuando... |
|---|---|
| Las reglas cambian con más frecuencia que el código. | Las reglas son pocas y estables. |
| El negocio debe ser dueño de las reglas. | Solo los desarrolladores tocarán las reglas. |
| Necesitas auditoría y versionado de decisiones. | La lógica es algorítmica, no declarativa (por ejemplo, optimización). |
| Hay muchas variantes por país, producto o canal. | La latencia extrema (< 1 ms) es crítica y no toleras un salto de red. |

**Alternativas a evaluar:** Drools (reglas en DRL), Camunda DMN (tablas de decisión estándar), *feature flags* o configuración en base de datos para casos simples, o código bien modularizado con el patrón *Strategy*.

> La respuesta correcta de un arquitecto casi siempre empieza por *"depende de..."* y continúa con **los criterios concretos de los que depende**.

---

## 10. Ruta de aprendizaje y ejercicios

| Nivel | Ejercicio | Habilidad de arquitecto |
|---|---|---|
| 1 | Lee la sección 4 y, sin mirar la 5, escribe tus propios hallazgos. | Análisis de soluciones existentes |
| 2 | Corrige H1, H3, H7 y H8 hasta que `getRate` responda vía REST. | Del diagnóstico a la acción |
| 3 | Implementa la arquitectura to-be (sección 6) con PostgreSQL. | Diseño de despliegue |
| 4 | Redacta una ADR nueva: ¿Git o JDBC como repositorio de diseño? | Toma y documentación de decisiones |
| 5 | Mide el escenario de rendimiento de la sección 7 con k6 o JMeter. | Validación de atributos de calidad |
| 6 | Diseña cómo pasar de laboratorio a producción: HA, seguridad, CI/CD de reglas. | Arquitectura de evolución |

---

## 11. Estructura del repositorio

```
.
├── README.md                     ← este documento
├── docker-compose.yml            ← orquestación actual (as-is)
├── docker/
│   ├── openl-engine/
│   │   └── openl-tablets/        ← clon del repo oficial (referencia; ver ADR-002)
│   └── openl-webstudio/
│       └── Dockerfile            ← WebStudio 5.22.1 sobre Tomcat 9
└── openl/
    ├── rules/
    │   └── PricingRules/         ← proyecto de reglas de ejemplo
    │       ├── pricing.xlsx
    │       └── rules-deploy.xml
    └── shared/                   ← volúmenes previstos (conf, logs, repository, temp)
```

> El clon `docker/openl-engine/openl-tablets/` es material de referencia. La documentación oficial está en su carpeta `Docs/`. Se recomienda **no versionarlo** en este repositorio: añádelo a `.gitignore` o reemplázalo por un enlace o un submódulo.

---

## 12. Cómo ejecutarlo

### Estado actual (solo WebStudio)

Mientras se corrige H1, levanta únicamente WebStudio:

```bash
docker compose build openl-webstudio
docker compose up openl-webstudio
```

Abre <http://localhost:8081>.

### Requisitos
- Docker y Docker Compose v2
- ~2 GB de RAM libres

---

## 13. Roadmap

- [ ] Corregir `rules-deploy.xml` y la tabla de `pricing.xlsx` (H7, H8)
- [ ] Reemplazar el compose por la arquitectura to-be con imágenes oficiales (ADR-002, ADR-003)
- [ ] Agregar volúmenes persistentes y healthchecks (H4, H9)
- [ ] Mover las ADR a `docs/adr/`
- [ ] Añadir colección de Postman o scripts `curl` para probar `PricingService`
- [ ] Pipeline de CI que valide las reglas en cada pull request
- [ ] Diagramas C4 nivel 3 (componentes internos de Rule Services)

---

## Recursos

- Repositorio oficial: <https://github.com/openl-tablets/openl-tablets>
- Documentación oficial: carpeta `Docs/` del repositorio oficial
- Modelo C4: <https://c4model.com>
- ADRs: <https://adr.github.io>
- *Software Architecture in Practice*, Bass, Clements y Kazman (atributos de calidad y ASR)
- *Fundamentals of Software Architecture*, Richards y Ford

---

## Licencia

Este repositorio es de **uso libre y gratuito** bajo la [licencia MIT](LICENSE): puedes usarlo, copiarlo, modificarlo y compartirlo, incluso con fines comerciales, siempre que mantengas el aviso de autoría.

OpenL Tablets es un proyecto independiente con su propia licencia; consulta su [repositorio oficial](https://github.com/openl-tablets/openl-tablets).

---

*¿Eres desarrollador y estás dando el salto a arquitectura? Abre un issue con tus hallazgos del ejercicio de nivel 1. Comparar diagnósticos es una de las mejores formas de aprender.*
