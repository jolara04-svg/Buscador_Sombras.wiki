En este proyecto hemos buscado implementar código autodescriptivo. No obstante, dado que la lógica de algunas funcionalidades no es trivial, se ha documentado de manera que facilite el mantenimiento y comprensión por compañeros que no lo hayan escrito.

## 1. Funciones Críticas (Prioridad Alta)
*Funciones con lógica matemática compleja, algoritmos espaciales, procesamiento de datos o núcleo de la aplicación.*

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
| `GET /manifest` | `backend/server.js` | **Parámetros**: Ninguno.<br>**Descripción**: Devuelve el manifiesto JSON con la estructura de teselas 3D. |
| `GET /api/search` | `backend/server.js` | **Parámetros**: `q` (string).<br>**Descripción**: Búsqueda difusa (fuzzy search con Fuse.js) que devuelve hasta 10 coincidencias de lugares. |
| `GET /chunk` | `backend/server.js` | **Parámetros**: `lat` (number), `lon` (number).<br>**Descripción**: Convierte coordenadas a tesela Mercator y sirve el archivo `.glb` binario. |
| `GET /tiles/:z/:x/:y.glb` | `backend/server.js` | **Parámetros**: `:z`, `:x`, `:y` (números).<br>**Descripción**: Servidor directo de chunks 3D utilizando índices de tesela exactos. |

---


## 3. Funciones y Hooks de Utilidad (Prioridad Media)
*Funciones auxiliares, formateo y utilidades compartidas.*

| Elemento | Archivo | Parámetros | Razón |
| :--- | :--- | :--- | :--- |
| `truncarA6Decimales()` | `mobile-app/src/app/index.tsx` | `valor: string \| number` | Formateador auxiliar para limitar la visualización de coordenadas a 6 decimales. |
| `determinarTipo()` | `backend/extract-places.js` | `tags: object` | Clasificador de etiquetas OSM para asignar categorías legibles en español (Calle, Parque, etc.). |
| `getChunkUrl()` | `mobile-app/src/constants/backend.ts` | `latitude: number`, `longitude: number` | Generador de URLs que adapta el host según la plataforma. |
| `updateOrbitCamera()` | `mobile-app/src/components/location-chunk-viewer.tsx` | `camera`, `orbit`, `aspect` | Actualiza la matriz de proyección y posición de la cámara ortográfica en Three.js. |
| `useMapaEstado()` | `mobile-app/src/hooks/useMapaEstado.ts` | Ninguno | Hook personalizado que centraliza y gestiona el estado global del mapa. |
| `useTheme()`, `useColorScheme()` | `mobile-app/src/hooks/` | Ninguno | Proveedores de esquemas de color y temas visuales para la interfaz. |
| `Colors`, `Fonts`, `Spacing` | `mobile-app/src/constants/theme.ts` | Ninguno (Objetos) | Sistema de diseño, paleta de colores, tipografías y espaciados globales. |
| `AppTabs` | `mobile-app/src/components/app-tabs.tsx` | Ninguno (Props) | Barra de navegación por pestañas de la aplicación (nativo y web). |
| `BACKEND_URL` | `mobile-app/src/constants/backend.ts` | Ninguno (Constante) | Dirección base del servidor backend adaptada dinámicamente según la plataforma. |