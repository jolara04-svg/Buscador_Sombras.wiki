# Memoria del Proyecto - Ingeniería del Software I (DGMAT)
**Curso:** 2026 - 2027  
**Fecha de entrega:** 18 de diciembre de 2026  

---

## Tabla de Contenidos
1. [Introducción](#1-introducción)
2. [Metodología Ágil: Scrum](#2-metodología-ágil-scrum)
   - [2.1. Estructura y funcionamiento del equipo Scrum](#21-estructura-y-funcionamiento-del-equipo-scrum)
   - [2.2. Historias de Usuario](#22-historias-de-usuario)
   - [2.3. Sprint Reviews](#23-sprint-reviews)
   - [2.4. Sprint Retrospectives](#24-sprint-retrospectives)
   - [2.5. Sprint Plannings](#25-sprint-plannings)
   - [2.6. Product Backlog](#26-product-backlog)
   - [2.7. Sprint Backlog](#27-sprint-backlog)
   - [2.8. Descripción del contenido del repositorio en GitHub](#28-descripción-del-contenido-del-repositorio-en-github)
3. [Otras tareas de gestión del proyecto](#3-otras-tareas-de-gestión-del-proyecto)
   - [3.1. Gestión de Riesgos](#31-gestión-de-riesgos)
   - [3.2. Revisiones Técnicas Formales (RTF)](#32-revisiones-técnicas-formales-rtf)
4. [Código y Pruebas](#4-código-y-pruebas)
5. [Uso de IA Generativa](#5-uso-de-ia-generativa)
6. [Descripción del trabajo realizado por cada miembro del grupo](#6-descripción-del-trabajo-realizado-por-cada-miembro-del-grupo)

---

## 1. Introducción
* **Descripción del proyecto:** *(Breve resumen de en qué consiste el sistema desarrollado y su propósito).*
* **Enlace a la Release definitiva:** *(Añadir enlace a la Release limpia creada en GitHub para la entrega).*
* **Evolución general:** *(Visión global de cómo ha ido evolucionando el producto y el proceso de trabajo a lo largo del cuatrimestre).*

---

## 2. Metodología Ágil: Scrum

### 2.1. Estructura y funcionamiento del equipo Scrum
* **Roles del equipo:**
  * **Product Owner:** Galileo García Herraiz ([@galileogUCM](https://github.com/galileogUCM))
  * **Scrum Master:** Ouyang Zhou Zhou ([@whymee-byte](https://github.com/whymee-byte))
  * **Developers:**
    * Min Guan ([@Min-Guan](https://github.com/Min-Guan))
    * José Manuel Lara Domenech ([@jolara04-svg](https://github.com/jolara04-svg))
    * Víctor Sánchez Romero ([@visanc11](https://github.com/visanc11))
    > Tanto el *Product Owner* como el *Scrum Master* participan también activamente en las tareas de desarrollo del proyecto junto al resto de *Developers*.

* **Organización, reuniones y aplicación de Scrum:** 
  * **Transparencia y seguimiento diario (*Daily Scrums*):** Uno de los pilares de Scrum es la comunicación continua y la transparencia sobre el estado del trabajo. Para cumplirlo de forma ágil, quedábamos presencialmente casi todos los días en la cafetería de la facultad de Ciencias Matemáticas. Estas reuniones rápidas funcionaban como nuestras *Daily Scrums*: servían para que todos supiéramos qué había avanzado cada compañero, detectar bloqueos a tiempo y coordinar los siguientes pasos sin perder tiempo.
  * **Planificación colaborativa y autoorganización (*Sprint Planning*):** El primer día de cada nuevo sprint realizábamos una reunión más extensa para organizar la iteración. En ella el *Product Owner* presentaba las prioridades, seleccionábamos las Historias de Usuario a abordar, consensuábamos las nuevas tecnologías que íbamos a incorporar y, siguiendo el principio de **autoorganización** de Scrum, cada miembro del equipo asumía voluntariamente las tareas técnicas que iba a desarrollar.
  * **Inspección y adaptación mediante las *Sprint Retrospectives*:** La clave de aplicar bien Scrum no es hacerlo perfecto desde el primer día, sino usar sus mecanismos para mejorar iteración tras iteración. Al principio del curso, durante los primeros sprints, nos costó organizarnos de forma eficiente y tener claro qué tareas asumía cada uno. De hecho, lo dejamos reflejado en la *Sprint Retrospective* del Sprint 2:
    > *"La cohesión del grupo es decente, pero todavía queda un montón por mejorar respecto a la organización de los contenidos, de la asignación de tareas y la comunicación entre integrantes del equipo. Cada uno debe tener clara la labor que tiene durante el sprint y qué problemas tiene que abordar."*
  * **Evolución real del equipo:** Gracias a tomar en serio estas retrospectivas al cierre de cada sprint, aplicamos el ciclo de **inspección y adaptación** propio de Scrum. Analizamos qué estaba fallando y corregimos el rumbo: empezamos a definir y autoasignarnos desde el primer día qué tareas concretas iba a abordar cada miembro en el tablero, mejorando además la comunicación interna. Esto reforzó la autoorganización del equipo y nos permitió trabajar de forma mucho más ordenada y productiva en los siguientes sprints.

* **Herramientas y tecnologías utilizadas:**
  * **Control de versiones y desarrollo colaborativo:** **GitHub** como repositorio central del proyecto, gestionando el código mediante ramas por funcionalidad, *Pull Requests* para revisar los cambios antes de integrarlos y *Releases* para las entregas formales.
  * **Gestión de tareas y seguimiento Scrum:** **GitHub Projects** e **Issues** para mantener actualizados el *Product Backlog* y los *Sprint Backlogs*, permitiendo visualizar el estado de cada tarea en un tablero y coordinar quién la asumía en cada sprint.
  * **Comunicación y documentación del equipo:** Además de las reuniones presenciales diarias en la facultad, utilizamos **WhatsApp** para la comunicación rápida del día a día, **Discord** para reuniones en remoto o sesiones conjuntas, y **Markdown** (junto con **Google Drive**) para redactar las actas de los eventos Scrum y la documentación del proyecto.
  * **Stack tecnológico y entornos de ejecución:**
    * **Backend y procesamiento de datos:** **Node.js** (v22.13+) para el servidor y la lógica de enrutamiento, apoyado por **Python** (con *NumPy*, *pygame*, *PyOpenGL*, *trimesh* y *osmium*) para el procesamiento de grafos geográficos de OpenStreetMap y el cálculo de exposición solar, además de **C++** para compilar el módulo nativo (*addon*) de sombras.
    * **Frontend / Aplicación móvil y web:** **Expo (React Native)** con **TypeScript / JavaScript** y **Three.js** para la visualización 3D y la interfaz de usuario, probada tanto en navegador web como en emulador Android y dispositivos móviles físicos.
    * **Gestión de paquetes, calidad y pruebas:** **npm** y **pip** para la gestión de dependencias, junto con herramientas de verificación estática y testing (`npm test`, `npm run lint` y `tsc`).
    * **Entorno de desarrollo (IDE):** *(Añadir aquí vuestro editor principal, por ejemplo: Visual Studio Code)*.

### 2.2. Historias de Usuario
*(Descripción completa de **todas** las historias de usuario que han existido, diferenciando las que entraron en el producto final de las que quedaron fuera. Debe ser consistente con el Product Backlog).*

#### Plantilla recomendada por Historia de Usuario:
> **ID - Título de la Historia de Usuario**
> * **Estado:** *(Incluida en producto final / Descartada)*
> * **Descripción:** Como `[rol]`, quiero `[funcionalidad]` para `[beneficio]`.
> * **Prioridad:** *(Alta / Media / Baja o valor numérico)*
> * **Estimación:** *(Puntos de historia / horas)* — **Justificación:** *(Por qué se le asignó ese valor).*
> * **Condiciones de aceptación:**
>   - [ ] Criterio 1
>   - [ ] Criterio 2

### 2.3. Sprint Reviews
*(Pegar el contenido de las Sprint Reviews realizadas y añadir un análisis de cómo ha ido mejorando —o no— el incremento/resultado en cada sprint gracias a la experiencia adquirida).*
* **Sprint 1 Review:** *(Contenido + análisis)*
* **Sprint 2 Review:** *(Contenido + análisis)*
* **Sprint N Review:** *(Contenido + análisis)*

### 2.4. Sprint Retrospectives
*(Pegar el contenido de las Sprint Retrospectives y analizar cómo ha evolucionado el uso de Scrum y la productividad del grupo a lo largo del cuatrimestre).*
* **Sprint 1 Retrospective:** *(Contenido + evolución)*
* **Sprint 2 Retrospective:** *(Contenido + evolución)*
* **Sprint N Retrospective:** *(Contenido + evolución)*

### 2.5. Sprint Plannings
*(Pegar el contenido de los Sprint Plannings y explicar cómo se aplicó lo aprendido en las Reviews y Retrospectives para mejorar la planificación y refinar las estimaciones).*
* **Sprint 1 Planning:** *(Contenido + análisis)*
* **Sprint 2 Planning:** *(Contenido + análisis)*
* **Sprint N Planning:** *(Contenido + análisis)*

### 2.6. Product Backlog
*(Trazabilidad completa de la evolución del Product Backlog: qué historias entraron, cuáles salieron, qué modificaciones sufrieron y qué motivó cada cambio).*

| Versión / Momento | ID Historia | Acción (Añadida / Modificada / Eliminada) | Motivo del cambio |
| :--- | :--- | :--- | :--- |
| Inicio / Sprint 1 | HU-01 | Añadida | Requisito inicial del cliente |
| Sprint 2 | HU-04 | Eliminada | Falta de tiempo / Cambio de alcance |

*(Incluir también enlaces o capturas del estado del Backlog en cada etapa).*

### 2.7. Sprint Backlog
*(Pegar el contenido de los Sprint Backlogs utilizados y relacionarlos explícitamente con lo acordado en su correspondiente Sprint Planning).*
* **Sprint 1 Backlog:** *(Tareas desglosadas y relación con el Planning 1)*
* **Sprint 2 Backlog:** *(Tareas desglosadas y relación con el Planning 2)*
* **Sprint N Backlog:** *(Tareas desglosadas y relación con el Planning N)*

### 2.8. Descripción del contenido del repositorio en GitHub
*(Explicación detallada de cómo se han aprovechado las herramientas de GitHub durante el desarrollo).*
* **Estructura de ramas y Releases:** *(Flujo de trabajo con ramas, Pull Requests y enlace a la Release final).*
* **Issues:** *(Cómo se usaron para tareas, bugs o historias).*
* **GitHub Projects:** *(Tableros Kanban/Scrum utilizados, columnas y automatizaciones).*
* **Wiki / Otros:** *(Documentación adicional, hipervínculos a elementos externos, etc.).*

---

## 3. Otras tareas de gestión del proyecto

### 3.1. Gestión de Riesgos
* **Metodología de seguimiento:** *(Cómo y cada cuánto se revisaron los riesgos).*
* **Tabla y análisis de riesgos:**

| ID | Riesgo | Gravedad y Justificación | Impacto y Justificación | Plan de Acción / Contingencia | ¿Se materializó? / Seguimiento |
| :--- | :--- | :--- | :--- | :--- | :--- |
| R-01 | *(Ej. Retraso en aprendizaje de tecnología)* | *(Alta: justificación)* | *(Alto: justificación)* | *(Acciones concretas si ocurre)* | *(Estado actual)* |

### 3.2. Revisiones Técnicas Formales (RTF)
* **RTFs realizadas a otros grupos:**
  * *Preparación y metodología seguida para auditar el proyecto del otro grupo.*
  * *Enlace o anexo con el documento completo de las RTFs realizadas.*
* **RTFs recibidas de otros grupos:**
  * *Análisis de los defectos/mejoras detectados por los revisores.*
  * *Acciones correctivas llevadas a cabo en nuestro proyecto.*
  * *Enlace o anexo con el documento completo de las RTFs recibidas.*

---

## 4. Código y Pruebas
* **Arquitectura y estado del código:** *(Breve explicación de la estructura del código fuente y confirmación de que compila y funciona sin errores en la Release).*
* **Pruebas Unitarias (Unit Testing):**
  * **Herramienta/Framework utilizado:** *(Ej. JUnit, PyTest, Jest, etc.).*
  * **Diseño y cobertura:** *(Qué partes del código están cubiertas, porcentaje de cobertura si se midió y criterios de diseño de casos de prueba).*
  * **Modo de empleo en el desarrollo:** *(Cuándo y cómo se ejecutaban: antes de hacer merge, CI/CD con GitHub Actions, etc.).*
  * **Estrategia de creación y utilización:** *(Cómo se planificaron y desarrollaron a la par que las funcionalidades).*

---

## 5. Uso de IA Generativa
*(Descripción detallada del uso de IA tanto para desarrollo de código como para gestión del proyecto).*
* **Herramientas utilizadas:** *(Ej. ChatGPT, Claude, GitHub Copilot, Gemini, etc.).*
* **Modo de empleo y casos de uso:**
  * *En gestión del proyecto:* *(Ej. refinamiento de historias, análisis de riesgos, redacción).*
  * *En desarrollo de código:* *(Partes concretas del código o tests generados/asistidos).*
* **Diseño, refinamiento de prompts y diálogos:** *(Ejemplos concretos de prompts iniciales, cómo se iteraron/mejoraron y extractos o enlaces a los diálogos relevantes para obtener los resultados finales).*

---

## 6. Descripción del trabajo realizado por cada miembro del grupo

### Miembro 1: [Nombre y Apellidos]
* **Rol(es) desempeñado(s):** *(Ej. Scrum Master / Desarrollador Backend)*
* **Tareas realizadas:** *(Listado detallado de funcionalidades implementadas, tests creados, documentación redactada y tareas de gestión).*
* **Contribución global al proyecto:** *(Valoración y resumen de su aportación al equipo).*

### Miembro 2: [Nombre y Apellidos]
* **Rol(es) desempeñado(s):** 
* **Tareas realizadas:** 
* **Contribución global al proyecto:** 

*(Repetir bloque para cada integrante del grupo).*