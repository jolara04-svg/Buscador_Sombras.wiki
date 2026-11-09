## Sprint 4 - Planning  

**Fechas**: 03/11/26 - 17/11/26  
**Objetivo**: Desarrollar e integrar las historias de usuario orientadas a la búsqueda y cálculo de rutas optimizadas por sombra, solucionar los errores de proyección gráfica 3D, conectar el sheeter con el backend, redactar la documentación de la API, y revisar, corregir y actualizar la gestión de riesgos del proyecto.

**HU seleccionadas**: HU-07, HU-13, HU-14, HU-15  

**Tareas**:  
- [x] Tarea 1 Revisar, corregir y actualizar la gestión de riesgos del proyecto - @Min
- [x] Tarea 2 Conectar el sheeter con el backend - @Víctor
- [x] Tarea 3 Desarrollar e integrar las historias de usuario orientadas a la búsqueda y cálculo de rutas optimizadas por sombra - @Ouyang
- [x] Tarea 4 Redactar la documentación de la API - @Jose
- [x] Tarea 5 Solucionar los errores de proyección gráfica 3D (completar HU-07) - @Galileo


**Riesgos**: 

### Riesgos del Sprint 4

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

## Sprint 4 - Review  
**Problemas encontrados**:
- Edificios no alineados al plano, por los cambios de elevación del terreno (**SOLUCIONADO**).
- ...

**Completado**: 
- ... 
 
**Demo**: 

**Feedback recibido**: De momento el usuario de la applicación no nos ha dicho nada.

**Backlog actualizado**: ...

## Sprint 4 - Retrospective  

**Qué fue bien**: 

...


**Qué mejorar**: 

...


**Reflexión**: 

...