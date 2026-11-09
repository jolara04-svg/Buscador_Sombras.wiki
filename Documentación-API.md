En este proyecto hemos buscado implementar código autodescriptivo. No obstante, dado que la lógica de algunas funcionalidades (...), se ha documentado de manera que facilite el mantenimiento y comprensión por compañeros que no lo hayan escrito.

 1. Funciones Críticas (Prioridad Alta)
  Funciones con lógica matemática compleja, algoritmos espaciales, procesamiento de datos o núcleo de la aplicación.

  ┌────────────────────────────┬─────────────────────────────────────────────────────┬─────────────────────────────┐
  │ Función / Método           │ Archivo                                             │ Razón para Documentar       │
  ├────────────────────────────┼─────────────────────────────────────────────────────┼─────────────────────────────┤
  │ calculateSunPosition(date, │ mobile-app/src/app/index.tsx                        │ Núcleo matemático de la     │
  │ latitude, longitude)       │                                                     │ app. Implementa cálculos    │
  │                            │                                                     │ astronómicos (Fecha         │
  │                            │                                                     │ Juliana, oblicuidad de la   │
  │                            │                                                     │ eclíptica, ángulo horario,  │
  │                            │                                                     │ acimut y elevación solar).  │
  │ latLonToTile(lat, lon,     │ backend/server.js                                   │ Algoritmo de proyección Web │
  │ zoom)                      │                                                     │ Mercator que traduce        │
  │                            │                                                     │ coordenadas geográficas     │
  │                            │                                                     │ reales a teselas (X, Y, Z)  │
  │                            │                                                     │ para los chunks 3D.         │
  │ chunkExiste(x, y)          │ backend/server.js                                   │ Lógica de validación        │
  │                            │                                                     │ espacial contra el          │
  │                            │                                                     │ manifiesto (manifest.json)  │
  │                            │                                                     │ para verificar la           │
  │                            │                                                     │ existencia de edificios 3D  │
  │                            │                                                     │ en una tesela.              │
  │ extraerLugaresMadrid()     │ backend/extract-places.js                           │ Script de ETL geoespacial   │
  │                            │                                                     │ que consulta Overpass API   │
  │                            │                                                     │ (OSM), filtra, deduplica y  │
  │                            │                                                     │ genera el catálogo          │
  │                            │                                                     │ optimizado places.json.     │
  │ applyGesture(touches,      │ mobile-app/src/components/location-chunk-viewer.tsx │ Controlador gestual         │
  │ rotate)                    │                                                     │ multitáctil para la         │
  │                            │                                                     │ navegación orbital y zoom   │
  │                            │                                                     │ ortográfico en el visor 3D  │
  │                            │                                                     │ con Three.js.               │
  │ Lógica de Debounce         │ mobile-app/src/app/index.tsx                        │ Control asíncrono con       │
  │ (handleTextChange)         │                                                     │ temporizadores (setTimeout) │
  │                            │                                                     │ para optimizar el           │
  │                            │                                                     │ autocompletado de búsquedas │
  │                            │                                                     │ y evitar saturar el         │

