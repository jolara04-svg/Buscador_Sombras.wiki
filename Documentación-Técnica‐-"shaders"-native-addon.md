# Addon nativo de sombras

Este documento describe `backend/shaders/` en el código suministrado. El addon exporta `initialize`, `isInitialized`, `debug_renderCube` y `getShadow`. `getShadow` recibe longitud/latitud en grados y ángulos solares en radianes en la convención interna del shader. El adaptador HTTP de rutas convierte elevación/azimut en grados a esa convención antes de llamar al addon. No pasar grados directamente a la API nativa.

## Limitaciones operativas conocidas

- `shader.py` crea una ventana mediante `pygame.display.set_mode(..., pygame.OPENGL)`. No es headless y depende de un contexto OpenGL disponible.
- `setMadridFilePath()` obtiene la ruta a partir de `__FILE__`, fuerza separadores `\\` y construye una ruta fija a `madrid_chunks`. Mover el binario o compilar con otra disposición puede impedir cargar modelos.
- `castShadows()` imprime la matriz de píxeles completa por llamada, lo que genera mucho ruido en consola.
- La revisión estática señaló puntos de gestión de memoria y referencias de Python en `shadowCalc.c`. Hasta que existan pruebas de estrés y correcciones verificadas, no asumir que el addon es portable ni que su ciclo de memoria está completamente validado.

# `main.cpp`

### `initialize`
```cpp
Napi::Value initialize(const Napi::CallbackInfo& info);
```
```js
function initialize():null
```

Inicializa el addon. Debe ser llamada antes de llamar a cualquier otra función (a no ser que se indique lo contrario).

Lanza `Error` si falla. El intérprete de Python no es finalizado en este caso.

> Es seguro llamar a esta función varias veces.

### `isInitialized`
```cpp
Napi::Value isInitialized(const Napi::CallbackInfo& info);
```
```js
function isInitialized():boolean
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
* `lat1`: Latitud del primer extremo del segmento, en grados
* `lon2`: Longitud del segundo extremo del segmento, en grados
* `lat2`: Latitud del segundo extremo del segmento, en grados
* `elev`: Elevación solar, en radianes
* `azim`: Ángulo solar en la convención interna del shader, en radianes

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
* `attrName`: El nombre del atributo/parámetro cuyo tipo se quiere comprobar.
* `res`: Parámetro de salida. El valor numérico de `val`.

### `parseGetShadow`
```cpp
bool parseGetShadow(Napi::Env& env, const Napi::CallbackInfo& info, const char* funcName, double& lon1, double& lat1, double& lon2, double& lat2, double& elev, double& azim);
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

### `initializePython_ExitCode`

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

# `shadowCalc.c` y `shadowCalc.h`

### `uchar`
```c
typedef unsigned char uchar;
```
Alias para `unsigned char`. Se utiliza para las coordenadas en la textura.

### `ushort`
```c
typedef unsigned short ushort;
```
Alias para `unsigned short`. Se utiliza para la parte entera de las coordenadas de las tiles.

### `ulong`
```c
typedef unsigned long ulong;
```
Alias para `unsigned long`. Se utiliza para los índices de los vértices.

### `Vertex`
```c
typedef float Vertex[3];
```
Lleva las coordenadas de un vértice.
### `Triangle`
```c
typedef ulong Triangle[3];
```
Contiene un triángulo llevando los **índices** de los vértices.
### `Model`
```c
typedef struct{
    size_t refc;
    uint32_t vertex_count;
    uint32_t triangle_count;
    Vertex* vertices;
    Triangle* triangles;
}Model;
```
Representa el modelo 3D de un chunk. Sus atributos no deben tocarse, salvo durante la inicialización y `refc` en `incref` y `decref`.

> Modificar `refc` fuera de `incref` y `decref` produce comportamiento indefinido de éstas.

### `CachedChunk`
```c
typedef struct{
    Model* model;
    ushort x;
    ushort y;
}CachedChunk;
```

Struct que contiene toda la información necesaria para guardar y recuperar el chunk del caché.

