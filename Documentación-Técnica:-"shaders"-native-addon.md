# `main.cpp`
## Funciones exportadas
### `initialize`
```cpp
Napi::Value initialize(const Napi::CallbackInfo& info);
```
```js
function initialize():void
```

Inicializa el addon. Debe ser llamada antes de llamar a cualquier otra función (a no ser que se indique lo contrario).

Lanza `Error` si falla. El intérprete de Python no es finalizado en este caso.

### `isInitialized`
```cpp
Napi::Value isInitialized(Napi::CallbackInfo& info);
```
```js
function initialize():boolean
```

Devuelve `true` si el addon ha sido inicializado correctamente. Devuelve `false` en cualquier otro caso

Esta función se puede llamar de manera segura sin haber inicializado el addon.

### `getShadow`
```cpp
Napi::Value getShadow(Napi::CallbackInfo& info);
```
```js
function getShadow(lon1: number, lat1: number, lon2: number, lat2: number, elev: number, azim: number):number
```

Devuelve la proporción del segmento con sombra, un número en $\left[0,1\right]$.
Los extremos del segmento deben estar lo suficientemente cerca como para poder asumir que la Tierra es plana.
Si no se pueden cargar los edificios, o éstos están demasiado lejos, se asume que no existen.

Parámetros:
* `lon1`: Longitud del primer extremo del segmento, en grados
* `lat1`: Latitud del primer extremo de segmento, en grados
* `lon1`: Longitud del segundo extremo del segmento, en grados
* `lat1`: Latitud del segundo extremo de segmento, en grados
* `elev`: Elevación solar, en grados
* `azim`: Acimut solar, en grados

> Presta mucha atención al orden de los parámetros y a las unidades.
## Funciones de uso interno
### `init`
```cpp
Napi::Object init(Napi::Env env, Napi::Object exports);
```
Exporta las funciones de Javascript del addon.