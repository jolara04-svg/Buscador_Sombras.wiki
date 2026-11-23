## Sprint 5 - Planning  

**Fechas**: 17/11/26 - 01/12/26  
**Objetivo**: Desarrollar el algoritmo de enrutamiento con pesos dinámicos basados en la proyección de sombras. Asimismo, se dotará al sistema de herramientas de consulta geoespacial y temporal (análisis estacional, filtrado por hora y evaluación por punto) para maximizar la precisión en la planificación de rutas.

**HU seleccionadas**: HU-08, HU-09, HU-10, HU-13, HU-14, HU-15, HU-16  

**Tareas**:  
- [x] Tarea 1 Implementar el análisis estacional de sombras y las consultas de sombra por punto y hora (HU-08, HU-09, HU-10) - @Min
- [x] Tarea 2 Arreglar errores relacionados con el shader - @Víctor
- [] Tarea 3 Desarrollar e integrar las historias de usuario orientadas a la búsqueda y cálculo de rutas optimizadas por sombra - @Ouyang
- [x] Tarea 4 Actualizar la documentación del proyecto e implementar la lógica de búsqueda de aparcamientos con sombra (HU-17). Mejorar la simulación solar (HU-06) - @Jose
- [x] Tarea 5 Actualizar la documentación del proyecto - @Galileo


**Riesgos**: 

### Riesgos del Sprint 5

| ID | Riesgo | Probabilidad | Impacto | Medidas de mitigación |
|---|---|---|---|---|
| R01 | Dependencia de la API de Overpass (caídas del servidor o límites de peticiones) | Alta | Alto | Descargar los datos una sola vez y servirlos localmente mediante un archivo `places.json` y `Fuse.js`, eliminando la dependencia en tiempo de ejecución. |
| R02 | Problemas de rendimiento en móviles al renderizar el mapa WebView y el buscador al mismo tiempo | Media | Alto | Uso de *debounce* en las búsquedas y limitación del número de resultados devueltos por el backend a 10. |
| R03 | Edificios flotando en el modelo 3D | Media | Medio | Ajustar las altitudes del terreno base o colocar una malla de suelo unificada que corrija la elevación de los edificios en la escena. |
| R04 | Datos de los mapas desactualizados | Alta | Medio | Encontrar los escaneos más recientes de la ciudad de Madrid hechos por el ayuntamiento. |
| R05 | Vulnerabilidad de seguridad o librerías maliciosas incluidas | Bajo | Alto | Revisar que las librerías utilizadas estén autenticadas y actualizadas, y mantener una copia de seguridad de datos para evitar que se corrompan. |
| R06 | Retrasos en las entregas por sobrecarga del Sprint 4 | Media | Alto | Priorizar la entrega de las Historias de Usuario principales (rutas por sombra) y revisar el progreso periódicamente para detectar bloqueos. |
| R07 | Ignorancia por el sobreuso de la IA | Alta | Bajo | Realizar cambios pequeños y progresivos para poder realizar un seguimiento constante de lo que realiza. |
| R08 | Cuellos de botella en el cálculo de rutas de sombra | Media | Alto | Optimizar el algoritmo por tramos/segmentos clave y simplificar la precisión del cálculo gráfico durante el desplazamiento de la ruta. |
| R09 | Incompatibilidad de formato al conectar el *sheeter* con el backend | Media | Medio | Definir estructuras de datos (DTOs/JSON) estandarizadas desde el inicio y realizar pruebas con datos de prueba (*mock*) antes de la integración final. |
| R10 | Desalineación en la documentación de la API durante la implementación | Bajo | Medio | Mantener un documento vivo en Swagger/OpenAPI o Markdown e ir actualizándolo en paralelo a la creación de los *endpoints*. |
| R11 | Falta de comunicación, duplicar el trabajo | Muy Alta | Medio | Hablar más con los compañeros de antemano, escribir todas las TASKS pendientes en el grupo de WhatsApp y asegurar que no hay ambigüedades en lo escrito. |
| R12 | Baja el rendimiento debido a la cantidad desorbitada de información en el backend | Medio | Alto | Utilizar estructuras de datos eficientes para almacenar la información y crearla de manera dinámica una vez lo exige el usuario |

## Sprint 5 - Review  
**Problemas encontrados**:
- Edificios no alineados al plano, por los cambios de elevación del terreno (**SOLUCIONADO**).
- Mesh de vegetacion ralentizaba la aplicacion muy basto (**SOLUCIONADO**).
- Falsos errores 404 de edificios 3d (**SOLUCIONADO**).
**Completado**: 
- Añadida vegetación 3d para sombras en capa paralela a edificios (permite ajuste de cantidad de sombra en la app).
 
**Demo**: 

**Feedback recibido**: De momento el usuario de la applicación no nos ha dicho nada.

**Backlog actualizado**: ...

## Sprint 5 - Retrospective  


**Qué mejorar**: 



**Reflexión**: 
