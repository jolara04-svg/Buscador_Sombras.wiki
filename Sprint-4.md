## Sprint 4 - Planning  

**Fechas**: 03/11/26 - 17/11/26  
**Objetivo**: Desarrollar e integrar las historias de usuario orientadas a la búsqueda y cálculo de rutas optimizadas por sombra, solucionar los errores de proyección gráfica 3D, conectar el sheeter con el backend, redactar la documentación de la API, y revisar, corregir y actualizar la gestión de riesgos del proyecto.

**HU seleccionadas**: HU-07, HU-13, HU-14, HU-15  

**Tareas**:  
- [x ] Tarea 1 Revisar, corregir y actualizar la gestión de riesgos del proyecto - @Min
- [ x] Tarea 2 Conectar el sheeter con el backend - @Víctor
- [x ] Tarea 3 Desarrollar e integrar las historias de usuario orientadas a la búsqueda y cálculo de rutas optimizadas por sombra - @Ouyang
- [x ] Tarea 4 Redactar la documentación de la API - @Jose
- [x ] Tarea 5 Solucionar los errores de proyección gráfica 3D (completar HU-07) - @Galileo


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
- Edificios no alineados al plano, por los cambios de elevación del terreno (**Pendiente de solución**).
- No se muestra la Facultad de Informática en un chunk
- Errores de la alineación de las sombras (**SOLUCIONADO**)
- Zoom descontrolado y errores al inclinar la cámara (**SOLUCIONADO**)

**Completado**: 
- Geolocalización: Integración de la librería `expo-location` y configuración de permisos para centrar el mapa en la posición del usuario.
- Proyección de sombras: Implementación de shaders para la proyección de sombras.
- Búsqueda y UI: Implementación del buscador local con Fuzzy Search y rediseño de la interfaz.
- Visulización 3D: Mejora del visor 3D para cargar más chunks simultáneamente y desplazamiento por el entorno mediante teclas WASD.  
 
**Demo**: 

**Feedback recibido**: (...)  

**Backlog actualizado**: Se ha añadido la HU-3.2

## Sprint 4 - Retrospective  

**Qué fue bien**: 

En este Sprint, la planificación fue notablemente más realista en comparación con iteraciones anteriores. Logramos una comunicación y coordinación mejores, lo que permitió dividir las tareas de manera que pudimos evitar colisiones en los commits. Gracias a esta organización, hemos conseguido terminar más tareas y sentar las bases para poder comenzar con el diseño del buscador de rutas y otras historias de usuario. 

**Qué mejorar**: 

En las clases presenciales de IS1 dedicadas al proyecto, deberíamos organizarnos mejor para aumentar la productividad. Asimismo, debemos mejorar la división de tareas orientadas a la documentación para que este trabajo no se concentre en la fase final de la iteración y poder garantizar calidad en la entrega. Por último, y como punto más crítico, comenzamos a trabajar con la pruebas unitarias demasiado tarde en el desarrollo, lo que ha supuesto que para el final del Sprint todavía no tengamos hecho ninguna prueba para controlar que nuestro programa funcione de la manera adecuada y que no haya bugs que estorben su uso o que el usuario pueda aprovechar malintencionadamente. 


**Reflexión**: 

De cara al próximo Sprint, debemos continuar con la organización y eficiencia que hemos alcanzado en esta iteración, pero añadir código de pruebas. También podríamos realizar una revisión paulatina de nuestro contenido para tener grabado en la wiki cualquier paso que hayamos dado pese a lo diminuto que sea. Así podremos detectar futuros errores de manera más sencilla y ensalzar el avance real de nuestro proyecto. Para el siguiente Sprint debemos darle el toque final a la proyección de sombras y también mejorar la interfaz para que el mapa se vea más harmónico. Podemos empezar a atacar historias de usuario relacionadas con el movimiento de los usuarios como meterle pesos a las sombras en el mapa 2D, el cálculo de la vía óptima, escribir destinos y rutas etc...