| Función/Método | Archivo | Razón para documentar |
|---|---|---|---|---|
| calculateSunPosition(date, latitude, longitude) | mobile-app/src/app/index.tsx | Núcleo matemático de la app. Implementa cálculos astronómicos (Fecha Juliana, oblicuidad de la eclíptica, ángulo horario, acimut y elevación solar).| 
| R02 | Problemas de rendimiento en móviles al renderizar el mapa WebView y el buscador al mismo tiempo | Media | Alto | Uso de *debounce* en las búsquedas y limitación del número de resultados devueltos por el backend a 10. |
| R03 | Edificios flotando en el modelo 3D | Media | Medio | Ajustar las altitudes del terreno base o colocar una malla de suelo unificada que corrija la elevación de los edificios en la escena. |
| R04 | Datos de los mapas desactualizados | Alta | Medio | Encontrar los escaneos más recientes de la ciudad de Madrid hechos por el ayuntamiento. |
| R05 | Vulnerabilidad de seguridad o librerías maliciosas incluidas | Bajo | Alto | Revisar que las librerías utilizadas estén autenticadas y actualizadas, y mantener una copia de seguridad de datos para evitar que se corrompan. |
| R06 | Retrasos en las entregas por sobrecarga del Sprint 4 | Media | Alto | Priorizar la entrega de las Historias de Usuario principales (rutas por sombra) y revisar el progreso periódicamente para detectar bloqueos. |
  2. Endpoints / API (Prioridad Alta)
  Rutas del backend expuestas para la comunicación cliente-servidor (ideal para incluir en la Wiki).

  ┌─────────────────────┬───────────────────┬──────────────────────────────────────────────────────────────────────┐
  │ Endpoint / Ruta     │ Archivo           │ Parámetros y Descripción                                             │
  ├─────────────────────┼───────────────────┼──────────────────────────────────────────────────────────────────────┤
  │ GET /manifest       │ backend/server.js │ Parámetros: Ninguno.<br>Descripción: Devuelve el manifiesto JSON con │
  │                     │                   │ la estructura completa de teselas 3D disponibles de Madrid.          │
  │ GET /api/search     │ backend/server.js │ Parámetros: q (string, término de búsqueda).<br>Descripción: Realiza │
  │                     │                   │ una búsqueda difusa (fuzzy search con Fuse.js) sobre places.json y   │
  │                     │                   │ devuelve hasta 10 coincidencias.                                     │
  │ GET /chunk          │ backend/server.js │ Parámetros: lat (número), lon (número).<br>Descripción: Convierte    │
  │                     │                   │ coordenadas geográficas en tesela Mercator, verifica disponibilidad  │
  │                     │                   │ y sirve el archivo .glb binario (model/gltf-binary).                 │
  │ GET                 │ backend/server.js │ Parámetros: :z (zoom), :x (coordenada X), :y (coordenada             │
  │ /tiles/:z/:x/:y.glb │                   │ Y).<br>Descripción: Servidor directo de chunks 3D utilizando índices │
  │                     │                   │ de tesela exactos.                                                   │
  └─────────────────────┴───────────────────┴──────────────────────────────────────────────────────────────────────┘
  ---

  3. Funciones de Utilidad (Prioridad Media)
  Funciones auxiliares y de formateo que facilitan la comprensión del código pero no constituyen el núcleo algorítmico.

  ┌───────────────────────────┬─────────────────────────────────────────────────────┬─────────────────────────────┐
  │ Función / Método          │ Archivo                                             │ Razón                       │
  ├───────────────────────────┼─────────────────────────────────────────────────────┼─────────────────────────────┤
  │ truncarA6Decimales(valor) │ mobile-app/src/app/index.tsx                        │ Formateador auxiliar para   │
  │                           │                                                     │ limitar la visualización de │
  │                           │                                                     │ coordenadas geográficas en  │
  │                           │                                                     │ los inputs.                 │
  │ determinarTipo(tags)      │ backend/extract-places.js                           │ Clasificador de etiquetas   │
  │                           │                                                     │ OSM para asignar categorías │
  │                           │                                                     │ legibles en español (Calle, │
  │                           │                                                     │ Parque, Plaza, etc.).       │
  │ getChunkUrl(latitude,     │ mobile-app/src/constants/backend.ts                 │ Generador de URLs           │
  │ longitude)                │                                                     │ parametrizadas que adapta   │
  │                           │                                                     │ el host según la plataforma │
  │                           │                                                     │ (Android emulador, Web o    │
  │                           │                                                     │ localhost).                 │
  │ updateOrbitCamera(camera, │ mobile-app/src/components/location-chunk-viewer.tsx │ Actualiza la matriz de      │
  │ orbit, aspect)            │                                                     │ proyección y posición de la │
  │                           │                                                     │ cámara ortográfica en       │
  │                           │                                                     │ Three.js en función del     │
  │                           │                                                     │ estado orbital.             │
  └───────────────────────────┴─────────────────────────────────────────────────────┴─────────────────────────────┘
  ---