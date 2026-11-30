# Documentación técnica: funciones y API

Esta página describe la implementación del código suministrado en `Buscador_Sombras/`. Es una referencia del estado del código inspeccionado, no una declaración de que todas las funciones estén validadas para producción. Los hallazgos marcados como limitación deben seguirse en el [backlog técnico](Backlog-de-producto) y el [registro de riesgos](Riesgos).

## Arquitectura relevante

- **Cliente móvil/web:** `mobile-app/src/app/index.tsx` coordina pantallas y estado. `mobile-app/src/components/location-chunk-viewer.tsx` administra el visor 3D y sus frames WebGL. `ShadowMap.tsx` es la variante nativa y `ShadowMap.web.tsx` la variante web.
- **API Node/Express:** `backend/server.js` sirve manifests, teselas, búsqueda y aparcamientos. `backend/routing/routes.cjs` registra `POST /api/routes` y delega el cálculo al proceso worker.
- **Motor de rutas:** `backend/routing/route-service.mjs` distingue contratos por nodos de los contratos por coordenadas. `coordinate-routes.mjs` calcula las rutas `fastest` y `shade` con grafos `local` o `campus`.
- **Addon de sombras:** `backend/shaders/` expone el addon Node/C++ y delega el render a Python, pygame y OpenGL.
- **Datos:** `backend/madrid_chunks/` y `backend/madrid_trees/` publican manifests separados. `backend/experiments/shadow-routing/data/` contiene grafos de demostración y campus.

## Funciones críticas

| Elemento | Archivo | Responsabilidad y límites actuales |
|---|---|---|
| `calculateSunPosition()` | `mobile-app/src/components/point-shadow-query.ts` | Calcula elevación y azimut con una fórmula solar simplificada. Usa `Date.getHours()` y `Date.getFullYear()` locales. El cálculo no normaliza explícitamente el instante a UTC ni corrige la longitud y zona horaria. Validar frente a una referencia antes de usarlo como dato de precisión. |
| `buildShadowTimeline()` | `mobile-app/src/components/point-shadow-query.ts` | Muestrea el día en intervalos y agrupa sol/sombra. El llamador de HU-09 en `app/index.tsx` no proporciona `isShadowed`, por lo que durante el día clasifica según altura solar y no según edificios/árboles. Debe mostrar desconocido hasta conectar geometría. |
| `buildRouteRequest()`, `fetchRoute()` | `mobile-app/src/components/route-api.ts` | Valida origen/destino, fecha y hora, genera el instante ISO y la posición solar, y envía la solicitud a `/api/routes`. La velocidad por defecto es 1,4 m/s y `shadePreference` está en `[0,1]`. |
| `createCoordinateRouteService()` | `backend/routing/coordinate-routes.mjs` | Ajusta puntos a la red peatonal, calcula duración, distancia y exposición. Los tramos sin datos tienen coste desconocido, no se presumen al sol. Devuelve 422 si no hay recorrido sombreable suficiente. |
| `evaluateVictorExposure()` | `backend/routing/victor-adapter.mjs` | Consulta el addon en subtramos de hasta 16 m, comprueba cobertura y separa metros de sombra, sol y cobertura desconocida. Convierte grados HTTP a la convención angular interna del addon. |
| `latLonToTile()` | `backend/server.js` | Convierte latitud/longitud a índices Web Mercator en zoom 16. |
| `chunkExiste()`, `sendChunk()` | `backend/server.js` | Comprueban el manifest de la capa y sirven el GLB solo si existe y la coordenada de tile es válida. |
| `extraerLugaresMadrid()` | `backend/extract-places.js` | ETL de lugares OSM que genera el catálogo local `places.json`. Overpass se usa en la extracción, no para cada búsqueda de la aplicación. |
| `BACKEND_URL`, `getChunkUrl()` | `mobile-app/src/constants/backend.ts` | Resuelven URL por `EXPO_PUBLIC_BACKEND_URL`, Android emulator o localhost. Las peticiones de parking en `app/index.tsx` no siguen esta constante y usan `http://localhost:3000`. |
| `ShadowMap` | `mobile-app/src/components/ShadowMap.tsx` | Variante nativa con GLView/Three.js. En el código inspeccionado devuelve `<div>` y no usa el ciclo de render de forma equivalente al visor nativo. No considerar validada para Android/iOS. |
| `ShadowMap` web | `mobile-app/src/components/ShadowMap.web.tsx` | Variante web con viewport, carga de tiles y manifiestos. Mantenerla separada de las limitaciones de la variante nativa. |

