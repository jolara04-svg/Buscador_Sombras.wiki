## Sprint 3 - Planning  

**Fechas**: 20/10/26 - 03/11/26  
**Objetivo**: Implementar la lógica de proyección de sombras, la infraestructura de búsqueda local, para localizar lugares y establecer rutas origen/destino, y la navegación en el mapa 3D, así como añadir la geolocalización del usuario y la renderización de múltiples chunks.

**HU seleccionadas**: HU-01, HU-07, HU-11, HU-12, HU-3.2  

**Tareas**:  
- [ ] Tarea 1 Integrar geolocalización del usuario (HU-01) - @Min
- [ ] Tarea 2 Implementar shaders y lógica de proyección de sombras (HU-07) - @Víctor
- [ ] Tarea 3 Carga dinámica de múltiples chunks y navegación 3D mediante teclas WASD (HU-3.2) - @Ouyang
- [ ] Tarea 4 Mejora de la UI, integración de buscador y de los setters de origen y destino (HU-11, HU-12)  - @Jose
- [ ] Tarea 5 Nada de momento - @Galileo


**Riesgos**: ...  

## Sprint 3 - Review  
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

## Sprint 3 - Retrospective  

**Qué fue bien**: 
En este Sprint, la planificación fue notablemente más realista en comparación con iteraciones anteriores. Logramos una comunicación y coordinación mejores, lo que permitió dividir las tareas de manera que pudimos evitar colisiones en los commits. Gracias a esta organización, hemos conseguido sentar las bases para poder comenzar con el diseño del buscador de rutas y la adición de otras historias de usuario previstas. 

**Qué mejorar**: 
En las clases presenciales de IS1 dedicadas al proyecto, deberíamos organizarnos mejor para aumentar la productividad. Asimismo, debemos mejorar la división de tareas orientadas a la documentación para que este trabajo no se concentre en la fase final de la iteración y poder garantizar calidad en la entrega. Por último, y como punto más crítico, comenzamos a trabajar con la pruebas unitarias demasiado tarde en el desarrollo, lo que ha supuesto que no las tengamos completamente preparadas para el final de Sprint.


**Reflexión**: 
De cara al próximo Sprint, debemos continuar con la organización y eficiencia que hemos alcanzado en esta iteración, pero incrementar la cantidad del código de pruebas. 