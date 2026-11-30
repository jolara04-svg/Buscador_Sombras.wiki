# Registro de riesgos del proyecto

Este registro consolida los riesgos repetidos en Sprint 2–5 y los hallazgos de las revisiones del 30/11/2026. Los IDs de esta página son permanentes. Las matrices dentro de las páginas de sprint son fotografías históricas y no deben reutilizarse como registro canónico, porque sus IDs locales cambian de significado entre iteraciones.

**Última revisión documental:** 30/11/2026.
**Estado de responsables:** la documentación consultada no identifica un responsable único para estos riesgos. Debe asignarse una persona en Planning antes de aceptar cada riesgo para un sprint. No se atribuyen responsables por inferencia.

## Registro activo inicial

| ID permanente | Riesgo / evidencia | Probabilidad / impacto inicial | Señal de activación | Prevención | Contingencia si ocurre | Responsable / estado |
|---|---|---|---|---|---|---|
| RSK-01 | El addon C/Python/OpenGL puede fallar en una instalación limpia, en Linux sin pantalla o al mover el proyecto. El código usa `pygame.display.set_mode` y deriva rutas de `__FILE__`. | Alta / Crítico | Instalación limpia o `npm run routes:check` falla, o `/api/routes` responde 503 por inicialización/rutas. | Fijar y documentar runtimes; pasar rutas de datos en configuración; probar instalación reproducible y contexto OpenGL offscreen. | Desactivar la recomendación de ruta sombreada y ofrecer solo una ruta rápida si está disponible, mostrando el motivo. No declarar el motor portable. | Por asignar / Abierto |
| RSK-02 | La vista `ShadowMap.tsx` usa elementos HTML y un ciclo WebGL no adaptado al render nativo. Puede cerrar la app en Android/iOS. | Alta / Crítico | Abrir «2D con sombras» o «Simulación Solar» falla en un dispositivo nativo. | Corregir el componente para React Native y probar la creación/render/cierre del contexto en Android e iOS. | Ocultar temporalmente esa vista nativa y mantener la vista 2D básica con un mensaje claro. | Por asignar / Abierto |
| RSK-03 | La fecha/hora solar y la consulta por punto pueden producir una clasificación incorrecta. `calculateSunPosition` usa getters locales y `buildShadowTimeline` no recibe actualmente una máscara geométrica desde su llamador principal. | Alta / Alto | Una muestra de referencia difiere más de 1° en azimut/elevación, o un punto conocido con sombra diurna se informa como sol directo. | Usar una fecha con zona explícita y un cálculo solar validado. Probar hora local, UTC, cambio de día y una batería de posiciones conocidas. | Etiquetar la consulta como experimental y devolver «Sombra no calculable» cuando no exista geometría verificada. | Por asignar / Abierto |
| RSK-04 | Cobertura incompleta de chunks/grafo produce rutas desconocidas o 422 fuera de la zona cubierta. | Alta / Alto | `unknownEdges > 0`, falta el chunk de un tramo o `/api/routes` devuelve 422 por cobertura/conectividad. | Medir cobertura del grafo y manifests, delimitar la zona disponible en la interfaz y añadir fixtures de bordes y zonas sin datos. | Ofrecer la ruta rápida solo si es válida y señalar el área o tramo sin cobertura. No presentar lo desconocido como exposición solar. | Por asignar / Abierto |
| RSK-05 | La disponibilidad de aparcamiento se deriva de solicitudes acumuladas, no de observaciones fiables de ocupación. El POST acepta IDs arbitrarios y persiste de forma síncrona. | Alta / Alto | Un ID que no existe modifica estadísticas, una franja sin historial produce un porcentaje o un error de escritura/corrupción afecta a `parking_stats.json`. | Validar IDs contra parkings existentes, validar radio y hora, proteger claves especiales, usar persistencia segura y definir una fuente/modelo validado. | Deshabilitar la estimación numérica, devolver «Sin datos suficientes» y conservar/recuperar la última copia validada. | Por asignar / Abierto |
| RSK-06 | Un bloqueo único del cliente nativo puede rechazar peticiones concurrentes y ocultar errores de diagnóstico. | Media / Alto | Una petición concurrente recibe 503, se alcanza el timeout de 120 s o no hay trazas suficientes para identificar el fallo. | Separar rutas rápidas del worker nativo, instrumentar tiempos/errores y fijar límites de carga. | Reintento controlado o respuesta explícita de servicio ocupado. No mantener una petición cliente cancelada como si hubiera cancelado el proceso servidor. | Por asignar / Abierto |
| RSK-07 | La app móvil puede ignorar la URL configurada del backend en las operaciones de parking, y quedarse apuntando a `localhost:3000`. | Alta / Alto | Búsqueda/chunks funcionan pero GET/POST de parking falla en emulador o teléfono real. | Centralizar todas las peticiones en el cliente que usa `BACKEND_URL` y probar Android emulado, dispositivo físico y web. | Mostrar URL y causa de conexión en el error, sin borrar datos de la pantalla ni registrar una solicitud falsa. | Por asignar / Abierto |
| RSK-08 | Errores de orientación, falta de datos o diferencia entre edificios y árboles pueden producir sombras o rutas engañosas. | Media / Alto | Pruebas con teselas asimétricas, borde de tesela o capas separadas dan resultados invertidos o inconsistentes. | Añadir pruebas asimétricas de norte/sur, validar signos y unidades, y registrar fuente/cobertura usada para cada respuesta. | Desactivar la capa o ruta cuya precisión no esté verificada y mostrar una advertencia localizada. | Por asignar / Abierto |
| RSK-09 | La documentación, las issues y el trabajo de sprint pueden desincronizarse, haciendo que una issue cerrada se interprete como aceptación. | Alta / Medio | HU sin issue, cambios de alcance sin fecha, demo sin versión o estado del backlog distinto del tablero. | Mantener esta página como registro canónico, vincular cada cambio de alcance y aplicar la DoD al cerrar historias. | Reconciliar backlog e issues antes de la Review y publicar las diferencias como pendientes, sin reescribir los cierres históricos. | Product Owner por confirmar / Abierto |
| RSK-10 | La dependencia de fuentes externas, CDNs o datos geoespaciales incompletos puede degradar el mapa y la búsqueda. | Media / Medio | Un CDN o fuente de actualización no responde, o el manifest no contiene el área consultada. | Mantener una copia de datos validada con fecha/fuente y probar funcionamiento sin recursos externos no esenciales. | Servir la última copia local conocida, mostrar su fecha y permitir reintentar la actualización. | Por asignar / Abierto |

