## Sprint 4 - Planning  

**Fechas**: 03/11/26 - 17/11/26  
**Objetivo**: Desarrollar e integrar las historias de usuario orientadas a la búsqueda y cálculo de rutas optimizadas por sombra, solucionar los errores de proyección gráfica 3D, conectar el sheeter con el backend, redactar la documentación de la API, y revisar, corregir y actualizar la gestión de riesgos del proyecto.

**HU seleccionadas**: HU-06, HU-07, HU-13, HU-14, HU-15  

**Tareas**:  
- [x] Tarea 1 Revisar, corregir y actualizar la gestión de riesgos del proyecto - @Min
- [x] Tarea 2 Conectar el sheeter con el backend - @Víctor
- [x] Tarea 3 Desarrollar e integrar las historias de usuario orientadas a la búsqueda y cálculo de rutas optimizadas por sombra - @Ouyang
- [x] Tarea 4 Redactar la documentación de la API e implementación de simulación solar (HU-06) - @Jose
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
| R11 | Falta de comunicación, duplicar el trabajo | Muy Alta | Medio | Hablar más con los compañeros de antemano, escribir todas las TASKS pendientes en el grupo de WhatsApp y asegurar que no hay ambigüedades en lo escrito. |
| R12 | Baja el rendimiento debido a la cantidad desorbitada de información en el backend | Medio | Alto | Utilizar estructuras de datos eficientes para almacenar la información y crearla de manera dinámica una vez lo exige el usuario |

## Sprint 4 - Review  
**Problemas encontrados**:
- Edificios no alineados al plano, por los cambios de elevación del terreno (**SOLUCIONADO**).
- Mesh de vegetacion ralentizaba la aplicacion muy basto (**SOLUCIONADO**).
- Falsos errores 404 de edificios 3d (**SOLUCIONADO**).
**Completado**: 
- Añadida vegetación 3d para sombras en capa paralela a edificios (permite ajuste de cantidad de sombra en la app).
 
**Demo**: 

**Feedback recibido**: De momento el usuario de la applicación no nos ha dicho nada.

**Backlog actualizado**: ...

## Sprint 4 - Retrospective  
En este sprint la visión ha sido más clara y el resultado ha sido una mejora de las funcionalidades clave mas clara y tangible. La implicación e el empeño del equipo de desarrollo y los encargados del apartado gráfico 3D, nos ha permitido no solo integrar con éxito el cálculo de rutas por sombra y conectar el *sheeter*, sino también resolver bloqueos técnicos importantes como los edificios desalineados por la elevación y el rendimiento de la malla de vegetación, cuya implementación esta en revisión para no sobresaturar el programa con demasiados datos. Además, actualizar la matriz de riesgos y documentar la API a tiempo ha aportado mucha solidez y orden al proyecto.

**Qué mejorar**: 
- **Comunicación proactiva con el cliente/usuario:** Dado que aún no hemos recibido *feedback* en la *Review*, debemos ser más insistentes con las pruebas unitarias para validar las nuevas funcionalidades de sombra cuanto antes y no arrastrar posibles cambios a futuros sprints.
- **Control y trazabilidad en el uso de herramientas de IA:** Mantener la disciplina acordada en los riesgos (hacer *commits* pequeños y revisiones constantes) para comprender al 100% el código generado, evitando falsos errores como los 404 detectados en los modelos 3D.
- **Entendimiento mutuo entre integrantes del equipo:** Debemos asegurarnos de que todos los integrantes del equipo entienden qué tarea específica se le ha asignado, para evitar las mínimas ambigüedades que causarían un desorden total del equipo de desarrollo, lo que provoca un freno inevitable del desarrollo de  la aplicación y un posible retraso al no poder completar las funcionalidades a tiempo.


**Reflexión**: 
Este sprint ha supuesto un punto de inflexión técnico para el proyecto. Hemos pasado de lidiar con problemas base de representación espacial a tener un producto funcional donde el valor principal —el cálculo de rutas optimizadas por sombra teniendo en cuenta tanto edificios como vegetación— ya es una realidad palpable (aunque temprana). De cara al próximo sprint, nuestro enfoque principal debe centrarse en pulir la experiencia de usuario en dispositivos móviles y conseguir validación externa para asegurar que el producto final cumple con las expectativas reales (podriamos probar a hacer que personas ajenas al desarrollo de la app probasen la funcionalidad y reportasen los bugs y/o dificultades que encuentren).
En cuanto a la integración de los miembros hemos vuelto a tropezar con la misma piedra, la falta de comunicación efectiva, en este caso ha causado que se repitan la realización de una misma tarea dos veces por dos integrantes distintos, estos fallos internos son muy perjudiciales por lo que en los próximos Sprints deberemos poner mucho más atención en dejar las tareas claras y asignarlas a cada uno.
