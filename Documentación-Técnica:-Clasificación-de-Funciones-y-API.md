En este proyecto hemos buscado implementar código autodescriptivo. No obstante, dado que la lógica de algunas funcionalidades (...), se ha documentado de manera que facilite el mantenimiento y comprensión por compañeros que no lo hayan escrito.

## 1. Funciones Críticas (Prioridad Alta)
*Funciones con lógica matemática compleja, algoritmos espaciales, procesamiento de datos o núcleo de la aplicación.*

  | Función / Método | Archivo | Razón para Documentar |
| :--- | :--- | :--- |
| `calculateSunPosition(date, latitude, longitude)` | `mobile-app/src/app/index.tsx` | Núcleo matemático de la app. Implementa cálculos astronómicos (Fecha Juliana, oblicuidad de la eclíptica, ángulo horario, acimut y elevación solar). |
| `latLonToTile(lat, lon, zoom)` | `backend/server.js` | Algoritmo de proyección Web Mercator que traduce coordenadas geográficas reales a teselas (X, Y, Z) para los chunks 3D. |
| `chunkExiste(x, y)` | `backend/server.js` | Lógica de validación espacial contra el manifiesto (`manifest.json`) para verificar la existencia de edificios 3D en una tesela. |
| `extraerLugaresMadrid()` | `backend/extract-places.js` | Script de ETL geoespacial que consulta Overpass API (OSM), filtra, deduplica y genera el catálogo optimizado `places.json`. |
| `applyGesture(touches, rotate)` | `mobile-app/src/components/location-chunk-viewer.tsx` | Controlador gestual multitáctil para la navegación orbital y zoom ortográfico en el visor 3D con Three.js. |
| Lógica de Debounce (`handleTextChange`) | `mobile-app/src/app/index.tsx` | Control asíncrono con temporizadores (`setTimeout`) para optimizar el autocompletado de búsquedas y evitar saturar el backend. |


---

| Elemento | Archivo | Parámetros | Razón para Documentar |
| :--- | :--- | :--- | :--- |
| `calculateSunPosition()` | `mobile-app/src/app/index.tsx` | `date: Date`, `latitude: number`, `longitude: number` | Núcleo matemático. Implementa cálculos astronómicos (Fecha Juliana, oblicuidad de la eclíptica, acimut y elevación solar). |
| `latLonToTile()` | `backend/server.js` | `lat: number`, `lon: number`, `zoom?: number` | Algoritmo de proyección Web Mercator que traduce coordenadas geográficas reales a teselas (X, Y, Z). |
| `chunkExiste()` | `backend/server.js` | `x: number`, `y: number` | Lógica de validación espacial contra el manifiesto (`manifest.json`) para verificar la existencia de edificios 3D. |
| `extraerLugaresMadrid()` | `backend/extract-places.js` | Ninguno | Script ETL geoespacial que consulta Overpass API (OSM), filtra, deduplica y genera el catálogo `places.json`. |
| `ShadowMap` | `mobile-app/src/components/ShadowMap.tsx` | `chunkURL`, `azimuth`, `elevation`, `initialLat`, `initialLon` (Props) | Componente core que superpone la capa de proyección de sombras solares sobre los edificios. |
| `ChunkStream` | `mobile-app/src/components/chunk-stream.ts` | `chunkUrl: string`, `onUpdate` (Constructor) | Gestor de streaming y carga progresiva de chunks 3D adyacentes al explorar el mapa. |
| `getMapGesture()` | `mobile-app/src/components/map-gesture.ts` | `previous`, `current` | Procesador de gestos táctiles y de movimiento para la navegación y zoom en la vista 3D. |
| `mercator()`, `chunkReference()` | `mobile-app/src/components/shadow-map-projection.ts` | Coordenadas, URLs, niveles de zoom | Utilidades de conversión geométrica y cálculo espacial para proyecciones de mapas y sombras. |
| `applyMaterials()` | `mobile-app/src/components/shaderMaterials.ts` | Materiales y mallas 3D | Aplicación de materiales y shaders gráficos avanzados sobre modelos 3D. |
| `applyGesture()` | `mobile-app/src/components/location-chunk-viewer.tsx` | `touches`, `rotate` | Controlador gestual multitáctil para la navegación orbital y zoom ortográfico en el visor 3D. |
| `handleTextChange()` | `mobile-app/src/app/index.tsx` | `text: string` | Control asíncrono (Debounce) para optimizar el autocompletado de búsquedas y evitar saturar el backend. |

---

## 2. Endpoints / API (Prioridad Alta)
*Rutas del backend expuestas para la comunicación cliente-servidor.*

| Endpoint / Ruta | Archivo | Parámetros y Descripción |
| :--- | :--- | :--- |
| `GET /manifest` | `backend/server.js` | **Parámetros**: Ninguno.<br>**Descripción**: Devuelve el manifiesto JSON con la estructura completa de teselas 3D disponibles de Madrid. |
| `GET /api/search` | `backend/server.js` | **Parámetros**: `q` (string, término de búsqueda).<br>**Descripción**: Realiza una búsqueda difusa (fuzzy search con Fuse.js) sobre `places.json` y devuelve hasta 10 coincidencias. |
| `GET /chunk` | `backend/server.js` | **Parámetros**: `lat` (número), `lon` (número).<br>**Descripción**: Convierte coordenadas geográficas en tesela Mercator, verifica disponibilidad y sirve el archivo `.glb` binario (`model/gltf-binary`). |
| `GET /tiles/:z/:x/:y.glb` | `backend/server.js` | **Parámetros**: `:z` (zoom), `:x` (coordenada X), `:y` (coordenada Y).<br>**Descripción**: Servidor directo de chunks 3D utilizando índices de tesela exactos. |

---

## 3. Funciones de Utilidad (Prioridad Media)
*Funciones auxiliares y de formateo que facilitan la comprensión del código pero no constituyen el núcleo algorítmico.*

| Función / Método | Archivo | Razón |
| :--- | :--- | :--- |
| `truncarA6Decimales(valor)` | `mobile-app/src/app/index.tsx` | Formateador auxiliar para limitar la visualización de coordenadas geográficas en los inputs. |
| `determinarTipo(tags)` | `backend/extract-places.js` | Clasificador de etiquetas OSM para asignar categorías legibles en español (Calle, Parque, Plaza, etc.). |
| `getChunkUrl(latitude, longitude)` | `mobile-app/src/constants/backend.ts` | Generador de URLs parametrizadas que adapta el host según la plataforma (Android emulador, Web o localhost). |
| `updateOrbitCamera(camera, orbit, aspect)` | `mobile-app/src/components/location-chunk-viewer.tsx` | Actualiza la matriz de proyección y posición de la cámara ortográfica en Three.js en función del estado orbital. |

---