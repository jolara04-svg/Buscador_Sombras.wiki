# `main.cpp`

### `initialize`
```cpp
Napi::Value initialize(const Napi::CallbackInfo& info);
```
```js
function initialize():void
```

Inicializa el addon. Debe ser llamada antes de llamar a cualquier otra función (a no ser que se indique lo contrario).

Lanza `Error` si falla. El intérprete de Python no es finalizado en este caso.

> Es seguro llamar a esta función varias veces.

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

### `init`
```cpp
Napi::Object init(Napi::Env env, Napi::Object exports);
```
Exporta las funciones de Javascript del addon.

# `checkArgs.cpp` y `checkArgs.h`

### `checkArgCount`
```cpp
bool checkArgCount(Napi::Env& env, const Napi::CallbackInfo& info, size_t argc, const char* funcName);
```
Comprueba que los argumentos de función proporcionados por `info` sean exactamente `argc`. En ese caso, devuelve `false`. Devuelve `true` y lanza una excepción de Javascript en cualquier otro caso.

Parámetros:
* `env`: El entorno en el que se lanzará la excepción si fuese necesario.
* `info`: Los argumentos de función que se quieren comprobar.
* `argc`: El número de argumentos que debe haber.
* `funcName`: El nombre de la función invocante.

### `checkFunction`
```cpp
bool checkFunction(Napi::Env& env, const Napi::Value& arg, const char* funcName, const char* argName);
```

Comprueba que el argumento `arg` sea una función de Javascript. En ese caso, devuelve `false`. Devuelve `true` y lanza una excepción de Javascript en cualquier otro caso.

Parámetros:
* `env`: El entorno en el que se lanzará la excepción si fuese necesario.
* `arg`: el argumento cuyo tipo se quiere comprobar.
* `funcName`: El nombre de la función invocante.
* `argName`: El nombre del parámetro cuyo tipo se quiere comprobar.

### `parseNumber`
```cpp
bool parseNumber(Napi::Env& env, const Napi::Value& val, const char* attrName, const char* funcName, float& res);
```

Comprueba que `val` sea de tipo `Number` y asigna a `res` su valor numérico. En ese caso, devuelve `false`. Devuelve `true` y lanza una excepción de Javascript en cualquier otro caso. No se garantiza que `res` contenga datos válidos si se ha devuelto `true`

Parámetros:
* `env`: El entorno en el que se lanzará la excepción si fuese necesario.
* `val`: el argumento supuestamente numérico cuyo valor se quiere obtener.
* `funcName`: El nombre de la función invocante.
* `argName`: El nombre del parámetro cuyo tipo se quiere comprobar.
* `res`: Parámetro de salida. El valor numérico de `val`.

### `parseGetShadow`
```cpp
bool parseGetShadow(Napi::Env& env, const Napi::CallbackInfo& info, const char* funcName, float& lon1, float& lat1, float& lon2, float& lat2, float& elev, float& azim);
```

Asigna a los parámetros de salida los valores numéricos de los argumentos de `getShadow` correspondientes.  En ese caso, devuelve `false`. Devuelve `true` y lanza una excepción de Javascript en cualquier otro caso. No se garantiza la validez de ninguno de los parámetros de salida si se devuelve `true`

Parámetros:
* `env`: El entorno en el que se lanzará la excepción si fuese necesario.
* `info`: Los argumentos de función que se quieren comprobar.
* `funcName`: El nombre de la función invocante.
* `lon1`: Parámetro de salida. Aquí se almacena el valor numérico del parámetro homónimo.
* `lat1`: Parámetro de salida. Aquí se almacena el valor numérico del parámetro homónimo.
* `lon2`: Parámetro de salida. Aquí se almacena el valor numérico del parámetro homónimo.
* `lat2`: Parámetro de salida. Aquí se almacena el valor numérico del parámetro homónimo.
* `elev`: Parámetro de salida. Aquí se almacena el valor numérico del parámetro homónimo.
* `azim`: Parámetro de salida. Aquí se almacena el valor numérico del parámetro homónimo.

# `cmodule.c` y `cmodule.h`

### `setFilePath`
```c
void setFilePath(PyObject* newFilePath);
```

Asigna el camino que devuelve `cmodule.getFilePath`. Debe recibir el camino a los ficheros fuente.

Parámetros:
* `newFilePath`: El nuevo camino. Es una referencia robada (stolen reference).

> Referencia robada: newFilePath

### `getFilePath`
```c
static PyObject* getFilePath(PyObject* self, PyObject* args);
```
```py
def getFilePath():str
```

Devuelve el camino donde se localizan los ficheros fuente. Lanza `RuntimeError` si no se ha llamado a `setFilePath`, o éste ha sido llamado con argumento nulo.

> No se garantiza la corrección de esta función si no se ha llamado a `setFilePath` correctamente o no se ha llamado.

### `firstPass`
```c
static PyObject* firstPass(PyObject* self, PyObject* args);
```
```py
def firstPass():bool
```

Devuelve `True` la primera vez que se llama. Devuelve `False` en las llamadas sucesivas.

### `cmodule_init`
```c
PyObject* cmodule_init(void);
```

Función de inicialización de `cmodule`.

# `init.c` y `init.h`

### `initializePytohn_ExitCode`

```c
typedef enum initializePython_ExitCode{
    initializePython_ExitCode_0,
    initializePython_ExitCode_PATH,
    initializePython_ExitCode_MODULE,
    initializePython_ExitCode_LOCAL_MODULE
}initializePython_ExitCode;
```

El valor de retorno de `initializePython`. 
* `initializePython_ExitCode_0` representa un éxito.
* `initializePython_ExitCode_PATH` indice un error al añadir el directorio `src` a los caminos de importación.
* `initializePython_ExitCode_MODULE` indica un error en la importación de las librerías externas de Python.
* `initializePython_ExitCode_LOCAL_MODULE` indica un error en la importación de `shader.py`.

### `initializePython`
```c
initializePython_ExitCode initializePython(void);
```

Inicializa Python e importa las librerías correspondientes.
* Devuelve `initializePython_ExitCode_0` en caso de éxito.
* Devuelve `initializePython_ExitCode_PATH` si no se ha podido añadir el directorio `src` a `sys.path`.
* Devuelve `initializePython_ExitCode_MODULE` si fracasa la importación de alguna librería externa.
* Devuelve `initializePython_ExitCode_LOCAL_MODULE` si fracasa la importación de `shader.py`.
Esta función deja Python inicializado independientemente del valor devuelto

> Nótese que devuelve `initializePython_ExitCode_LOCAL_MODULE` ante cualquier problema con `shader.py`, incluyendo fallos en la importación de sus librerías, en la lectura de los shaders y en la compilación de éstos.

> Finalizar el intérprete de Python causará que esta función fracase.

> Es seguro llamar a esta función varias veces.

### `isPythonInitialized`

```c
int isPythonInitialized(void);
```

Devuelve verdadero (distinto de `0`) sii Python ha sido inicializado y se han importado todas las librerías correctamente. Devuelve falso (`0`) en cualquier otro caso