La probabilidad y el impacto son una primera evaluación tomada de las matrices existentes y de los informes de revisión. El equipo debe revisarlos en la siguiente Planning, asignar responsables nominales y conservar la fecha de cada cambio. «Abierto» no significa que la corrección esté en curso.

## Procedimiento de seguimiento

1. En cada Planning, revisar los riesgos activos que afectan a las historias seleccionadas y asignar un responsable nominal.
2. Para cada riesgo que se acepte en el sprint, confirmar probabilidad, impacto, señal de activación, acción preventiva y contingencia.
3. Durante el sprint, el responsable actualiza el estado y registra cualquier activación con fecha y enlace a issue, prueba o commit.
4. En la Review, documentar si el riesgo ocurrió y qué evidencia muestra el resultado.
5. En la Retrospective, decidir si el riesgo sigue abierto, se mitiga, se acepta temporalmente o se cierra. Un riesgo solo se cierra con evidencia verificable.
6. No reciclar IDs. Si el tipo de riesgo cambia, crear un ID nuevo y enlazarlo con el anterior.

## Plantilla para una nueva entrada

| Campo | Valor |
|---|---|
| ID permanente | `RSK-NN` |
| Riesgo y alcance | Qué puede ocurrir y qué historias/módulos afecta |
| Probabilidad / impacto | Baja, media o alta, con fecha de evaluación |
| Señal de activación | Evento o umbral que permite reconocer que ocurrió |
| Prevención | Acción antes de que ocurra |
| Contingencia | Respuesta si la prevención no basta |
| Responsable | Persona que vigila la señal y ejecuta la respuesta |
| Estado / fecha | Abierto, mitigado, aceptado o cerrado |
| Evidencia | Issue, prueba, commit o Review relacionada |