### `CachedTexture`
```c
typedef struct{
    PyObject* surface;
    ushort x;
    ushort y;
    double elev;
    double azim;
}CachedTexture;
```
Struct que contiene toda la información necesaria para guardar y recuperar la textura del caché.

### `_Triangle`
```c
typedef Vertex _Triangle[3];
```

Lleva un triángulo guardando las **coordenadas** de sus vértices.

### `setModule`
```c
void setModule(PyObject* _module);
```

Da valor a la variable global que contiene el módulo de Python definido en `shader.py`.

Parámetros:
* `_module`: El resultado de `PyImport_ImportModule("shader")` o equivalente.

> Llamar a esta función con otro objecto de Python o `NULL` produce excepciones de Python más adelante. Si `_module` no es un objeto de Python, o éste es liberado, causa comportamiento indefinido.

> Esta función debe ser llamada antes de llamar a algunas funciones del archivo.

### `setTrimesh`
```c
void setTrimesh(PyObject* _module);
```

Da valor a la variable global que contiene el módulo de Python `trimesh`.

Parámetros:
* `_module`: El resultado de `PyImport_ImportModule("trimesh")` o equivalente.

> Llamar a esta función con otro objecto de Python o `NULL` produce excepciones de Python más adelante. Si `_module` no es un objeto de Python, o éste es liberado, causa comportamiento indefinido.

> Esta función debe ser llamada antes de llamar a algunas funciones del archivo.

### `setMadridFilePath`
```c
void setMadridFilePath();
```
Inicializa la cadena con el patrón de ruta a los chunks. En el código actual deriva la base de `__FILE__`, usa separadores `\\` y fija el directorio `madrid_chunks/16`. No recibe una ruta en tiempo de ejecución. Esto limita portabilidad entre sistemas y ubicaciones de instalación.

> Esta función debe ser llamada antes de llamar a algunas funciones del archivo.

### `incref`
```c
void incref(Model* model);
```
Aumenta el contador de referencias de `model`. Si el bit más significativo de `model->refc` es 1, no hace nada.

Parámetros:
* `model`: El modelo cuyo contador de referencias se va a actualizar.

> Utilizar mal esta función, junto con `decref` puede causar fugas de memoria o fallos de segmentación, entre otros.

### `decref`
```c
void decref(Model* model)
```
Disminuye el contador de referencias de `model`. Si el bit más significativo de `model->refc` es 1, no hace nada. Si después de ser disminuido alcanza el valor `0`, se libera la memoria.

Parámetros:
* `model`: El modelo cuyo contador de referencias se va a actualizar.

> Utilizar mal esta función, junto con `incref` puede causar fugas de memoria o fallos de segmentación, entre otros.

> `model`, `model->vertices` y `model->triangles` deben ser punteros devueltos por `malloc`, `calloc` o `realloc`, y no haber sido previamente liberados. De no serlo,´ésta función tiene comportamiento indefinido (heredado de `free`) salvo que el bit más significativo de `model->refc` sea 1.

### `matches_model`
```c
int matches_model(CachedChunk* model, ushort x, ushort y);
```

Comprueba si las coordenadas de `model` son (`x`, `y`). 

Parámetros:
* `model`: Un puntero al struct que se quiere comparar.
* `x`: La coordenada $x$ que se quiere comprobar, en coordenadas de tile.
* `y`: La coordenada $y$ que se quiere comprobar, en coordenadas de tile.

### `getCachedChunk`
```c
borrowed Model* getCachedChunk(ushort x, ushort y);
```
Devuelve un chunk con coordenadas (`x`, `y`). Devuelve `NULL` si ningún chunk tiene dichas coordenadas.

Parámetros:
* `x`: La coordenada $x$, en coordenadas de tile.
* `y`: La coordenada $y$, en coordenadas de tile.

> Referencia prestada: No se debe llamar a `decref` sobre el resultado de esta función a no ser que se haya llamado antes a `incref`.

> Detalle de implementación: Si hay varios chunks con las coordenadas pedidas, se devuelve el último en entrar al caché.

