<div align = "center">
 <h1>Universidad Peruana de Ciencias Aplicadas</h1>
 <img style="height: 200px" src=https://upload.wikimedia.org/wikipedia/commons/f/fc/UPC_logo_transparente.png?    utm_source=es.wikipedia.org&utm_campaign=index&utm_content=original>
  
  <h2>Facultad de Ingeniería</h2>
  <h2>Carrera: Ingeniería de Software</h2>
  <h2>Ciclo: 2026-20</h2>
<br>
  <h2>Curso: 1ASI0729 Desarrollo de Aplicaciones Open Source</h2>
  <h2>NRC: 7769</h2>
  <h2>Profesor: Hugo Allan Mori Paiva</h2>
<br>
 <h1>Informe de Trabajo Final</h1>
  <h2>Startup: Telemtrix</h2>
  <h2>Producto: Motus</h2>
<br>
  <h2>Integrantes</h2>
<ul style="list-style: none;">
  <li><h3>u20241g014 Echevarria Lizana Santiago Israel</h3></li>
  <li><h3>u20241g197 Ysidro Llashag Valeria Milagros</h3></li>
  <li><h3>u202523271 Mejia Poma Patricia Valeria</h3></li>
  <li><h3>u20241g402 Segura Guerra Alison Ariana</h3></li>
  <li><h3>u202312343 Mendoza Vergara Alejandro Franklin</h3></li>
</ul>
<br>
   <h3>Octubre 2026</h3>
</div>

## Registro de Versiones del Informe

| Versión | Fecha      | Autor               | Descripción de modificación                                     |
|---------|------------|----------------------|-----------------------------------------------------------------|
| 1.0.1     | 08/09/2026 | Santiago Israel Echevarria Lizana        | Desarrollo los user persona, diagrama de clases, diagrama de base datos, wireframes, mockups, landing page. |
| 1.0.2     | 10/09/2026 | Alison Ariana Segura Guerra | Desarrollo del Capítulo 3|
| 1.0.3     | 10/09/2026 | Patricia Valeria Mejia Poma | Definio historias de usuario, además se elaboró un mapa de impacto para relacionar los objetivos del negocio con los usuarios y las funcionalidades del sistema. |
| 1.0.4     | 10/09/2026 | Valeria Milagros Ysidro Llashag | Desarrollo el User Task Matrix, los User Journey Maps, los Style Guidelines, la Information Architecture y los Landing Page Wireframes y Mock-ups.   |
| 1.0.5     | 11/09/2026 | Alejandro Franklin, Mendoza Vergara | Desarrollo del Capítulo 5  |
| 1.1.0     | 09/10/2026 | Santiago Israel Echevarria Lizana | Desarrollo de la primera versión del Frontend Web Application de Motus, organizada por bounded contexts. |
| 1.1.1     | 09/10/2026 | Patricia Valeria Mejia Poma | Publicación del Frontend Web Application en el repositorio, configuración del Mock API y del despliegue automático con GitHub Actions. |
| 1.1.2     | 09/10/2026 | Valeria Milagros Ysidro Llashag | Nueva versión del Landing Page: traducción al inglés y al español, validación del formulario de contacto, navegación móvil, términos y condiciones y enlace a la aplicación web. Corrección del formato del informe. |
| 1.1.3     | 09/10/2026 | Alejandro Franklin Mendoza Vergara | Evidencias con imágenes del Sprint 1 y documentación del Sprint 2 en el Capítulo V. |
| 1.1.4     | 09/10/2026 | Alison Ariana Segura Guerra | Revisión del informe y elaboración de la presentación de la entrega TB1. |
| 1.1.5     | 15/11/2026 | Santiago Israel Echevarria Lizana | Desarrollo del informe Sprint 3, Desarrollo del BackEnd Primera versión|
| 1.1.6     | 02/12/2026 | Santiago Israel Echevarria Lizana | Desarrollo de la segunda versión del Backend de Motus (autenticación JWT por roles, ciclo de vida de las incidencias y telemetría) y del informe Sprint 4: planificación, backlog, evidencias de desarrollo, despliegue y colaboración. |
| 1.1.7     | 02/12/2026 | Valeria Milagros Ysidro Llashag | Desarrollo del reporte del TB2 y verificación del bounded context vehicleoperations. |
| 1.1.8     | 02/12/2026 | Patricia Valeria Mejia Poma | Verificación del bounded context fleetmanagement. |
| 1.1.9     | 02/12/2026 | Alison Ariana Segura Guerra | Verificación del bounded context incidentmanagement. |
| 1.1.10    | 02/12/2026 | Alejandro Franklin Mendoza Vergara | Verificación del bounded context maintenancemanagement. |

## Project Report Collaboration Insights

- Url de la Organización: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix
- Url del Repositorio del reporte: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-1ASI0729-2620-7769-report 
- Url del repositorio del Landing Page: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/telemtrix-landing-page
- Url del repositorio del Frontend Web Application: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-FrontEnd-2.0
- Url del Landing Page desplegado: https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/telemtrix-landing-page/
- Url del Frontend Web Application desplegado: https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/Telemtrix-FrontEnd/
- Url del Backend: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/telemtrix-backend--2.0

El informe se elabora de forma colaborativa en el repositorio del reporte, aplicando GitFlow y Conventional Commits. La siguiente imagen muestra la participación de los integrantes en dicho repositorio.

![Reporte](images/reporte/participacion.jpeg)


## Contenido