## API HTTP del backend

Servidor de `backend/server.js`, por defecto en el puerto fijo `3000`. Las pruebas usan `TEST_PORT` mediante `test/server-launcher.js`, no es una configuración de puerto de producción. En el código inspeccionado `cors()` permite cualquier origen y no se configura autenticación. No desplegar sin revisar CORS, puerto y protección de endpoints de escritura.

| Método y ruta | Parámetros / contrato | Respuesta y errores relevantes |
|---|---|---|
| `GET /manifest` | Sin parámetros. | Manifest de edificios. |
| `GET /manifest/:layer` | `layer`: `buildings` o `trees`. | Manifest de la capa. `400` para otra capa. |
| `GET /chunk` | Query `lat`, `lon`; `layer` opcional, por defecto `buildings`. | Sirve GLB. `400` para coordenadas/capa inválidas, `404` si falta la tesela. |
| `GET /tiles/:z/:x/:y.glb` | Índices de tesela, edificios. | GLB con MIME `model/gltf-binary`; `404` si no existe o no es zoom 16. |
| `GET /tiles/:layer/:z/:x/:y.glb` | Capa `buildings` o `trees` e índices de tesela. | GLB de esa capa; `400` para capa inválida, `404` para tesela inexistente. |
| `GET /api/search?q=...` | Texto `q`. | Hasta diez coincidencias Fuse.js. Query vacía devuelve `[]`. |
| `GET /api/parkings` | Query `lat`, `lon`, `radius` opcional (por defecto 500 m), `hora` opcional (`HH` o `HH:MM`). | Hasta 30 aparcamientos ordenados por distancia. Incluye `id`, `nombre`, `lat`, `lon`, `distancia`, `probabilidad` y `franjaHoraria`. `probabilidad` es una heurística `max(0, 1 - contador/50)` derivada de solicitudes, no una probabilidad calibrada de ocupación. `lat/lon` inválidos dan `400`. `radius` no tiene validación explícita. |
| `POST /api/parkings/:id/request` | `id` en ruta, `hora` opcional en query. No requiere cuerpo. | Incrementa el contador por hora, escribe `parking_stats.json` sincrónicamente y devuelve `{success, hora, contadorActual}`. El código acepta IDs arbitrarios y no valida que correspondan a un parking real. |
| `POST /api/routes` | JSON de coordenadas: `origin`, `destination`, `graph` (`local`/`campus`), `mode` (`fastest`/`shade`), `at` ISO con zona, `speedMps`, `shadePreference` `[0,1]`, `sun` con elevación/azimut en grados. También se conserva un contrato legado por nodos. Cuerpo máximo 16 KB. | `200` con geometría, distancia, duración y exposición; `400` para entrada inválida; `422` para ruta sin conexión/cobertura suficiente; `503` si el worker nativo está ocupado o falla. El timeout por defecto del cliente nativo es 120 s. |

### Límites de la API que deben mostrarse al usuario

- El grafo y los chunks no cubren toda la ciudad. Una ruta `422` o los tramos `unknown` indican falta de datos, no que la zona esté expuesta al sol.
- El cliente nativo mantiene una petición pendiente y rechaza concurrencia con `503`. La cancelación de la petición HTTP del cliente no garantiza detener el proceso worker.
- Las capas edificios/árboles existen en manifests distintos. La interfaz de pesos no prueba que cada fuente esté conectada al cálculo de rutas.
- La API de aparcamientos devuelve `franjaHoraria`, pero su indicador de disponibilidad es sintético. No presentarlo como probabilidad fiable.

## Pruebas y documentación relacionada

- Backend: `cd backend && npm test`.
- App: `cd mobile-app && npm test`.
- Comprobación HTTP que requiere addon compilado, Python/OpenGL y datos locales: `cd backend && npm run routes:check`.
- La instantánea de código contiene suites en `backend/test/` y `mobile-app/tests/`. Una suite que exista no demuestra que haya pasado en el entorno de entrega. Registrar el comando y resultado en la Review según la [Definition of Done](Definition-of-Done).
- Para instalación y configuración, consultar el [README del repositorio](https://github.com/jolara04-svg/Buscador_Sombras#readme). Ese README debe sincronizar sus cifras y pasos con el código actual.
