## Sprint 5 - Planning

**Fechas**: 17/11/2026 - 01/12/2026<br>
**Estado al 30/11/2026**: En curso. El sprint todavía no ha cerrado.<br>
**Objetivo**: Desarrollar el algoritmo de enrutamiento con pesos dinámicos basados en la proyección de sombras y añadir consultas geoespaciales y temporales para planificar rutas.

**HU seleccionadas inicialmente**: HU-08, HU-09, HU-10, HU-13, HU-14, HU-15, HU-16.

**Tareas registradas**:
- [x] Tarea 1. Implementar análisis estacional y consultas de sombra por punto y hora (HU-08, HU-09, HU-10) - @Min
- [x] Tarea 2. Arreglar errores relacionados con el shader - @Víctor
- [x] Tarea 3. Desarrollar e integrar las historias de usuario de búsqueda y cálculo de rutas optimizadas por sombra - @Ouyang
- [x] Tarea 4. Actualizar documentación, implementar búsqueda de aparcamientos con sombra (HU-17) y mejorar simulación solar (HU-06) - @Jose
- [x] Tarea 5. Actualizar documentación del proyecto - @Galileo

Las marcas reflejan el estado anotado en el Planning. No sustituyen la comprobación de criterios y evidencias de la [Definition of Done](Definition-of-Done).

## Riesgos del Sprint 5

La matriz siguiente conserva la evaluación local registrada en el Planning. Sus identificadores R01-R12 son históricos y no deben reutilizarse como IDs permanentes. Para seguimiento actual, usar el [Registro de riesgos](Riesgos) y enlazar los IDs RSK correspondientes.

| ID local histórico | Riesgo | Probabilidad | Impacto | Medida preventiva registrada |
|---|---|---|---|---|
| R01 | Dependencia de la API de Overpass | Alta | Alto | Mantener `places.json` local y usar Fuse.js en tiempo de ejecución. |
| R02 | Rendimiento móvil al renderizar WebView y buscador | Media | Alto | Debounce y límite de diez resultados. |
| R03 | Edificios flotando en el modelo 3D | Media | Medio | Ajustar altitudes o malla de suelo. |
| R04 | Datos cartográficos desactualizados | Alta | Medio | Revisar las fuentes y fechas de los datos. |
| R05 | Vulnerabilidad de seguridad o dependencia maliciosa | Baja | Alto | Revisar dependencias y conservar copia validada de datos. |
| R06 | Retrasos por sobrecarga del Sprint 4 | Media | Alto | Priorizar rutas por sombra y revisar bloqueos. |
| R07 | Sobreuso de IA sin comprensión del código | Alta | Bajo | Cambios pequeños y revisiones. |
| R08 | Cuello de botella en cálculo de rutas | Media | Alto | Optimizar por tramos y medir la precisión. |
| R09 | Incompatibilidad de formato entre *sheeter* y backend | Media | Medio | Acordar DTO/JSON y probar con fixtures. |
| R10 | Documentación de API desactualizada | Baja | Medio | Actualizar el contrato junto con los endpoints. |
| R11 | Falta de comunicación y tareas duplicadas | Muy alta | Medio | Registrar responsables y tareas antes de empezar. |
| R12 | Rendimiento por volumen de datos | Media | Alto | Usar estructuras eficientes y carga bajo demanda. |

## Cambios de alcance registrados

La Tarea 4 incluye HU-17 y HU-06, aunque ninguna estaba en la selección inicial de HU. En el caso particular de la HU-06, el alcance real de esta iteración se limitó a la corrección de un par de bugs (como el reinicio de los estados de tiempo y la fluidez de los frames), ya que el núcleo de la funcionalidad había sido desarrollado en fases previas. La documentación no registra la fecha real, la motivación ni la aprobación de este cambio de alcance. La discrepancia queda identificada en esta actualización del 30/11/2026, no como fecha del cambio. Completar esos datos en la Review y decidir si se aceptan como trabajo del sprint o se trasladan. 

| HU añadida a una tarea | Evidencia actual | Pendiente para la Review |
|---|---|---|
| HU-17 | Incluida en Tarea 4, marcada como completada en el Planning | Registrar fecha/motivo/aprobación, prueba de sombra real y decisión de aceptación. |
| HU-06 | Incluida en Tarea 4. Solo se realizaron correcciones de bugs (reinicio del estado y duración de la animación); el desarrollo base ya existía. | Registrar fecha/motivo/aprobación y evidenciar el cierre de los bugs corregidos (p. ej., prueba de la simulación con fecha y zona horaria). |

## Sprint 5 - Review

**Pendiente de cierre.** La página anterior repetía los problemas y el resultado sobre vegetación de Sprint 4. Se retiran de esta Review para no atribuirlos a Sprint 5.

- **Demo**: Pendiente de registrar.
- **Feedback**: Sí se obtuvo gracias a las RTFs especialmente en el README, la inicialización del programa, las pruebas unitarias insuficientes y el fallo del cálculo de la ruta óptima que ya están resueltos
- **Versión/build y pruebas**: Se hicieron más pruebas que están dentro de la carpeta test
- **Resultado por HU**: Se cerraron todas las historias de usuario excepto 1, que por su dificultad de implementación se descartará finalmente.
- **Backlog**: Reconciliado en [Backlog de producto](Backlog-de-producto) con estado de issues consultado el 30/11/2026. Todavía se necesita añadir decisión sobre HU-17 y HU-06 y cualquier trabajo no terminado.

## Sprint 5 - Retrospective

**¿Qué ha ido bien?**
Hemos conseguido avanzar en la integración del mapa 2D y la visualización 3D de las sombras, mejorando su alineación y representación. Hemos incorporado funcionalidades que mejoran la experiencia del usuario, como la geolocalización, el buscador de lugares y la selección de origen y destino. Hemos conseguido resolver problemas técnicos relacionados con la proyección de sombras y la carga dinámica de edificios y hemos incorporado pruebas automatizadas tanto en el backend como en la aplicación móvil, sentando las bases para detectar posibles errores en futuras modificaciones.
- Todas estas modificaciones fueron introducidas gracias al feedback propuesto por los otros equipos.

**Reflexión: **  Durante este último sprint nos hemos dividido mejor las tareas los que antes se encargaban del desarrollo cambiaron a hacer la especificación del github y viceversa. Seguimos teniendo un problema bastante grave de comunicación, pero hemos estado mejorando respecto al Sprint 4. El principal problema era que dejamos los RTFs para muy tarde lo que hizo que no tuviéramos tiempo de realizar los cambios necesario entre otras cosas.