- [Student Outcome](#student-outcome)
- [Capítulo I: Introducción](#capítulo-i-introducción)
  - [1.1. Startup Profile](#11-startup-profile)
    - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
    - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
  - [1.2. Solution Profile](#12-solution-profile)
    - [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
    - [1.2.2. Lean UX Process](#122-lean-ux-process)
      - [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
      - [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
      - [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
      - [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
  - [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
  - [2.1. Competidores](#21-competidores)
    - [2.1.1. Análisis competitivo](#211-análisis-competitivo)
    - [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
  - [2.2. Entrevistas](#22-entrevistas)
    - [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
    - [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
    - [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
  - [2.3. Needfinding](#23-needfinding)
    - [2.3.1. User Personas](#231-user-personas)
    - [2.3.2. User Task Matrix](#232-user-task-matrix)
    - [2.3.3. User Journey Mapping](#233-user-journey-mapping)
    - [2.3.4. Empathy Mapping](#234-empathy-mapping)
  - [2.4. Big Picture Event Storming](#24-big-picture-event-storming)
  - [2.5. Ubiquitous Language](#25-ubiquitous-language)
- [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
  - [3.1. User Stories](#31-user-stories)
  - [3.2. Impact Mapping](#32-impact-mapping)
  - [3.3. Product Backlog](#33-product-backlog)
- [Capítulo IV: Product Design](#capítulo-iv-product-design)
  - [4.1. Style Guidelines](#41-style-guidelines)
    - [4.1.1. General Style Guidelines](#411-general-style-guidelines)
    - [4.1.2. Web Style Guidelines](#412-web-style-guidelines)
  - [4.2. Information Architecture](#42-information-architecture)
    - [4.2.1. Organization Systems](#421-organization-systems)
    - [4.2.2. Labeling Systems](#422-labeling-systems)
    - [4.2.3. SEO Tags and Meta Tags](#423-seo-tags-and-meta-tags)
    - [4.2.4. Searching Systems](#424-searching-systems)
    - [4.2.5. Navigation Systems](#425-navigation-systems)
  - [4.3. Landing Page UI Design](#43-landing-page-ui-design)
    - [4.3.1. Landing Page Wireframe](#431-landing-page-wireframe)
    - [4.3.2. Landing Page Mock-up](#432-landing-page-mock-up)
  - [4.4. Web Applications UX/UI Design](#44-web-applications-uxui-design)
    - [4.4.1. Web Applications Wireframes](#441-web-applications-wireframes)
    - [4.4.2. Web Applications Wireflow Diagrams](#442-web-applications-wireflow-diagrams)
    - [4.4.3. Web Applications Mock-ups](#443-web-applications-mock-ups)
    - [4.4.4. Web Applications User Flow Diagrams](#444-web-applications-user-flow-diagrams)
  - [4.5. Web Applications Prototyping](#45-web-applications-prototyping)
  - [4.6. Domain-Driven Software Architecture](#46-domain-driven-software-architecture)
    - [4.6.2. Software Architecture Context Diagram](#462-software-architecture-context-diagram)
    - [4.6.3. Software Architecture Container Diagrams](#463-software-architecture-container-diagrams)
    - [4.6.4. Software Architecture Components Diagrams](#464-software-architecture-components-diagrams)
  - [4.7. Software Object-Oriented Design](#47-software-object-oriented-design)
    - [4.7.1. Class Diagrams](#471-class-diagrams)
  - [4.8. Database Design](#48-database-design)
    - [4.8.1. Database Diagram](#481-database-diagram)
- [Capítulo V: Product Implementation, Validation & Deployment](#capítulo-v-product-implementation-validation--deployment)
  - [5.1. Software Configuration Management](#51-software-configuration-management)
    - [5.1.1. Software Development Environment Configuration](#511-software-development-environment-configuration)
    - [5.1.2. Source Code Management](#512-source-code-management)
    - [5.1.3. Source Code Style Guide & Conventions](#513-source-code-style-guide--conventions)
    - [5.1.4. Software Deployment Configuration](#514-software-deployment-configuration)
  - [5.2. Landing Page, Services & Applications Implementation](#52-landing-page-services--applications-implementation)
    - [5.2.1. Sprint 1](#521-sprint-1)
      - [5.2.1.1. Sprint Planning 1](#5211-sprint-planning-1)
      - [5.2.1.2. Aspect Leaders and Collaborators](#5212-aspect-leaders-and-collaborators)
      - [5.2.1.3. Sprint Backlog 1](#5213-sprint-backlog-1)
      - [5.2.1.4. Development Evidence for Sprint Review](#5214-development-evidence-for-sprint-review)
      - [5.2.1.5. Execution Evidence for Sprint Review](#5215-execution-evidence-for-sprint-review)
      - [5.2.1.6. Services Documentation Evidence for Sprint Review](#5216-services-documentation-evidence-for-sprint-review)
      - [5.2.1.7. Software Deployment Evidence for Sprint Review](#5217-software-deployment-evidence-for-sprint-review)
      - [5.2.1.8. Team Collaboration Insights during Sprint](#5218-team-collaboration-insights-during-sprint)
    - [5.2.2. Sprint 2](#522-sprint-2)
      - [5.2.2.1. Sprint Planning 2](#5221-sprint-planning-2)
      - [5.2.2.2. Aspect Leaders and Collaborators](#5222-aspect-leaders-and-collaborators)
      - [5.2.2.3. Sprint Backlog 2](#5223-sprint-backlog-2)
      - [5.2.2.4. Development Evidence for Sprint Review](#5224-development-evidence-for-sprint-review)
      - [5.2.2.5. Execution Evidence for Sprint Review](#5225-execution-evidence-for-sprint-review)
      - [5.2.2.6. Services Documentation Evidence for Sprint Review](#5226-services-documentation-evidence-for-sprint-review)
      - [5.2.2.7. Software Deployment Evidence for Sprint Review](#5227-software-deployment-evidence-for-sprint-review)
      - [5.2.2.8. Team Collaboration Insights during Sprint](#5228-team-collaboration-insights-during-sprint)
- [Conclusiones](#conclusiones)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)


## Student Outcome 
 
El curso contribuye al cumplimiento del Student Outcome ABET: ABET – EAC - Student Outcome 3. 
En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 3. 
 
| Criterio Específico | Acciones realizadas | Conclusiones | 
|--------------|--------------|-------------| 
| Comunica oralmente con efectividad a diferentes rangos de audiencia. | **Santiago Israel Echevarria Lizana**<br></br>AV1: Expliqué oralmente ante mis compañeros los User Personas, Wireframes y Mockups que elaboré. Justifiqué las decisiones de diseño y respondí las consultas del equipo para que todos entendieran la propuesta visual y funcional del proyecto.<br></br>TB1: Presenté al equipo la primera versión de la aplicación web de Motus, explicando cómo ejecutarla y cómo está organizada por bounded contexts, para que mis compañeros pudieran revisarla y documentarla.<br></br>AV2: Expliqué oralmente al equipo el diseño e implementación del backend de Motus, detallando la arquitectura por bounded contexts, los endpoints principales de la API REST y el modelo de datos.<br></br>TB2: Expliqué al equipo la segunda versión del backend de Motus: la seguridad con JWT y roles, el ciclo de vida de las incidencias (el conductor reporta y el jefe de flota las atiende) y la telemetría con registro de lecturas y alertas, indicando cómo probarlos desde Swagger.<br><br>**Ysidro Llashag, Valeria Milagros**<br></br>AV1: Realicé una entrevista a un representante del segmento objetivo para conocer sus necesidades y problemas relacionados con la gestión y mantenimiento de vehículos. Asimismo, comuniqué al equipo los principales hallazgos obtenidos y expliqué cómo estos aportaron al User Journey Mapping y a las decisiones de diseño de la propuesta.<br></br>TB1: Expliqué al equipo los cambios de la nueva versión del Landing Page (traducción, validación del formulario y términos y condiciones) y coordiné con mis compañeros el enlace entre el Landing Page y la aplicación web desplegada.<br></br>TB2: Comuniqué al equipo los resultados de la verificación del bounded context vehicleoperations y coordiné con mis compañeros el contenido y la estructura del reporte del TB2.<br><br>**Mendoza Vergara, Alejandro Franklin**<br></br>AV1: Me comuniqué con mis compañeros para entender cada herramienta que usaremos para el trabajo de la aplicación web, además de cómo aportará en solucionar la problemática.<br></br>TB1: Coordiné con mis compañeros qué evidencias del Sprint 1 y del Sprint 2 debían incorporarse al capítulo V y les expliqué cómo quedó organizada la documentación de cada Sprint.<br></br>TB2: Expliqué al equipo los resultados de mi verificación del bounded context maintenancemanagement y las observaciones que encontré.<br><br>**Mejia Poma, Patricia Valeria**<br></br>AV1: Expliqué al equipo las historias de usuario, el impact mapping y el product backlog que elaboré, para acordar la prioridad de las funcionalidades del producto.<br></br>TB1: Comuniqué las decisiones arquitectónicas para la configuración base de la aplicación Angular y Angular Material, explicando al equipo el flujo de GitFlow y el uso del Mock API.<br></br>TB2: Expuse al equipo los resultados de mi verificación del bounded context fleetmanagement y las observaciones que encontré.<br><br>**Segura Guerra, Alison Ariana**<br></br>AV1: Realicé una entrevista al propietario de una empresa de transporte de carga ligera para conocer cómo gestiona el mantenimiento de su flota, y compartí con el equipo los hallazgos obtenidos.<br></br>TB1: Coordiné con el equipo el contenido de la presentación de la entrega TB1, acordando qué artefactos y avances del Sprint 2 debía exponer cada integrante.<br></br>TB2: Comuniqué al equipo los resultados de mi verificación del bounded context incidentmanagement y las observaciones que encontré. | Este informe permitió al equipo desarrollar habilidades de comunicación oral mediante reuniones constantes, exposiciones de avances y discusiones técnicas. Se concluyó que la comunicación efectiva entre los integrantes fue fundamental para coordinar tareas, resolver dudas y mantener una visión compartida del producto durante el AV1, TB1, AV2 y TB2. En el TB2, además, la comunicación oral permitió repartir la verificación de los bounded contexts entre los integrantes y compartir sus resultados, lo que ayudó a corregir y alinear la segunda versión del backend. |
| Comunica por escrito con efectividad a diferentes rangos de audiencia. | **Santiago Israel Echevarria Lizana**<br></br>AV1: Elaboré los User Personas, Wireframes y Mockups del proyecto. Dejé la estructura, los flujos y la propuesta visual para que mis compañeros pudieran revisarlos y usarlos como base en el desarrollo.<br></br>TB1: Desarrollé las vistas de la aplicación web de Motus y redacté los textos de la interfaz en inglés y en español mediante los archivos de internacionalización.<br></br>AV2: Documenté el diseño y la implementación del backend de Motus: la arquitectura por bounded contexts, el modelo de datos, la especificación de los endpoints de la API REST.<br></br>TB2: Documenté la segunda versión del backend de Motus en el informe (Sprint 4): sprint planning, backlog por bounded context, decisiones de diseño, documentación de los servicios y despliegue.<br><br>**Ysidro Llashag, Valeria Milagros**<br></br>AV1: Documenté los Style Guidelines y la Information Architecture de Motus, definiendo lineamientos visuales, organización, etiquetado, navegación y elementos SEO. Además, elaboré los Wireframes y Mock-ups del Landing Page, documentando la propuesta visual y la estructura de la información para facilitar su comprensión y posterior implementación por parte del equipo.<br></br>TB1: Redacté los textos del Landing Page en inglés y en español y la página de términos y condiciones, documenté mis cambios con Conventional Commits y pull requests, y actualicé en el informe la carátula, el registro de versiones y la documentación del Landing Page en el Sprint 2.<br></br>TB2: Redacté el reporte del TB2 y documenté los resultados de la verificación del bounded context vehicleoperations.<br><br>**Mendoza Vergara, Alejandro Franklin**<br></br>AV1: Para este AV1 realicé el software configuration management que conlleva parte como el code management y el deployment configuration, para que se sepa qué usamos en el proyecto.<br></br>TB1: Documenté en el capítulo V las evidencias del Sprint 1 con capturas y la sección del Sprint 2: planificación, backlog, commits, despliegue y colaboración del equipo.<br></br>TB2: Documenté por escrito los resultados de la verificación del bounded context maintenancemanagement.<br><br>**Mejia Poma, Patricia Valeria**<br></br>AV1: Redacté las historias de usuario con criterios de aceptación en formato Gherkin, el impact mapping y el product backlog, además de los artefactos de needfinding del capítulo II.<br></br>TB1: Redacté y estructuré los mensajes de los Conventional Commits para el repositorio Frontend, así como también colaboré en la redacción detallada del reporte para el Sprint 2 de la entrega TB1.<br></br>TB2: Documenté por escrito los resultados de la verificación del bounded context fleetmanagement.<br><br>**Segura Guerra, Alison Ariana**<br></br>AV1: Registré en el informe la entrevista que realicé, con su resumen, y colaboré en la redacción del capítulo III.<br></br>TB1: Revisé la redacción del informe y elaboré la presentación de la entrega TB1, resumiendo los avances del Sprint 2.<br></br>TB2: Documenté por escrito los resultados de la verificación del bounded context incidentmanagement. | A lo largo de este proyecto se elaboraron diversos documentos técnicos y de diseño, e informes de sprint. Se concluyó que la comunicación escrita clara y estructurada fue esencial para documentar decisiones, dejar registro de los avances (commits, reportes de Sprint) y permitir que todos los miembros del equipo trabajaran de forma coordinada. En el TB2, el reporte y los registros de verificación dejaron constancia de lo revisado en cada bounded context y de las decisiones de la segunda versión del backend, para que todo el equipo trabajara con la misma información. |


# Capítulo I: Introducción

## 1.1. Startup Profile
### 1.1.1. Descripción de la Startup

* **Nombre de la Startup:** Telemtrix

* **Descripción:**  
  Telemtrix es una solución digital y tecnológica orientada a la telemetría vehicular y a la gestión proactiva del mantenimiento para flotas de transporte de carga ligera. En las micro y pequeñas empresas (MYPEs) del sector logístico, el estado mecánico de los vehículos suele identificarse únicamente ante fallas imprevistas en plena ruta de distribución. En ese escenario, la reparación se convierte en una urgencia reactiva que eleva sustancialmente los presupuestos operativos de taller, paraliza despachos programados y causa el reemplazo prematuro de autopartes. Telemtrix nace para mitigar este dolor operativo, centralizando historiales mecánicos continuos, registros de kilometraje y métricas de desempeño para anticipar desgastes críticos antes de que deriven en paralizaciones en vía.

* **Propuesta de Valor:**  
  Transformar la administración mecánica de flotas comerciales ligeras mediante una plataforma SaaS integral y accesible que sustituye las hojas de cálculo y registros manuales por alertas de servicio técnico automatizadas, checklists preventivos pre-viaje y monitoreo telemático en tiempo real, garantizando la continuidad operativa y la optimización de los costos de mantenimiento.

* **Modelo de Negocio y Escalabilidad:**  
  Telemtrix opera bajo un modelo de software como servicio (SaaS) B2B sustentado en suscripciones mensuales por vehículo monitoreado. La arquitectura digital se compone de una aplicación web responsiva optimizada para dispositivos móviles —a través de la cual los conductores y técnicos registran lecturas de odómetro, capturan incidencias fotográficas y completan listas de verificación antes de cada ruta— y un panel de control web centralizado para los coordinadores de operaciones. Desde este panel administrativo, los gestores auditan indicadores térmicos, consumo de carburante y órdenes de servicio preventivo (revisión de frenos, recambio de lubricantes y filtros). Este esquema garantiza un modelo de ingresos recurrentes (MRR), alta retención, bajos costos marginales de infraestructura en la nube y una fácil escalabilidad hacia flotas de diferentes envergaduras en el mercado logístico nacional y regional.

* **Misión:**  
  Proporcionar a las pequeñas y medianas empresas de transporte de carga ligera una plataforma telemática accesible, intuitiva y robusta que convierta el mantenimiento reactivo en un proceso preventivo confiable, incrementando la seguridad operativa y reduciendo los sobrecostos mecánicos en cada trayecto.

* **Visión:**  
  Consolidarnos como la plataforma SaaS de telemetría y gestión de flotas ligeras de referencia en el Perú y Latinoamérica, reconocida por democratizar el acceso a tecnologías de monitoreo vehicular y elevar la eficiencia operativa del sector logístico.
  

### 1.1.2. Perfiles de integrantes del equipo

|                                 Foto                                 | Biografía de los integrantes del equipo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|:--------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    ![foto](images/chapter01/equipo-fotos/santiago-echevarria.jpg)    | **Santiago Israel Echevarria Lizana (u20241g014)**<br><br>Estudiante de Ingeniería de Software de la UPC. Me interesa la tecnología y disfruto aprender sobre desarrollo de software, diseño de soluciones y nuevas herramientas que me permitan seguir mejorando mis habilidades. Tengo conocimientos en HTML, CSS, SQLServer, MongoDB.                                                                                                                                                                                                                                                                                                                                                                                 |
|                                                                      | **Patricia Valeria Mejía Poma (u202523271)**<br><br>Estudiante de Ingeniería de Software en la UPC. Cuento con conocimientos en fundamentos de programación con C++ y Java, maquetación básica con HTML y CSS, y nociones en bases de datos relacionales con SQL. Me considero una persona responsable, organizada y comprometida con el trabajo en equipo, con disposición constante para aprender y adaptarme a nuevos retos técnicos. Mis expectativas en el curso son adquirir experiencia práctica en el desarrollo de aplicaciones web, fortalecer el trabajo colaborativo con Git y GitFlow, y aportar activamente en la documentación y construcción del proyecto Telemtrix.                                     |
|    ![foto](images/chapter01/equipo-fotos/Valeria_Ysidro_foto.png)    | **Valeria Milagros Ysidro Llashag (U20241G197)**<br><br>Estudiante de Ingeniería de Software en la UPC. Me considero una persona responsable, organizada y comprometida con mis objetivos académicos y profesionales. Cuento con conocimientos en programación y desarrollo de aplicaciones, y tengo especial interés en áreas como inteligencia artificial y análisis de datos. Asimismo, tengo experiencia trabajando en equipo y desarrollando proyectos académicos, lo que me ha permitido fortalecer mis habilidades de organización, comunicación y resolución de problemas. Espero aportar estos conocimientos y habilidades al desarrollo del proyecto y contribuir al cumplimiento de los objetivos del equipo. |
| ![foto](images/chapter01/equipo-fotos/Segura-Guerra-Alison-Foto.png) | **Alison Ariana Segura Guerra (U20241G402)**<br><br>Estudiante de Ingeniería de Software en la UPC. Me considero una persona responsable, organizada y comprometida con los proyectos que realizo. Cuento con conocimientos en programación. También tengo interés por el diseño de interfaces y la creación de soluciones digitales, lo que me permite combinar aspectos técnicos y creativos en mis proyectos. Asimismo, tengo experiencia trabajando en equipo y organizando ideas, habilidades que espero aportar al desarrollo y documentación del proyecto.                                                                                                                                                        |
|             ![foto](images/chapter01/equipo-fotos/alejandro.png)             | **Alejandro Franklin Mendoza Vergara (U202312343)**<br><br>Estudiante de Ingeniería de Software en la UPC. Mi nombre es Alejandro Mendoza y soy estudiante de la carrera de Ingeniería de Software. Actualmente tengo experiencia en C++ y Python. Estoy interesado en seguir aprendiendo sobre diferentes lenguajes de programación y en la creación de distintas aplicaciones web y móviles, por lo que intento dar todo de mí para tener buenos resultados.                                                                                                                                                                                                                                                           |

## 1.2. Solution Profile
### 1.2.1. Antecedentes y problemática
En el Perú, el sector de transporte de carga y logística urbana ha experimentado un incremento acelerado en sus niveles de demanda operativa; sin embargo, las micro y pequeñas empresas (MYPEs) enfrentan severas deficiencias estructurales en el control y la conservación técnica de sus flotas vehiculares. La mayoría de estas organizaciones opera bajo un modelo de mantenimiento puramente reactivo —interviniendo las unidades únicamente tras suscitarse averías mecánicas intempestivas en pleno servicio logístico— debido a la ausencia de herramientas digitales accesibles que permitan un seguimiento técnico continuo y automatizado.

Esta carencia de control sistemático impacta negativamente en la rentabilidad y la continuidad del negocio. Investigaciones operativas en flotas de transporte terrestre en el contexto peruano demuestran que las desviaciones presupuestarias generadas por reparaciones mecánicas imprevistas y la inmovilización de vehículos pueden representar entre un 20% y 25% de sobrecostos operativos anuales respecto a una planificación preventiva rigurosa (Villar et al., 2025). Asimismo, se evidencia que la falta de registro del kilometraje real y el monitoreo manual de las unidades incrementa innecesariamente el consumo de combustible, lubricantes y desgaste de piezas críticas, afectando los márgenes de utilidad operativa y la puntualidad comercial (Chamochumbi & Cruz, 2026). Ante este escenario, Telemtrix propone cerrar la brecha mediante una plataforma web responsiva de telemetría y checklists digitales que optimice la trazabilidad de los vehículos y anticipe los mantenimientos periódicos.

A continuación, se detalla el análisis del problema bajo la técnica 5W+2H:

* **Who (¿Quiénes experimentan el problema?):** Las micro y pequeñas empresas (MYPEs) dedicadas al transporte y distribución logística de carga ligera en el Perú. Los actores directamente impactados son los propietarios, administradores o coordinadores de flota —quienes carecen de visibilidad centralizada sobre el estado mecánico de sus unidades—, así como los choferes y técnicos de mantenimiento mecánico, sujetos a contingencias en ruta e historiales dispersos (Villar et al., 2025).

* **What (¿Qué sucede?):** Se suscitan fallas mecánicas imprevistas, desgaste prematuro de componentes esenciales (frenos, lubricantes, suspensión) y consumos anómalos de carburante durante las jornadas diarias de distribución, derivados de la inexistencia de un control riguroso de odómetro y checklists mecánicos previos al viaje.

* **Where (¿Dónde ocurre?):** En los corredores logísticos y rutas urbanas de distribución (con especial incidencia en Lima Metropolitana por su alta densidad de tráfico), así como en las bases de despacho y talleres donde los administradores gestionan operaciones a ciegas y sin información telemática centralizada (Chamochumbi & Cruz, 2026).

* **When (¿Cuándo ocurre?):** Durante la ejecución de los despachos diarios programados, manifestándose críticamente en dos momentos: cuando un vehículo queda varado intempestivamente a mitad de la entrega al cliente, y al cierre mensual cuando se contabilizan sobrecostos por reparaciones mecánicas de emergencia.

* **Why (¿Por qué sucede?):** Porque el mantenimiento vehicular se gestiona de forma empírica y reactiva, dependiendo de la memoria de los conductores o reportes verbales informales, sin un software que consolide el kilometraje recorrido ni programe notificaciones técnicas preventivas basadas en tiempo y desgaste de motor (Chamochumbi & Cruz, 2026).

* **How (¿Cómo impacta / Cómo se atiende actualmente?):** Actualmente se mitiga mediante registros informales en papel, hojas de cálculo en Excel desactualizadas y llamadas telefónicas en tiempo real. Este flujo artesanal genera pérdidas de trazabilidad, demoras en las entregas pactadas y riesgos en la integridad vial de la flota y la mercancía transportada.

* **How Much (¿Cuánto cuesta / afecta no resolverlo?):** Provoca sobrecostos y desviaciones operativas de hasta un 25% del presupuesto asignado a la flota por concepto de reparaciones correctivas y compras imprevistas de repuestos (Villar et al., 2025), sumado a incrementos directos de hasta 15% en consumo de combustible y lubricantes por ineficiencias de combustión y falta de control telemático de ruta (Chamochumbi & Cruz, 2026).


### 1.2.2. Lean UX Process
#### 1.2.2.1. Lean UX Problem Statements

**English:**
* **The current state of** light cargo logistics and fleet maintenance for micro and small enterprises (MSEs) has focused mainly on reactive maintenance workflows, paper-based inspection sheets, and unscheduled workshop visits caused by unexpected breakdowns during transit.
* **What existing products/services fail to address is** an accessible, lightweight, and centralized SaaS solution tailored to small operations, leaving a substantial gap between expensive corporate telematics platforms and the day-to-day operational reality of drivers and mechanics who need quick pre-trip checks and mileage tracking.
* **Our product/service will address this gap by** providing an end-to-end platform that integrates responsive web reporting (odometer readings, photographic evidence, and checklist inspections) with a real-time web management dashboard to automate preventive maintenance schedules and mechanical health alerts under a predictable per-vehicle monthly subscription model.
* **Our initial focus will be** business owners, fleet managers, and delivery drivers of light cargo MSEs in urban logistics corridors seeking to eliminate roadside breakdowns and stabilize workshop expenditures.
* **We'll know we are successful when we see** a daily completion rate of pre-trip inspection checklists exceeding 85%, a measurable reduction in unplanned fleet downtime during delivery routes, and sustained renewal rates for subscribed vehicles.

**Español:**
* **El estado actual de** la logística de transporte de carga ligera para micro y pequeñas empresas (MYPEs) se ha centrado principalmente en flujos de trabajo de mantenimiento reactivo, donde las fallas técnicas se identifican únicamente cuando ocurre una avería en pleno servicio, dependiendo de controles informales y visitas no programadas al taller mecánico.
* **Lo que los productos y servicios existentes no logran resolver es** una solución de gestión telemática y preventiva accesible para operaciones pequeñas, dejando un vacío significativo entre los costosos sistemas corporativos de flotas y la rutina diaria de choferes y técnicos que requieren herramientas sencillas para registrar inspecciones previas al viaje y controlar el kilometraje.
* **Nuestro producto y servicio abordará este vacío mediante** una solución SaaS que integra el reporte directo desde la interfaz web responsiva (captura de odómetro, fotografías de incidencias y listas de verificación previas al viaje) con un panel web de administración en tiempo real para automatizar alertas de mantenimiento preventivo (lubricantes, sistema de frenos y niveles térmicos) bajo un modelo de suscripción mensual predecible por vehículo.
* **Nuestro enfoque inicial serán** los propietarios, coordinadores de flota y choferes de MYPEs de transporte de carga ligera en Lima Metropolitana y corredores urbanos que buscan eliminar averías intempestivas y estabilizar sus presupuestos operativos.
* **Sabremos que tenemos éxito cuando veamos** una tasa de cumplimiento diario superior al 85% en las listas de verificación completadas por los choferes, una reducción en las horas de inactividad no planificada de los vehículos en ruta y una adopción sostenida de las órdenes de servicio preventivo en las unidades suscritas.

---

#### 1.2.2.2. Lean UX Assumptions

**Business Assumptions:**
* Creemos que existe un mercado desatendido de MYPEs de transporte de carga ligera dispuestas a adoptar un software de gestión telemática y mantenimiento preventivo si su estructura de costos es accesible y escalable.
* Creemos que un modelo de suscripción mensual basado en una tarifa fija por unidad vehicular generará ingresos recurrentes, predecibles y financieramente sostenibles para la empresa.
* Creemos que la propuesta de valor enfocada en la reducción directa de costos por reparaciones correctivas es el factor determinante para la adquisición de clientes en este segmento.
* Creemos que el despliegue de una arquitectura de software en la nube basada en servicios RESTful y aplicaciones web permite mantener costos de infraestructura técnica reducidos y alta disponibilidad.
* Creemos que la complejidad operativa y las tarifas elevadas de las plataformas corporativas existentes constituyen una barrera de entrada que podemos capitalizar mediante una interfaz intuitiva y ligera.

**Business Outcome Assumptions:**
* Creemos que mantendremos una tasa de cancelación mensual (*churn rate*) inferior al 5% al demostrar un ahorro tangible en gastos de taller mecánico durante los primeros tres meses de uso.
* Creemos que reduciremos el Costo de Adquisición de Clientes (CAC) a través de recomendaciones y validación directa entre coordinadores de transporte del sector logístico.
* Creemos que incrementaremos el valor de vida del cliente (*Lifetime Value*) a medida que las empresas asociadas expandan su flota vehicular e incorporen nuevas unidades a la plataforma.
* Creemos que alcanzaremos el punto de equilibrio operativo en los primeros 12 meses gracias a la baja fricción en la adopción del modelo SaaS por vehículo.

**User Assumptions:**
* Creemos que el coordinador de flota o propietario de la MYPE busca visibilidad centralizada sobre la condición mecánica, kilometraje y rendimiento de sus unidades sin depender de llamadas o reportes manuales.
* Creemos que el conductor de carga ligera está dispuesto a utilizar una interfaz web responsiva desde su dispositivo móvil para registrar lecturas de odómetro y completar listas de verificación antes de iniciar su ruta diaria.
* Creemos que el mecánico o responsable de mantenimiento prefiere recibir alertas técnicas tempranas acompañadas de evidencia fotográfica antes de que un componente sufra un daño crítico.
* Creemos que los usuarios de los segmentos objetivo cuentan con dispositivos móviles con acceso a navegadores web estándar y conectividad básica suficiente para interactuar con la plataforma.

**User Outcome and Benefit Assumptions:**
* Creemos que el coordinador de flota logrará una planificación presupuestaria predecible y evitará la paralización no programada de sus entregas comerciales.
* Creemos que el chofer operará en condiciones mecánicas más seguras y evitará retrasos laborales provocados por desperfectos imprevistos en ruta.
* Creemos que el personal técnico de taller optimizará sus tiempos de atención al contar con un historial digital unificado de mantenimiento por vehículo.
* Creemos que la empresa cliente incrementará la vida útil de los repuestos y componentes críticos mediante revisiones e inspecciones efectuadas a tiempo.

**Feature Assumptions:**
1. Creemos que la funcionalidad de listas de verificación interactivas con carga de evidencia fotográfica optimizada para navegadores web móviles asegurará la veracidad y rigor de las inspecciones previas al recorrido.
2. Creemos que el módulo de alertas de mantenimiento preventivo automáticas (programadas según kilometraje recorrido y tiempo operativo) garantizará el recambio oportuno de lubricantes, filtros y revisión del sistema de frenado.
3. Creemos que un panel de control web centralizado (*dashboard*) permitirá al administrador monitorear la salud técnica global de la flota en tiempo real sin requerir capacitaciones extensas.
4. Creemos que el módulo de registro digital de odómetro y seguimiento de consumo de carburante en la aplicación web responsiva facilitará la detección temprana de anomalías en el rendimiento del motor.

---

#### 1.2.2.3. Lean UX Hypothesis Statements

**Hypothesis 1: Responsive Checklist & Photographic Incident Module**
* **We believe we will achieve** a reduction in unplanned roadside downtime and a customer churn rate below 5%
* **If** fleet coordinators and light cargo delivery drivers
* **Attain** complete pre-trip operational visibility and rapid incident reporting without causing delays in scheduled delivery windows
* **With** an interactive, mobile-responsive pre-trip checklist feature that includes direct photo uploading and digital odometer capture.

*Versión en Español:*
* **Creemos que lograremos** una reducción en los tiempos de inactividad no planificados de los vehículos en ruta y una tasa de cancelación mensual (*churn*) inferior al 5%
* **Si** los encargados de flota y los conductores de transporte de carga ligera de las MYPEs
* **Consiguen** visibilidad operativa integral antes de cada viaje y un reporte de incidencias inmediato sin generar retrasos en sus itinerarios de entrega
* **Con** una lista de verificación interactiva adaptada a navegadores web móviles que integra la captura rápida de fotografías y el registro del odómetro.

---

**Hypothesis 2: Automated Preventive Maintenance Alert System**
* **We believe we will achieve** an increase in customer lifetime value and consistent subscription renewals
* **If** fleet managers and mechanical workshop technicians
* **Attain** timely component replacements (lubricants, brake systems, filters), thereby extending vehicle lifecycle and preventing costly engine failures
* **With** an automated notification system configured to trigger preventive maintenance orders based on cumulative mileage and operating hours.

*Versión en Español:*
* **Creemos que lograremos** un incremento en el valor de vida del cliente (*Lifetime Value*) y la renovación continua de las suscripciones vehiculares
* **Si** los coordinadores de flota y los mecánicos del taller
* **Consiguen** la sustitución oportuna de componentes críticos (lubricantes, frenos, filtros), prolongando la vida útil de las unidades y previniendo averías severas
* **Con** un sistema automatizado de notificaciones de mantenimiento preventivo configurado según la distancia recorrida y el tiempo de operación acumulado.

---

**Hypothesis 3: Centralized Fleet Health Web Dashboard**
* **We believe we will achieve** lower Customer Acquisition Costs (CAC) driven by industry referrals and accelerated platform onboarding
* **If** logistics business owners and operations coordinators
* **Attain** predictable monthly maintenance budgets and comprehensive oversight of overall fleet status in real time
* **With** a centralized responsive web dashboard that displays real-time vehicle status indicators, pending tasks, and mechanical health metrics.

*Versión en Español:*
* **Creemos que lograremos** una reducción en el Costo de Adquisición de Clientes (CAC) respaldada por recomendaciones del sector logístico y una adopción rápida de la plataforma
* **Si** los propietarios y administradores de operaciones de las MYPEs
* **Consiguen** presupuestos mensuales de mantenimiento predecibles y un control centralizado en tiempo real sobre la operatividad técnica de sus vehículos
* **Con** un panel de control web centralizado (*dashboard*) que presenta el estado de la flota e indicadores de rendimiento mecánico y térmico en tiempo real.

---

**Hypothesis 4: Digital Odometer & Fuel Tracking Module**
* **We believe we will achieve** higher daily active usage (DAU) and improved contract renewal rates
* **If** fleet coordinators and drivers
* **Attain** early detection of abnormal fuel consumption trends and mechanical inefficiencies before severe breakdowns occur
* **With** a digital odometer tracking and fuel log feature integrated into the mobile-responsive web application.

*Versión en Español:*
* **Creemos que lograremos** una mayor tasa de uso activo diario de la plataforma (DAU) y mejores índices de renovación contractual
* **Si** los coordinadores de flota y los choferes
* **Consiguen** la detección temprana de consumos anómalos de carburante e ineficiencias de combustión antes de que deriven en fallas mayores de motor
* **Con** un módulo de registro digital de odómetro y seguimiento de combustible integrado en la aplicación web responsiva.

---

#### 1.2.2.4. Lean UX Canvas

![Lean UX Canvas](images/chapter01/lean-UX-canvas.jpg)


## 1.3. Segmentos objetivo

### Segmento Objetivo 1: Encargados de Flota y Dueños de MYPEs Logísticas

Este segmento comprende a los usuarios con capacidad de decisión estratégica y disposición de pago de la suscripción SaaS de Telemtrix.

* **Perfil Demográfico y Geográfico:**
  * **Cargo / Rol:** Propietarios, gerentes de operaciones, administradores de logística o coordinadores de flota.
  * **Edad:** 30 a 55 años.
  * **Ubicación:** Zonas urbanas y corredores logísticos (Lima Metropolitana y principales ciudades comerciales) con alta densidad de distribución de mercancías y despachos de última milla (Chamochumbi & Cruz, 2026).
  * **Nivel Educativo:** Técnica o universitaria (Administración, Ingeniería Industrial, Logística o carreras afines).

* **Características Operativas:**
  * Administran flotas compuestas por 2 a 15 vehículos de carga ligera (furgonetas, camionetas pick-up, paneles).
  * Operan con márgenes financieros ajustados donde cualquier gasto imprevisto de taller mecánico compromete la rentabilidad operativa mensual.
  * Mantienen un control empírico o informal de los mantenimientos vehiculares mediante registros manuales en papel o plantillas de cálculo desactualizadas.

* **Sustento Estadístico del Sector:**
  * Las micro y pequeñas empresas representan más del 95% del tejido empresarial peruano, concentrando un volumen crítico del transporte urbano de distribución liviana.
  * Investigaciones aplicadas en flotas de transporte en el Perú evidencian que las fallas mecánicas imprevistas y la inmovilización de vehículos generan sobrecostos y desviaciones de entre 20% y 25% respecto a presupuestos preventivos planificados (Villar et al., 2025).
  * La ausencia de monitoreo preventivo continuo genera pérdidas operativas significativas debido a la inoperatividad intempestiva de unidades en plena ruta comercial (Chamochumbi & Cruz, 2026).

---

### Segmento Objetivo 2: Choferes y Conductores de Carga Ligera

Este segmento comprende a los usuarios finales que interactúan directamente en su rutina diaria con la aplicación web responsiva desde sus dispositivos móviles.

* **Perfil Demográfico y Digital:**
  * **Cargo / Rol:** Conductores repartidores, choferes de distribución urbana y transportistas de carga ligera.
  * **Edad:** 21 a 50 años.
  * **Nivel Digital:** Usuarios de smartphones de gama media con conexión a datos móviles, habituados a la navegación por internet y al uso recurrente de herramientas digitales cotidianas (WhatsApp, Waze, Google Maps).

* **Características Operativas:**
  * Cumplen jornadas laborales extensas con múltiples paradas de reparto y ventanas de entrega ajustadas.
  * Perciben la documentación de novedades mecánicas como una carga burocrática cuando se gestiona en formatos físicos o papeleo tradicional.
  * Asumen el riesgo operativo y de seguridad de quedar inmovilizados en vías públicas ante desperfectos mecánicos no detectados antes de salir a ruta.

* **Sustento Operativo del Uso:**
  * La alta penetración de smartphones en conductores urbanos garantiza la viabilidad de adopción de la aplicación web responsiva sin incurrir en costos adicionales de hardware especializado (Chamochumbi & Cruz, 2026).
  * El tiempo regular disponible para una verificación previa a la salida oscila entre 3 y 5 minutos, justificando la necesidad de checklists interactivos ligeros con captura fotográfica inmediata y registro de odómetro para asegurar la continuidad operativa.


# Capítulo II: Requirements Elicitation & Analysis

## 2.1. Competidores

### ¿Por qué llevar a cabo este análisis?

El análisis competitivo resulta fundamental para comprender el panorama del mercado de telemática y monitoreo vehicular en el Perú. A través de esta evaluación, es posible contrastar las capacidades técnicas, modelos comerciales y alcances funcionales de los actores consolidados frente a los dolores específicos de las micro y pequeñas empresas (MYPEs) de logística de carga liviana. Este análisis permite validar la propuesta de valor de **Telemtrix**, identificando oportunidades de nicho no atendidas y fundamentando una estrategia de diferenciación basada en accesibilidad de costos, despliegue 100% web responsivo y foco en mantenimiento mecánico preventivo sin dependencia de costosos contratos de hardware.

---

### 2.1.1. Análisis competitivo

#### Competitive Analysis Landscape

| Categoría | Subcategoría | Telemtrix (Perú) | Tracklink (Perú) | Comsatel (Perú) | PSTech / MiX Telematics (Perú) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Perfil** | **Overview** | Plataforma SaaS B2B de telemetría y gestión de mantenimiento preventivo para flotas comerciales ligeras mediante aplicación web responsiva. | Empresa líder de conectividad y seguridad vehicular con más de 16 años en el Perú y amplia cobertura en flotas medianas y grandes. | Corporación peruana con más de 29 años especializada en seguridad, telemática vehicular, sensores avanzados y video con IA. | Distribuidor oficial de MiX Telematics en Perú, enfocado en transporte pesado, minería e industrias de alto riesgo operativo. |
| | **Ventaja competitiva** | **Especialización en MYPEs:** Enfoque preventivo puro, sin requerimiento de hardware propietario costoso; suscripción mensual fija y accesible por vehículo. | **Ecosistema y Marca:** Gran escala de mercado, alianzas de fábrica con concesionarios automotrices y red de respuesta de recuperación física. | **Seguridad Integral:** Integración de videotelemática con IA para monitoreo de fatiga, control de aperturas no autorizadas y normatividad. | **Robustez Industrial:** Plataforma corporativa de alta potencia (MiX Fleet Manager) diseñada para condiciones de operación extrema y minería. |
| **Perfil de Marketing** | **Mercado objetivo** | Micro y pequeñas empresas de transporte, mensajería urbana y logística de carga ligera en Lima Metropolitana y regiones. | Empresas con flotas corporativas medianas y grandes; transporte interprovincial y flotas vehiculares comerciales. | Flotas corporativas, transporte terrestre de carga general y empresas obligadas al cumplimiento normativo estricto. | Grandes corporaciones logísticas, consorcios de transporte pesado, maquinaria de construcción y sector minero. |
| | **Estrategia de marketing** | Venta directa B2B demostrando retorno de inversión (ahorro en taller), marketing digital de contenidos, pruebas de concepto y alianzas con gremios MYPE. | Fuerza de ventas corporativa directa, convenios comerciales con importadores y concesionarios, presencia en ferias de transporte. | Venta consultiva orientada al cumplimiento regulatorio (SUTRAN) y mitigación de riesgos de siniestralidad con aseguradoras. | Licitaciones institucionales corporativas, marketing enfocado en seguridad industrial y venta consultiva técnica de largo plazo. |
| **Perfil de Producto** | **Productos y Servicios** | Aplicación web responsiva (checklists pre-viaje, captura de odómetro y fotos) y dashboard administrativo con alertas preventivas e historial unificado. | Sistema de gestión de flotas web, módulos de rastreo satelital GPS, telemetría estándar, recuperación ante robo y servicios de conectividad. | Plataforma web y móvil de monitoreo telemático, cámaras inteligentes en cabina, sensores de carga/combustible y control de vencimientos. | Suite MiX Fleet Manager, cámaras MiX Vision AI, módulos de conducción eficiente, telemetría satelital avanzada y analítica de ruta. |
| | **Precios y Tarifas** | **Suscripción SaaS mensual predecible por vehículo.** Sin costo de compra ni instalación de hardware especializado (100% OPEX). | Modelo comercial mixto: cobro inicial por adquisición/instalación de hardware más renta mensual sujeta a plazos forzosos. | Modelo mixto corporativo: venta o arrendamiento de equipos telemáticos/sensores sumado a mensualidad de servicio por unidad. | Alta inversión inicial (CAPEX) en hardware importado y licencias corporativas por volumen de flota con contratos a largo plazo. |
| | **Canales de distribución** | **100% Digital:** Plataforma web en la nube accesible desde cualquier navegador (desktop y móvil), con autoservicio y soporte remoto. | Red de oficinas a nivel nacional, ejecutivos corporativos en campo, portal web y aplicaciones de monitoreo. | Fuerza comercial directa, agencias en principales provincias, portal web de clientes y soporte centralizado 24/7. | Representantes comerciales técnicos en sedes corporativas, soporte técnico presencial en mina/taller y portales web dedicados. |

---

#### Análisis SWOT – Telemtrix

| Dimensión | Detalle de Factores |
| :--- | :--- |
| **Fortalezas** | - Solución concebida específicamente para cubrir las restricciones presupuestarias y operativas de las MYPEs.<br>- Despliegue 100% web responsivo que elimina la fricción de instalar hardware propietario o aplicaciones pesadas.<br>- Propuesta de valor concentrada en mantenimiento preventivo (frenos, lubricantes, neumáticos) y mitigación de sobrecostos de taller.<br>- Curva de aprendizaje mínima para choferes y administradores logísticos. |
| **Debilidades** | - Marca nueva en el ecosistema logístico sin historial previo ni reputación institucional.<br>- Dependencia de la disciplina operativa de los choferes para el registro diario de checklists y odómetro.<br>- Capacidad financiera y de soporte técnico acotada frente a corporaciones con centrales de monitoreo 24/7.<br>- Ausencia de telemetría automática directa al bus CAN del motor en la versión inicial. |
| **Oportunidades** | - Más del 95% del parque empresarial logístico está compuesto por MYPEs desatendidas por el software corporativo.<br>- Creciente digitalización de la última milla y distribución comercial en Lima Metropolitana.<br>- Alianzas estratégicas con talleres mecánicos independientes para homologar programas de mantenimiento preventivo.<br>- Necesidad urgente de las pequeñas empresas de amortiguar sobrecostos de taller generados por la antigüedad de sus vehículos. |
| **Amenazas** | - Resistencia cultural al cambio por parte de transportistas acostumbrados a la gestión manual o informal.<br>- Estrategias comerciales agresivas de competidores consolidados reduciendo tarifas en gamas de entrada.<br>- Ingreso potencial de plataformas SaaS internacionales de bajo costo a la región.<br>- Inestabilidad económica local que reduzca los márgenes operativos de las empresas de transporte urbano. |

---

### 2.1.2. Estrategias y tácticas frente a competidores

#### Especialización en el dolor de las MYPEs
* **Enfoque preventivo sobre la seguridad:** Mientras competidores corporativos como Tracklink y Comsatel centran su propuesta de valor en el rastreo antirrobo y la videovigilancia de cabina, Telemtrix se posiciona como una herramienta operativa enfocada exclusivamente en evitar la inmovilización mecánica de unidades mediante el control continuo del odómetro y piezas de desgaste crítico.
* **Cero barreras de hardware:** La solución prescinde de instalaciones complejas o intrusivas en el sistema eléctrico del automotor. El registro de datos se efectúa a través de la aplicación web responsiva desde el navegador del dispositivo móvil del chofer, reduciendo la fricción inicial y permitiendo que la MYPE inicie operaciones de inmediato.

#### Simplicidad operativa y experiencia de usuario ligera
* **Checklists pre-viaje en menos de 3 minutos:** Flujos de trabajo sintetizados y optimizados para dispositivos móviles, donde el conductor inspecciona niveles esenciales (aceite, neumáticos, refrigerante, luces), adjunta evidencia fotográfica de averías y registra el odómetro inicial de manera ágil antes de salir a ruta.
* **Dashboard administrativo intuitivo:** Visualización unificada del estado operativo de toda la flota mediante indicadores de color (semáforo técnico: verde para condición óptima, amarillo para mantenimiento próximo y rojo para servicio vencido o crítico), prescindiendo de interfaces corporativas densas y difíciles de interpretar.

#### Estructura comercial accesible y sin ataduras
* **Modelo SaaS 100% OPEX:** Esquema de suscripción mensual predecible por vehículo registrado, eliminando costos de adquisición de equipos (CAPEX), gastos de mantenimiento técnico de hardware y cláusulas de permanencia forzosa.
* **Escalabilidad modular:** Esquemas flexibles diseñados a la medida de pequeñas operaciones que administran entre 2 y 15 vehículos, facilitando altas y bajas de unidades según la demanda logística estacional de la empresa.

#### Validación y fidelización en el ecosistema local
* **Periodo de evaluación guiado (30 días):** Acceso sin costo durante el primer mes de servicio para que el administrador cuantifique de forma directa la mitigación de sobrecostos de taller y la disminución de horas de inactividad vehicular antes de contratar el servicio.
* **Canal de soporte ágil e integrado:** Atención técnica directa y personalizada mediante mensajería instantánea en horario comercial local, evitando las mesas de ayuda automatizadas e impersonales de los proveedores tradicionales.


## 2.2. Entrevistas
### 2.2.1. Diseño de entrevistas
El objetivo de estas entrevistas es identificar y comprender las necesidades operativas, dificultades mecánicas y expectativas de los usuarios potenciales de Telemtrix. Para ello, se consideraron dos segmentos clave del sector de transporte y logística de carga ligera:
* Encargados de flota y dueños de MYPEs logísticas
* Choferes y conductores de carga ligera

##### Segmento 1: Encargados de flota y dueños de MYPEs logísticas

Preguntas principales:
1. ¿Cuántos vehículos conforman actualmente su flota y qué tipo de mercadería o servicio de transporte atienden con regularidad?
2. ¿Cómo realiza hoy en día el seguimiento y control del mantenimiento de sus vehículos?
3. ¿Cada cuánto tiempo y de qué manera revisa el kilometraje o el desgaste de sus unidades?
4. ¿Quién es el responsable de avisar o decidir cuándo toca cambiar aceite, filtros o revisar frenos?
5. ¿Qué pasa en su negocio cuando una unidad se malogra de forma imprevista en plena ruta de entrega?
6. ¿Cuánto dinero calcula que ha llegado a gastar en una reparación de emergencia en el taller?
7. ¿De qué manera las averías imprevistas le han generado retrasos en entregas o problemas con sus clientes?
8. ¿Qué es lo que más le preocupa o molesta respecto al mantenimiento de sus vehículos?
9. ¿Ha intentado utilizar algún sistema, software o plantilla digital para administrar su flota? ¿Cómo le fue?
10. Si contara con un sistema web que le avise a tiempo cuándo hacer mantenimiento según el kilometraje recorrido, ¿qué funciones indispensables debería tener?
11. ¿Cuánto consideraría razonable pagar al mes por cada vehículo registrado por un servicio de este tipo?
12. ¿Qué impacto tendría en su negocio lograr estabilizar y reducir los gastos imprevistos de taller?
13. ¿De qué forma le ayudaría tener un historial técnico digital de cada vehículo al momento de cambiar repuestos o programar revisiones?
14. ¿Qué dispositivos (computadora, celular, tablet) y aplicaciones usa a diario para coordinar el trabajo de su empresa?
15. ¿Estaría dispuesto a probar sin costo durante 30 días una plataforma web para evaluar si realmente le ayuda a ahorrar en mantenimiento?

##### Segmento 2: Choferes y conductores de carga ligera

Preguntas principales:
1. ¿Cuántas entregas o vueltas realiza en promedio durante un día habitual de trabajo?
2. ¿De cuánto tiempo dispone antes de encender el vehículo y salir a ruta para revisarlo?
3. ¿Qué partes del vehículo suele revisar antes de salir (llantas, aceite, agua/refrigerante, luces)?
4. ¿Le ha tocado quedarse varado en plena ruta por una falla mecánica? ¿Qué ocurrió y cómo lo solucionaron?
5. ¿Cómo le avisa hoy en día a su jefe o al mecánico cuando nota un ruido raro o un problema en la camioneta?
6. ¿Le piden llenar algún papel, formato o libreta antes de salir a trabajar?
7. ¿Qué partes de su rutina de trabajo le quitan más tiempo o le resultan más incómodas?
8. ¿Qué piensa de tener que llenar reportes manuales o papeles durante sus horas de entrega?
9. ¿Qué mecanismo le facilitaría avisar de forma rápida y sin trámites que el vehículo presenta una falla?
10. Si tuviera que usar una página o sistema web en su celular antes de salir, ¿qué debería tener para que sea rápida y fácil de usar?
11. ¿Preferiría recibir recordatorios automáticos sobre revisiones preventivas en lugar de avisos verbales?
12. ¿Cómo le ayudaría en su día a día que el encargado de flota sepa que una pieza está fallando antes de que el vehículo se pare?
13. ¿Qué significaría para su seguridad y tranquilidad evitar quedarse botado en la calle por una avería mecánica?
14. ¿Qué tan fácil se le hace usar aplicaciones en su celular (como WhatsApp o mapas GPS)?
15. ¿Estaría dispuesto a usar una página web sencilla desde su celular para registrar el kilometraje y una lista rápida de revisión antes de cada viaje?

### 2.2.2. Registro de entrevistas

#### Segmento 1: Encargados de Flota y Dueños de MYPES Logísticas

---

| Campo | Información |
|---|---|
| Segmento | Encargados de Flota y Dueños de MYPES Logísticas |
| Entrevistado | Aracely Paucar Huayta |
| Edad | 30 años |
| Distrito | Lima |
| Foto | ![Entrevista a Aracely Paucar Huayta](images/chapter02/Motus-Interview-Aracely-Paucar.png) |
| Timing | 7:21 min |
| Link | https://youtu.be/YNINC8JcV5Y |

---
**Entrevista 2:**

| Campo | Información |
|---|---|
| Segmento | Encargados de Flota y Dueños de MYPES Logísticas |
| Entrevistado | Anthony Segura |
| Edad | 32 años |
| Distrito | Ate, Lima |
| Foto | ![Captura entrevista02](images/chapter02/Entrevist02.png) |
| Timing | 6:20 min |
| Link | [Ver entrevista en SharePoint](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241g402_upc_edu_pe/IQBlRVbxPDKmQ7_1NTxNbb7NAU3OqT4uyFrSFxuxQtmHwuU?e=J27GNq&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |

**Resumen:**
Anthony Segura, de 32 años, es propietario de una empresa de transporte de carga ligera en Ate y cuenta con una flota de 8 vehículos. Actualmente gestiona el mantenimiento de forma manual, lo que puede ocasionar fallas inesperadas, retrasos y gastos de reparación. Considera útil una herramienta sencilla que registre el kilometraje, envíe alertas de mantenimiento y permita reportar problemas desde el celular. Estaría dispuesto a pagar entre S/20 y S/30 mensuales por vehículo y probar una aplicación web gratuita durante 30 días.


#### Segmento 2: Choferes y Conductores de Carga Ligera 


| Campo        | Información |
|--------------|-------------|
| Segmento | Choferes y Conductores de Carga Ligera|
| Entrevistado |  Junior Quispe |
| Edad     |  23 años |
| Distrito | Los Olivos            |
| Foto | ![entrevista](images/chapter02/entrevistas-foto/entrevista-segmento-02.png) |
| Timing |  6:25 min|
| Link | https://youtu.be/sB9HQMniJHk |

---


### 2.2.3. Análisis de entrevistas

#### Segmento 1: Jefe de flota

Características
- Edad: entre 38 y 42 años.
- Ubicación: Lima, Perú.
- Roles: jefes de flota, administradores o propietarios de pequeñas empresas dedicadas al transporte y la distribución.
- Tamaño de flota: flotas reducidas de vehículos de carga ligera.
- Dispositivos: smartphone y computadora.
- Herramientas digitales: Excel, WhatsApp, documentos compartidos y herramientas básicas para organizar información.
- Uso de tecnología: emplean herramientas digitales a diario, aunque buena parte de la información de la flota todavía se registra y consolida de forma manual.

Objetivos comunes

- Mantener los vehículos disponibles y en buen estado para cumplir con las operaciones planificadas.
- Reunir en un solo lugar la información de kilometraje, mantenimientos, combustible e incidencias de cada vehículo.
- Ejecutar los mantenimientos preventivos en el momento oportuno y evitar demoras en su programación.
- Detectar con rapidez los vehículos que presentan fallas o incidencias pendientes.
- Consultar el historial de cada vehículo para tomar mejores decisiones sobre su mantenimiento y operación.

Motivaciones comunes

- Disminuir la probabilidad de fallas imprevistas durante las operaciones de transporte.
Evitar retrasos en las entregas causados por vehículos no disponibles.
- Tener un mayor control sobre los mantenimientos y los gastos de cada vehículo.
- Recibir información y alertas que permitan anticipar los próximos mantenimientos.
- Contar con una visión general de la flota sin necesidad de revisar varios archivos, mensajes o documentos.
- 
Frustraciones comunes
- Información repartida entre hojas de cálculo, mensajes de WhatsApp y documentos físicos.
- Dificultad para mantener al día el kilometraje y el estado de todos los vehículos.
- Mantenimientos que terminan realizándose después de la fecha o el kilometraje recomendado.
- Dificultad para consultar con rapidez los gastos, incidencias e historial de mantenimiento de un vehículo.
- Fallas inesperadas que pueden provocar retrasos y obligar a reorganizar las operaciones.


#### Segmento 2: Conductor de carga ligera
Características
- Edad: adultos en edad laboral con experiencia como conductores de vehículos de carga ligera.
- Ubicación: Lima, Perú.
- Roles: conductores de vehículos de carga ligera vinculados directamente con la operación diaria de las unidades.
- Experiencia: experiencia práctica en conducción, inspección básica y operación de vehículos de carga ligera.
- Dispositivos: principalmente smartphone durante la jornada de trabajo.
- Herramientas digitales: WhatsApp, aplicaciones de ubicación y otras herramientas móviles usadas durante las operaciones.
- Uso de tecnología: utilizan herramientas móviles con frecuencia y necesitan registrar información de manera rápida debido a las características de su trabajo.

Objetivos comunes
- Mantener los vehículos en condiciones adecuadas y detectar posibles problemas antes de iniciar una ruta.
- Registrar con rapidez el kilometraje, las inspecciones y las incidencias encontradas.
- Comunicar con claridad las fallas detectadas al responsable de la flota.
- Consultar información sobre mantenimientos o problemas anteriores de un vehículo cuando sea necesario.
- Contar con un proceso simple para registrar las actividades realizadas sobre cada unidad.

Motivaciones comunes
- Detectar problemas mecánicos antes de que provoquen una falla durante una operación.
- Realizar inspecciones mediante checklists sencillos que permitan verificar los principales componentes del vehículo.
- Reportar incidencias usando fotografías y descripciones que faciliten la evaluación del problema.
- Tener acceso al historial del vehículo para conocer los trabajos realizados previamente.
- Utilizar una herramienta que pueda manejarse rápidamente desde un smartphone durante la jornada laboral.

Frustraciones comunes
- Reportes de fallas e incidencias que quedan dispersos entre distintas conversaciones de WhatsApp.
- Dificultad para consultar después fotografías, observaciones o reportes hechos anteriormente.
- Falta de un historial centralizado sobre los mantenimientos realizados a cada vehículo.
- Necesidad de revisar documentos, mensajes o preguntar a otras personas para conocer trabajos anteriores.
- Formularios o procesos extensos que podrían dificultar el registro de información durante una jornada de trabajo.
---

## 2.3. Needfinding

### 2.3.1. User Personas

Las fichas de User Persona presentadas a continuación sintetizan el perfil conductual, motivaciones y dolores de los dos segmentos objetivo de Telemtrix. Estas fichas humanizan los requerimientos identificados y sirven como guía fundamental para el diseño funcional de la aplicación web y la arquitectura del producto.

##### Segmento 1: Encargados de Flota y Dueños de MYPEs Logísticas

![User Persona Segmento 1 - Carlos Mendoza](images/chapter02/Carlos-Mendoza-User%20Person.png)

##### Segmento 2: Choferes y Conductores de Carga Ligera

![User Persona Segmento 2 - Luis Quispe](images/chapter02/Luis%20Quispe-User%20Person.png)

---

### 2.3.2. User Task Matrix

Se identificaron las principales actividades operativas y de control realizadas por los encargados de flota y los conductores de carga ligera en la gestión, mantenimiento y operación diaria de los vehículos. La siguiente matriz compara la frecuencia e importancia asignada por cada segmento objetivo para priorizar las características clave de Telemtrix:

| **Task** | **Encargados de Flota y Dueños de MYPEs** <br>(Carlos Mendoza, 42 años) | | **Choferes y Conductores de Carga Ligera** <br>(Luis Quispe, 31 años) | |
| :--- | :--- | :--- | :--- | :--- |
| | **Frequency** | **Importance** | **Frequency** | **Importance** |
| Supervisar el estado general de los vehículos de la flota | Always | High | Always | High |
| Revisar el kilometraje (odómetro) de los vehículos | Often | High | Always | High |
| Verificar el estado del vehículo antes de iniciar una ruta | Sometimes | Medium | Always | High |
| Registrar o comunicar fallas mecánicas detectadas | Often | High | Sometimes | High |
| Coordinar la atención de fallas mecánicas con taller | Sometimes | High | Sometimes | Medium |
| Controlar las fechas y vencimientos de mantenimiento preventivo | Often | High | Sometimes | Medium |
| Llevar un registro del historial técnico de los vehículos | Often | High | Sometimes | Low |
| Controlar los gastos y presupuestos de reparaciones de taller | Often | High | Never | Low |
| Supervisar el consumo de combustible de las unidades | Often | High | Always | Medium |
| Informar al responsable de flota sobre incidencias en ruta | Never | Low | Sometimes | High |
| Coordinar la disponibilidad operativa de vehículos para despachos | Always | High | Sometimes | Medium |
| Realizar entregas de carga y recorridos asignados | Never | Low | Always | High |

---


### 2.3.3. User Journey Mapping

Los siguientes User Journey Maps representan el flujo operativo actual de ambos segmentos objetivo en las actividades vinculadas al mantenimiento, detección de anomalías y operación de sus vehículos, evidenciando las fricciones previas a la adopción de Telemtrix.

##### Segmento 1: Encargados de Flota y Dueños de MYPEs Logísticas

![User Journey Map - Carlos Mendoza](images/chapter02/Carlos-Mendoza-User-Journey-Map.png)

##### Segmento 2: Choferes y Conductores de Carga Ligera

![User Journey Map - Luis Quispe](images/chapter02/Luis-Quispe-User-Journey-Map.png)

---

### 2.3.4. Empathy Mapping

A partir del análisis de las entrevistas y la caracterización de los arquetipos de usuario, se elaboraron los mapas de empatía para ambos segmentos objetivo, permitiendo profundizar en sus pensamientos, percepciones del entorno, dolores y expectativas operativas frente a Telemtrix:

##### Segmento 1: Carlos Mendoza (Encargado de Flota y Dueño de MYPE)

![Empathy Map - Carlos Mendoza](images/chapter02/Carlos-Mendoza-Empathy-Map.png)

##### Segmento 2: Luis Quispe (Chofer y Conductor de Carga Ligera)

![Empathy Map - Luis Quispe](images/chapter02/Luis-Quispe-Empathy-Map.png)

---

## 2.4. Big Picture Event Storming

Para definir el alcance y comportamiento funcional de Telemtrix, se aplicó la dinámica de *Event Storming*. Este artefacto visual permite mapear el flujo integral del negocio sin ambigüedades, estructurando los eventos de dominio en orden cronológico (desde el alta de la MYPE hasta el cierre de una orden de taller). Además, identifica a los actores clave, los comandos desencadenantes, los sistemas externos integrados y las reglas de negocio que automatizan las alertas.

El diagrama evidencia los tres flujos operativos centrales de la plataforma: el onboarding multi-tenant de empresas, la recolección diaria de datos (odómetro y checklist con soporte offline) por parte del chofer, y la gestión de mantenimiento preventivo a cargo de la administración.

![Big Picture Event Storming - Telemtrix](images/chapter02/event-storming-big-picture.jpg)

---

## 2.5. Ubiquitous Language

El Lenguaje Ubicuo establece un vocabulario estandarizado y sin ambigüedades compartido entre los involucrados del negocio logístico y el equipo de ingeniería de software. Estos términos rigen la nomenclatura del modelo de dominio, las entidades de base de datos y la arquitectura técnica de Telemtrix:

| Término | Definición en el Dominio Telemtrix |
| :--- | :--- |
| **Flota (Fleet)** | Conjunto de vehículos comerciales de carga ligera administrados operativamente por una MYPE logística suscrita a la plataforma. |
| **Unidad / Vehículo (Vehicle)** | Activo de transporte individual registrado en el sistema, caracterizado por su placa, marca, modelo, año y estado operativo actual. |
| **Odómetro (Odometer)** | Valor numérico del kilometraje acumulado por un vehículo, reportado periódicamente por el chofer a través de la aplicación web responsiva. |
| **Checklist Pre-viaje (Pre-trip Checklist)** | Formulario interactivo diario completado por el conductor antes de iniciar su recorrido, que valida el estado de neumáticos, fluidos, luces e integridad física. |
| **Incidencia Mecánica (Mechanical Issue)** | Reporte de anomalía, avería o falla no programada detectada en ruta o inspección previa, acompañada opcionalmente de evidencia fotográfica. |
| **Mantenimiento Preventivo (Preventive Maintenance)** | Rutina técnica planificada (cambio de lubricantes, filtros, pastillas de freno) ejecutada en función de umbrales predeterminados de kilometraje o tiempo de uso. |
| **Mantenimiento Correctivo (Corrective Maintenance)** | Intervención mecánica de emergencia provocada por la falla o inmovilización de una unidad durante su operación comercial habitual. |
| **Alerta de Mantenimiento (Maintenance Alert)** | Notificación automática emitida por el motor de reglas cuando el odómetro o fecha límite de una pieza se aproxima o supera el umbral de servicio. |
| **Plan de Mantenimiento (Maintenance Schedule)** | Parámetros configurados por el administrador que dictan cada cuántos kilómetros o meses debe intervenirse un componente mecánico específico. |
| **Historial Técnico (Technical Log)** | Registro cronológico e inmutable de todos los mantenimientos, inspecciones pre-viaje, recambios de piezas y gastos de taller asociados a un vehículo. |
| **Estado Operativo (Operational Status)** | Clasificación técnica del vehículo en tiempo real dentro del panel web: *Disponible* (apto para ruta), *En Mantenimiento* (en taller) o *Inoperativo* (parada crítica). |
| **Encargado de Flota (Fleet Manager)** | Usuario con privilegios de gestión que administra vehículos, aprueba intervenciones de taller, supervisa el presupuesto y monitorea el estado de la flota. |
| **Chofer (Driver)** | Usuario operativo asignado a un vehículo que realiza el registro de odómetro inicial/final y completa la verificación física pre-viaje desde su dispositivo móvil. |
| **Suscripción SaaS (SaaS Subscription)** | Membresía periódica basada en una tarifa fija por vehículo activo registrado, que otorga acceso a las funcionalidades y almacenamiento del sistema. |

---


# Capítulo III: Requirements Specification

## 3.1. User Stories

En esta sección se especifican los requisitos funcionales del sistema mediante un conjunto estructurado de Épicas (Epics), Historias de Usuario (User Stories) e Historias Técnicas (Technical Stories). Las historias cubren el sitio web estático (Landing Page), la aplicación web responsiva y los servicios web (RESTful API), integrando criterios de aceptación verificables bajo la sintaxis Gherkin (Scenario, Given-When-Then).

| Epic / Story ID | Título | Descripción | Criterios de Aceptación | Relacionado con (Epic ID) |
| :--- | :--- | :--- | :--- | :--- |
| **EP01** | Landing Page y Captación | Proveer un sitio web estático que presente el modelo de negocio, planes de suscripción y capture prospectos comerciales. | N/A (Contenedor de requisitos de captación web) | N/A |
| **EP01/US01** | Visualizar Propuesta de Valor y Beneficios | **Como** visitante del segmento encargado de flota,<br>**deseo** visualizar los beneficios y características de Telemtrix,<br>**para** evaluar si resuelve los sobrecostos de mantenimiento de mi empresa. | **Escenario 1: Navegación por beneficios clave**<br>**Dado que** el visitante ingresa a la página principal,<br>**cuando** se desplaza por la sección de características,<br>**entonces** visualiza la propuesta de ahorro preventivo, inspección digital y sin inversión en hardware.<br><br>**Escenario 2: Redirección hacia registro**<br>**Dado que** el visitante revisa la sección principal,<br>**cuando** presiona el botón de llamada a la acción (CTA) "Iniciar Prueba Gratuita",<br>**entonces** el navegador lo redirige al formulario de registro de la aplicación web. | EP01 |
| **EP01/US02** | Consultar Planes y Tarifas SaaS | **Como** visitante corporativo,<br>**deseo** revisar la tabla comparativa de precios por vehículo,<br>**para** calcular el presupuesto mensual requerido para mi flota. | **Escenario 1: Consulta de tarifas vigentes**<br>**Dado que** el visitante navega hasta la sección de precios,<br>**cuando** observa los planes disponibles,<br>**entonces** visualiza el costo mensual por vehículo y las funciones incluidas en cada nivel.<br><br>**Escenario 2: Enlace a suscripción**<br>**Dado que** el visitante selecciona un plan tarifario,<br>**cuando** hace clic en "Elegir Plan",<br>**entonces** es derivado a la vista de suscripción con el plan preseleccionado. | EP01 |
| **EP01/US03** | Envío de Formulario de Contacto Comercial | **Como** visitante interesado en una solución corporativa,<br>**deseo** enviar mis datos mediante un formulario de contacto,<br>**para** solicitar una demostración guiada y asesoría técnica. | **Escenario 1: Envío exitoso de consulta**<br>**Dado que** el visitante ingresa su nombre, correo corporativo, teléfono y tamaño de flota en el formulario,<br>**cuando** presiona el botón "Solicitar Asesoría",<br>**entonces** el sistema almacena el prospecto y muestra un mensaje de confirmación de envío.<br><br>**Escenario 2: Campos obligatorios incompletos**<br>**Dado que** el visitante omite el correo o teléfono de contacto,<br>**cuando** intenta enviar el formulario,<br>**entonces** el sistema bloquea el envío y resalta en rojo los campos obligatorios faltantes. | EP01 |
| **EP02** | Onboarding B2B y Suscripción | Gestionar el alta de empresas de transporte bajo una arquitectura multi-tenant y la activación de membresías de servicio. | N/A (Contenedor de requisitos de afiliación SaaS) | N/A |
| **EP02/US04** | Registro de Organización MYPE | **Como** encargado de flota,<br>**deseo** registrar los datos de mi empresa en la plataforma,<br>**para** disponer de un espacio de trabajo aislado (tenant) y gestionar mis vehículos. | **Escenario 1: Registro exitoso de cuenta**<br>**Dado que** el usuario ingresa RUC válido, razón social, correo y contraseña segura,<br>**cuando** confirma el envío del formulario,<br>**entonces** el sistema crea la cuenta de la organización y solicita la activación del plan.<br><br>**Escenario 2: RUC o correo duplicado**<br>**Dado que** el usuario introduce un RUC o correo previamente registrado,<br>**cuando** intenta crear la cuenta,<br>**entonces** el sistema rechaza la operación y muestra una notificación de duplicidad sin crear el registro. | EP02 |
| **EP02/US05** | Pago de Membresía Mensual | **Como** encargado de flota,<br>**deseo** afiliar un medio de pago con tarjeta,<br>**para** mantener activa la suscripción y el acceso operativo de mis conductores. | **Escenario 1: Transacción exitosa**<br>**Dado que** el usuario ingresa datos válidos de tarjeta de crédito/débito en la pasarela,<br>**cuando** procesa el pago del periodo,<br>**entonces** el sistema registra el cobro, actualiza la membresía a "Activa" y emite el comprobante digital.<br><br>**Escenario 2: Fondos insuficientes o tarjeta rechazada**<br>**Dado que** la pasarela de pagos rechaza la transacción bancaria,<br>**cuando** se intenta efectuar el cobro,<br>**entonces** el sistema mantiene la cuenta en estado "Pendiente de Pago" e informa el motivo del rechazo. | EP02 |
| **EP02/US06** | Gestión de Usuarios Conductores | **Como** encargado de flota,<br>**deseo** crear accesos y credenciales para mis conductores asociados a la empresa,<br>**para** que puedan identificarse en la aplicación web responsiva desde sus teléfonos móviles. | **Escenario 1: Alta de chofer exitosa**<br>**Dado que** el encargado completa los nombres, apellidos, número de brevete y teléfono del chofer,<br>**cuando** confirma la creación del usuario,<br>**entonces** el sistema genera un PIN/credencial de acceso y vincula al chofer con la empresa.<br><br>**Escenario 2: Asignación de unidad vehicular**<br>**Dado que** el chofer ya está dado de alta,<br>**cuando** el encargado lo asocia a una placa vehicular específica,<br>**entonces** el chofer visualiza dicha unidad preseleccionada al iniciar sesión. | EP02 |
| **EP03** | Gestión de Flota y Mantenimiento Preventivo | Proveer herramientas administrativas para dar de alta unidades, definir reglas de kilometraje y registrar órdenes de taller. | N/A (Contenedor de administración de flota) | N/A |
| **EP03/US07** | Alta de Unidades Vehiculares | **Como** encargado de flota,<br>**deseo** dar de alta vehículos con placa, marca, modelo y año,<br>**para** incorporarlos al seguimiento técnico de la empresa. | **Escenario 1: Creación de unidad**<br>**Dado que** el usuario completa los datos obligatorios de la unidad,<br>**cuando** guarda el registro,<br>**entonces** el vehículo se almacena en el sistema con estado operativo inicial "Disponible".<br><br>**Escenario 2: Placa vehicular duplicada**<br>**Dado que** se ingresa una placa ya existente dentro de la misma organización,<br>**cuando** se solicita el registro,<br>**entonces** el sistema impide el guardado y exige corregir el dato. | EP03 |
| **EP03/US08** | Configuración de Umbrales de Servicio | **Como** encargado de flota,<br>**deseo** parametrizar el límite de kilometraje para revisiones (ej. aceite cada 5,000 km),<br>**para** que la plataforma detecte automáticamente la proximidad del servicio. | **Escenario 1: Definición de plan de mantenimiento**<br>**Dado que** el usuario selecciona un vehículo y un componente mecánico,<br>**cuando** asigna el intervalo de kilometraje y guarda los cambios,<br>**entonces** el motor de monitoreo asocia dicha regla al historial de la unidad.<br><br>**Escenario 2: Valor de intervalo no numérico o negativo**<br>**Dado que** se ingresa un valor de intervalo menor o igual a cero,<br>**cuando** se intenta guardar la regla,<br>**entonces** el sistema invalida el formulario y solicita un kilometraje positivo válido. | EP03 |
| **EP03/US09** | Registro y Liquidación de Taller | **Como** encargado de flota,<br>**deseo** registrar los costos y repuestos cambiados al culminar un servicio mecánico,<br>**para** actualizar el historial técnico e inicializar el contador de desgaste. | **Escenario 1: Cierre de orden preventiva**<br>**Dado que** un vehículo concluye su atención en el taller mecánico,<br>**cuando** el encargado registra el costo, factura y detalle de servicios efectuados,<br>**entonces** la unidad retorna a estado "Disponible" y el kilometraje de referencia se actualiza a la lectura actual.<br><br>**Escenario 2: Historial técnico inmutable**<br>**Dado que** se liquida la orden de trabajo,<br>**cuando** se consulta la ficha del vehículo,<br>**entonces** el nuevo mantenimiento figura listado cronológicamente en el historial técnico histórico. | EP03 |
| **EP03/US10** | Consulta de Historial Técnico de Unidad | **Como** encargado de flota,<br>**deseo** consultar la cronología completa de intervenciones, checklists y gastos de una unidad,<br>**para** evaluar la rentabilidad del vehículo y detectar fallas mecánicas repetitivas. | **Escenario 1: Filtrado de intervenciones históricas**<br>**Dado que** el usuario selecciona una placa vehicular,<br>**cuando** abre la pestaña de historial técnico,<br>**entonces** visualiza la lista en orden descendente de mantenimientos, fechas, talleres y costos asociados.<br><br>**Escenario 2: Descarga de reporte consolidado**<br>**Dado que** el vehículo cuenta con registros de taller,<br>**cuando** el usuario presiona "Exportar Resumen",<br>**entonces** el sistema genera un archivo estructurado con el balance acumulado de gastos técnicos. | EP03 |
| **EP04** | Operación en Ruta y Verificación Diaria | Proveer a los choferes interfaces web responsivas para ingresar el odómetro e inspeccionar la unidad con tolerancia a fallos de red. | N/A (Contenedor de operación de conductores) | N/A |
| **EP04/US11** | Registro Diario de Odómetro | **Como** chofer,<br>**deseo** registrar la lectura del kilometraje antes de iniciar mi ruta,<br>**para** mantener informado al sistema sobre el uso acumulado del vehículo. | **Escenario 1: Lectura de kilometraje válida**<br>**Dado que** el chofer selecciona su unidad asignada,<br>**cuando** digita un kilometraje mayor o igual al último registrado y confirma,<br>**entonces** el sistema almacena la lectura y actualiza el contador de la flota.<br><br>**Escenario 2: Lectura incoherente (menor a la previa)**<br>**Dado que** el chofer ingresa un kilometraje inferior al último valor histórico guardado,<br>**cuando** presiona confirmar,<br>**entonces** el sistema emite una advertencia de inconsistencia y solicita corroborar el número. | EP04 |
| **EP04/US12** | Checklist Pre-viaje con Sincronización Offline | **Como** chofer,<br>**deseo** completar la inspección física diaria (luces, fluidos, llantas) aun sin cobertura de internet,<br>**para** no demorar mi salida en cocheras subterráneas o zonas remotas. | **Escenario 1: Inspección completada sin conexión**<br>**Dado que** el dispositivo se encuentra sin acceso a red de datos,<br>**cuando** el chofer llena el formulario y presiona "Finalizar Inspección",<br>**entonces** los datos se guardan localmente en el almacenamiento del navegador.<br><br>**Escenario 2: Sincronización automática de datos**<br>**Dado que** existen inspecciones almacenadas localmente en el dispositivo,<br>**cuando** el navegador recupera la conexión a internet,<br>**entonces** la aplicación envía los registros pendientes al servidor en segundo plano sin intervención del usuario. | EP04 |
| **EP04/US13** | Reporte Inmediato de Incidencia Mecánica | **Como** chofer,<br>**deseo** reportar una avería o ruido anormal durante el trayecto con descripción y nivel de severidad,<br>**para** alertar al encargado de flota antes de que el vehículo quede inoperativo. | **Escenario 1: Envío de reporte de falla en ruta**<br>**Dado que** el chofer detecta un desperfecto durante su jornada,<br>**cuando** selecciona la categoría de la falla (frenos, motor, eléctrico) y confirma el envío,<br>**entonces** el sistema cambia la unidad a "Estado de Advertencia" y notifica al encargado.<br><br>**Escenario 2: Falla crítica con inmovilización**<br>**Dado que** la avería impide el desplazamiento del camión,<br>**cuando** el chofer marca el reporte como "Crítico / Varado",<br>**entonces** el vehículo pasa de inmediato a estado "Inoperativo" en el panel central. | EP04 |
| **EP05** | RESTful API y Servicios de Backend | Proveer servicios web RESTful seguros y desacoplados para la persistencia, consulta y lógica de negocio de Telemtrix. | N/A (Contenedor de endpoints y lógica técnica) | N/A |
| **EP05/TS01** | Endpoint de Registro de Lectura de Odómetro | **Como** Developer,<br>**deseo** exponer un endpoint RESTful seguro `POST /api/v1/vehicles/{id}/odometer-records`,<br>**para** que la aplicación cliente envíe y valide las mediciones de kilometraje. | **Escenario 1: Petición con datos válidos (HTTP 201 Created)**<br>**Dado que** el cliente envía una solicitud `POST` con un token JWT válido y un payload JSON con kilometraje consistente,<br>**cuando** el servicio procesa la solicitud,<br>**entonces** persiste el registro en base de datos y retorna un código de respuesta `201 Created` con el ID generado.<br><br>**Escenario 2: Carga útil inválida o kilometraje inconsistente (HTTP 400 Bad Request)**<br>**Dado que** la solicitud contiene un valor de kilometraje inferior al registro previo,<br>**cuando** el controlador valida las reglas de negocio,<br>**entonces** rechaza la persistencia y retorna un código `400 Bad Request` detallando el error en formato JSON. | EP05 |
| **EP05/TS02** | Endpoint del Motor de Evaluación de Alertas | **Como** Developer,<br>**deseo** proveer un endpoint `GET /api/v1/fleets/{id}/maintenance-alerts`,<br>**para** consultar las unidades vehiculares que alcanzaron el umbral de servicio. | **Escenario 1: Consulta de alertas pendientes (HTTP 200 OK)**<br>**Dado que** el cliente envía una solicitud `GET` autenticada con el identificador de flota,<br>**cuando** el servicio ejecuta el cálculo comparativo entre odómetro actual y plan preventivo,<br>**entonces** devuelve un código `200 OK` junto con la lista serializada de vehículos que requieren mantenimiento.<br><br>**Escenario 2: Solicitud no autenticada (HTTP 401 Unauthorized)**<br>**Dado que** la solicitud carece de encabezado `Authorization` con token válido,<br>**cuando** el filtro de seguridad intercepta la petición,<br>**entonces** rechaza el acceso retornando un código de error `401 Unauthorized`. | EP05 |
| **EP05/TS03** | Endpoint de Persistencia de Checklists Pre-viaje | **Como** Developer,<br>**deseo** exponer el endpoint `POST /api/v1/inspections`,<br>**para** registrar las verificaciones pre-viaje procesadas desde el cliente web. | **Escenario 1: Registro de inspección (HTTP 201 Created)**<br>**Dado que** la petición incluye los ítems inspeccionados y el identificador de la unidad,<br>**cuando** el servicio valida la estructura del payload JSON,<br>**entonces** persiste la inspección y responde con estado `201 Created`.<br><br>**Escenario 2: Formato de inspección no válido (HTTP 422 Unprocessable Entity)**<br>**Dado que** faltan parámetros requeridos de validación física,<br>**cuando** el modelo de datos ejecuta la validación de campos,<br>**entonces** devuelve un código `422 Unprocessable Entity`. | EP05 |

## 3.2. Impact Mapping

Este Impact Mapping representa la síntesis estratégica de las historias de usuario definidas para Telemtrix, estructurado a partir del objetivo principal de negocio (Goal) y articulado sobre los dos segmentos objetivo del proyecto: el encargado de flota y el chofer de carga ligera. A partir de ellos, el mapa se desglosa en impactos (Impacts), que detallan cómo la solución influye y beneficia directamente el comportamiento y las actividades diarias del usuario, y en entregables (Deliverables), que especifican los componentes y módulos funcionales que se le proporcionarán dentro de la aplicación para materializar dicho valor.

![Impact Mapping - Telemtrix](images/chapter03/telemtrix-impact-mapping.png)


## 3.3. Product Backlog

El Product Backlog de Telemtrix centraliza y prioriza el conjunto completo de Historias de Usuario e Historias Técnicas requeridas para el desarrollo del producto digital. La priorización está estrictamente guiada por el valor estratégico aportado al modelo de negocio: en primer lugar se ubican las historias del Landing Page para habilitar la captación temprana desde el Sprint 1; en segundo lugar se posicionan las funcionalidades centrales de recolección de datos operativos (odómetro y checklist con soporte offline); en tercer lugar se sitúa el motor de reglas y alertas preventivas junto a la gestión de taller; posteriormente se integran los servicios backend y flujos de suscripción; y finalmente los módulos de gestión y administración de usuarios.

La estimación de esfuerzo se realizó mediante la escala estándar de Fibonacci (1, 2, 3, 5 y 8 Story Points), reflejando la complejidad relativa y técnica de cada ítem de trabajo.

| # Orden | User Story Id | Título | Descripción | Story Points |
| :---: | :---: | :--- | :--- | :---: |
| 1 | EP01/US01 | Visualizar Propuesta de Valor y Beneficios | Como visitante del segmento encargado de flota, deseo visualizar los beneficios y características de Telemtrix, para evaluar si resuelve los sobrecostos de mantenimiento de mi empresa. | 3 |
| 2 | EP01/US02 | Consultar Planes y Tarifas SaaS | Como visitante corporativo, deseo revisar la tabla comparativa de precios por vehículo, para calcular el presupuesto mensual requerido para mi flota. | 2 |
| 3 | EP01/US03 | Envío de Formulario de Contacto Comercial | Como visitante interesado en una solución corporativa, deseo enviar mis datos mediante un formulario de contacto, para solicitar una demostración guiada y asesoría técnica. | 2 |
| 4 | EP04/US11 | Registro Diario de Odómetro | Como chofer, deseo registrar la lectura del kilometraje antes de iniciar mi ruta, para mantener informado al sistema sobre el uso acumulado del vehículo. | 3 |
| 5 | EP04/US12 | Checklist Pre-viaje con Sincronización Offline | Como chofer, deseo completar la inspección física diaria (luces, fluidos, llantas) aun sin cobertura de internet, para no demorar mi salida en cocheras subterráneas o zonas remotas. | 5 |
| 6 | EP04/US13 | Reporte Inmediato de Incidencia Mecánica | Como chofer, deseo reportar una avería o ruido anormal durante el trayecto con descripción y nivel de severidad, para alertar al encargado de flota antes de que el vehículo quede inoperativo. | 3 |
| 7 | EP03/US08 | Configuración de Umbrales de Servicio | Como encargado de flota, deseo parametrizar el límite de kilometraje para revisiones (ej. aceite cada 5,000 km), para que la plataforma detecte automáticamente la proximidad del servicio. | 3 |
| 8 | EP03/US09 | Registro y Liquidación de Taller | Como encargado de la flota, deseo registrar los costos y repuestos cambiados al culminar un servicio mecánico, para actualizar el historial técnico e inicializar el contador de desgaste. | 5 |
| 9 | EP03/US10 | Consulta de Historial Técnico de Unidad | Como encargado de flota, deseo consultar la cronología completa de intervenciones, checklists y gastos de una unidad, para evaluar la rentabilidad del vehículo y detectar fallas mecánicas repetitivas. | 3 |
| 10 | EP03/US07 | Alta de Unidades Vehiculares | Como encargado de flota, deseo dar de alta vehículos con placa, marca, modelo y año, para incorporarlos al seguimiento técnico de la empresa. | 3 |
| 11 | EP02/US05 | Pago de Membresía Mensual | Como encargado de flota, deseo afiliar un medio de pago con tarjeta, para mantener activa la suscripción y el acceso operativo de mis conductores. | 5 |
| 12 | EP02/US04 | Registro de Organización MYPE | Como encargado de flota, deseo registrar los datos de mi empresa en la plataforma, para disponer de un espacio de trabajo aislado (tenant) y gestionar mis vehículos. | 3 |
| 13 | EP02/US06 | Gestión de Usuarios Conductores | Como encargado de flota, deseo crear accesos y credenciales para mis conductores asociados a la empresa, para que puedan identificarse en la aplicación web responsiva desde sus teléfonos móviles. | 3 |
| 14 | EP05/TS01 | Endpoint de Registro de Lectura de Odómetro | Como Developer, deseo exponer un endpoint RESTful seguro POST /api/v1/vehicles/{id}/odometer-records, para que la aplicación cliente envíe y valide las mediciones de kilometraje. | 3 |
| 15 | EP05/TS02 | Endpoint del Motor de Evaluación de Alertas | Como Developer, deseo proveer un endpoint GET /api/v1/fleets/{id}/maintenance-alerts, para consultar las unidades vehiculares que alcanzaron el umbral de servicio. | 5 |
| 16 | EP05/TS03 | Endpoint de Persistencia de Checklists Pre-viaje | Como Developer, deseo exponer el endpoint POST /api/v1/inspections, para registrar las verificaciones pre-viaje procesadas desde el cliente web. | 3 |

---

### Enlace al Tablero de Gestión del Backlog

* **Herramienta de Gestión:** Trello
* **Enlace Público del Product Backlog:** [https://trello.com/b/6aadcb3e/telemtrix-product-backlog](https://trello.com/b/6aadcb3e/telemtrix-product-backlog)
* 
![Product Backlog Board - Telemtrix](images/chapter03/telemtrix-product-backlog.png)


# Capítulo IV: Product Design
## 4.1. Style Guidelines

Las Style Guidelines de Motus establecen los lineamientos visuales y de comunicación que orientarán el diseño de la landing page y de la aplicación web. Estos lineamientos permiten mantener una identidad visual consistente y facilitar una experiencia clara para los dos principales tipos de usuario: los encargados de flota y los conductores de carga ligera.

La propuesta visual de Motus busca transmitir confianza, prevención, control y agilidad. Por ello, se adopta un estilo moderno y predominantemente claro, evitando interfaces excesivamente oscuras o sobrecargadas y priorizando la rápida comprensión de la información relacionada con vehículos, mantenimientos, alertas e incidencias.

### 4.1.1. General Style Guidelines
#### Branding

Motus es la solución digital desarrollada por Telemtrix para facilitar la gestión y el mantenimiento preventivo de flotas de carga ligera. Su identidad visual busca representar movimiento, prevención y control, manteniendo una apariencia moderna, tecnológica y accesible.

El logotipo de Motus constituye el principal identificador visual del producto. Su diseño integra el concepto de movimiento mediante la representación de una carretera dentro de la letra inicial de la marca, relacionando directamente la identidad del producto con la operación continua de los vehículos.

<p align="center">
  <img src="images/chapter04/Motus-Logo.png" alt="Motus Logo" width="600">
</p>

El logotipo debe mantener sus proporciones originales y contar con suficiente espacio libre a su alrededor para conservar su legibilidad. Se priorizará su utilización sobre fondos blancos o de tonalidades claras.
#### Color Palette

La paleta de colores de Motus combina principalmente tonalidades azules y verdes con fondos claros. El azul representa confianza, estabilidad y control, mientras que el verde se relaciona con movimiento, disponibilidad y prevención. Adicionalmente, se incorporan colores de estado que permiten comunicar visualmente advertencias e incidencias dentro de la plataforma.

La siguiente paleta presenta los colores establecidos para la identidad visual de Motus:
<p align="center">
  <img src="images/chapter04/Motus-Color-Palette.png" alt="Motus Color Palette" width="900">
</p>

| Color | Código HEX | Aplicación |
|---|---|---|
| Azul Motus | `#1E4D6B` | Identidad de marca, títulos y navegación |
| Verde Motus | `#27A67A` | Acciones principales y estados positivos |
| Verde claro | `#E8F6F1` | Fondos destacados y elementos secundarios |
| Ámbar | `#F4A62A` | Advertencias y mantenimientos próximos |
| Rojo | `#E05252` | Fallas, incidencias y estados críticos |
| Gris claro | `#F5F8FA` | Fondos secundarios |
| Gris oscuro | `#263238` | Texto principal |
| Blanco | `#FFFFFF` | Fondo principal y tarjetas |

Los colores de estado mantienen un significado consistente dentro de Motus: el verde identifica condiciones normales o vehículos disponibles, el ámbar señala situaciones que requieren atención, como mantenimientos próximos, y el rojo se reserva para incidencias, mantenimientos vencidos o estados críticos.

#### Typography

Motus utiliza **Inter** como tipografía principal debido a su legibilidad, simplicidad y adecuada visualización en interfaces digitales. Su uso permite mantener una experiencia consistente tanto en la landing page como en la aplicación web responsiva.

La siguiente referencia visual establece la familia tipográfica y las principales jerarquías utilizadas por Motus:

<p align="center">
  <img src="images/chapter04/Motus-Typography.png" alt="Motus Typography" width="700">
</p>

La jerarquía tipográfica se establece de la siguiente manera:

- **Inter Bold (700):** títulos principales y encabezados de mayor jerarquía.
- **Inter SemiBold (600):** subtítulos y elementos destacados.
- **Inter Medium (500):** botones, etiquetas y elementos de navegación.
- **Inter Regular (400):** párrafos, descripciones y contenido general.

El tamaño y peso de los textos deberán mantener una jerarquía visual clara, facilitando la lectura y evitando la saturación de información.

#### Spacing and Visual Elements

Motus utiliza un sistema de espaciado basado en múltiplos de 8 px, permitiendo mantener una distribución consistente entre textos, botones, tarjetas y demás componentes de la interfaz.

Los elementos visuales mantienen formas simples, bordes ligeramente redondeados y espacios en blanco suficientes para separar adecuadamente la información. Las tarjetas y contenedores presentan una apariencia limpia, evitando sombras excesivas o elementos decorativos que puedan distraer al usuario.

La iconografía será sencilla y fácilmente reconocible, utilizando representaciones relacionadas con vehículos, mantenimiento, kilometraje, combustible, alertas, fotografías y listas de verificación.

#### Communication Tone

La comunicación de Motus será clara, directa y profesional. Debido a que la plataforma será utilizada durante actividades operativas, los mensajes deberán ser breves y fáciles de comprender, evitando términos técnicos innecesarios.

El tono de comunicación de Motus se caracteriza por ser:

- **Serio antes que divertido**, debido al contexto de mantenimiento y operación vehicular.
- **Cercano antes que excesivamente formal**, utilizando instrucciones sencillas y comprensibles.
- **Respetuoso**, especialmente en mensajes de error y advertencias.
- **Calmado antes que alarmista**, comunicando claramente las incidencias y las acciones recomendadas.

Por ejemplo, ante un mantenimiento vencido se priorizará un mensaje como *“El mantenimiento de frenos está vencido. Programa una revisión para mantener el vehículo disponible”*, evitando mensajes excesivamente alarmistas o difíciles de interpretar.

#### Design Principles

El diseño de Motus se desarrolla considerando los siguientes principios:

- **Claridad:** La información relevante debe poder identificarse rápidamente, evitando interfaces sobrecargadas.
- **Consistencia:** Los colores, componentes, iconos y estados deben conservar el mismo significado en toda la plataforma.
- **Prevención:** La interfaz debe destacar información que permita anticipar mantenimientos y posibles incidencias.
- **Accesibilidad:** Los elementos deben utilizar textos legibles, contraste adecuado y etiquetas comprensibles.
- **Eficiencia:** Las acciones frecuentes, como registrar kilometraje, completar un checklist o reportar una incidencia, deben realizarse mediante flujos simples y con la menor cantidad posible de pasos.

### 4.1.2. Web Style Guidelines

Las Web Style Guidelines de Motus establecen los criterios visuales y de interacción que se aplicarán tanto en la landing page como en la aplicación web responsiva. Su objetivo es mantener una experiencia consistente, intuitiva y adaptable a diferentes tamaños de pantalla.

La interfaz seguirá un enfoque predominantemente claro y minimalista, utilizando espacios en blanco, jerarquías visuales definidas y componentes fácilmente reconocibles. Debido a que Motus será utilizado tanto por encargados de flota desde computadoras como por conductores desde dispositivos móviles, se priorizará un diseño responsive y una navegación sencilla.

#### Navigation

La navegación utilizará una estructura simple y fácilmente reconocible. En la landing page se empleará una barra de navegación horizontal en escritorio, mientras que en dispositivos móviles se adaptará a un menú compacto.

El logotipo de Motus se ubicará en la parte izquierda de la navegación y los principales accesos se distribuirán de manera ordenada, destacando visualmente las acciones principales mediante el color Verde Motus.

#### Buttons

Los botones tendrán un diseño simple, bordes ligeramente redondeados y textos breves que indiquen claramente la acción que realizará el usuario.

Se utilizarán tres variantes principales:

- **Primary Button:** fondo Verde Motus (#27A67A) y texto blanco. Se utilizará para acciones principales.
- **Secondary Button:** fondo blanco, borde Azul Motus (#1E4D6B) y texto del mismo color.
- **Destructive Button:** color rojo (#E05252) para acciones que requieran especial atención, como eliminar o cancelar determinados registros.

Los botones deberán presentar cambios visuales en estados como *hover*, *focus* y *disabled*, permitiendo que el usuario identifique fácilmente si un elemento es interactivo.

#### Cards and Containers

Las tarjetas se utilizarán para organizar información relacionada con vehículos, mantenimientos, incidencias, alertas y otros elementos relevantes del sistema.

Estas utilizarán fondos blancos, bordes suaves, esquinas ligeramente redondeadas y sombras discretas. La información más importante deberá ocupar una posición visual destacada, evitando incorporar contenido innecesario dentro de una misma tarjeta.

#### Forms and Inputs

Los formularios mantendrán una estructura sencilla y ordenada. Cada campo contará con una etiqueta visible que indique claramente la información requerida.

Los campos de entrada utilizarán fondos claros, bordes definidos y estados visuales diferenciados para indicar selección, error o deshabilitación. Los mensajes de validación serán breves y explicarán al usuario cómo corregir la información ingresada.

En dispositivos móviles, los campos y controles tendrán dimensiones adecuadas para facilitar la interacción táctil.

#### Alerts and Status

Las alertas y estados utilizarán tanto colores como textos e iconos para comunicar su significado, evitando depender exclusivamente del color.

- **Verde:** vehículo disponible o condición normal.
- **Ámbar:** mantenimiento próximo o situación que requiere atención.
- **Rojo:** incidencia crítica, mantenimiento vencido o vehículo inoperativo.

Las alertas deberán presentar información breve y, cuando corresponda, indicar claramente la acción que puede realizar el usuario.

#### Icons

La iconografía mantendrá un estilo simple y consistente. Se utilizarán iconos reconocibles para representar acciones y conceptos como vehículos, mantenimiento, kilometraje, combustible, checklist, fotografías, notificaciones e incidencias.

Siempre que sea necesario, los iconos estarán acompañados por etiquetas de texto para evitar ambigüedades.

#### Responsive Design

La interfaz de Motus seguirá un enfoque responsive que permita su correcta utilización en computadoras, tablets y dispositivos móviles.

En pantallas pequeñas, los componentes se reorganizarán verticalmente, la navegación se simplificará y las acciones principales mantendrán un tamaño adecuado para la interacción táctil.

Se priorizarán especialmente los flujos utilizados por los conductores, como el registro del odómetro, la realización del checklist pre-viaje y el reporte de incidencias, buscando reducir la cantidad de pasos necesarios para completar estas acciones.

## 4.2. Information Architecture

La arquitectura de información de Motus se ha definido con el objetivo de organizar el contenido de manera clara y facilitar que los usuarios encuentren rápidamente la información que necesitan. La estructura considera tanto la landing page, orientada a presentar la propuesta de valor y las principales funcionalidades del producto, como la aplicación web, donde los usuarios realizan tareas relacionadas con la gestión y mantenimiento de los vehículos.

La organización de la información prioriza una navegación sencilla, etiquetas comprensibles y una jerarquía que permita acceder rápidamente a las funcionalidades más importantes de acuerdo con las necesidades de cada tipo de usuario.

### 4.2.1. Organization Systems

Motus emplea principalmente un sistema de organización jerárquico, complementado con una organización por audiencia y por tópicos. Esta combinación permite estructurar el contenido según su importancia y separar las funcionalidades de acuerdo con las necesidades de los encargados de flota y los conductores.

#### Organización jerárquica

La información se distribuye desde contenidos generales hacia contenidos más específicos. En la landing page, el usuario comienza con una presentación general de Motus y posteriormente puede conocer sus beneficios, funcionalidades, funcionamiento y opciones de acceso.

En la aplicación web, la información principal se presenta inicialmente mediante un dashboard que resume el estado de la flota. Desde este punto, el encargado de flota puede acceder a información más específica relacionada con vehículos, mantenimientos, incidencias, alertas e historiales.

#### Organización por audiencia

La estructura considera las necesidades de los dos principales segmentos de usuario:

- **Encargados de flota:** requieren acceder principalmente al estado general de los vehículos, mantenimientos, alertas, incidencias e historial técnico.
- **Conductores:** requieren accesos rápidos al vehículo asignado, registro de odómetro, checklist pre-viaje y reporte de incidencias.

Esta separación permite priorizar las funcionalidades más relevantes para cada usuario y evitar mostrar información innecesaria durante sus tareas habituales.

#### Organización por tópicos

Las funcionalidades se agrupan de acuerdo con el tipo de información que representan. Los principales tópicos considerados son:

- Vehículos
- Mantenimiento
- Checklists
- Incidencias
- Alertas
- Historial técnico
- Odómetro y combustible
- Gestión de la flota

Esta organización permite que los usuarios relacionen cada sección con una actividad específica y encuentren la información de forma predecible.
### 4.2.2. Labeling Systems

El sistema de etiquetado de Motus utiliza términos breves, descriptivos y relacionados directamente con las actividades que realizan los usuarios. Se evita el uso de términos técnicos innecesarios para facilitar la comprensión tanto de los encargados de flota como de los conductores.

Las etiquetas principales de la aplicación se mantienen alineadas con los conceptos utilizados dentro del dominio de Motus. Entre las principales se encuentran:

- **Inicio:** acceso a la vista principal o dashboard.
- **Vehículos:** consulta y gestión de las unidades registradas.
- **Mantenimientos:** planificación y seguimiento del mantenimiento de los vehículos.
- **Checklists:** registro y consulta de las inspecciones pre-viaje.
- **Incidencias:** registro y seguimiento de fallas o problemas detectados.
- **Alertas:** visualización de mantenimientos próximos, vencidos u otras situaciones que requieren atención.
- **Historial:** consulta de mantenimientos, inspecciones e incidencias registradas.
- **Mi vehículo:** acceso del conductor a la información de la unidad que tiene asignada.
- **Registrar odómetro:** acción para ingresar el kilometraje actual del vehículo.
- **Reportar incidencia:** acción para registrar una falla o anomalía detectada.

En los botones se utilizarán etiquetas orientadas a acciones, como `Registrar`, `Guardar`, `Reportar`, `Programar`, `Ver detalle` o `Completar checklist`, permitiendo que el usuario pueda anticipar el resultado de cada interacción.
### 4.2.3. SEO Tags and Meta Tags

La landing page de Motus utilizará etiquetas SEO y metadatos que permitan describir correctamente el producto para los motores de búsqueda y facilitar su identificación por potenciales usuarios interesados en soluciones para gestión y mantenimiento de flotas.

Se establecen inicialmente los siguientes metadatos:

| Meta Tag | Contenido |
|---|---|
| **Title** | Motus - Gestión y mantenimiento preventivo de flotas |
| **Description** | Motus facilita la gestión de flotas de carga ligera mediante mantenimiento preventivo, control de kilometraje, checklists, alertas y reporte de incidencias. |
| **Keywords** | gestión de flotas, mantenimiento preventivo, flotas de vehículos, mantenimiento vehicular, control de kilometraje, logística, Motus |
| **Author** | Telemtrix |

Su implementación en la landing page seguirá una estructura similar a la siguiente:

```html
<title>Motus - Gestión y mantenimiento preventivo de flotas</title>

<meta
  name="description"
  content="Motus facilita la gestión de flotas de carga ligera mediante mantenimiento preventivo, control de kilometraje, checklists, alertas y reporte de incidencias."
>

<meta
  name="keywords"
  content="gestión de flotas, mantenimiento preventivo, flotas de vehículos, mantenimiento vehicular, control de kilometraje, logística, Motus"
>

<meta name="author" content="Telemtrix">
```

Estos metadatos buscan representar de manera directa el propósito del producto y mantener coherencia entre el contenido presentado en la landing page y los términos relacionados con su propuesta de valor.
### 4.2.4. Searching Systems

Debido a que la landing page de Motus contiene una cantidad limitada de información y utiliza una estructura de navegación directa por secciones, no se considera necesario implementar un buscador dentro de esta página.

En la aplicación web, en cambio, los encargados de flota podrán gestionar una mayor cantidad de vehículos, mantenimientos e incidencias. Por este motivo, se contemplan mecanismos de búsqueda y filtrado que permitan localizar información de manera rápida.

La búsqueda de vehículos podrá realizarse mediante datos como la placa o información identificativa de la unidad. Además, las vistas que contengan múltiples registros podrán incorporar filtros relacionados con:

- Estado del vehículo.
- Estado del mantenimiento.
- Fecha.
- Tipo de incidencia.
- Mantenimientos próximos o vencidos.

Los resultados se presentarán mediante listas, tablas o tarjetas según el tipo de información consultada. Los filtros activos deberán ser visibles y podrán eliminarse fácilmente para regresar a la vista completa de los registros.

En el caso de los conductores, se priorizará el acceso directo a las funciones relacionadas con su vehículo asignado en lugar de implementar sistemas de búsqueda complejos.

### 4.2.5. Navigation Systems

El sistema de navegación de Motus se ha diseñado para permitir que los usuarios accedan de manera sencilla a las principales secciones de la landing page y de la aplicación web. La estructura de navegación mantiene una organización jerárquica y adapta las opciones disponibles de acuerdo con el tipo de usuario.

#### Navegación de la Landing Page

La landing page utiliza una navegación lineal mediante una barra superior que permite desplazarse directamente hacia las principales secciones de la página:

- Inicio
- Beneficios
- Funcionalidades
- Cómo funciona
- Planes
- Contacto
- Iniciar sesión

El recorrido principal sigue la secuencia:

**Inicio → Beneficios → Funcionalidades → Cómo funciona → Planes → Contacto**

#### Navegación de la Aplicación Web

Después de iniciar sesión, la navegación se adapta al rol del usuario y prioriza las funcionalidades correspondientes a las actividades que realiza dentro de Motus.

Para el **Encargado de Flota**, las principales opciones son:

- Dashboard
- Vehículos
- Conductores
- Mantenimientos
- Alertas
- Historial

Desde la sección **Vehículos**, el encargado puede registrar nuevas unidades y acceder a la información específica de cada vehículo. Asimismo, puede configurar los umbrales de mantenimiento según kilometraje, registrar los servicios realizados en taller y consultar el historial técnico de cada unidad.

La sección **Conductores** permite gestionar los usuarios asociados a la empresa y vincularlos con las unidades vehiculares correspondientes.

Para el **Conductor**, la navegación se simplifica y prioriza las tareas operativas realizadas durante su jornada:

- Inicio
- Mi vehículo
- Registrar odómetro
- Checklist pre-viaje
- Reportar incidencia

El conductor puede registrar el kilometraje de su unidad, completar el checklist pre-viaje incluso cuando no dispone de conexión a Internet y reportar incidencias mecánicas detectadas durante el trayecto.

En dispositivos móviles, estas opciones se adaptarán a una navegación compacta para facilitar el acceso a las funciones principales desde teléfonos móviles.

#### Navigation System

El siguiente mapa representa la estructura de navegación propuesta para Motus y las principales rutas disponibles para los visitantes, encargados de flota y conductores.

<p align="center">
  <img src="images/chapter04/Motus-Navigation-System-v2.png" alt="Motus Navigation System" width="900">
</p>

## 4.3. Landing Page UI Design

La landing page de Motus fue diseñada con el propósito de comunicar de manera clara la propuesta de valor del producto y presentar sus principales beneficios y funcionalidades a potenciales usuarios. Su estructura busca facilitar la comprensión de la solución mediante una navegación sencilla y una organización visual coherente con las Style Guidelines y la Information Architecture previamente definidas.

El diseño considera las principales secciones de la landing page, como inicio, beneficios, funcionalidades, funcionamiento de la plataforma, tipos de usuario, planes, contacto y accesos principales. Asimismo, se desarrollaron wireframes y mock-ups para representar tanto la estructura inicial de la interfaz como su propuesta visual final.

### 4.3.1. Landing Page Wireframe

Para definir la estructura y distribución de los elementos de la landing page de Motus, se desarrollaron los wireframes correspondientes a la versión Desktop. Estos permiten representar la organización del contenido, jerarquía de información, navegación y principales componentes de la interfaz antes de aplicar los elementos visuales definidos en las Style Guidelines.

#### Desktop Wireframe

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-1.png" alt="Motus Landing Page Wireframe 1" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-2.png" alt="Motus Landing Page Wireframe 2" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-3.png" alt="Motus Landing Page Wireframe 3" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-4.png" alt="Motus Landing Page Wireframe 4" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-5.png" alt="Motus Landing Page Wireframe 5" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-6.png" alt="Motus Landing Page Wireframe 6" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-7.png" alt="Motus Landing Page Wireframe 7" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-8.png" alt="Motus Landing Page Wireframe 8" width="900">
</p>

#### Mobile Wireframe

Para la versión Mobile, la estructura de la landing page se adapta a una distribución vertical, manteniendo la jerarquía de contenidos y facilitando la navegación desde dispositivos móviles.

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-Mobile-1.png" alt="Motus Landing Page Mobile Wireframe 1" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-Mobile-2.png" alt="Motus Landing Page Mobile Wireframe 2" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-Mobile-3.png" alt="Motus Landing Page Mobile Wireframe 3" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-Mobile-4.png" alt="Motus Landing Page Mobile Wireframe 4" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-Mobile-5.png" alt="Motus Landing Page Mobile Wireframe 5" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-Mobile-6.png" alt="Motus Landing Page Mobile Wireframe 6" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-Mobile-7.png" alt="Motus Landing Page Mobile Wireframe 7" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Wireframe-Mobile-8.png" alt="Motus Landing Page Mobile Wireframe 8" width="400">
</p>

### 4.3.2. Landing Page Mock-up

El mock-up de la landing page de Motus presenta la propuesta visual final de la interfaz, aplicando los lineamientos de diseño, identidad visual y arquitectura de información definidos previamente.

#### Desktop Mock-up

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Home.png" alt="Motus Landing Page Home Mock-up" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Benefits.png" alt="Motus Landing Page Benefits Mock-up" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Features.png" alt="Motus Landing Page Features Mock-up" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-How-It-Work.png" alt="Motus Landing Page How It Work Mock-up" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Audience.png" alt="Motus Landing Page Audience Mock-up" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Plans.png" alt="Motus Landing Page Plans Mock-up" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Contact.png" alt="Motus Landing Page Contact Mock-up" width="900">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Footer.png" alt="Motus Landing Page Footer Mock-up" width="900">
</p>

#### Mobile Mock-up

Para la versión Mobile, el diseño de la landing page de Motus se adapta a una distribución vertical, manteniendo la identidad visual, paleta de colores, tipografía y componentes definidos para la versión Desktop.

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Mobile-1.png" alt="Motus Landing Page Mobile Mock-up 1" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Mobile-2.png" alt="Motus Landing Page Mobile Mock-up 2" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Mobile-3.png" alt="Motus Landing Page Mobile Mock-up 3" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Mobile-4.png" alt="Motus Landing Page Mobile Mock-up 4" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Mobile-5.png" alt="Motus Landing Page Mobile Mock-up 5" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Mobile-6.png" alt="Motus Landing Page Mobile Mock-up 6" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Mobile-7.png" alt="Motus Landing Page Mobile Mock-up 7" width="400">
</p>

<p align="center">
  <img src="images/chapter04/Motus-Landing-Mockup-Mobile-8.png" alt="Motus Landing Page Mobile Mock-up 8" width="400">
</p>


## 4.4. Web Applications UX/UI Design
### 4.4.1. Web Applications Wireframes

#### Wireframe – Login web 
![Wireframe - Login](images/chapter04/wireframe-01-motus.png)


#### Wireframe – Dashboard de flota
![Wireframe - Dashboard](images/chapter04/wireframe-02-motus.png)


#### Wireframe – Listado de vehículos
![Wireframe - listado](images/chapter04/wireframe-03-motus.png)

#### Wireframe – Agregar unidad
![Wireframe - Agregar](images/chapter04/wireframe-03.1-motus.png)

#### Wireframe – Unidad Agregada
![Wireframe - Agregada](images/chapter04/wireframe-03.2-motus.png)

#### Wireframe – Detalle de vehículo: Resumen
![Wireframe - resumen](images/chapter04/wireframe-04-motus.png)

#### Wireframe – Detalle de vehículo: Historial
![Wireframe - Historial](images/chapter04/wireframe-04.1-motus.png)

#### Wireframe – Alertas
![Wireframe - alertas](images/chapter04/wireframe-05-motus.png)

#### Wireframe: Agendar mantenimiento
![Wireframe - Mantenimiento](images/chapter04/wireframe-06-motus.png)

#### Wireframe: Cita agendada
![Wireframe - agendada](images/chapter04/wireframe-06.1-motus.png)

#### Wireframe: Fallo al agendar
![Wireframe - Fallo](images/chapter04/wireframe-06.2-motus.png)

#### Wireframe – Reportes de flota
![Wireframe - Login](images/chapter04/wireframe-07-motus.png)


#### Wireframe – Membresía y facturación
![Wireframe - Membresía](images/chapter04/wireframe-08-motus.png)


#### Wireframe – Estado vacío: flota sin vehículos
![Wireframe - Flota](images/chapter04/wireframe-09-motus.png)


#### Wireframe – Checklist pre-viaje
![Wireframe - Checklist](images/chapter04/wireframe-10-motus.png)


#### Wireframe – Login web chofer (Conductor)
![Wireframe - Login](images/chapter04/motus-drive-wireframe-01.png)

#### Wireframe – Inicio del chofer (Conductor)
![Wireframe - Inicio](images/chapter04/motus-driver-wireframe-02.png)

#### Wireframe – Checklist Enviado (Conductor)
![Wireframe - Checklist](images/chapter04/motus-driver-wireframe-03.png)

#### Wireframe – Checklist pre-viaje (Conductor)
![Wireframe - Checklist](images/chapter04/motus-driver-wireframe-03.1.png)


#### Wireframe – Registrar odómetro (Conductor)
![Wireframe - Registrar](images/chapter04/motus-driver-wireframe-04.png)

#### Wireframe – Registro exitoso (Conductor)
![Wireframe - Registrar](images/chapter04/motus-driver-wireframe-04.1.png)

#### Wireframe – Reportar incidencia (Conductor)
![Wireframe - Reportar](images/chapter04/motus-driver-wireframe-05.png)

#### Wireframe – Incidencia Enviada (Conductor)
![Wireframe - Incidencia](images/chapter04/motus-driver-wireframe-05.1.png)

#### Wireframe – Historial de registros (Conductor)
![Wireframe - Historial](images/chapter04/motus-driver-wireframe-06.png)

#### Wireframe – Perfil del chofer (Conductor)
![Wireframe - Perfil](images/chapter04/motus-driver-wireframe-07.png)

Link del Figma: https://www.figma.com/design/d7ZBQLVuOW0bolEI9JEaG3/Wireframe---Motus?node-id=0-1&t=wOngJ3zArkuQ0l82-1 


### 4.4.2. Web Applications Wireflow Diagrams
#### User Goal 1

*Como encargado de flota de una MYPE logística quiero monitorear el estado general de todas las unidades registradas para detectar riesgos operativos a tiempo.*
##### Task Flow
![taskflow1](images/chapter04/wireflow-diagrams/task-flow-01.png)

##### Wire Flow
![taskflow1](images/chapter04/wireflow-diagrams/wireflow-01.png)


#### User Goal 2

*Como encargado de flota quiero revisar el historial técnico completo de una unidad específica para verificar su estado antes de tomar decisiones de mantenimiento.*

##### Task Flow
![taskflow1](images/chapter04/wireflow-diagrams/taskflow-02.png)

##### Wire Flow
![taskflow1](images/chapter04/wireflow-diagrams/wireflow-02.png)


#### User Goal 3

*Como chofer de una unidad de carga ligera quiero completar el checklist pre-viaje antes de cada trayecto para asegurar que el vehículo esté en condiciones óptimas.*
##### Task Flow
![taskflow1](images/chapter04/wireflow-diagrams/taskflow-03.png)

##### Wire Flow
![taskflow1](images/chapter04/wireflow-diagrams/wireflow-03.png)


#### User Goal 4

*Como chofer quiero registrar el kilometraje del vehículo al inicio o fin del viaje con evidencia fotográfica para llevar un control preciso del uso.*
##### Task Flow
![taskflow1](images/chapter04/wireflow-diagrams/taskflow-04.png)

##### Wire Flow
![taskflow1](images/chapter04/wireflow-diagrams/wireflow-04.png)

### 4.4.3. Web Applications Mock-ups
#### Mockup – Login web 
![Mockup - Login](images/chapter04/mockups/mockup-01.png)


#### Mockup – Dashboard de flota
![Mockup - Dashboard](images/chapter04/mockups/mockup-02.png)

#### Mockup – Agregar unidad
![Mockup - Agregar](images/chapter04/mockups/mockup-03.png)

#### Mockup – Unidad Agregada
![Mockup - Agregada](images/chapter04/mockups/mockup-04.png)

#### Mockup – Detalle de vehículo: Resumen
![Mockup - resumen](images/chapter04/mockups/mockup-05.png)

#### Mockup – Detalle de vehículo: Historial
![Mockup - Historial](images/chapter04/mockups/mockup-06.png)

#### Mockup – Alertas
![Mockup - alertas](images/chapter04/mockups/mockup-07.png)

#### Mockup: Agendar mantenimiento
![Mockup - Mantenimiento](images/chapter04/mockups/mockup-08.png)

#### Mockup: Cita agendada
![Mockup - agendada](images/chapter04/mockups/mockup-09.png)

#### Mockup: Fallo al agendar
![Mockup - Fallo](images/chapter04/mockups/mockup-10.png)

#### Mockup – Reportes de flota
![Mockup - Login](images/chapter04/mockups/mockup-11.png)


#### Mockup – Membresía y facturación
![Mockup - Membresía](images/chapter04/mockups/mockup-12.png)


#### Mockup – Estado vacío: flota sin vehículos
![Mockup - Flota](images/chapter04/mockups/mockup-13.png)


#### Mockup – Checklist pre-viaje
![Mockup - Checklist](images/chapter04/mockups/mockup-14.png)


#### Mockup – Login web chofer (Conductor)
![Mockup - Login](images/chapter04/mockups/mockup-15.png)

#### Mockup – Inicio del chofer (Conductor)
![Mockup - Inicio](images/chapter04/mockups/mockup-16.png)

#### Mockup – Checklist Enviado (Conductor)
![Mockup - Checklist](images/chapter04/mockups/mockup-17.png)

#### Mockup – Checklist pre-viaje (Conductor)
![Mockup - Checklist](images/chapter04/mockups/mockup-18.png)


#### Mockup – Registrar odómetro (Conductor)
![Mockup - Registrar](images/chapter04/mockups/mockup-19.png)

#### Mockup – Registro exitoso (Conductor)
![Mockup - Registrar](images/chapter04/mockups/mockup-20.png)

#### Mockup – Reportar incidencia (Conductor)
![Mockup - Reportar](images/chapter04/mockups/mockup-21.png)

#### Mockup – Incidencia Enviada (Conductor)
![Mockup - Incidencia](images/chapter04/mockups/mockup-22.png)

#### Mockup – Historial de registros (Conductor)
![Mockup - Historial](images/chapter04/mockups/mockup-23.png)

#### Mockup – Perfil del chofer (Conductor)
![Mockup - Perfil](images/chapter04/mockups/mockup-24.png)

Link del Figma: https://www.figma.com/design/TslvLgCKKlpcxui3YkztKh/MockUps--Motus?node-id=0-1&t=Wa6m0Ri9nFV5BK9n-1 


### 4.4.4. Web Applications User Flow Diagrams

#### User Goal 1

*Como encargado de flota de una MYPE logística quiero monitorear el estado general de todas las unidades registradas para detectar riesgos operativos a tiempo.*
![user-flow](images/chapter04/user-flow-diagrams/user-flow-diagram-01.png)



#### User Goal 2

*Como encargado de flota quiero revisar el historial técnico completo de una unidad específica para verificar su estado antes de tomar decisiones de mantenimiento.*
![user-flow](images/chapter04/user-flow-diagrams/user-flow-diagram-02.png)


#### User Goal 3

*Como chofer de una unidad de carga ligera quiero completar el checklist pre-viaje antes de cada trayecto para asegurar que el vehículo esté en condiciones óptimas.*
![user-flow](images/chapter04/user-flow-diagrams/user-flow-diagram-03.png)



#### User Goal 4

*Como chofer quiero registrar el kilometraje del vehículo al inicio o fin del viaje con evidencia fotográfica para llevar un control preciso del uso.*
![user-flow](images/chapter04/user-flow-diagrams/user-flow-diagram-04.png)



## 4.5. Web Applications Prototyping

A continuación se presenta el prototipo de la aplicación de Motus, el cual permite a los usuarios observar como sería el producto.
https://www.figma.com/proto/TslvLgCKKlpcxui3YkztKh/MockUps--Motus?node-id=2001-2&t=Z4IdwUdU355jJLP3-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1 


## 4.6. Domain-Driven Software Architecture

### 4.6.2. Software Architecture Context Diagram
El Context Diagram es el primer nivel del modelo C4 y muestra el sistema como una caja negra. Su propósito es delimitar el alcance de Telemtrix y responder: ¿qué es el sistema, quién lo usa y con qué sistemas externos se comunica? No muestra detalles internos, solo las fronteras y las relaciones de alto nivel.
![diagram](images/chapter04/domain-driven/context-diagram.png)


### 4.6.3. Software Architecture Container Diagrams
El Container Diagram es el segundo nivel del modelo C4 y abre la caja negra del sistema. Muestra cómo Telemtrix se descompone en contenedores desplegables e independientes: la app móvil, el panel web, el API Gateway, los microservicios de dominio, la base de datos, la caché y el broker de mensajes. Indica qué tecnología usa cada contenedor y cómo se comunican entre sí.
![diagram](images/chapter04/domain-driven/container-diagrams.png)


### 4.6.4. Software Architecture Components Diagrams
El Component Diagram es el tercer nivel del modelo C4 y abre cada contenedor para mostrar sus componentes internos. Debido a que Telemtrix sigue un enfoque de Domain-Driven Design (DDD), este diagrama se elabora por bounded context, y cada uno incluye sus controllers, servicios de dominio, repositorios, adaptadores y publicadores/consumidores de eventos. Así se evidencia la separación de responsabilidades y la arquitectura hexagonal. <br></br>

#### Identity & Access Context
El Identity & Access Context gestiona la identidad de los usuarios y el control de acceso a la plataforma. Se encarga del registro, autenticación mediante JWT, asignación de roles (administrador, encargado de flota, chofer, técnico) y permisos. Es un contexto transversal, ya que todos los demás servicios validan la identidad antes de ejecutar operaciones.
![diagram](images/chapter04/domain-driven/component-diagram-01.png)


#### Fleet Management Context
El Fleet Management Context administra las empresas, vehículos y planes de mantenimiento. Es el núcleo del modelo de negocio: define qué vehículos pertenecen a cada empresa, su estado operativo y qué planes preventivos tienen asignados. Publica eventos cuando un vehículo cambia de estado o se registra uno nuevo.
![diagram](images/chapter04/domain-driven/component-diagram-02.png)

#### Maintenance Context
El Maintenance Context gestiona los planes, ejecuciones y repuestos del mantenimiento preventivo. Consume eventos del contexto de telemetría para calcular cuándo corresponde el próximo servicio y programa las intervenciones. Es el contexto que transforma los datos en acciones planificadas y reduce los imprevistos operativos.
![diagram](images/chapter04/domain-driven/component-diagram-03.png)

## 4.7. Software Object-Oriented Design

### 4.7.1. Class Diagrams

El diagrama de clases representa la estructura estática del sistema Telemtrix mediante entidades, atributos, métodos y relaciones.

![diagrama-clases](images/chapter04/diagramas/diagrama-de-clases.png)

## 4.8. Database Design

### 4.8.1. Database Diagram

El diagrama de base de datos muestra el modelo entidad-relación que sustenta a Telemtrix. Define las tablas, columnas, tipos de datos, claves primarias, claves foráneas y cardinalidades entre entidades.

![diagrama-bd](images/chapter04/diagramas/diagrama-bd.png)

# Capítulo V: Product Implementation, Validation & Deployment

## 5.1. Software Configuration Management

A continuación, presentaremos el proceso por el cual organizamos, gestionamos y controlamos los cambios en el desarrollo de este proyecto.

### 5.1.1. Software Development Environment Configuration

Requirements Management

1. Trello: Es una herramienta utilizada para gestionar el flujo de trabajo de proyectos principalmente basados en marcos de
   trabajos ágiles. Será empleado para visualizar y actualizar el estado actual de las tareas e historias de usuario
   pertenecientes al sprint a desarrollar.  
   Ruta de referencia: https://trello.com/es

Product UX/UI Design

1. Figma: Plataforma de elaboración de prototipos y edición gráfica, principalmente utilizado para el diseño digital. En el
   caso del proyecto, será utilizado para el prototipado de la aplicación y sus versiones de Desktop y Mobile Web Browser.

   Ruta de referencia: https://www.figma.com/login

2. Lucidchart: Aplicación para diagramar flujos. Será empleado para el diseño de wireflows, user-flows y el diagrama de
   clases asociado a la aplicación.

   Ruta de referencia: https://www.lucidchart.com/

Software Development

1. IntelliJ IDEA: Entorno de desarrollo integrado utilizado para construir el backend (Web Services) en Java con Spring Boot. Ofrece soporte para Maven, ejecucion y depuracion de aplicaciones Spring Boot, conexion a bases de datos MySQL e integracion con Git.

   Ruta de referencia: https://www.jetbrains.com/idea/
   <br>

2. WebStorm: Entorno de desarrollo integrado utilizado para el Landing Page y el Frontend Web Application. Brinda soporte para HTML, CSS, TypeScript y Angular, ademas de integracion con Git y una terminal integrada.

   Ruta de referencia: https://www.jetbrains.com/webstorm/
   <br>

3. HTML5: HyperText Markup Language, o por sus siglas HTML, es un lenguaje de etiquetado para paginas web. Es empleado para estructurar el contenido del Landing Page y de las vistas de la aplicacion.

   Ruta de referencia: https://www.w3schools.com/html/html5_syntax.asp
   <br>

4. CSS: Cascading Style Sheets es el lenguaje que define el diseno y la presentacion de las paginas web, de la mano con HTML.

   Ruta de referencia: https://google.github.io/styleguide/htmlcssguide.html
   <br>

5. TypeScript (v6.0): Lenguaje que extiende JavaScript con tipado estatico. Es el lenguaje con el que se desarrolla el Frontend Web Application en Angular.

   Ruta de referencia: https://www.typescriptlang.org/
   <br>

6. Angular (v22) y Angular Material (v22): Framework para construir aplicaciones web de una sola pagina (SPA). Se utiliza para el Frontend Web Application, junto con Angular Material para los componentes visuales y ngx-translate para la internacionalizacion (espanol e ingles).

   Ruta de referencia: https://angular.dev/
   <br>

7. Node.js y npm: Entorno de ejecucion y gestor de paquetes necesarios para instalar las dependencias del frontend y ejecutar el servidor de desarrollo de Angular.

   Ruta de referencia: https://nodejs.org/
   <br>

8. Java (v27): Lenguaje de programacion orientado a objetos con el que se desarrollan los Web Services del proyecto.

   Ruta de referencia: https://dev.java/
   <br>

9. Spring Boot (v4.1.2): Framework para construir el RESTful API del proyecto. Se utiliza junto con Spring Data JPA para la persistencia, Spring Security con JWT para la autenticacion y autorizacion, y Bean Validation para validar los datos de entrada.

   Ruta de referencia: https://spring.io/projects/spring-boot
   <br>

10. Maven: Herramienta de gestion y construccion de proyectos Java. Administra las dependencias del backend definidas en el archivo pom.xml.

    Ruta de referencia: https://maven.apache.org/
    <br>

11. MySQL (v8): Sistema de gestion de base de datos relacional donde se almacena la informacion de la plataforma: usuarios, vehiculos, inspecciones, incidencias, ordenes de mantenimiento y registros de telemetria.

    Ruta de referencia: https://www.mysql.com/
    <br>

12. Swagger / OpenAPI (SpringDoc): Herramienta que genera la documentacion interactiva de los endpoints del RESTful API y permite probarlos desde el navegador.

    Ruta de referencia: https://springdoc.org/
    <br>

13. Git: Herramienta de control de versiones que permite registrar y gestionar los cambios del codigo fuente. Los integrantes del equipo la utilizan desde la terminal de sus equipos locales siguiendo el modelo GitFlow.

    Ruta de referencia: https://git-scm.com/
    <br>

Software Documentation and Project Management

1. GitHub: Plataforma en la nube que hospeda los repositorios del proyecto (reporte, Landing Page, Frontend Web Application y Web Services). Permite la colaboracion del equipo mediante ramas, pull requests y la revision de las contribuciones de cada integrante.

   Ruta de referencia: https://github.com/

Software Deployment

1. GitHub Pages: GitHub Pages es un servicio de alojamiento web que permite a los usuarios crear y publicar sitios web estáticos directamente desde sus repositorios de GitHub. Es especialmente útil para proyectos personales, portafolios, documentación de proyectos o blogs.

   Ruta de referencia: https://pages.github.com/
   <br>

### 5.1.2. Source Code Management

El proyecto seguirá las convenciones del flujo de trabajo establecido por el modelo GitFlow para el control de versiones, empleando GitHub como plataforma y sistema de control de versiones. A continuación, se describirá la implementación de GitFlow como un flujo de trabajo para el control de versiones, junto con el enlace del Landing Page.

Repositorio de GitHub:

- Enlace para acceder a la organización en GitHub: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix
- Enlace para acceder al repositorio de la landing Page: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/telemtrix-landing-page
- Enlace para acceder al repositorio del Frontend Web Application: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-FrontEnd
- Enlace para acceder al repositorio del reporte: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-1ASI0729-2620-7769-report 
- Enlace para acceder al repositorio de los Web Services (Sprint 4): https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/telemtrix-backend--2.0
- Enlace para acceder al repositorio del Frontend Web Application (Sprint 4): https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-FrontEnd-2.0
Flujo de trabajo GitFlow

El flujo de trabajo a ser implementado para el desarrollo del proyecto se basará en el modelo propuesto por Vincent Driessen en "A successful Git branching model".


Estructura de branches (Ramas):

1. Main branch (Rama principal): Esta rama servirá como la principal para la aplicación, alojando versiones estables y finales del desarrollo. Únicamente se aceptarán cambios que hayan sido previamente probados y verificados en los features y de ahí en Developer.
2. Develop branch (Rama de desarrollo): El propósito de esta rama es facilitar los avances del proyecto en equipo y mantener los archivos centrales del desarrollo continuo.
3. Feature branch(Ramas de funcionalidad): Cada capitulo desarrollado por el equipo, o separada del enfoque actual del desarrollo, tendrá su propia rama. Una vez que una funcionalidad esté completamente trabajada, se fusionará con la rama de desarrollo del proyecto. Las convenciones para nombrar las ramas de funcionalidad seguirán un patrón descriptivo y único, por ejemplo, "feature/chapter-#".

### 5.1.3. Source Code Style Guide & Conventions

#### HTML

Algunas de las prácticas que deben seguirse para alcanzar un código coherente, sostenible y ordenado son las siguientes:

1. Cerrar todos los elementos HTML: Por ejemplo, `<p>Esto es un párrafo.</p>`.
2. Siempre declarar el tipo de documento en la primera línea del documento, para HTML es `<!DOCTYPE html>`.
3. Escribir en una línea los comentarios cortos.
4. Utilizar comillas en caso de que los atributos contengan espacios entre sí.
5. Procurar especificar el texto `alt` y las dimensiones `width` y `height` de las imágenes, ya que de esta manera se facilitará la disponibilidad del contenido. Por ejemplo:
6. Se nos recomienda no usar el espacio al momento de utilizar los signos porque es más fácil de leerlo de esta forma.

Referencia: [HTML5 Syntax](https://www.w3schools.com/html/html5_syntax.asp)

#### CSS

Entre las prácticas empleadas se menciona:

1. Se nos recomienda tener una sangría por 2 espacios a la vez, no debemos utilizar tabulaciones ni mezclarlas tabulaciones con espacios para la sangría.
2. Todo el código debe estar en minúscula.
3. Eliminar los espacios en blanco.
4. Usar comentarios para explicar el código.
5. Utilizar nombres de clase significativos o genéricos, nombres que reflejen el propósito de su elemento.

Referencia: [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html)

#### TypeScript

Algunas de las mejores prácticas para programar incluyen:

1. Utilizar nombres de variables claros: Es importante que los nombres reflejen el propósito de la variable.
2. Ser consistente con las comillas: Elegir entre comillas simples o dobles y mantener esa elección a lo largo del código.
3. Incluir comentarios explicativos: Usar comentarios para aclarar bloques de código, especialmente en secciones complejas, facilita la comprensión.
4. Minimizar el uso de variables globales: Limitar el ámbito de las variables para evitar conflictos y mejorar la mantenibilidad del código.
5. Encapsular lógica en funciones: Mantener el código modular y reutilizable mediante el uso de funciones.
6. Seguir un estilo de codificación uniforme: Mantener un formato consistente mejora la legibilidad del código.

Referencia: [JavaScript Best Practices](https://www.w3schools.com/js/DEFAULT.asp)

#### Angular

Para asegurar que el código en Angular sea claro y eficiente, se recomiendan las siguientes prácticas:

1. Estructura de carpetas organizada: Mantener una estructura clara para components, pages, models y services.
2. Crear componentes reutilizables: Diseñar componentes que puedan ser utilizados en diversas partes de la aplicación.
3. Separar lógica de negocio de la vista: Utilizar servicios y propiedades computadas para mantener la lógica separada de la presentación.
4. Emplear Angular Router para la navegación: Usar Angular Router para gestionar eficazmente la navegación entre vistas.
5. Documentar componentes: Incluir comentarios y documentación sobre inputs, outputs y métodos dentro de los componentes.

Referencia: [Angular Guide](https://angular.dev/overview)

#### Java (Spring Boot y Domain-Driven Design)

El RESTful API se desarrolla en Java con Spring Boot, aplicando Domain-Driven Design (DDD), arquitectura en capas y Command Query Responsibility Segregation (CQRS). Se siguen las siguientes convenciones:

1. Idioma: Todo el codigo fuente (paquetes, clases, metodos, variables, endpoints y mensajes de la API) se escribe en ingles.
2. Paquetes por bounded context: Cada bounded context tiene su propio paquete dentro de `com.acme.motus`: `iam`, `fleetmanagement`, `inspectionmanagement`, `incidentmanagement`, `maintenancemanagement`, `vehicleoperations` y `shared`.
3. Capas dentro de cada bounded context:
  - `domain`: agregados (`aggregates`), value objects (`valueobjects`), commands, queries, eventos de dominio (`events`) e interfaces de repositorio (`repositories`). No contiene anotaciones de persistencia.
  - `application`: servicios de comandos y consultas (`commandservices`, `queryservices`), sus implementaciones en `internal`, manejadores de eventos (`eventhandlers`) y fachadas de comunicacion entre contextos (`acl`).
  - `infrastructure`: entidades JPA (`entities`), repositorios de Spring Data (`repositories`), adaptadores que implementan los repositorios del dominio (`adapters`) y conversores entre dominio y persistencia (`assemblers`).
  - `interfaces`: controladores REST (`rest`), recursos de entrada y salida (`rest/resources`) y conversores entre recursos, comandos y entidades (`rest/transform`).
4. Convenciones de nombres:

   | Elemento | Convencion | Ejemplo |
      |---|---|---|
   | Paquetes | minusculas, sin guiones | `fleetmanagement` |
   | Clases e interfaces | PascalCase | `Vehicle`, `VehicleRepository` |
   | Metodos y variables | camelCase | `changeStatus`, `vehicleId` |
   | Constantes | UPPER_SNAKE_CASE | `MAX_FUEL_LEVEL` |
   | Commands | verbo + agregado + `Command` | `CreateVehicleCommand` |
   | Queries | `Get` + criterio + `Query` | `GetVehicleByIdQuery` |
   | Servicios | agregado + `CommandService` / `QueryService` | `VehicleCommandService` |
   | Implementaciones | nombre del servicio + `Impl` | `VehicleCommandServiceImpl` |
   | Entidades JPA | agregado + `PersistenceEntity` | `VehiclePersistenceEntity` |
   | Resources | accion + agregado + `Resource` | `CreateVehicleResource` |
   | Controladores | agregado en plural + `Controller` | `VehiclesController` |
   | Endpoints REST | sustantivos en plural, en kebab-case, con version | `/api/v1/maintenance-orders` |

5. Commands, queries y resources se implementan como `record` de Java, inmutables y con validaciones en su constructor.
6. La logica de negocio reside en el dominio (agregados y value objects) y en los servicios de aplicacion. Los controladores solo reciben la peticion, la convierten en un command o query y devuelven la respuesta.
7. Los errores de negocio se devuelven con el tipo `Result` y se transforman en respuestas HTTP con el formato estandar Problem Details (RFC 9457).
8. Los mensajes de respuesta se internacionalizan en ingles y espanol mediante archivos `messages.properties`.
9. Formato del codigo: codificacion UTF-8, indentacion de 4 espacios y finales de linea LF, definidos en el archivo `.editorconfig` del proyecto.

Referencias:
- [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
- [Domain-Driven Design Reference](https://www.domainlanguage.com/ddd/reference/)
- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/index.html)

### 5.1.4. Software Deployment Configuration

#### Landing Page Deployment

La landing page del proyecto se ha desplegado utilizando GitHub Pages, lo que permite alojar el sitio web de manera gratuita y sencilla directamente desde el repositorio de GitHub:


Ruta de referencia: https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/telemtrix-landing-page/

#### Web Application Deployment

La aplicación web del proyecto se despliega en GitHub Pages mediante un workflow de GitHub Actions (`.github/workflows/deploy.yml`) que se ejecuta en cada push a la rama `main` del repositorio. El workflow instala las dependencias, compila la aplicación Angular para producción y publica el resultado.

Ruta de referencia: https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/Telemtrix-FrontEnd/

## 5.2. Landing Page, Services & Applications Implementation
### 5.2.1. Sprint 1

En esta sección, se documentará y explicará, en términos de producto y colaboración, el primer sprint de trabajo.

#### 5.2.1.1. Sprint Planning 1
Esta sección presenta los detalles de la primera reunión de planificación de Sprint del equipo. Durante esta sesión, se definieron los objetivos principales del Sprint, la capacidad del equipo y las tareas a abordar. Al ser el primer Sprint del proyecto, no se incluyen resúmenes de revisión ni retrospectiva previos. El enfoque principal fue la implementación de la landing page, con el objetivo de validar el interés del público en la propuesta de negocio. A continuación, se detallan los aspectos clave discutidos durante la reunión:

| **Sprint #**                  | Sprint 1                                                                                                                                                                            |
|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint Planning Background** |                                                                                                                                                                                     |
| **Date**                       | 15 de septiembre del 2026                                                                                                                                                           |
| **Time**                       | 18:00 horas                                                                                                                                                                         |
| **Location**                   | Modalidad remota a través de Whatsapp                                                                                                                                               |
| **Prepared By**                | Todos los integrantes del equipo TelemTrix                                                                                                                                          |
| **Attendees (to planning meeting)** | Todos los integrantes del equipo Telemtrix                                                                                                                                          |
| **Sprint 0 Review Summary**    | Dado que es nuestro primer sprint de desarrollo, aún no se ha realizado un resumen del sprint anterior.                                                                             |
| **Sprint 0 Retrospective Summary** | No se identificaron mejoras ya que es el primer sprint.                                                                                                                             |
| **Sprint Goal & User Stories** | US01, US02, US03, US04, US05                                                                                                                                                        |
| **Sprint 1 Goal**              | En este sprint, nuestro enfoque está en describir nuestra startup y en construir la estructura de la Landing Page, realizar las entrevisas, y tener definidos nuestros user stories |
| **Sprint 1 Velocity**          | 5                                                                                                                                                                                   |
| **Sum of Story Points**        | 5                                                                                                                                                                                   |


#### 5.2.1.2. Aspect Leaders and Collaborators

En este apartado se detallan los principales aspectos considerados en el Sprint 1 y la asignación de responsabilidades dentro del equipo. Para este primer sprint, se priorizó la definición y desarrollo de los siguientes aspectos clave:

- Elaboración y refinamiento de las User Stories fundamentales para la plataforma.
- Diseño y construcción de la estructura inicial de la Landing Page.
- Descripción y desarrollo de los primeros capítulos del informe, asegurando una base sólida para el proyecto.

Cada uno de estos aspectos fue liderado o apoyado por diferentes miembros del equipo, promoviendo la colaboración y el aprendizaje conjunto. La siguiente tabla muestra la distribución de roles y responsabilidades para cada aspecto relevante del Sprint:

 | Github Username | Elaboracion de User Stories Leader (L), Collaborator (C) | Desarrollo del landing page Leader (L), Collaborator (C) | Descripcion y desarrollo de los primeros capitulos Leader (L), Collaborator (C) |
 |-----------------| ------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------- |
       | AlexBoo578      | (C)                                                     | (C)                                                            | (C)                                                |
        | veniku08        | (L)                                                     | (C)                                                            | (C)                                                |
       | patriciavmp     | (C)                                                     | (L)                                                            | (C)                                                |
 | vysidrol        | (C)                                                     | (L)                                                            | (C)                                                |
 | Nox010111       | (C)                                                     | (L)                                                            | (C)                                                |


#### 5.2.1.3. Sprint Backlog 1

En esta sección se detalla el Sprint Backlog correspondiente al Sprint 1, el cual incluye todas las historias de usuario priorizadas, así como las tareas específicas asociadas a cada una. Cada tarea contiene su respectiva descripción, estimación en horas, asignación de responsable y estado de avance. 



| Sprint # | Sprint 1 | | | | |
|----------|------|-|--|--|-----|
| | **User Story** | | | | |
| **Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status (To-do / In-Process / To-Review / Done)** |
| EP01/US01 | Visualizar Propuesta de Valor y Beneficios | Como visitante del segmento encargado de flota, deseo visualizar los beneficios y características de Telemtrix, para evaluar si resuelve los sobrecostos de mantenimiento de mi empresa. | | | |
| | - Diseñar sección de propuesta de valor y beneficios | Definir estructura visual de la sección de beneficios clave (ahorro preventivo, inspección digital, sin hardware). | 2 | Santiago Echevarria | Done |
| | - Implementar sección de beneficios responsive | Maquetar y programar la sección asegurando correcta visualización en desktop y móvil. | 3 | Santiago Echevarria | Done |
| | - Implementar botón CTA "Iniciar Prueba Gratuita" | Programar la redirección del botón hacia el formulario de registro de la aplicación web. | 2 | Valeria Ysidro | Done |
| EP01/US02 | Consultar Planes y Tarifas SaaS | Como visitante corporativo, deseo revisar la tabla comparativa de precios por vehículo, para calcular el presupuesto mensual requerido para mi flota. | | | |
| | - Diseñar tabla comparativa de planes y tarifas | Definir estructura y contenido de los planes SaaS disponibles por vehículo. | 2 | Valeria Ysidro | Done |
| | - Implementar sección de planes con enlace a suscripción | Maquetar la sección y programar la redirección al flujo de suscripción con el plan preseleccionado. | 3 | Patricia Mejía | Done |
| EP01/US03 | Envío de Formulario de Contacto Comercial | Como visitante interesado en una solución corporativa, deseo enviar mis datos mediante un formulario de contacto, para solicitar una demostración guiada y asesoría técnica. | | | |
| | - Diseñar formulario de contacto comercial | Definir los campos requeridos (nombre, correo corporativo, teléfono, tamaño de flota). | 2 | Patricia Mejía | Done |
| | - Implementar validación de campos obligatorios | Programar validaciones para bloquear el envío ante campos incompletos. | 2 | Alison Segura | Done |
| | - Integrar envío y confirmación del formulario | Programar el almacenamiento del prospecto y el mensaje de confirmación de envío. | 2 | Alison Segura | Done |

#### 5.2.1.4. Development Evidence for Sprint Review

Durante este Sprint, el equipo logró avances significativos en la implementación del proyecto. Se completó la estructura y diseño de la landing page, integrando las secciones principales como navegación, testimonios, funcionalidades, planes premium, formulario de contacto, redes sociales y servicios. Además, se documentaron los commits y ramas utilizados, asegurando trazabilidad y colaboración efectiva entre los miembros del equipo. A continuación, se presentan los commits de los repositorios del informe y del Landing Page realizados durante el Sprint. Los commits no incluyen cuerpo de mensaje.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|------------|--------|-----------|----------------|--------------------|--------------------|
| Telemtrix-1ASI0729-2620-7769-report | develop | 4fc587d | docs(chapter02): add 2.2.1 interview question design for target segments | — | 17/09/2026 |
| Telemtrix-1ASI0729-2620-7769-report | develop | 8cbef6b | docs(chapter02): complete needfinding artifacts, personas, task matrix, and journey-empathy maps | — | 17/09/2026 |
| Telemtrix-1ASI0729-2620-7769-report | develop | 0e8d5c4 | docs(chapter02): add big picture event storming and ubiquitous language | — | 18/09/2026 |
| Telemtrix-1ASI0729-2620-7769-report | develop | 21b1482 | docs(chapter03): complete requirements specification with user stories, impact mapping and product backlog | — | 18/09/2026 |
| Telemtrix-1ASI0729-2620-7769-report | feature/chapter04-design-valeria | 701f2f6 | docs: add mobile landing page mockup section | — | 19/09/2026 |
| Telemtrix-1ASI0729-2620-7769-report | feature/chapter04-wireframes-santiago | 08a47d6 | Update wireframe titles and images in README | — | 20/09/2026 |
| Telemtrix-1ASI0729-2620-7769-report | feature/chapter02-interview-valeria | f800e15 | docs: add Aracely Paucar interview record | — | 20/09/2026 |
| Telemtrix-1ASI0729-2620-7769-report | feature/student-outcome | b564fb1 | docs: add Valeria Ysidro student outcome | — | 20/09/2026 |
| Telemtrix-1ASI0729-2620-7769-report | feature/student-outcome | 5b7cc0b | add foto profile | — | 20/09/2026 |
| Telemtrix-1ASI0729-2620-7769-report | chapter05 | 55f5014 | docs: feat chapter 5.1.1. | — | 20/09/2026 |
| Telemtrix-1ASI0729-2620-7769-report | chapter05 | 53a1c4d | docs: feat chapter 5.2 | — | 20/09/2026 |
| telemtrix-landing-page | main | 16cec1e | Initial commit | — | 20/09/2026 |
| telemtrix-landing-page | main | e1a2901 | Add files via upload | — | 20/09/2026 |
| telemtrix-landing-page | main | 59da70b | Add files via upload | — | 20/09/2026 |
#### 5.2.1.5. Execution Evidence for Sprint Review

En este Sprint se logró desplegar la primera versión funcional de la landing page del proyecto, cumpliendo con los objetivos planteados en el backlog. El equipo trabajó de manera colaborativa para implementar y publicar las principales secciones, asegurando una experiencia de usuario coherente y alineada con los requerimientos iniciales. A continuación, se presenta la evidencia visual y el enlace de acceso a la landing page desplegada:

<img src="images/chapter05/landing-motus-1.jpg" alt="Landing Page Motus" width="600">
<img src="images/chapter05/landing-motus-2.jpg" alt="Landing Page Motus" width="600">
<img src="images/chapter05/landing-motus-3.jpg" alt="Landing Page Motus" width="600">
<img src="images/chapter05/landing-motus-4.jpg" alt="Landing Page Motus" width="600">
<img src="images/chapter05/landing-motus-5.jpg" alt="Landing Page Motus" width="600">
<img src="images/chapter05/landing-motus-6.jpg" alt="Landing Page Motus" width="600">
<img src="images/chapter05/landing-motus-7.jpg" alt="Landing Page Motus" width="600">
<img src="images/chapter05/landing-motus-8.jpg" alt="Landing Page Motus" width="600">

Enlace de la Landing Page: <br>
https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/telemtrix-landing-page/
#### 5.2.1.6. Services Documentation Evidence for Sprint Review
Para esta entrega no se han empleado APIS, por lo cuál no se he requerido hacer una documentación sobre servicios implementados durante el Sprint


#### 5.2.1.7. Software Deployment Evidence for Sprint Review

Durante este Sprint, el equipo realizó el despliegue exitoso de la landing page utilizando GitHub Pages. El objetivo fue asegurar que la solución estuviera disponible en línea para su revisión y validación, cumpliendo con los estándares de entrega continua y visibilidad del avance del proyecto.

<img src="images/chapter05/deployment-motus-evidence.jpg" alt="Landing Page Motus" width="600">


**Pasos realizados durante el despliegue:**
1. Se verificó que el repositorio de la landing page contara con un archivo `index.html` en la raíz, listo para ser publicado.
2. Se accedió a la sección Settings > Pages del repositorio de la landing page en GitHub.
3. Se configuró la rama principal (`main`) del repositorio como fuente de despliegue automático.
4. Se seleccionó la carpeta raíz (`/ (root)`) como origen de los archivos estáticos a publicar.
5. Se realizó el primer despliegue, verificando que la landing page estuviera accesible públicamente y funcionando correctamente.
6. Se validó el acceso desde diferentes dispositivos y navegadores para garantizar la experiencia de usuario.
7. Se documentó la URL de acceso (`https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/telemtrix-landing-page/`) y se compartió con el equipo para revisión y feedback.

**Diseño.** Para el diseño de los wireframes y mock-ups del Landing Page de este Sprint se utilizó Figma (https://www.figma.com/), en un archivo colaborativo compartido por el equipo.

**Repositorios.** Para este Sprint se crearon dos repositorios en la organización de GitHub:

| Repositorio | Enlace | Uso |
|---|---|---|
| Informe | https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-1ASI0729-2620-7769-report | Contiene el informe del proyecto. |
| Landing Page | https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/telemtrix-landing-page | Contiene el código del Landing Page, que se despliega mediante GitHub Pages. |


#### 5.2.1.8. Team Collaboration Insights during Sprint

Durante este Sprint, las actividades de implementación se desarrollaron de manera colaborativa y organizada. El equipo utilizó herramientas como GitHub para la gestión de versiones y asignación de tareas, y WhatsApp para la comunicación y coordinación diaria. Cada integrante asumió responsabilidades específicas según el backlog y los aspectos definidos en la planificación, participando activamente en el desarrollo, revisión de código y validación de entregables.

Se promovió la revisión cruzada de avances, el registro de commits detallados y la documentación de los cambios realizados. Las reuniones periódicas permitieron resolver dudas, ajustar prioridades y asegurar que todos los miembros estuvieran alineados con los objetivos del Sprint. Esta dinámica facilitó la integración continua y la entrega oportuna de los resultados esperados.

<img src="images/chapter05/insights-sprint1.jpg" alt="Insights Sprint 1" width="600">

### 5.2.2. Sprint 2

En el segundo Sprint, el equipo se centró en la implementación de la primera versión del **Frontend Web Application** de Motus, el producto de Telemtrix. La aplicación se desarrolló con **Angular 22**, con soporte de internacionalización (i18n) en Español e Inglés, y se organizó por *bounded contexts*: Shared, Fleet Management, Incident Management, Inspection Management, Maintenance Management y Vehicle Operations. En esta versión, la aplicación consume un **Mock API** construido con `json-server`, lo que permitió validar la experiencia de usuario antes de contar con el backend RESTful definitivo. Las vistas cubren los flujos de ambos segmentos objetivo: el encargado de flota (listado de vehículos, mantenimientos, telemetría) y el chofer (checklist pre-viaje, reporte de incidencias y registro de odómetro). Además, se publicó una nueva versión del **Landing Page**, que atiende las observaciones de la entrega anterior e incorpora la traducción al inglés y al español.

#### 5.2.2.1. Sprint Planning 2

| **Sprint #** | Sprint 2 |
| --- | --- |
| **Sprint Planning Background** | |
| **Date** | 2026-10-02 |
| **Time** | 07:00 PM |
| **Location** | Modalidad remota a través de WhatsApp |
| **Prepared By** | Todos los integrantes del equipo Telemtrix |
| **Attendees (to planning meeting)** | Echevarria Lizana Santiago Israel, Ysidro Llashag Valeria Milagros, Mejia Poma Patricia Valeria, Segura Guerra Alison Ariana, Mendoza Vergara Alejandro Franklin |
| **Sprint 1 Review Summary** | En el Sprint 1 se logró definir la base estructural del proyecto: la descripción de la startup, la investigación con usuarios, las historias de usuario, los artefactos UX/UI y la primera versión desplegada de la landing page en GitHub Pages. Los entregables fueron revisados y aprobados como base para iniciar el desarrollo de la aplicación web. En la revisión de la entrega, el docente observó el formato del entregable, la falta de imágenes y texto en las evidencias y la ausencia de traducción en el Landing Page; estas observaciones se atendieron durante el Sprint 2. |
| **Sprint 1 Retrospective Summary** | El equipo identificó mejoras en la comunicación a través de mensajería instantánea y en la revisión cruzada de avances. Se acordó reforzar el uso obligatorio de GitFlow y Conventional Commits, aplicar una revisión de código más rigurosa en el repositorio Frontend y automatizar los despliegues mediante CI/CD. |
| **Sprint Goal & User Stories** | EP03/US07, EP03/US09, EP03/US10, EP04/US11, EP04/US12, EP04/US13 |
| **Sprint 2 Goal** | **Our focus is on** implementing the core modules of the responsive Angular web application for fleet, incident, inspection, maintenance and telemetry management. **We believe it delivers** a unified and intuitive web experience for fleet managers and drivers. **This will be confirmed when** users can navigate the deployed web application, list and register vehicles, report incidents, complete pre-trip checklists, follow maintenance orders and monitor telemetry records. |
| **Sprint 2 Velocity** | 22 Story Points |
| **Sum of Story Points** | 22 |

#### 5.2.2.2. Aspect Leaders and Collaborators

A continuación se presenta la matriz de liderazgo (L) y colaboración (C) del Sprint 2, organizada por los *bounded contexts* implementados en el frontend y por la nueva versión del Landing Page.

| Team Member (Last Name, First Name) | GitHub Username | Shared & Config | Fleet Management | Incident Management | Inspection Management | Maintenance Management | Vehicle Operations | Landing Page |
| --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Echevarria Lizana, Santiago Israel | veniku08 | C | C | C | C | L | C | C |
| Ysidro Llashag, Valeria Milagros | vysidrol | C | C | C | L | C | C | L |
| Mejia Poma, Patricia Valeria | patriciavmp | L | L | C | C | C | C | C |
| Segura Guerra, Alison Ariana | Nox010111 | C | C | L | C | C | C | C |
| Mendoza Vergara, Alejandro Franklin | AlexBoo578 | C | C | C | C | C | L | C |

#### 5.2.2.3. Sprint Backlog 2

El Sprint Backlog 2 se enfoca en la construcción del frontend de Motus y en la nueva versión del Landing Page. Las historias de usuario del Product Backlog se descompusieron en tareas técnicas, con su estimación en horas, responsable y estado de avance. Las interfaces consumen un Mock API local (`json-server`) para simular los servicios que luego serán provistos por el backend.


| User Story Id | User Story Title | Work-Item / Task Id | Work-Item / Task Title | Description | Estimation (Hours) | Assigned To | Status |
| --- | --- | --- | --- | --- | :---: | --- | --- |
| — | Configuración base del frontend | TK2-01 | Setup del proyecto Angular | Scaffolding del proyecto con Angular Material, routing, layout compartido, selector de idioma e i18n (ES/EN). | 3 | Patricia Mejía | Done |
| EP03/US07 | Alta de Unidades Vehiculares | TK2-02 | Módulo Fleet Management | Implementar la entidad vehículo, el endpoint de API, la vista de listado de unidades y el formulario de registro (placa, marca, modelo, año). | 5 | Patricia Mejía | Done |
| EP04/US13 | Reporte Inmediato de Incidencia Mecánica | TK2-03 | Módulo Incident Management | Implementar la entidad incidencia, el endpoint de API, la vista de listado y el formulario de reporte con categoría y severidad. | 4 | Alison Segura | Done |
| EP04/US12 | Checklist Pre-viaje | TK2-04 | Módulo Inspection Management | Construir la entidad inspección, el endpoint de API y las interfaces del checklist pre-viaje y su listado. | 4 | Valeria Ysidro | Done |
| EP03/US09 | Registro y Liquidación de Taller | TK2-05 | Módulo Maintenance Management | Crear las vistas para la administración y seguimiento de órdenes de mantenimiento preventivo y correctivo. | 5 | Santiago Echevarria | Done |
| EP04/US11 | Registro Diario de Odómetro | TK2-06 | Módulo Vehicle Operations | Implementar la entidad de registro de telemetría y odómetro, el endpoint de API y la vista de listado. | 4 | Alejandro Mendoza | Done |
| EP03/US10 | Consulta de Historial Técnico de Unidad | TK2-07 | Historial técnico de la unidad | Mostrar en el detalle del vehículo la cronología de inspecciones, mantenimientos e incidencias asociadas. | 3 | Santiago Echevarria | To-do |
| — | Mock API | TK2-08 | Configuración de json-server | Configurar el Mock API local con `db.json`, `routes.json` y el script de arranque para el desarrollo del frontend. | 3 | Alejandro Mendoza | Done |
| — | CI/CD | TK2-09 | Workflow de despliegue | Configurar el workflow de GitHub Actions para compilar y desplegar automáticamente a GitHub Pages. | 3 | Patricia Mejía | Done |
| EP01/US01 | Visualizar Propuesta de Valor y Beneficios | TK2-10 | Traducción del Landing Page | Incorporar el selector de idioma inglés/español, con inglés como idioma por defecto (i18n). | 4 | Valeria Ysidro | Done |
| EP01/US01 | Visualizar Propuesta de Valor y Beneficios | TK2-11 | Enlace a la aplicación web | Redirigir los botones "Log in" y "Start Free Trial" al Frontend Web Application desplegado. | 1 | Valeria Ysidro | Done |
| EP01/US03 | Envío de Formulario de Contacto Comercial | TK2-12 | Validación del formulario de contacto | Validar nombre, correo y teléfono, mostrando mensajes de error y de confirmación. | 2 | Valeria Ysidro | Done |
| — | Landing Page | TK2-13 | Navegación móvil y términos y condiciones | Implementar el menú de navegación para pantallas pequeñas y la página de términos y condiciones enlazada desde el footer. | 3 | Valeria Ysidro | Done |

Enlace público al tablero de Trello: [https://trello.com/b/6aadcb3e/telemtrix-product-backlog](https://trello.com/b/6aadcb3e/telemtrix-product-backlog)

#### 5.2.2.4. Development Evidence for Sprint Review

La implementación de la aplicación web fue documentada en el repositorio **Telemtrix-FrontEnd** de GitHub, siguiendo la estrategia GitFlow y la convención de Conventional Commits. Los siguientes commits evidencian el desarrollo de los módulos implementados durante el Sprint 2, así como la nueva versión del Landing Page en el repositorio **telemtrix-landing-page**.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| --- | --- | --- | --- | --- | --- |
| Telemtrix-FrontEnd | develop | 0b45671 | chore: initial project scaffold with Angular 22, Angular Material and i18n support | Configuración base del proyecto, dependencias NPM esenciales y archivos raíz. | 09/10/2026 |
| Telemtrix-FrontEnd | develop | 5e5c9a7 | feat(shared): add base entity, base API service, layout component, dialog and language-switcher | Módulo compartido con layout, diálogos modales genéricos y soporte multi-idioma. | 09/10/2026 |
| Telemtrix-FrontEnd | develop | 4486735 | feat(fleet-management): add vehicle entity, API endpoint, vehicle-list view and vehicle-form | Listado de unidades vehiculares y formulario de registro para los encargados de flota. | 09/10/2026 |
| Telemtrix-FrontEnd | develop | f2ec426 | feat(incident-management): add incident entity, API endpoint, incident-list view and incident-form | Interfaces para reportar averías mecánicas y darles seguimiento. | 09/10/2026 |
| Telemtrix-FrontEnd | develop | f38db5b | feat(inspection-management): add inspection entity, API endpoint, inspection-list view | Interfaces de checklists para la evaluación técnica rápida del vehículo. | 09/10/2026 |
| Telemtrix-FrontEnd | develop | 825d17b | feat(maintenance-management): add maintenance-order entity, API endpoint, maintenance-list | Vistas para órdenes de mantenimiento preventivo y correctivo. | 09/10/2026 |
| Telemtrix-FrontEnd | develop | a5f0883 | feat(vehicle-operations): add telemetry-record entity, API endpoint, telemetry-list view | Monitor de métricas operativas y registros de telemetría de los vehículos. | 09/10/2026 |
| Telemtrix-FrontEnd | develop | 8177cbd | feat(server): add json-server mock API with db.json, routes.json and start script | Mock API local para agilizar el desarrollo del frontend. | 09/10/2026 |
| Telemtrix-FrontEnd | develop | 046890f | ci: add GitHub Actions workflow for automated deployment to GitHub Pages | Integración continua para compilar y desplegar a GitHub Pages en cada merge a `main`. | 09/10/2026 |
| telemtrix-landing-page | feature/landing-translation | f440b6c | feat(i18n): add English translation with ES/EN language switch | — | 09/10/2026 |
| telemtrix-landing-page | feature/landing-improvements | 0c288bb | feat(i18n): set English as the default language | — | 09/10/2026 |
| telemtrix-landing-page | feature/landing-improvements | e95337a | feat(landing): add form validation, mobile menu, terms page and web application links | — | 09/10/2026 |

#### 5.2.2.5. Execution Evidence for Sprint Review

Durante el Sprint 2 se implementó la primera versión funcional de la aplicación web de Motus. Se desarrollaron los módulos de gestión de flota, incidencias, inspecciones, mantenimientos y telemetría, junto con la navegación entre módulos mediante Angular Router, componentes reutilizables (layout, diálogos y selector de idioma) y soporte multilenguaje (ES/EN). La aplicación consume los datos del Mock API y mantiene la separación por *bounded contexts* definida en la arquitectura del proyecto.

A continuación se presenta la evidencia visual de las principales vistas implementadas.

<img src="images/chapter05/sprint2-evidence-motus-1.jpg" alt="Motus Web Application - Fleet Management" width="600">
<img src="images/chapter05/sprint2-evidence-motus-2.jpg" alt="Motus Web Application - Fleet Management" width="600">
<img src="images/chapter05/sprint2-evidence-motus-3.jpg" alt="Motus Web Application - Fleet Management" width="600">
<img src="images/chapter05/sprint2-evidence-motus-4.jpg" alt="Motus Web Application - Fleet Management" width="600">
<img src="images/chapter05/sprint2-evidence-motus-5.jpg" alt="Motus Web Application - Fleet Management" width="600">

En el Landing Page se publicó una nueva versión que incorpora la traducción al inglés y al español (con inglés como idioma por defecto), la validación del formulario de contacto, el menú de navegación para pantallas pequeñas, la página de términos y condiciones y el enlace hacia la aplicación web.

<img src="images/chapter05/sprint2-landing-i18n.png" alt="Landing Page - Language switch" width="600">
<img src="images/chapter05/sprint2-landing-form.png" alt="Landing Page - Contact form validation" width="600">
<img src="images/chapter05/sprint2-landing-terms.png" alt="Landing Page - Terms and conditions" width="600">

#### 5.2.2.6. Services Documentation Evidence for Sprint Review

En este Sprint no se consumió el RESTful Web API definitivo de Telemtrix, ya que su desarrollo corresponde a otro componente de la arquitectura. En su lugar, la aplicación Angular consume un **Mock API** implementado con `json-server`, cuyos datos se definen en `db.json` y cuyas rutas se estandarizan en `routes.json`. De esta forma, el cliente trabaja con la misma estructura de endpoints que luego expondrá el backend.

La URL base de los servicios está definida en el servicio compartido `BaseApi` de la aplicación (`http://localhost:3000` en el entorno local). En la siguiente tabla dicha base se referencia como `{apiUrl}`.

| Contexto / Módulo | Recurso (Endpoint Base) | Acciones Implementadas | Ejemplo de uso |
| --- | --- | --- | --- |
| Fleet Management | `{apiUrl}/api/v1/vehicles` | GET, POST, PUT, DELETE | `GET /api/v1/vehicles?status=AVAILABLE` |
| Incident Management | `{apiUrl}/api/v1/incidents` | GET, POST | `POST /api/v1/incidents` con `{ "vehicleId", "description" }` |
| Inspection Management | `{apiUrl}/api/v1/inspections` | GET, POST | `GET /api/v1/inspections?vehicleId=2` |
| Maintenance Management | `{apiUrl}/api/v1/maintenance-orders` | GET, POST, PUT | `GET /api/v1/maintenance-orders` |
| Vehicle Operations | `{apiUrl}/api/v1/telemetry` | GET, POST | `GET /api/v1/telemetry?vehicleId=2` |

**Ejemplo de respuesta (200 OK) para `GET /api/v1/vehicles`:**

```json
[
  { "id": 1, "plate": "ABC-123", "status": "AVAILABLE" }
]
```

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

El despliegue de la aplicación web se automatizó con **GitHub Actions**. Se configuró un workflow (`deploy.yml`) que, en cada push a la rama `main`, compila la aplicación Angular en modo producción y publica los artefactos en **GitHub Pages**.

**Pasos realizados:**

1. Se creó el workflow de GitHub Actions en el repositorio `Telemtrix-FrontEnd`.
2. Se configuró la compilación de producción de la aplicación Angular en el pipeline.
3. Se habilitó GitHub Pages en el repositorio, usando como fuente el resultado del workflow.
4. Se validó que la aplicación estuviera accesible públicamente y funcionara correctamente en distintos dispositivos y navegadores.

**Landing Page.** La nueva versión del Landing Page se publicó en GitHub Pages desde la rama `main` de su repositorio. Los cambios se integraron mediante pull requests de la rama de funcionalidad hacia `develop` y de `develop` hacia `main`.

**Enlaces de despliegue:**

* **Frontend Web Application:** [https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/Telemtrix-FrontEnd/](https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/Telemtrix-FrontEnd/)
* **Landing Page:** [https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/telemtrix-landing-page/](https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/telemtrix-landing-page/)

<img src="images/chapter05/deployment-evidence-sprint2.jpg" alt="Motus Web Application Deployment" width="600">

#### 5.2.2.8. Team Collaboration Insights during Sprint

Durante el Sprint 2, los integrantes del equipo participaron en la implementación del frontend, dividiendo el trabajo según los *bounded contexts* de la aplicación. La coordinación se realizó mediante WhatsApp. En el repositorio del Landing Page, los cambios se integraron a través de ramas de funcionalidad y Pull Requests hacia `develop` y `main`. La adopción temprana de CI/CD permitió detectar errores de compilación de forma inmediata. La participación de cada integrante se evidencia en los reportes de actividad del repositorio.

<img src="images/chapter05/sprint2-insight.jpg" alt="Motus Web Application Team Collaboration" width="600">

---

### 5.2.3. Sprint 3
Durante la planificación de Sprint 3, Telemtrix estableció como objetivo implementar la capa backend real de Motus, reemplazando progresivamente los servicios simulados utilizados durante Sprint 2 por APIs REST desarrolladas con Spring Boot y persistencia mediante Spring Data JPA.

#### 5.2.3.1. Sprint Planning 3

Durante la planificación de Sprint 3, Telemtrix estableció como objetivo implementar la capa backend real de Motus, reemplazando progresivamente los servicios simulados utilizados durante Sprint 2 por APIs REST desarrolladas con Spring Boot y persistencia mediante Spring Data JPA.

Para ello, se retomaron 37 User Stories previamente abordadas desde el frontend. La inclusión de estas historias no representa una repetición del trabajo realizado durante Sprint 2, debido a que en la iteración anterior el alcance estuvo concentrado en la Web Application y en el consumo de información proporcionada mediante JSON Server.

En Sprint 3, las mismas funcionalidades son implementadas desde la perspectiva del backend, incorporando endpoints REST, Commands y Queries, lógica de aplicación, repositorios y persistencia en base de datos.

La implementación se organizó de acuerdo con los cinco Bounded Contexts principales de Motus, permitiendo distribuir las responsabilidades entre los integrantes del equipo y mantener correspondencia entre la arquitectura del frontend y la nueva capa de servicios.

| Sprint Planning Background | |
|---|---|
| **Sprint #** | 3 |
| **Date** | 01/11/2026 |
| **Time** | 8 PM |
| **Location** | Reunión virtual por Google Meet |
| **Prepared By** | Telemtrix |
| **Attendees** | Telemtrix Members |
| **Sprint 3 Review Summary** | El Sprint se orientó a la construcción del backend de Motus. Se avanzó con la implementación de los servicios REST para los principales Bounded Contexts del producto, incorporando lógica de aplicación, persistencia y acceso a datos para reemplazar progresivamente el uso de JSON Server empleado durante Sprint 2. |
| **Sprint 3 Retrospective Summary** | El desarrollo permitió trasladar las funcionalidades previamente validadas desde el frontend hacia una arquitectura backend organizada por Bounded Contexts. Durante la iteración se reforzó la importancia de mantener consistencia entre los contratos REST utilizados por la Web Application, las entidades del dominio, la estructura de persistencia y el modelo de datos. |
| **Sprint 3 Goal** | Implementar los servicios backend reales de Motus para los principales Bounded Contexts de negocio, incorporando APIs REST, lógica de aplicación y persistencia de datos que permitan sustituir progresivamente los servicios simulados utilizados durante Sprint 2. |
| **Sprint 3 Velocity** | 24 Story Points |
| **Sum of Story Points** | **117 Story Points** |

#### 5.2.3.2. Aspect Leaders and Collaborators

Durante Sprint 3, las responsabilidades del equipo se organizaron considerando los cinco Bounded Contexts principales del backend de Motus. Cada integrante mantuvo responsabilidad principal sobre un contexto funcional, mientras que el equipo colaboró en actividades transversales relacionadas con arquitectura, persistencia, integración y documentación.

La distribución permitió mantener correspondencia con los módulos desarrollados en la Web Application durante Sprint 2 y facilitar la implementación de los servicios backend requeridos por cada área funcional.

**L:** Leader  
**C:** Collaborator

| Miembro del equipo | Código | Fleet Management | Inspection Management | Incident Management | Maintenance Management | Vehicle Operations | Project Report |
|---|---|---:|---:|---:|---:|---:|---:|
| Santiago Echevarria | SE | **L** | **L** | C | C | C | C |

---

#### 5.2.3.3. Sprint Backlog 3

Sprint Backlog 3 reúne las User Stories seleccionadas para implementar el backend de los principales Bounded Contexts de Motus.

Estas User Stories también estuvieron presentes durante Sprint 2; sin embargo, su alcance en aquella iteración estuvo orientado principalmente al desarrollo de la Web Application y a la validación funcional mediante JSON Server.

Durante Sprint 3 las historias son retomadas para implementar la infraestructura backend real necesaria para soportar dichas funcionalidades. Las tareas consideran la implementación de endpoints REST, Commands, Queries, servicios de aplicación, repositorios y mecanismos de persistencia según las necesidades de cada funcionalidad.

### Fleet Management

| ID de User Story | Título | ID de tarea | Tarea | Descripción | Asignado | Estado |
|---|---|---|---|---|---|---|
| US01 | Registrar vehículo | T01 | Implementar API de registro de vehículo | Implementar el servicio backend necesario para registrar y persistir un vehículo dentro de una flota. | Santiago Echevarria | Completado |
| US02 | Consultar vehículos de la flota | T02 | Implementar API de consulta de vehículos | Implementar el servicio backend para obtener los vehículos registrados de una flota. | Santiago Echevarria | Completado |

### Inspection Management

| ID de User Story | Título | ID de tarea | Tarea | Descripción | Asignado | Estado |
|---|---|---|---|---|---|---|
| US08 | Iniciar inspección preoperacional | T08 | Implementar API de inicio de inspección | Implementar el servicio backend para crear una inspección preoperacional asociada a un vehículo. | Santiago Echevarria | Completado |
| US09 | Completar lista de verificación | T09 | Implementar persistencia de checklist | Implementar el registro backend de los resultados correspondientes a los elementos del checklist. | Santiago Echevarria | Completado |
| US10 | Registrar observación de inspección | T10 | Implementar registro de observaciones | Implementar la persistencia de observaciones asociadas a resultados no conformes de una inspección. | Santiago Echevarria | Completado |
| US12 | Finalizar inspección preoperacional | T11 | Implementar cierre de inspección | Implementar la lógica backend necesaria para finalizar una inspección y registrar su resultado. | Santiago Echevarria | En progreso |
| US13 | Consultar historial de inspecciones | T12 | Implementar API de historial de inspecciones | Implementar la consulta backend de inspecciones registradas para un vehículo. | Santiago Echevarria | Completado |
| US14 | Consultar detalle de inspección | T13 | Implementar API de detalle de inspección | Implementar la consulta backend de resultados, observaciones y datos asociados a una inspección. | Santiago Echevarria | En progreso |
| US15 | Consultar inspecciones con observaciones | T14 | Implementar consulta de inspecciones con observaciones | Implementar la consulta backend de inspecciones que contienen resultados no conformes u observaciones. | Santiago Echevarria | En progreso |

### Incident Management

| ID de User Story | Título | ID de tarea | Tarea | Descripción | Asignado | Estado |
|---|---|---|---|---|---|---|
| US22 | Registrar resolución de incidencia | T14 | Implementar registro de resolución | Implementar la persistencia de la solución registrada al resolver una incidencia. | Santiago Echevarria | Completado |
| US23 | Consultar historial de incidencias | T15 | Implementar historial de incidencias | Implementar la consulta backend de incidencias anteriores asociadas a un vehículo. | Santiago Echevarria | En progreso |

### Maintenance Management

| ID de User Story | Título | ID de tarea | Tarea | Descripción | Asignado | Estado |
|---|---|---|---|---|---|---|
| US27 | Identificar mantenimientos vencidos | T16 | Implementar consulta de mantenimientos vencidos | Implementar la lógica backend para identificar mantenimientos que superaron sus criterios programados. | Matthias Romero | En progreso |
| US28 | Registrar mantenimiento realizado | T17 | Implementar registro de mantenimiento | Implementar el servicio backend para persistir un mantenimiento realizado sobre un vehículo. | Santiago Echevarria | Completado |
| US29 | Registrar trabajos de mantenimiento | T18 | Implementar registro de trabajos | Implementar la persistencia de los trabajos realizados durante un mantenimiento. | Santiago Echevarria | En progreso |


### Vehicle Operations Management

| ID de User Story | Título | ID de tarea | Tarea | Descripción | Asignado | Estado |
|---|---|---|---|---|---|---|
| US35 | Consultar historial de kilometraje | T32 | Implementar historial de kilometraje | Implementar la consulta backend de los registros cronológicos de kilometraje de un vehículo. | Santiago Echevarria | En progreso |
| US37 | Registrar abastecimiento de combustible | T33 | Implementar API de registro de combustible | Implementar el servicio backend para registrar un abastecimiento de combustible. | Santiago Echevarria | Completado |

---

#### 5.2.3.4. Development Evidence for Sprint Review

Esta sección presenta las evidencias de desarrollo correspondientes a Sprint 3. Durante esta iteración, los cambios se concentraron principalmente en la construcción del backend de Motus y en la implementación de los servicios correspondientes a los cinco Bounded Contexts principales del producto.

La solución backend fue organizada manteniendo separación de responsabilidades entre las capas Application, Domain, Infrastructure e Interfaces. Asimismo, se utilizaron Commands y Queries para representar las operaciones de escritura y lectura, servicios de aplicación para coordinar la lógica de los casos de uso, repositorios para abstraer el acceso a los datos y **Spring Data JPA / Hibernate** como mecanismo de persistencia.

<p align="center">
  <strong>Backend Repository:</strong>
</p>

<p align="center">
  <a href="https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-1ASI0729-2620-7769-backend">
    https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-1ASI0729-2620-7769-backend
  </a>
</p>

<p align="center">
  <strong>Project Report Repository:</strong>
</p>

<p align="center">
  <a href="https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-1ASI0729-2620-7769-report">
    https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-1ASI0729-2620-7769-report
  </a>
</p>

| Repository | Branch | User | Commit Id | Commit Message | 
|---|---|---|---|---|
| motus-backend | main | veniku08 | `cac391a` | feat: add Backend |


<p align="center">
  <img src="images/reporte/contribuitors.jpg" alt="Contribuitors" width="600">
</p>

---

#### 5.2.3.5. Execution Evidence for Sprint Review

Como evidencia de ejecución de Sprint 3 se presenta el backend de Motus.

Durante esta iteración se implementaron servicios correspondientes a Fleet Management, Inspection Management, Incident Management, Maintenance Management y Vehicle Operations Management.

<p align="center">
  <img src="images/reporte/backend-evidence.jpg" alt="backend-evidence" width="600">
</p>

---

#### 5.2.3.6. Services Documentation Evidence for Sprint Review

En Sprint 3 se implemento la primera version del RESTful API de Motus con Spring Boot. Los servicios fueron documentados con SpringDoc OpenAPI (Swagger UI), disponible de forma local en `http://localhost:8080/swagger-ui/index.html`.

Repositorio del backend (Sprint 3): https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-1ASI0729-2620-7769-backend

**Flujo de una peticion en el backend:**

```
Web Application
-> HTTP Request
-> REST Controller
-> Command / Query
-> Application Service
-> Repository
-> Spring Data JPA / Hibernate
-> Database (H2 en memoria durante el desarrollo)
```

**Estructura de cada bounded context:**

```
BoundedContext
├── application
├── domain
├── infrastructure
└── interfaces
```

**Endpoints implementados en Sprint 3:**

| Bounded Context | Verbo | Endpoint | Descripcion | Parametros / Body | Respuesta |
|---|---|---|---|---|---|
| Fleet Management | POST | `/api/v1/vehicles` | Registra un vehiculo | Body: `plateNumber`, `brand`, `model`, `year`, `currentMileage`, `lastMaintenanceDate` | 201 Created con el vehiculo |
| Fleet Management | GET | `/api/v1/vehicles` | Lista los vehiculos de la flota | - | 200 OK con la lista |
| Fleet Management | POST | `/api/v1/vehicles/{plateNumber}/maintenance` | Envia un vehiculo a mantenimiento | Path: `plateNumber` | 200 OK con el vehiculo actualizado |
| Inspection Management | POST | `/api/v1/inspections` | Registra una inspeccion preoperacional | Body: `vehiclePlate`, `inspectorName`, `findings`, `inspectionDate`, `passed` | 201 Created con la inspeccion |
| Inspection Management | GET | `/api/v1/inspections` | Lista las inspecciones | - | 200 OK con la lista |
| Incident Management | POST | `/api/v1/incidents` | Reporta una incidencia | Body: `vehiclePlate`, `description`, `severity`, `reportedAt` | 201 Created con la incidencia |
| Incident Management | GET | `/api/v1/incidents` | Lista las incidencias | - | 200 OK con la lista |
| Incident Management | PATCH | `/api/v1/incidents/{id}/resolve` | Marca una incidencia como resuelta | Path: `id` | 200 OK con la incidencia / 404 si no existe |
| Maintenance Management | POST | `/api/v1/maintenance-orders` | Crea una orden de mantenimiento | Body: `vehiclePlate`, `description`, `scheduledDate` | 201 Created con la orden |
| Maintenance Management | GET | `/api/v1/maintenance-orders/vehicles/{plateNumber}` | Lista las ordenes de un vehiculo | Path: `plateNumber` | 200 OK con la lista |
| Maintenance Management | POST | `/api/v1/maintenance-orders/{orderCode}/start` | Inicia una orden de mantenimiento | Path: `orderCode` | 200 OK con la orden |
| Maintenance Management | POST | `/api/v1/maintenance-orders/{orderCode}/complete` | Completa una orden de mantenimiento | Path: `orderCode` | 200 OK con la orden |
| Vehicle Operations | POST | `/api/v1/telemetry` | Registra una lectura de telemetria | Body: `vehiclePlate`, `engineTemperature`, `recordedAt` | 201 Created con el registro |
| Vehicle Operations | GET | `/api/v1/telemetry/vehicles/{plateNumber}` | Historial de telemetria de un vehiculo | Path: `plateNumber` | 200 OK con la lista |
| Profiles | GET | `/api/v1/profiles` | Lista los perfiles | - | 200 OK con la lista |
| Profiles | GET | `/api/v1/profiles/{profileId}` | Obtiene un perfil | Path: `profileId` | 200 OK con el perfil |

**Ejemplo de peticion (registrar vehiculo):**

```json
{
  "plateNumber": "ABC-123",
  "brand": "Toyota",
  "model": "Hiace",
  "year": 2020,
  "currentMileage": 45000,
  "lastMaintenanceDate": "2026-10-15"
}
```

**Ejemplo de respuesta de error (formato comun de errores):**

```json
{
  "timestamp": "2026-11-16T15:30:00Z",
  "status": 404,
  "code": "NOT_FOUND",
  "message": "Incident not found",
  "details": {}
}
```

En este sprint se configuro la seguridad con JWT para proteger los endpoints; sin embargo, el endpoint de autenticacion para obtener el token quedo pendiente y fue incorporado en Sprint 4.

---

#### 5.2.3.7. Software Deployment Evidence for Sprint Review

Durante Sprint 3 los servicios backend fueron desarrollados y probados en el entorno local de los integrantes, utilizando una base de datos H2 en memoria y la documentacion de Swagger UI para verificar los endpoints. En este sprint los Web Services no fueron desplegados en un entorno productivo, por lo que el despliegue del RESTful API, junto con su base de datos MySQL, se planifico para Sprint 4.

Durante este sprint se mantuvieron desplegados en GitHub Pages el Landing Page y la Web Application publicados en Sprint 2:

- Landing Page: https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/telemtrix-landing-page/
- Web Application: https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/Telemtrix-FrontEnd/

---

#### 5.2.3.8. Team Collaboration Insights during Sprint
Durante Sprint 3, los integrantes de Telemtrix trabajaron colaborativamente en la construcción del backend de Motus. Las actividades fueron distribuidas considerando los cinco Bounded Contexts principales del producto y la correspondencia existente con las funcionalidades desarrolladas previamente en la Web Application.

### 5.2.4. Sprint 4

#### 5.2.4.1. Sprint Planning 4

Durante la planificación de Sprint 4, Telemtrix estableció como objetivo integrar la Web Application de Motus con el RESTful API real, reemplazando por completo el Mock API (`json-server`) usado en Sprint 2, y completar los casos de uso que en Sprint 3 quedaron en progreso.

Además de la integración, el Sprint incorporó tres mejoras surgidas de la revisión del producto en ejecución:

1. **Seguridad por roles.** Se agregó el Bounded Context de Identity & Access Management (IAM) con registro de usuarios, inicio de sesión con token JWT y autorización por rol (`DRIVER` y `FLEET_MANAGER`) en cada endpoint.
2. **Ciclo de vida de las incidencias.** Los conductores reportan incidencias y únicamente el jefe de flota las atiende: les asocia una orden de mantenimiento y las marca como resueltas. Ninguna incidencia cambia de estado de forma automática. El estado (`OPEN`, `IN_MAINTENANCE`, `RESOLVED`) se persiste en el backend.
3. **Telemetría con uso real.** La pantalla de telemetría dejó de ser solo de consulta: permite registrar lecturas, simularlas cada 5 segundos, mostrar alertas por límites (temperatura del motor, combustible bajo y exceso de velocidad) y convertir una alerta en una incidencia.

| Sprint Planning Background | |
|---|---|
| **Sprint #** | 4 |
| **Location** | Reunión virtual por Google Meet |
| **Prepared By** | Telemtrix |
| **Attendees** | Telemtrix Members |
| **Sprint 3 Review Summary** | En Sprint 3 se construyó la primera versión del backend de Motus con Spring Boot, organizada por Bounded Contexts y con capas Application, Domain, Infrastructure e Interfaces. Quedaron en progreso varias historias de Inspection, Incident, Maintenance y Vehicle Operations, y la Web Application seguía consumiendo el Mock API. |
| **Sprint 3 Retrospective Summary** | Se identificó la necesidad de mantener consistencia entre los contratos REST y los modelos del frontend, de proteger los endpoints según el rol del usuario y de documentar los servicios con una herramienta que permita probarlos. Se acordó integrar el frontend directamente con el backend y documentar la API con Swagger. |
| **Sprint 4 Goal** | Integrar la Web Application con el RESTful API de Motus, incorporar autenticación JWT y autorización por roles, implementar el ciclo de vida de las incidencias gestionado por el jefe de flota y dar un uso real a la telemetría. |


#### 5.2.4.2. Aspect Leaders and Collaborators

Durante Sprint 4, las responsabilidades se organizaron por Bounded Context, incluyendo el nuevo contexto de IAM y el contexto transversal Shared & Config, que agrupa la seguridad, el manejo de errores, la internacionalización y la configuración de ambos proyectos (backend y frontend).


#### 5.2.4.3. Sprint Backlog 4
Sprint Backlog 4 reúne el trabajo de integración entre la Web Application y el RESTful API, las historias que quedaron en progreso en Sprint 3 y las historias técnicas incorporadas en este Sprint. Las tareas que no corresponden a una User Story del Product Backlog se identifican como **Historia técnica (HT)**.

### Identity & Access Management

| ID de User Story | Título | ID de tarea | Tarea | Descripción | Asignado | Estado |
|---|---|---|---|---|---|---|
| HT-01 | Registro de usuarios | T01 | Implementar registro de usuarios | Registrar conductores (con número de licencia) y jefes de flota (con código de empleado), validando correo único y reglas de contraseña. | Santiago Echevarria | Completado |
| HT-02 | Inicio de sesión con JWT | T02 | Implementar autenticación con token JWT | Generar el token con el correo, el rol y el identificador del usuario, y validarlo en cada petición. | Santiago Echevarria | Completado |
| HT-03 | Autorización por roles | T03 | Restringir endpoints según el rol | Aplicar `DRIVER` y `FLEET_MANAGER` en los endpoints del backend y en las rutas del frontend mediante guards. | Santiago Echevarria | Completado |
| HT-04 | Gestión de usuarios por el jefe de flota | T04 | Crear y listar usuarios desde la aplicación | El jefe de flota puede crear usuarios con rol de conductor o de jefe de flota desde la Web Application. | Santiago Echevarria | Completado |

### Fleet Management

| ID de User Story | Título | ID de tarea | Tarea | Descripción | Asignado | Estado |
|---|---|---|---|---|---|---|
| US01 | Registrar vehículo | T05 | Integrar el registro de vehículos con el API | Reemplazar el Mock API por `POST /api/v1/vehicles` con validación de placa y año. | Santiago Echevarria | Completado |
| US02 | Consultar vehículos de la flota | T06 | Integrar la consulta de vehículos con el API | Listado, detalle, edición, cambio de estado y eliminación consumiendo los endpoints reales. | Santiago Echevarria | Completado |

### Inspection Management

| ID de User Story | Título | ID de tarea | Tarea | Descripción | Asignado | Estado |
|---|---|---|---|---|---|---|
| US08 | Iniciar inspección preoperacional | T07 | Integrar el formulario de inspección | Registrar la inspección con su checklist mediante `POST /api/v1/inspections`. | Santiago Echevarria | Completado |
| US12 | Finalizar inspección preoperacional | T08 | Completar el cierre de inspección | Calcular el resultado (OK / FAIL) según los ítems del checklist y devolverlo al registrar. | Santiago Echevarria | Completado |
| US13 | Consultar historial de inspecciones | T09 | Integrar el historial de inspecciones | Listado filtrable por vehículo y por inspecciones con fallas. | Santiago Echevarria | Completado |
| US14 | Consultar detalle de inspección | T10 | Integrar el detalle de inspección | Mostrar ítems, observaciones y resultado en la ficha del vehículo. | Santiago Echevarria | Completado |

### Incident Management

| ID de User Story | Título | ID de tarea | Tarea | Descripción | Asignado | Estado |
|---|---|---|---|---|---|---|
| US22 | Registrar resolución de incidencia | T11 | Implementar el estado de la incidencia | Agregar los estados `OPEN`, `IN_MAINTENANCE` y `RESOLVED` y los endpoints `PUT /incidents/{id}/maintenance-order` y `PATCH /incidents/{id}/resolve`, solo para el jefe de flota. | Santiago Echevarria | Completado |
| US22 | Registrar resolución de incidencia | T12 | Pantalla del jefe de flota para solucionar incidencias | Botones «Dar mantenimiento» (crea y vincula la orden) y «Marcar como resuelta»; el conductor solo reporta y consulta el estado. | Santiago Echevarria | Completado |
| US23 | Consultar historial de incidencias | T13 | Integrar el historial de incidencias | Pestañas Activas / Resueltas / Todas según el estado real y línea de tiempo en la ficha del vehículo. | Santiago Echevarria | Completado |

### Maintenance Management

| ID de User Story | Título | ID de tarea | Tarea | Descripción | Asignado | Estado |
|---|---|---|---|---|---|---|
| US28 | Registrar mantenimiento realizado | T14 | Integrar el tablero de mantenimiento | Tablero PENDING / IN_PROGRESS / COMPLETED con avance de estado mediante `PATCH /maintenance-orders/{id}/status`. | Santiago Echevarria | Completado |
| US29 | Registrar trabajos de mantenimiento | T15 | Vincular órdenes con incidencias | El formulario de mantenimiento recibe los datos de la incidencia y enlaza la orden creada; el tablero muestra las incidencias por resolver. | Santiago Echevarria | Completado |
| US27 | Identificar mantenimientos vencidos | T16 | Estado del vehículo según la orden | Al iniciar una orden el vehículo pasa a mantenimiento y al completarla vuelve a disponible. | Matthias Romero | En progreso |

### Vehicle Operations Management

| ID de User Story | Título | ID de tarea | Tarea | Descripción | Asignado | Estado |
|---|---|---|---|---|---|---|
| HT-05 | Registrar lecturas de telemetría | T17 | Formulario de registro de lecturas | Registrar velocidad, combustible, temperatura y ubicación para el vehículo elegido, con validación de rangos. | Santiago Echevarria | Completado |
| HT-06 | Simulador de telemetría | T18 | Implementar el simulador de lecturas | Enviar una lectura verosímil cada 5 segundos y detenerla al cambiar de vehículo o salir de la pantalla. | Santiago Echevarria | Completado |
| HT-07 | Alertas de telemetría | T19 | Implementar alertas por límites | Alertar por motor sobre 105 °C, combustible bajo 15 % y velocidad sobre 100 km/h, con acceso directo a reportar una incidencia. | Santiago Echevarria | Completado |
| US35 | Consultar historial de kilometraje | T20 | Historial de lecturas paginado | Consulta paginada de lecturas por vehículo y última lectura. | Santiago Echevarria | En progreso |

### Shared & Configuration

| ID de User Story | Título | ID de tarea | Tarea | Descripción | Asignado | Estado |
|---|---|---|---|---|---|---|
| HT-08 | Integración Frontend – Backend | T21 | Reemplazar el Mock API por el RESTful API | Configurar el cliente HTTP, el interceptor del token JWT, el manejo de errores Problem Details (RFC 9457) y el proxy de desarrollo. | Santiago Echevarria | Completado |
| HT-09 | Internacionalización | T22 | Mantener español e inglés | Textos de la interfaz y mensajes de error del backend disponibles en ambos idiomas. | Santiago Echevarria | Completado |
| HT-10 | Documentación de servicios | T23 | Documentar la API con Swagger UI | Documentar endpoints, roles y respuestas con SpringDoc OpenAPI y mantener el archivo `motus.http`. | Santiago Echevarria | Completado |
| HT-11 | Despliegue del backend | T24 | Preparar el despliegue del backend | Crear el Dockerfile y definir las variables de entorno para desplegar en Render con una base MySQL externa. | Santiago Echevarria | En progreso |

#### 5.2.4.4. Development Evidence for Sprint Review
Esta sección presenta las evidencias de desarrollo de Sprint 4. El trabajo se concentró en tres frentes: el backend (nuevo contexto IAM, seguridad y ciclo de vida de las incidencias), el frontend (integración con el API, vistas por rol, telemetría y diseño) y la documentación de los servicios.
**Decisiones de diseño relevantes:**

- **Persistencia compatible con datos existentes.** Las columnas `status` y `maintenance_order_id` de la tabla `incidents` aceptan valores nulos; un registro sin estado se interpreta como `OPEN`, por lo que las bases ya creadas siguen funcionando.
- **Resolución explícita.** El agregado `Incident` solo cambia de estado mediante los comandos `AssignMaintenanceOrderToIncidentCommand` y `ResolveIncidentCommand`, disponibles únicamente para el jefe de flota. Una incidencia resuelta no puede volver a enviarse a mantenimiento (error 409).
- **Vinculación en dos pasos.** El frontend crea la orden de mantenimiento y luego la vincula a la incidencia, evitando dependencias directas entre los Bounded Contexts de incidencias y mantenimiento.
- **Seguridad.** Los endpoints se protegen con `@PreAuthorize` por rol y el token se envía en el encabezado `Authorization: Bearer`.
- **Frontend.** Angular 22 con componentes standalone, signals y plantillas con `@if` / `@for`, Angular Material y `@ngx-translate/core` para español e inglés.

#### 5.2.4.5. Execution Evidence for Sprint Review

En Sprint 4 la Web Application se integro con el RESTful API, reemplazando el Mock API utilizado en sprints anteriores. A continuacion se muestran las principales vistas de la aplicacion en ejecucion, consumiendo los servicios reales del backend.

**Inicio de sesion:**

![Inicio de sesion](images/chapter05/sprint4-exec-login.png)

**Dashboard del jefe de flota:**

![Dashboard](images/chapter05/sprint4-exec-dashboard.png)

**Gestion de vehiculos:**

![Lista de vehiculos](images/chapter05/sprint4-exec-vehicles.png)

![Registro de vehiculo](images/chapter05/sprint4-exec-vehicle-form.png)

**Inspeccion preoperacional con checklist:**

![Inspeccion](images/chapter05/sprint4-exec-inspection.png)

**Incidencias y su estado de atencion:**

![Incidencias](images/chapter05/sprint4-exec-incidents.png)

**Tablero de mantenimiento:**

![Mantenimiento](images/chapter05/sprint4-exec-maintenance.png)

**Telemetria del vehiculo:**

![Telemetria](images/chapter05/sprint4-exec-telemetry.png)

**Vista del conductor (permisos restringidos):**

![Vista del conductor](images/chapter05/sprint4-exec-driver.png)

**Internacionalizacion (ingles):**

![Aplicacion en ingles](images/chapter05/sprint4-exec-english.png)

<!-- Pendiente: reemplazar por capturas de la version desplegada. -->


#### 5.2.4.6. Services Documentation Evidence for Sprint Review

En Sprint 4 se reconstruyo el RESTful API de Motus con Spring Boot, aplicando Domain-Driven Design, arquitectura en capas y CQRS, y se incorporo la autenticacion con JWT y la autorizacion por roles (`DRIVER` y `FLEET_MANAGER`). Los servicios estan documentados con SpringDoc OpenAPI (Swagger UI), disponible en `/swagger-ui/index.html`.

Todos los endpoints, salvo el registro de usuarios y el inicio de sesion, requieren el encabezado `Authorization: Bearer <token>`. Los errores se devuelven con el formato estandar Problem Details (RFC 9457) y los mensajes se encuentran disponibles en ingles y espanol.

**Endpoints implementados en Sprint 4:**

| Bounded Context | Verbo | Endpoint | Descripcion | Parametros / Body | Rol | Respuesta |
|---|---|---|---|---|---|---|
| IAM | POST | `/api/v1/users` | Registra un usuario | Body: `email`, `password`, `name`, `role`, `licenseNumber` o `employeeCode` | Publico | 201 Created / 409 correo repetido |
| IAM | POST | `/api/v1/tokens` | Inicia sesion y genera el token JWT | Body: `email`, `password` | Publico | 200 OK con el usuario y el `token` |
| IAM | GET | `/api/v1/users` | Lista los usuarios | - | FLEET_MANAGER | 200 OK |
| IAM | GET | `/api/v1/users/{id}` | Obtiene un usuario por id | Path: `id` | FLEET_MANAGER o el propio usuario | 200 OK / 404 |
| IAM | GET | `/api/v1/users/by-email` | Obtiene un usuario por correo | Query: `email` | FLEET_MANAGER o el propio usuario | 200 OK / 404 |
| Fleet Management | POST | `/api/v1/vehicles` | Registra un vehiculo | Body: `plate`, `brand`, `model`, `year`, `odometer`, `status` | FLEET_MANAGER | 201 Created / 409 placa repetida |
| Fleet Management | GET | `/api/v1/vehicles` | Lista los vehiculos | Query opcional: `status` | Ambos | 200 OK |
| Fleet Management | GET | `/api/v1/vehicles/{id}` | Obtiene un vehiculo | Path: `id` | Ambos | 200 OK / 404 |
| Fleet Management | PUT | `/api/v1/vehicles/{id}` | Actualiza un vehiculo (el odometro no puede disminuir) | Path: `id`; Body: `plate`, `brand`, `model`, `year`, `odometer` | FLEET_MANAGER | 200 OK / 400 / 404 |
| Fleet Management | PATCH | `/api/v1/vehicles/{id}/status` | Cambia el estado del vehiculo | Path: `id`; Body: `status` | FLEET_MANAGER | 200 OK / 409 |
| Fleet Management | DELETE | `/api/v1/vehicles/{id}` | Elimina un vehiculo | Path: `id` | FLEET_MANAGER | 204 / 404 |
| Inspection Management | POST | `/api/v1/inspections` | Registra una inspeccion con su checklist | Body: `vehicleId`, `date`, `items` (`name`, `status`), `observations`, `inspectorId` | Ambos | 201 Created / 400 |
| Inspection Management | GET | `/api/v1/inspections` | Lista las inspecciones | Query opcional: `vehicleId` | Ambos | 200 OK |
| Inspection Management | GET | `/api/v1/inspections/{id}` | Obtiene una inspeccion | Path: `id` | Ambos | 200 OK / 404 |
| Incident Management | POST | `/api/v1/incidents` | Reporta una incidencia | Body: `vehicleId`, `description`, `severity`, `date`, `driverId` | Ambos | 201 Created / 404 vehiculo inexistente |
| Incident Management | GET | `/api/v1/incidents` | Lista las incidencias | Query opcional: `vehicleId`, `severity`, `status` | Ambos | 200 OK |
| Incident Management | GET | `/api/v1/incidents/{id}` | Obtiene una incidencia | Path: `id` | Ambos | 200 OK / 404 |
| Incident Management | PUT | `/api/v1/incidents/{id}/maintenance-order` | Asocia una orden de mantenimiento (estado `IN_MAINTENANCE`) | Path: `id`; Body: `maintenanceOrderId` | FLEET_MANAGER | 200 OK / 409 si esta resuelta |
| Incident Management | PATCH | `/api/v1/incidents/{id}/resolve` | Marca la incidencia como resuelta | Path: `id` | FLEET_MANAGER | 200 OK / 409 si ya esta resuelta |
| Incident Management | DELETE | `/api/v1/incidents/{id}` | Elimina una incidencia | Path: `id` | FLEET_MANAGER | 204 / 404 |
| Maintenance Management | POST | `/api/v1/maintenance-orders` | Programa una orden de mantenimiento (estado inicial `PENDING`) | Body: `vehicleId`, `type`, `description`, `scheduledDate`, `cost` | FLEET_MANAGER | 201 Created / 404 |
| Maintenance Management | GET | `/api/v1/maintenance-orders` | Lista las ordenes | Query opcional: `status` | Ambos | 200 OK |
| Maintenance Management | GET | `/api/v1/maintenance-orders/{id}` | Obtiene una orden | Path: `id` | Ambos | 200 OK / 404 |
| Maintenance Management | PATCH | `/api/v1/maintenance-orders/{id}/status` | Avanza el estado (`PENDING` -> `IN_PROGRESS` -> `COMPLETED`) y actualiza el estado del vehiculo | Path: `id`; Body: `status` | FLEET_MANAGER | 200 OK / 409 transicion invalida |
| Vehicle Operations | POST | `/api/v1/telemetry` | Registra una lectura de telemetria | Body: `vehicleId`, `timestamp`, `latitude`, `longitude`, `speed`, `fuelLevel`, `engineTemperature` | Ambos | 201 Created / 400 fuera de rango |
| Vehicle Operations | GET | `/api/v1/telemetry/vehicle/{vehicleId}` | Historial de telemetria de un vehiculo (paginado) | Path: `vehicleId`; Query: `page`, `size` | Ambos | 200 OK |
| Vehicle Operations | GET | `/api/v1/telemetry/vehicle/{vehicleId}/latest` | Ultima lectura de un vehiculo | Path: `vehicleId` | Ambos | 200 OK / 404 |

**Ejemplo de peticion (inicio de sesion):**

```json
{
  "email": "jefe@motus.com",
  "password": "123456"
}
```

**Ejemplo de respuesta:**

```json
{
  "id": 2,
  "email": "jefe@motus.com",
  "name": "Maria Torres",
  "role": "FLEET_MANAGER",
  "licenseNumber": null,
  "employeeCode": "EMP-001",
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

**Evidencia de la documentacion en Swagger UI:**

![Swagger - Vista general](images/chapter05/sprint4-swagger-general.png)

![Swagger - Vista general 2](images/chapter05/sprint4-swagger-general-2.png)

![Swagger - Inicio de sesion](images/chapter05/sprint4-swagger-login.png)

![Swagger - Listado de vehiculos](images/chapter05/sprint4-swagger-vehicles.png)


#### 5.2.4.7. Software Deployment Evidence for Sprint Review


#### 5.2.4.8. Team Collaboration Insights during Sprint


## 5.3. Validation Interviews
### 5.3.1. Diseño de Entrevistas
Con el objetivo de validar la propuesta de solución de Motus, se elaboró una guía de entrevistas enfocada en los principales módulos de la Web Application. Las preguntas fueron diseñadas para identificar posibles problemas relacionados con comprensión de la información, consistencia visual, prevención de errores, eficiencia de uso, claridad de los estados del sistema y facilidad de aprendizaje.

#### Sección 1: Acceso y navegación general
Al ingresar a Motus, ¿te resulta sencillo identificar las principales opciones disponibles y comprender cómo navegar entre los diferentes módulos de la plataforma?
Si utilizas Motus por primera vez, ¿los nombres de las secciones y opciones del menú te permiten comprender rápidamente para qué sirve cada funcionalidad?

#### Sección 2: Fleet Management
Al revisar la lista de vehículos de la flota, ¿consideras que la información mostrada, como placa, marca, modelo y estado operativo, permite identificar fácilmente cada vehículo?
Al observar estados como Operacional, En Mantenimiento o Fuera de Servicio, ¿te resulta claro qué representa cada uno y cómo afecta la disponibilidad del vehículo?
Si necesitas localizar rápidamente un vehículo específico, ¿consideras que la búsqueda por placa y los filtros por estado operativo son fáciles de utilizar?

#### Sección 3: Inspection Management
Al iniciar una inspección preoperacional, ¿te resulta claro qué vehículo estás inspeccionando y qué elementos debes revisar antes de finalizarla?
Al registrar un elemento como conforme o no conforme, ¿consideras que el sistema comunica claramente el resultado seleccionado?
Si encuentras una condición no conforme, ¿te resulta sencillo comprender dónde debes registrar una observación relacionada con el problema detectado?
Antes de finalizar una inspección, ¿consideras que el sistema debería advertirte claramente si existen elementos que todavía no han sido revisados?

#### Sección 4: Incident Management
Al reportar una incidencia, ¿consideras claros los campos necesarios para describir el problema, como vehículo, tipo de problema, severidad y descripción?
Al consultar una incidencia registrada, ¿te resulta sencillo identificar su estado actual y comprender si se encuentra reportada, en atención o resuelta?
Cuando una incidencia cambia de estado, ¿consideras importante que el sistema muestre claramente que la actualización fue realizada correctamente?
Al consultar el historial de incidencias de un vehículo, ¿la información presentada te permite comprender fácilmente qué problemas se presentaron anteriormente?

#### Sección 5: Maintenance Management
Al programar un mantenimiento, ¿te resulta clara la diferencia entre programarlo por una fecha objetivo y programarlo por kilometraje?
Al consultar los mantenimientos próximos o vencidos, ¿consideras que la información mostrada permite identificar rápidamente qué vehículos requieren atención?
Cuando se registra un mantenimiento realizado, ¿te parece clara la forma en que se presentan los trabajos efectuados, repuestos utilizados y costos asociados?
Al revisar el historial de mantenimiento de un vehículo, ¿consideras que la información disponible es suficiente para comprender las intervenciones realizadas anteriormente?

#### Sección 6: Vehicle Operations Management
Al registrar el kilometraje diario de un vehículo, ¿consideras claro qué valor debe ingresarse y a qué vehículo corresponde el registro?
Al registrar un abastecimiento de combustible, ¿los campos de fecha, litros, costo y kilometraje resultan fáciles de comprender y completar?
Al consultar el historial de kilometraje o combustible, ¿consideras que la organización de los registros permite revisar fácilmente la evolución del vehículo?
Al observar indicadores como gasto o rendimiento de combustible, ¿te resulta claro qué representan y cómo podrían ayudarte en la gestión de la flota?

#### Sección 7: Experiencia general
¿Existe alguna funcionalidad de Motus que te haya resultado difícil de encontrar o comprender durante la navegación?
¿Consideras que Motus presenta suficiente información para que un jefe de flota pueda identificar rápidamente vehículos que requieren atención?
¿Qué funcionalidad o aspecto de la plataforma mejorarías para facilitar su uso durante las actividades diarias de gestión de una flota?


### 5.3.2. Registro de Entrevistas

Las entrevistas de validacion se realizaron siguiendo la guia de la seccion 5.3.1. En cada sesion, el entrevistado realizo tareas en la Web Application de Motus conectada al RESTful API, y luego respondio preguntas sobre su experiencia.

#### Entrevista 1

| Campo | Detalle |
|---|---|
| **Entrevistado** | Eduardo Osorios |
| **Edad** | 30 |
| **Distrito** | San Miguel |
| **Ocupacion** | Jefe de flota |
| **Segmento** | Jefe de flota |
| **Fecha** | 04/12/2026 |
| **Entrevistador** | Valeria Ysidro Llashag |
| **Enlace** | https://youtu.be/B47PPDTKdig |

![Entrevista 1](images/chapter05/entrevista-validacion-1.png)

**Tareas realizadas:**

| Tarea | Resultado | Observacion |
|---|---|---|
| Iniciar sesion como jefe de flota | Completada | Accedio sin dificultades. |
| Registrar un vehiculo | Completada | Considero clara y suficiente la informacion del vehiculo (placa, marca, modelo, estado). |
| Crear y avanzar una orden de mantenimiento | Completada | Destaco que el estado del vehiculo se actualice automaticamente al avanzar la orden. |
| Reportar una incidencia como conductor | Completada | Considero sencillo el proceso y util la clasificacion por severidad. |

**Resumen de la entrevista:**

Durante la entrevista se buscó evaluar la experiencia del usuario con Motus desde su rol como jefe de flota, considerando la facilidad de uso, la comprensión de las funcionalidades y su utilidad para la gestión del mantenimiento vehicular.

El entrevistado manifestó que la aplicación cuenta con una interfaz organizada e intuitiva, que permite acceder fácilmente a las diferentes secciones. Asimismo, consideró que la información de los vehículos es clara y suficiente para supervisar la flota e identificar rápidamente qué unidades se encuentran disponibles, en mantenimiento o fuera de servicio, facilitando la planificación de las operaciones diarias.

Respecto a la gestión de incidencias, consideró que el proceso es sencillo y que la clasificación por severidad permite priorizar los problemas reportados por los conductores. Sin embargo, sugirió incorporar fotografías como evidencia para evaluar mejor las fallas antes de generar una orden de mantenimiento.

En cuanto a las órdenes de mantenimiento, indicó que los estados de pendiente, en progreso y completado permiten realizar un seguimiento adecuado de los trabajos programados. También destacó la utilidad de la actualización automática del estado de los vehículos.

Sobre la telemetría, señaló que conocer la velocidad, el nivel de combustible, la ubicación y la temperatura del motor facilitaría la supervisión de los vehículos durante las rutas y permitiría detectar posibles problemas de manera anticipada.

Aunque no identificó mayores dificultades durante la navegación, sugirió incorporar filtros para localizar vehículos e incidencias con mayor rapidez, notificaciones sobre próximos mantenimientos y reportes descargables del historial de mantenimiento.

En general, el entrevistado mostró una percepción favorable de Motus, considerando que la aplicación podría contribuir a mejorar el control de la flota, reducir los tiempos de inactividad de los vehículos y disminuir los costos asociados al mantenimiento correctivo.

**Hallazgos principales:**

- La interfaz fue percibida como organizada e intuitiva; el entrevistado completó las tareas sin dificultades relevantes.
- Los estados de los vehículos y de las órdenes de mantenimiento son comprensibles y permiten planificar las operaciones diarias.
- La actualización automática del estado del vehículo al avanzar una orden de mantenimiento fue valorada como una funcionalidad útil.
- La clasificación de incidencias por severidad ayuda a priorizar los problemas reportados por los conductores.
- Oportunidades de mejora: adjuntar fotografías como evidencia en las incidencias, contar con filtros y búsqueda más rápidos, recibir notificaciones de próximos mantenimientos y descargar reportes del historial de mantenimiento.
- Las sugerencias del entrevistado coinciden con las funcionalidades planteadas en las hipótesis del proceso Lean UX (evidencia fotográfica y alertas de mantenimiento preventivo), lo que respalda su incorporación en el roadmap del producto.
### 5.3.3. Evaluaciones segun heuristicas

**UX Heuristics & Principles Evaluation**
**Usability – Inclusive Design – Information Architecture**

| Campo | Detalle |
|---|---|
| **Carrera** | Ingenieria de Software |
| **Curso** | Desarrollo de Aplicaciones Open Source |
| **Seccion** | 7769 |
| **Profesor** | Hugo Allan Mori Paiva |
| **Auditor** | Telemtrix |
| **Cliente(s)** | Eduardo Osorio |

**Site o App a evaluar:** Motus Web Application

**Tareas a evaluar:**

El alcance de esta evaluacion incluye la revision de la usabilidad de las siguientes tareas:

1. Inicio de sesion como jefe de flota y como conductor.
2. Registro de un vehiculo.
3. Programacion de una orden de mantenimiento y avance de su estado.
4. Reporte de una incidencia por parte del conductor.
5. Consulta de la telemetria de un vehiculo.

No estan incluidas en esta version de la evaluacion las siguientes tareas:

1. Alertas automaticas de mantenimiento por kilometraje.
2. Carga de evidencia fotografica en inspecciones e incidencias.
3. Suscripcion y pago del servicio.
4. Registro de consumo de combustible.

**Escala de severidad:**

| Nivel | Descripcion |
|---|---|
| 1 | Problema superficial: puede ser facilmente superado por el usuario o ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| 2 | Problema menor: puede ocurrir un poco mas frecuentemente o es un poco mas dificil de superar para el usuario. Se le deberia asignar una prioridad baja de cara al siguiente release. |
| 3 | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlo. Es importante que sea corregido y se le debe asignar una prioridad alta. |
| 4 | Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

**Tabla resumen:**

| # | Problema | Escala de severidad | Heuristica / Principio violado(a) |
|---|---|---|---|
| 1 | No existe una busqueda por placa ni filtros suficientes para localizar vehiculos e incidencias rapidamente | 2 | Information Architecture: Is it findable? |
| 2 | No se notifica al jefe de flota sobre los proximos mantenimientos | 2 | Usability: Visibilidad del estado del sistema |
| 3 | No es posible adjuntar fotografias como evidencia al reportar una incidencia | 2 | Usability: Ayudar a reconocer, diagnosticar y recuperarse de errores |
| 4 | No es posible descargar reportes del historial de mantenimiento | 1 | Usability: Flexibilidad y eficiencia de uso |

**Descripcion de problemas:**

#### Problema #1: No existe una busqueda por placa ni filtros suficientes

**Severidad:** 2

**Heuristica violada:** Information Architecture - Is it findable?

**Problema:**
Para ubicar un vehiculo o una incidencia especifica, el jefe de flota debe recorrer la lista completa. A medida que la flota crece, esta tarea toma mas tiempo. El entrevistado sugirio incorporar filtros para localizar vehiculos e incidencias con mayor rapidez.

![Problema 1](images/chapter05/sprint4-exec-vehicles.png)

**Recomendacion:**
Agregar un campo de busqueda por placa y filtros combinables (estado, severidad y vehiculo) en las listas de vehiculos e incidencias.

#### Problema #2: No se notifica sobre los proximos mantenimientos

**Severidad:** 2

**Heuristica violada:** Usability - Visibilidad del estado del sistema

**Problema:**
Las ordenes de mantenimiento solo pueden consultarse ingresando al tablero. La aplicacion no avisa cuando un mantenimiento esta proximo, por lo que el jefe de flota depende de revisar el tablero constantemente.

![Problema 2](images/chapter05/sprint4-exec-maintenance.png)

**Recomendacion:**
Mostrar notificaciones y un indicador en el dashboard con los mantenimientos programados para los proximos dias.

#### Problema #3: No es posible adjuntar fotografias a una incidencia

**Severidad:** 2

**Heuristica violada:** Usability - Ayudar a reconocer, diagnosticar y recuperarse de errores

**Problema:**
Al reportar una incidencia solo se registra una descripcion y la severidad. El entrevistado indico que, sin una fotografia, es dificil evaluar la falla antes de generar una orden de mantenimiento.

![Problema 3](images/chapter05/sprint4-exec-incidents.png)

**Recomendacion:**
Permitir adjuntar una o mas fotografias al reportar una incidencia y mostrarlas en su detalle.

#### Problema #4: No es posible descargar reportes del historial de mantenimiento

**Severidad:** 1

**Heuristica violada:** Usability - Flexibilidad y eficiencia de uso

**Problema:**
El historial de mantenimiento solo puede revisarse dentro de la aplicacion. El entrevistado sugirio poder descargarlo como reporte para compartirlo o archivarlo.

![Problema 4](images/chapter05/sprint4-exec-maintenance.png)

**Recomendacion:**
Agregar la exportacion del historial de mantenimiento por vehiculo en formato PDF o Excel.
## 5.4. Video About-the-Product.

<p align="center">
  <a href="https://youtu.be/nQ7XtXZzuYk">
    https://youtu.be/nQ7XtXZzuYk
  </a>
</p>

# Conclusiones

## Conclusiones y recomendaciones
Telemtrix propone una solución enfocada en centralizar la gestión de vehículos, checklists, incidencias, mantenimientos preventivos, kilometraje y consumo de combustible, permitiendo que la información técnica de la flota se encuentre organizada, unificada y sea más fácil de consultar por parte de los encargados y choferes.

El desarrollo del Sprint 1 permitió definir la base funcional y visual del producto mediante investigación con usuarios, historias de usuario, arquitectura de software, diseño UX/UI y el Landing Page, manteniendo coherencia entre las necesidades identificadas en las micro y pequeñas empresas del sector logístico y la solución propuesta.

Asimismo, la definición de la arquitectura basada en bounded contexts y el modelo de datos relacional permitió establecer una base sólida para escalar el producto, facilitar el mantenimiento del código y asegurar el aislamiento multi-tenant entre las empresas clientes.

En el Sprint 2 se desplegó la primera versión del Frontend Web Application y una nueva versión del Landing Page, enlazadas entre sí. Trabajar con un Mock API permitió avanzar en las interfaces sin depender del backend, y aplicar GitFlow, Conventional Commits y despliegue automatizado dio trazabilidad al trabajo del equipo.

En Sprint 3, estas User Stories son retomadas con un alcance técnico diferente. El trabajo se concentra en implementar los servicios backend utilizando Spring Boot (Java 26) y Spring Data JPA, organizando la solución de acuerdo con los Bounded Contexts definidos para Motus: Fleet Management, Inspection Management, Incident Management, Maintenance Management y Vehicle Operations Management.

En Sprint 4 se reconstruyo el RESTful API de Motus aplicando Domain-Driven Design, arquitectura en capas y CQRS, incorporando autenticacion con JWT, autorizacion por roles (conductor y jefe de flota) y reglas de negocio en el dominio, como la validacion de transiciones de estado en las ordenes de mantenimiento y su efecto sobre el estado del vehiculo. Asimismo, la Web Application paso a consumir el API real en lugar del Mock API, permitiendo validar el flujo completo de la solucion: registro de vehiculos, inspecciones, reporte y atencion de incidencias, mantenimiento y telemetria.


**Recomendaciones (Roadmap):**

1. Implementar alertas automaticas de mantenimiento preventivo segun el kilometraje acumulado y el tiempo de operacion de cada vehiculo, funcionalidad central de la Hypothesis 2 que aun no forma parte del producto.
2. Incorporar la carga de evidencia fotografica en las inspecciones y en el reporte de incidencias, tal como se plantea en la Hypothesis 1.
3. Actualizar automaticamente el odometro del vehiculo a partir de las lecturas de telemetria y agregar el registro de consumo de combustible para detectar anomalias de rendimiento.
4. Convertir los eventos que hoy solo se registran internamente (combustible bajo, temperatura elevada, incidencias de severidad alta e inspecciones con fallas) en notificaciones visibles para el jefe de flota.
5. Desarrollar el modulo de suscripcion y facturacion por vehiculo, necesario para sostener el modelo de negocio planteado.
6. Evaluar una version instalable (PWA) con soporte sin conexion para que los conductores puedan completar inspecciones en zonas con baja conectividad.
7. Medir los criterios de exito definidos en el proceso Lean UX (cumplimiento de checklists superior al 85%, reduccion de inactividad no planificada y renovacion de suscripciones) con usuarios reales una vez desplegada la version final.

## Video About-the-Team

<!-- Pendiente: resumen del video, pauta de secuencias (hh:mm:ss de cada seccion), captura representativa, URL en Microsoft Stream y URL en YouTube. -->



# Bibliografía
- Brown, S. (2020). The C4 model for visualising software architecture. https://c4model.com
- Conventional Commits. (s. f.). Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- Driessen, V. (2010). A successful Git branching model. https://nvie.com/posts/a-successful-git-branching-model/
- Evans, E. (2004). Domain-driven design: Tackling complexity in the heart of software. Addison-Wesley. https://domainlanguage.com/ddd/
- Fowler, M. (2011). CQRS. https://martinfowler.com/bliki/CQRS.html
- Google. (s. f.). Angular. https://angular.dev/
- Google. (s. f.). Angular Material. https://material.angular.dev/
- Google. (s. f.). Google HTML/CSS style guide. https://google.github.io/styleguide/htmlcssguide.html
- Google. (s. f.). Google Java style guide. https://google.github.io/styleguide/javaguide.html
- Jones, M., Bradley, J. y Sakimura, N. (2015). JSON Web Token (JWT) (RFC 7519). Internet Engineering Task Force. https://datatracker.ietf.org/doc/html/rfc7519
- Microsoft. (s. f.). TypeScript documentation. https://www.typescriptlang.org/docs/
- Nottingham, M., Wilde, E. y Dalal, S. (2023). Problem details for HTTP APIs (RFC 9457). Internet Engineering Task Force. https://datatracker.ietf.org/doc/html/rfc9457
- Oracle. (s. f.). MySQL 8.0 reference manual. https://dev.mysql.com/doc/refman/8.0/en/
- Preston-Werner, T. (s. f.). Semantic Versioning 2.0.0. https://semver.org/
- SpringDoc. (s. f.). SpringDoc OpenAPI documentation. https://springdoc.org/
- VMware. (s. f.). Spring Boot reference documentation. https://docs.spring.io/spring-boot/index.html
- VMware. (s. f.). Spring Data JPA reference documentation. https://docs.spring.io/spring-data/jpa/reference/
- VMware. (s. f.). Spring Security reference documentation. https://docs.spring.io/spring-security/reference/
- Vernon, V. (2013). Implementing domain-driven design. Addison-Wesley. https://www.oreilly.com/library/view/implementing-domain-driven/9780133039900/

# Anexos

- Url de la Organización: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix
- Url del Repositorio del reporte: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-1ASI0729-2620-7769-report 
- Url de la Landing Page: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/telemtrix-landing-page
- Despliegue de la landing en GitHub Pages: https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/telemtrix-landing-page/ 
- Url del repositorio del Frontend Web Application: https://github.com/upc-pre-202620-1asi0729-7769-Telemtrix/Telemtrix-FrontEnd
- Despliegue del Frontend Web Application en GitHub Pages: https://upc-pre-202620-1asi0729-7769-telemtrix.github.io/Telemtrix-FrontEnd/
- Link del Figma MockUp: https://www.figma.com/design/TslvLgCKKlpcxui3YkztKh/MockUps--Motus?node-id=0-1&t=Wa6m0Ri9nFV5BK9n-1
- Link del Figma WireFrames: https://www.figma.com/design/d7ZBQLVuOW0bolEI9JEaG3/Wireframe---Motus?node-id=0-1&t=wOngJ3zArkuQ0l82-1