### `cacheChunk`
```c
void cacheChunk(stolen Model* model, ushort x, ushort y);
```
Guarda en caché el modelo `model` con coordenadas (`x`, `y`).

Parámetros:
* `model`: El modelo a guardar.
* `x`: La coordenada $x$, en coordenadas de tile.
* `y`: La coordenada $y$, en coordenadas de tile.

> Referencia robada: Está función actúa como si se llamase a `decref`.

### `ModelCache_clear`
```c
void modelCache_clear(void);
```
Vacía el caché de chunks.

### `matches_texture`
```c
int matches_texture(CachedTexture* surface, ushort x, ushort y, double elev, double azim);
```
Comprueba que las coordenadas de `surface` sean (`x`, ``y`) y que la posición del sol con la que fue calculada la dada por `elev` y `azim`

Parámetros:
* `surface`: Ptuntero a la textura que se quiere comprobar
* `x`: Coordenada $x$, en coordenadas de tile.
* `y`: Coordenada $y$, en coordenadas de tile.
* `elev`: La elevación solar, en grados.
* `azim`: El azimut solar, en grados.

> Presta atención a las unidades.

### `getCachedTexture`
```c
borrowed PyObject* getCachedTexture(ushort x, ushort y, double elev, double azim);
```

Devuelve una textura asociada a la tile (`x`, `y`) y a la posición solar dada por `elev` y `azim`. Devuelve `NULL` si no se encuentra una textura que cumpla los requisitos.

Parámetros:
* `x`: La coordenada $x$, en coordenadas de tile.
* `y`: La coordenada $y$, en coordenadas de tile.
* `elev`: La elevación solar, en grados.
* `azim`: El azimut solar, en grados.

> Referencia prestada: No se debe llamar a `Py_DECREF` sobre el resultado de esta función a no ser que se haya llamado antes a `Py_INCREF`.

> Detalle de implementación: Si hay varios chunks con las coordenadas pedidas, se devuelve el último en entrar al caché.

> Presta atención a las unidades.

### `textureCache_clear`
```c
void textureCache_clear(void);
```
Vacía el caché de texturas.

### `cacheTexture`
```c
void cacheTexture(stolen PyObject* surface, ushort x, ushort y, double elev, double azim);
```
Guarda en caché la textura `texture` con coordenadas (`x`, `y`) y posición solar dada por `elev` y `azim`.

Parámetros:
* `surface`: La textura a guardar.
* `x`: La coordenada $x$, en coordenadas de tile.
* `y`: La coordenada $y$, en coordenadas de tile.
* `elev`: La elevación solar, en grados.
* `azim`: El azimut solar, en grados.

> Referencia robada: Está función actúa como si se llamase a `Py_DECREF`.

> Presta atención a las unidades.

### `latLonToTile`
```c
void latLonToTile(double lon, double lat, double* x, double* y)
```
Convierte las coordenadas `lat`N `lon`E a coordenadas le tile (`x`, `y`)

Parámetros:
* `lon`: Longitud, en grados.
* `lat`: Latitud, en grados.
* `x`: Dirección de memoria en la que se guardará `x`.
* `y`: Dirección de memoria en la que se guardará `y`.

> `x` e `y` deben ser punteros a `double` válidos y distintos.

> Presta mucha atención al orden de los parámetros y a las unidades.

### `getMatrix`
```c
PyObject* getMatrix(double elev, double azim);
```
Calcula la matriz de la proyección que clacula las sombras cuando la elevación solar es `elev` y el azimut `azim`, como un array de NumPy.

Parámetros:
* `elev`: La elevación solar, en radianes.
* `azim`: El azimut solar, en radianes.

### `getLength`
```c
size_t getLength(PyObject* array);
````

Devuelve la longitud de un array de NumPy o similar, `array`.

Parámetros:
* `array`: El array de NumPy o similar cuya longitud se puede calcular.

> Detalle de implementación: Es suficiente con que:
> 1. `array` tnega el atributo `shape`.
> 2. `array.shape` sea una tupla no vacía.
> 3. `array.shape[0]` sea un `PyLong` (`ìnt` de Python).

### `reserve`
```c
int reserve(Model* model, PyObject* list);
```
Reserva la memoria necesaria para almacenar los vértices del modelo `list` en `model`. Guarda dichos punteros en `model->vertices` y `model->triangles`. Devuelve `0` ante un éxito y `-1` ante un fracaso.

Parámetros:
* `model`: El struct `Model` en el que se guardará el modelo. La memoria para dicho struct no se reserva.
* `list`: El modelo que se va a guardar. Debe ser un iterable tal que cada uno de sus elementos tenga atributos `vertices` y `faces`, que a su vez deben poderse pasar a `getLength`.

> Esta función no libera los contenidos previos de `model->vertices` y `model->triangles`, pero sí sobreescribe los punteros.

### `copyTriangles`
```c
size_t copyTriangles(Triangle* dest, PyObject* src, size_t start, size_t offset);
```

Copia los triángulos de `src` a `dest`, empezando en `dest[start]`. A los índices de los vértices se les suma ´offset´. Devuelve la cantidad de datos escritos. Devuelve `-1` si falla.

Parámetros:
* `dest`: El array en el que se copian los datos.
* `src`: La fuente de los datos. Debe poder pasarse a `getLength` y haber implementado `__getitem__`.
* `start`: El índice en el que se empieza a escribir en `dest`.
* `offset`: La constante que se suma a los índices de los vértices.

> Se debe garantizar que `dest` apunta a un array lo suficientemente largo como para poder escribirlo todo.

### `copyVertices`
```c
size_t copyTriangles(Vertex* dest, PyObject* src, size_t start);
```

Copia los vértices de `src` a `dest`, empezando en `dest[start]`. Devuelve la cantidad de datos escritos. Devuelve `-1` si falla.

Parámetros:
* `dest`: El array en el que se copian los datos.
* `src`: La fuente de los datos. Debe poder pasarse a `getLength` y haber implementado `__getitem__`.
* `start`: El índice en el que se empieza a escribir en `dest`

> Se debe garantizar que `dest` apunta a un array lo suficientemente largo como para poder escribirlo todo. 

### `populate`
```c
int populate(Model* model, PyObject* list);
```

Copia el modelo de `list` en `model`. Devuelve `0` en éxito y `-1` en caso de error.

Parámetros:
* `model`: El struct model en el que se copia el modelo.
* `list`: El modelo que se va a guardar. Debe ser un iterable tal que cada uno de sus elementos tenga atributos `vertices` y `faces`, que a su vez deben poderse pasar a `getLength`.

> `model->vertices` y `model->triangles` deben apuntar a arrays lo suficientemente grandes como para copiar los datos.

> Se garantiza que algo de la forma
> ```c
> if(reserve(model, list)){
>   //Cleanup
> }
> else
>   populate(model, list);
> ```
> es seguro mientras `model` y `list` cumplan las condiciones para llamar a `reserve`, no se modifiquen entre las llamadas y se traten los errores de `reserve` antes de llamar a `populate`.

### `newModel`
```c
Model* newModel(borrowed PyObject* mesh);
```

Devuelve un nuevo modelo, copiado de mesh. Devuelve `NULL` ante un fracaso.

Parámetros:
* `mesh`: La malla que se quiere copiar. Debe ser del tipo `Trimesh.Trimesh`.

### `loadModel`
```c
const borrowed Model* loadModel(ushort x, ushort y);
```
Carga el modelo con coordenadas (`x`, `y`) y lo guarda en caché. Si no existe el archivo, guarda y devuelve un modelo vacío (`&EMPTY`). En caso de error, devuelve `NULL`.

Parámetros:
* `x`: La coordenada $x$, en coordenadas de tile.
* `y`: La coordenada $y$, en coordenadas de tile.

> Referencia prestada: No se debe llamar a `decref` sobre el resultado de esta función a no ser que se haya llamado antes a `incref`.

### `getModel`
```c
const borrowed Model* getModel(ushort x, ushort y);
```
Devuelve un modelo con coordenadas (`x`, `y`) del caché. Si no encuentra tal modelo, carga uno, lo guarda en caché y lo devuelve.

> Referencia prestada: No se debe llamar a `decref` sobre el resultado de esta función a no ser que se haya llamado antes a `incref`.

### `copyArray`
```c
PyObject* copyArray(Model* models[DIAMETER][DIAMETER]);
```
Copia la matriz con los modelos a un nuevo array de NumPy, en el formato necesario para llamar a `getShadeAt`.

Parámteros:
* `models`: La matriz con los modelos que se quieren copiar.

### `getModelMatrix`
```c
int getModelMatrix(Model* model[DIAMETER][DIAMETER], ushort x, ushort y);
```
Rellena la matriz `model` con los modelos entorno a (`x`, `y`). Crea una neva referencia a los contenidos de `model`. Devuelve `0` en éxito y `-1` en fracaso.

Parámetros:
* `model`: La matriz en la que se guardan los modelos.
* `x`: La coordenada $x$, en coordenadas de tile.
* `y`: La coordenada $y$, en coordenadas de tile.

> Esta función no disminuye los contadores de referencias de los contenidos de `model`, pero sí que sobreescribe los punteros.

> Los contenidos de `model` después de llamar a esta función son referencias nuevas, exepto en caso de error.

### `newTexture`
```c
borrowed PyObject* newTexture(ushort x, ushort y, double elev, double azim, PyObject* matrix);
```
Crea una nueva textura asociada a las coordenadas (`x`, `y`) y a la posición solar dada por `elev` y `azim`, usando `matrix` como matriz de proyección. Guarda la textura en caché y la devuelve. Devuelve `NULL` en caso de error.

Parámetros:
* `x`: La coordenada $x$, en coordenadas de tile.
* `y`: La coordenada $y$, en coordenadas de tile.
* `elev`: La elevación solar, en grados.
* `azim`: El azimut solar, en grados.

> `matrix` debe ser el resultado de llamar a `getMatrix(elev, azim)` o equivalente. No se garantiza la corrección del resultado en caso contrario.

> Referencia prestada: No se debe llamar a `Py_DECREF` sobre el resultado de esta función a no ser que se haya llamado antes a `Py_INCREF`.

### `getTexture`
```c
borrowed PyObject* getTexture(ushort x, ushort y, double elev, double azim, PyObject* matrix);
```
Devuelve una textura asociada a las coordenadas (`x`, `y`) y a la posición solar dada por `elev` y `azim`. La devuelve del caché si es posible. Si no, la crea utilizando `matrix` como matriz de proyección. Devuelve `NULL` en caso de error.

> `matrix` debe ser el resultado de llamar a `getMatrix(elev, azim)` o equivalente. No se garantiza la corrección del resultado en caso contrario.

> Referencia prestada: No se debe llamar a `Py_DECREF` sobre el resultado de esta función a no ser que se haya llamado antes a `Py_INCREF`.

### `getShade`
```c
double getShade(double lon1, double lat1, double lon2, double lat2, double elev, double azim, size_t samples)
```
Devuelve la fracción del segmento que está sombreada, tomando `samples+1` muestras. Devuelve `-1.0` en caso de error.

Parámetros:
* `lon1`: Longitud del primer extremo del segmento, en grados
* `lat1`: Latitud del primer extremo del segmento, en grados
* `lon2`: Longitud del segundo extremo del segmento, en grados
* `lat2`: Latitud del segundo extremo del segmento, en grados
* `elev`: Elevación solar, en radianes
* `azim`: Ángulo solar en la convención interna del shader, en radianes
* `samples`: El número de muestras menos uno.

### `initializeNumPy`
```c
void* initializeNumPy();
```

Importa NumPy y lo devuelve. Devuelve `NULL` en caso de error.

> Referencia prestada: No se debe llamar a `Py_DECREF` sobre el resultado de esta función a no ser que se haya llamado antes a `Py_INCREF`.