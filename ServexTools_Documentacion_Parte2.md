# ServexTools — Documentación Completa (Parte 2)

---

# MÓDULO: `conexion.py`

**Importación:**
```python
import ServexTools.conexion as conexion
```

**Descripción General:** Gestiona la conexión a MongoDB usando un patrón Singleton (una sola instancia del cliente por proceso). También gestiona la conexión SQLite para la configuración de la cadena de conexión, historial de cambios y transacciones.

---

## 1. `Get(Coleccion, agregarzona=False)`

**Descripción:** Obtiene una colección MongoDB lista para usar. Si `agregarzona=True`, configura el codec para zona horaria `America/Santo_Domingo`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `Coleccion` | `str` | Nombre de la colección |
| `agregarzona` | `bool` | Si `True` aplica zona horaria (default: `False`) |

**Retorna:** `tuple` — `(collection: Collection, client: MongoClient)` o `('', '')` en error.

**Ejemplo de uso:**
```python
col, client = conexion.Get('clientes')
doc = col.find_one({'idcliente': 1})
```

---

## 2. `GetDB(agregarzona=False)`

**Descripción:** Obtiene la instancia de la base de datos MongoDB. Implementa Singleton — solo crea el `MongoClient` una vez por proceso. Lee la configuración desde SQLite (cadena cifrada en JWT). Soporta réplica si el archivo `.Replica` contiene `"True"`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `agregarzona` | `bool` | Si `True` aplica zona horaria (default: `False`) |

**Retorna:** `tuple` — `(db: Database, client: MongoClient)` o `('', '')` en error.

**Configuración del pool de conexiones:**
- `maxPoolSize`: 10 conexiones por worker
- `minPoolSize`: 1
- `maxIdleTimeMS`: 30,000 ms
- `connectTimeoutMS`: configurable por `TIMEOUT`

**Ejemplo de uso:**
```python
db, client = conexion.GetDB()
col = db['facturas']
```

---

## 3. `poner_historial(idcoleccion, accion, datos, coleccion, idusuario, mongoDbSession=None)`

**Descripción:** Gestiona el historial de cambios de un documento. Para inserciones (`'I'`) agrega el campo `_historial` con la acción "Registro". Para actualizaciones (`'U'`) compara el documento anterior con el nuevo y registra solo los campos que cambiaron.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `idcoleccion` | `str` | Nombre del campo ID de la colección (ej: `'idcliente'`) |
| `accion` | `str` | `'I'` = Inserción, `'U'` = Actualización |
| `datos` | `dict` | Datos del documento |
| `coleccion` | `Collection` | Colección pymongo |
| `idusuario` | `int` | ID del usuario que realiza la acción |
| `mongoDbSession` | `ClientSession` | Sesión de transacción opcional |

**Retorna:**
- En inserción: `dict` — datos con campo `_historial` agregado.
- En actualización: `dict` — solo los campos que cambiaron.

**Estructura del historial:**
```python
{
    '_historial': [
        {
            '_idusuario': 1,
            '_accion': 'Registro',   # o 'Actualización'
            '_fechareg': datetime(...),
            'campo_modificado': nuevo_valor   # Solo en actualizaciones
        }
    ]
}
```

---

## 4. `ProcesarDatos(Coleccion, args, idcolecion=None, session=None, ColecionString=True, ReturnId=False, PonerHistorial=True)`

**Descripción:** Función central del CRUD. Inserta o actualiza un documento en MongoDB automáticamente según la presencia del campo `_id` en `args`. En inserción, genera el ID autoincremental. Registra historial automáticamente. Evita violaciones de integridad.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `Coleccion` | `str` o `Collection` | Nombre o instancia de colección |
| `args` | `dict` | Datos del documento. Si tiene `_id` válido se actualiza, sino se inserta |
| `idcolecion` | `str` | Campo ID de la colección (ej: `'idcliente'`) |
| `session` | `ClientSession` | Sesión de transacción MongoDB opcional |
| `ColecionString` | `bool` | Si `True`, `Coleccion` es string; si `False` es instancia (default: `True`) |
| `ReturnId` | `bool` | Si `True` retorna `(result, id_generado)` (default: `False`) |
| `PonerHistorial` | `bool` | Si registra historial de cambios (default: `True`) |

**Comportamiento en Inserción:**
- Verifica que el campo `idcolecion` sea `0` (sino bloquea)
- Obtiene el último ID y suma 1
- Reintenta hasta 100 veces si hay conflicto de concurrencia
- Excluye campos marcados con `Tools.NoActualizar()`

**Comportamiento en Actualización:**
- Detecta `_id` válido → hace `update_one` por `_id`
- Excluye campos con `Tools.NoActualizar()`

**Retorna:**
- Si `ReturnId=False`: resultado pymongo del update/insert
- Si `ReturnId=True`: `tuple` — `(result, id_generado: int)`

**Ejemplo de uso:**
```python
# Inserción
datos = {'_id': '0', 'idcliente': 0, 'nombre': 'Juan', 'estatus': 'A'}
result = conexion.ProcesarDatos('clientes', datos, 'idcliente')

# Inserción con ID retornado
result, nuevo_id = conexion.ProcesarDatos('clientes', datos, 'idcliente', ReturnId=True)

# Actualización
datos = {'_id': '64abc...', 'idcliente': 5, 'nombre': 'Pedro'}
conexion.ProcesarDatos('clientes', datos, 'idcliente')
```

---

## 5. `ProcesarDatosPRG(Coleccion, args, idcolecion=None, session=None, PonerHistorial=True)`

**Descripción:** Versión especializada de `ProcesarDatos` para pre-registros. Asigna IDs negativos a los registros pre-insertados y luego los convierte a positivos cuando se confirman. Recibe directamente una instancia de `Collection` (no string).

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `Coleccion` | `Collection` | Instancia pymongo de la colección |
| `args` | `dict` | Datos del documento |
| `idcolecion` | `str` | Campo ID |
| `session` | `ClientSession` | Sesión de transacción |
| `PonerHistorial` | `bool` | Si registra historial |

**Retorna:** `tuple` — `(result, id_final: int)`

---

## 6. `GetTestConexionMongo()`

**Descripción:** Prueba la conexión a MongoDB enviando un ping al servidor.

**Retorna:** `tuple` — `(mensaje: str, conectado: bool)`

**Ejemplo de uso:**
```python
msj, ok = conexion.GetTestConexionMongo()
if not ok:
    print("Error de conexión:", msj)
```

---

## 7. `TypeConnection()`

**Descripción:** Lee y descifra la cadena de conexión MongoDB almacenada en SQLite. Decodifica el JWT con clave `"Ijusneed"`.

**Retorna:** `tuple` — `(HOST, PASSWORD, USER, DATABASE, DATABASE_REPLICA, PORT, REPLICASET, TIMEOUT, DIRECTCONNNECTION)`

---

## 8. `GetSQLite()`

**Descripción:** Abre y retorna una conexión a la base de datos SQLite local (`conexion.db`).

**Retorna:** `tuple` — `(cursor, connection)`

---

## 9. `ExecuteSQLite(query, args=())`

**Descripción:** Ejecuta una consulta SQL en SQLite y retorna los resultados como lista de diccionarios.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `query` | `str` | Consulta SQL |
| `args` | `tuple` | Parámetros de la consulta |

**Retorna:** `list` de `dict`

**Ejemplo de uso:**
```python
rows = conexion.ExecuteSQLite("SELECT cadena FROM conexion WHERE idconexion=?", (1,))
```

---

## 10. `create_database()`

**Descripción:** Crea la base de datos SQLite desde cero (`conexion.db`) con la tabla `conexion` y un registro de cadena de conexión por defecto. Elimina la BD existente antes de crear.

**Retorna:** `None`

---

# MÓDULO: `Necesario.py`

**Importación:**
```python
import ServexTools.Necesario as Necesario
```

---

## 1. `Clase Session`

**Descripción:** Sistema de sesiones alternativo que persiste datos en MongoDB (colección `reportes_temp`) en lugar de cookies/memoria del servidor. Soporta grandes volúmenes de datos usando serialización pickle + base64 dividida en chunks de 1MB.

**Uso como diccionario:**
```python
from ServexTools.Necesario import Session

# Guardar datos en sesión
Session['reporte_datos'] = lista_grande

# Leer datos de sesión
datos = Session['reporte_datos']
```

**Funcionamiento interno:**
- Los datos se serializan con `pickle` y se codifican en `base64`
- Si superan 1MB, se dividen en chunks numerados (`key_chunk_0`, `key_chunk_1`, etc.)
- Se identifican por `idusuario` de la sesión Flask y `nombre_session`

---

## 2. `find_paginacion(RUTA_TABLA, idusuario, page=0)`

**Descripción:** Recupera datos de paginación almacenados en MongoDB (colección `paginacion_server`).

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `RUTA_TABLA` | `str` | Identificador único de la tabla/ruta |
| `idusuario` | `int` | ID del usuario |
| `page` | `int` | Número de página. `0` = traer todas las páginas |

**Retorna:**
- Si `page=0`: `list` de documentos paginados
- Si `page>0`: `dict` del documento de esa página específica

---

## 3. `insert_paginacion(RUTA_TABLA, datos, ps_idusuario, longitud_paginacion=200, parametros_tabla={}, totales=None)`

**Descripción:** Guarda datos en MongoDB para paginación server-side. Divide los datos en páginas de `longitud_paginacion` registros cada una. Limpia los datos previos de ese usuario/ruta antes de insertar.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `RUTA_TABLA` | `str` | Identificador único |
| `datos` | `list` | Lista de datos a paginar |
| `ps_idusuario` | `int` | ID del usuario |
| `longitud_paginacion` | `int` | Registros por página (default: 200) |
| `parametros_tabla` | `dict` | Parámetros adicionales para la tabla del frontend |
| `totales` | `dict` | Totales calculados a incluir en cada página |

**Retorna:** `None`

---

## 4. `delete_paginacion(RUTA_TABLA, ps_idusuario)`

**Descripción:** Elimina los datos de paginación de un usuario/tabla específica.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `RUTA_TABLA` | `str` | Identificador de la tabla |
| `ps_idusuario` | `int` | ID del usuario |

---

## 5. `delete_paginacionRT(RUTA_TABLA)`

**Descripción:** Elimina todos los datos de paginación de una ruta/tabla sin importar el usuario.

---

## 6. `BloquearProceso(lock_id, expiracion, process_id)`

**Descripción:** Implementa un mecanismo de bloqueo distribuido (distributed lock) en MongoDB usando la colección `system_locks`. Garantiza que solo el worker líder pueda adquirir bloqueos. Operación atómica con `find_one_and_update`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `lock_id` | `str` | ID único del bloqueo |
| `expiracion` | `datetime` | Fecha/hora de expiración del bloqueo |
| `process_id` | `str` | ID del proceso que solicita el bloqueo |

**Retorna:** `dict` del documento de bloqueo o `None` si no pudo adquirirlo.

---

## 7. `AdquirirBloqueoProceso(lock_id, expiracion=None, tiempo_espera=3600)`

**Descripción:** Intenta adquirir un bloqueo de proceso. Si falla, espera `tiempo_espera` segundos. Es la función de alto nivel recomendada.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `lock_id` | `str` | ID del bloqueo |
| `expiracion` | `datetime` | Expiración (default: 1 hora 5 minutos) |
| `tiempo_espera` | `int` | Segundos a esperar si no logra el bloqueo |

**Retorna:** `tuple` — `(adquirido: bool, process_id: str)`

**Ejemplo de uso:**
```python
adquirido, pid = Necesario.AdquirirBloqueoProceso("tarea_sincronizacion")
if adquirido:
    # ejecutar tarea
    Necesario.LiberarBloqueoProceso("tarea_sincronizacion", pid)
```

---

## 8. `LiberarBloqueoProceso(lock_id, process_id)`

**Descripción:** Libera un bloqueo previamente adquirido. Solo lo elimina si pertenece al proceso indicado.

**Retorna:** `bool` — `True` si se liberó, `False` en error.

---

## 9. `VerificarBloqueoProceso(lock_id, process_id)`

**Descripción:** Verifica si un bloqueo pertenece al proceso y no ha expirado.

**Retorna:** `bool`

---

## 10. `ActualizarLock(lock_id, process_id)`

**Descripción:** Extiende la expiración de un bloqueo activo por 1 hora y 5 minutos más. Usar periódicamente en tareas largas.

**Retorna:** Resultado pymongo `update_one`.

---

## 11. `BloqueoLiderActivo()`

**Descripción:** Verifica si el worker líder tiene un bloqueo activo y el proceso está corriendo.

**Retorna:** `bool`

---

## 12. `BorrarLock()`

**Descripción:** Elimina TODOS los bloqueos de la colección `system_locks`.

---

## 13. `BorrarLockNoLider()`

**Descripción:** Elimina todos los bloqueos EXCEPTO el del worker líder (`worker_lider_tareas`).

---

## 14. `ObtenerInfoBloqueo(lock_id)`

**Descripción:** Retorna el documento de un bloqueo específico.

**Retorna:** `dict` o `None`.

---

## 15. `InsertaProceso(idproceso)`

**Descripción:** Registra un proceso en la colección `procesos` con su fecha.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `idproceso` | `any` | Identificador del proceso |

---

## 16. `SProcesos()`

**Descripción:** Retorna todos los procesos registrados en la colección `procesos`.

**Retorna:** `list` de dicts.

---

## 17. `BorrarProceso(idproceso)`

**Descripción:** Elimina un proceso de la colección `procesos`.

---

## 18. `convertir_documento(doc)`

**Descripción:** Convierte recursivamente un documento MongoDB a tipos JSON-serializables: `datetime` → `str`, `ObjectId` → `str`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `doc` | `dict`, `list`, `datetime`, `ObjectId` | Documento o valor a convertir |

**Retorna:** Valor convertido (mismo tipo de estructura).

**Ejemplo de uso:**
```python
doc = db['clientes'].find_one({'idcliente': 1})
doc_json = Necesario.convertir_documento(doc)
return jsonify(doc_json)
```

---

## 19. `Clase ServexApp(Flask)`

**Descripción:** Subclase de Flask que aplica automáticamente el middleware de normalización de host al instanciarse. Resuelve el error `400 Bad Request: Host 'dominio.com,dominio.com' is not trusted` que ocurre cuando nginx reenvía headers duplicados.

**Uso:**
```python
# En lugar de:
from flask import Flask
app = Flask(__name__)

# Usar:
from ServexTools.Necesario import ServexApp
app = ServexApp(__name__)
```

---

## 20. `NormalizarHost(app)`

**Descripción:** Aplica el middleware de normalización de host a una app Flask existente. Alternativa a `ServexApp` para código legado.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `app` | `Flask` | Instancia de la aplicación Flask |

**Retorna:** `Flask` app con middleware aplicado.

**Ejemplo de uso:**
```python
from flask import Flask
from ServexTools.Necesario import NormalizarHost
app = Flask(__name__)
NormalizarHost(app)
```

---

# MÓDULO: `EscribirLog.py`

**Importación:**
```python
from ServexTools.EscribirLog import EscribirLog, EscribirConsola, EscribirProcesos, EscribirUpdate, LimpiarLogsAntiguos
```

**Descripción General:** Sistema de logging avanzado con rotación automática de archivos (RotatingFileHandler). Máximo 10MB por archivo, mantiene 2 archivos de backup. Usa emojis para distinguir tipos de log visualmente.

---

## Clase `TipoLog`

Constantes de tipo de log:
| Constante | Valor | Emoji | Archivo |
|---|---|---|---|
| `TipoLog.Error` | `"Error"` | ❌ | `Error.log` |
| `TipoLog.Success` | `"Success"` | ✅ | `Success.log` |
| `TipoLog.Info` | `"Info"` | ℹ️ | `Success.log` |
| `TipoLog.Warning` | `"Warning"` | ⚠️ | `Success.log` |
| `TipoLog.Debug` | `"Debug"` | 🔍 | `Success.log` |
| `TipoLog.Consola` | `"Consola"` | 💬 | `Consola.log` |
| `TipoLog.Proceso` | `"Proceso"` | ⚡ | `Procesos.log` |
| `TipoLog.Update` | `"Update"` | 🔄 | `Update.log` |

---

## 1. `EscribirLog(texto, tipo=TipoLog.Error)`

**Descripción:** Escribe un mensaje en el archivo de log correspondiente. También imprime en consola con emoji y timestamp. Rotación automática al superar 10MB.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `texto` | `str` | Mensaje a registrar |
| `tipo` | `TipoLog` | Tipo de log (default: `TipoLog.Error`) |

**Ejemplo de uso:**
```python
from ServexTools.EscribirLog import EscribirLog, TipoLog

EscribirLog("Error al conectar a MongoDB")                     # → Error.log ❌
EscribirLog("Proceso completado", TipoLog.Success)             # → Success.log ✅
EscribirLog("Iniciando sincronización", TipoLog.Info)          # → Success.log ℹ️
```

---

## 2. `EscribirConsola(texto)`

**Descripción:** Escribe en `Consola.log` y en stdout. Para mensajes generales del sistema.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `texto` | `str` | Mensaje |

---

## 3. `EscribirProcesos(texto)`

**Descripción:** Escribe en `Procesos.log`. Para mensajes relacionados con workers, bloqueos de procesos y tareas programadas.

---

## 4. `EscribirUpdate(texto)`

**Descripción:** Escribe en `Update.log`, emite el mensaje por SocketIO al evento `"EscribirEnConsola"` y también llama a `EscribirConsola`. Para notificar actualizaciones en tiempo real al frontend.

**Nota:** Requiere que `socketio` esté importado desde `app`.

---

## 5. `LimpiarLogsAntiguos(dias=30)`

**Descripción:** Escanea el directorio `Log/` y elimina archivos `.log` con más de `dias` días de antigüedad. Llamar periódicamente desde cron o inicio de app.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dias` | `int` | Días de antigüedad para eliminar (default: 30) |

---

# MÓDULO: `Limiter.py`

**Importación:**
```python
from ServexTools.Limiter import rate_limit, limitar_peticiones, get_real_ip
```

**Descripción General:** Sistema de rate limiting (limitación de peticiones) usando Redis. Implementa bloqueo progresivo: a más exceso, más tiempo bloqueado (hasta 24 horas). Requiere Redis corriendo.

---

## 1. `get_real_ip()`

**Descripción:** Obtiene la IP real del cliente de una request Flask, considerando que puede haber proxies/nginx delante. Prioridad: `X-Real-IP` → `X-Forwarded-For` → `remote_addr`.

**Retorna:** `str` — IP del cliente.

---

## 2. `limitar_peticiones(key, max_requests=15, window_seconds=60, redisconexion={'host':'localhost','port':6379,'db':2})`

**Descripción:** Función de bajo nivel. Verifica y registra peticiones en Redis. Implementa bloqueo progresivo cuando se supera el límite.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `key` | `str` | Identificador único del cliente (ej: `"usuario:192.168.1.1"`) |
| `max_requests` | `int` | Máximo de peticiones en la ventana (default: 15) |
| `window_seconds` | `int` | Duración de la ventana en segundos (default: 60) |
| `redisconexion` | `dict` | Configuración de Redis: `host`, `port`, `db` |

**Retorna:** `tuple` — `(permitido: bool, peticiones_restantes: int)`

**Bloqueo progresivo:**
```
exceso = peticiones - max_requests
block_time = min(window_seconds * (2 ** min(exceso, 5)), 86400)
# Máximo 24 horas de bloqueo
```

---

## 3. `rate_limit(max_requests=15, window_seconds=60, key_func=None)`

**Descripción:** **Decorador** para aplicar rate limiting automáticamente a una ruta Flask. Si se supera el límite, retorna HTTP 429 con headers estándar de rate limiting.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `max_requests` | `int` | Máximo de peticiones (default: 15) |
| `window_seconds` | `int` | Ventana de tiempo en segundos (default: 60) |
| `key_func` | `callable` | Función que retorna la clave del cliente. Default: usa `get_real_ip()` |

**Headers retornados en respuestas exitosas:**
- `X-RateLimit-Limit`: máximo permitido
- `X-RateLimit-Remaining`: restantes
- `X-RateLimit-Reset`: timestamp de reset

**Headers en respuesta 429:**
- `X-RateLimit-Limit`, `X-RateLimit-Remaining: 0`, `Retry-After`

**Ejemplo de uso:**
```python
from ServexTools.Limiter import rate_limit

@app.route('/login', methods=['POST'])
@rate_limit(max_requests=5, window_seconds=60)
def login():
    # Máximo 5 intentos por minuto por IP
    ...

# Con clave personalizada (por usuario)
def mi_clave():
    from flask import session
    return f"usuario:{session.get('idusuario', 'anonimo')}"

@app.route('/api/datos', methods=['GET'])
@rate_limit(max_requests=100, window_seconds=60, key_func=mi_clave)
def obtener_datos():
    ...
```

---

# MÓDULO: `GetTime.py`

**Importación:**
```python
import ServexTools.GetTime as GetTime
```

---

## 1. `CalDias(fechaInicial, FechaActual=datetime.now(), tiempoGratis=0)`

**Descripción:** Calcula días transcurridos entre dos fechas. Si la diferencia es menor al `tiempoGratis` (en minutos) retorna 0.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `fechaInicial` | `datetime` | Fecha de inicio |
| `FechaActual` | `datetime` | Fecha de referencia (default: ahora) |
| `tiempoGratis` | `int` | Minutos de gracia |

**Retorna:** `int` — días (redondeado hacia arriba).

---

## 2. `CalDiasExactos(fechaInicial)`

**Descripción:** Calcula los días exactos (sin redondeo, sin tiempo gratis) entre `fechaInicial` y ahora.

**Retorna:** `int` — días exactos.

---

## 3. `CalHoras(fechaInicial, FechaActual=datetime.now(), tiempoGratis=0, redondear=True)`

**Descripción:** Calcula horas transcurridas. Si `redondear=False` retorna minutos en lugar de horas.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `fechaInicial` | `datetime` | Fecha de inicio |
| `FechaActual` | `datetime` | Fecha de referencia |
| `tiempoGratis` | `int` | Minutos de gracia |
| `redondear` | `bool` | Si `True` retorna horas redondeadas; si `False` retorna minutos |

**Retorna:** `int` — horas (redondeadas) o minutos si `redondear=False`.

---

## 4. `CalMinutos(fechaInicial, FechaActual=datetime.now(), tiempoGratis=0)`

**Descripción:** Calcula minutos transcurridos redondeados hacia arriba.

**Retorna:** `int` — minutos.

---

## 5. `CalSegundos(fechaInicial)`

**Descripción:** Calcula los segundos transcurridos desde `fechaInicial` hasta ahora.

**Retorna:** `float` — segundos totales.

---

## 6. `CalHolaYMinutos(fechaInicial, fechaFinal=datetime.now())`

**Descripción:** Calcula la diferencia entre dos fechas y la retorna en formato `"HH:MM"`.

**Retorna:** `str` — formato `"HH:MM"`. Ej: `"02:30"`

**Ejemplo de uso:**
```python
inicio = Tools.StrToDateTimeAmerican("2025-03-31 08:00:00")
duracion = GetTime.CalHolaYMinutos(inicio)
# duracion = "05:30"
```

---

## 7. `CalMinutosTransc(fechaInicial)`

**Descripción:** Calcula los minutos transcurridos desde `fechaInicial` como un entero compuesto (horas*100 + minutos). Retorna `10` en caso de error.

**Retorna:** `int`

---

# MÓDULO: `MTRequest.py`

**Importación:**
```python
import ServexTools.MTRequest as MTRequest
```

---

## 1. `GetMetaData(datosusuario: dict = None)`

**Descripción:** Recopila metadatos completos de la request HTTP actual: IP del cliente, navegador, SO, URL, fecha, método HTTP, y más. Ideal para registros de auditoría y logs de acceso.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `datosusuario` | `dict` | Dict con `nombre` y `apellido` del usuario (opcional) |

**Retorna:** `tuple` — `(datos_conexion: dict, error: str)`

**Estructura de `datos_conexion`:**
```python
{
    'usuario_nombre': 'Juan Pérez',
    'ip_cliente': '192.168.1.100',
    'user_agent': 'Mozilla/5.0...',
    'navegador_info': {
        'navegador': 'Chrome',
        'version_navegador': '120.0',
        'sistema_operativo': 'Windows 10/11',
        'dispositivo_tipo': 'Desktop',
        'es_movil': False,
        'es_tablet': False,
        'es_bot': False
    },
    'fecha_conexion': datetime(...),
    'metodo_http': 'POST',
    'url_acceso': 'https://app.ejemplo.com/clientes/guardar',
    'esquema': 'https',
    'host': 'app.ejemplo.com',
    'referer': 'https://app.ejemplo.com/clientes',
    'idioma_preferido': 'es-DO,es;q=0.9',
    'codificacion_aceptada': 'gzip, deflate, br',
    'headers_adicionales': {
        'X-Forwarded-For': '',
        'X-Real-IP': '',
        'Connection': 'keep-alive',
        'Cache-Control': 'no-cache'
    },
    'estado': 'A',
    'fecha_registro': datetime(...)
}
```

**Ejemplo de uso:**
```python
@app.route('/guardar', methods=['POST'])
def guardar():
    usuario = {'nombre': 'Juan', 'apellido': 'Pérez'}
    meta, err = MTRequest.GetMetaData(usuario)
    datos['_metadata'] = meta
    conexion.ProcesarDatos('clientes', datos, 'idcliente')
```

---

# MÓDULO: `Enumerable.py`

**Importación:**
```python
from ServexTools.Enumerable import TipoMensaje, Metodo, async_mode
```

---

## Clase `TipoMensaje`

Define el tipo de mensaje UI a mostrar en el frontend.

| Constante | Valor | Descripción |
|---|---|---|
| `TipoMensaje.MSJ` | `"MSJ"` | Mensaje modal estándar |
| `TipoMensaje.ALT` | `"ALT"` | Alerta/toast |

---

## Clase `Metodo`

Métodos HTTP para `OptenerDatoApi`.

| Constante | Valor |
|---|---|
| `Metodo.GET` | `"GET"` |
| `Metodo.POST` | `"POST"` |

---

## Clase `async_mode`

Modos asíncronos para SocketIO.

| Constante | Valor |
|---|---|
| `async_mode.GEVENT` | `"gevent"` |
| `async_mode.THREADING` | `"threading"` |
| `async_mode.ASGI` | `"asgi"` |

---

# MÓDULO: `socket_manager.py`

**Importación:**
```python
from ServexTools.socket_manager import init_socketio, get_socketio, init
```

---

## 1. `init()`

**Descripción:** Aplica el monkey-patching de gevent. Debe llamarse **al inicio de la aplicación**, antes de cualquier otro import.

**Uso:**
```python
# Al inicio de app.py, ANTES de todo:
from ServexTools.socket_manager import init
init()

from flask import Flask
# ... resto de imports
```

---

## 2. `get_socketio()`

**Descripción:** Retorna la instancia global de SocketIO (patrón Singleton). Retorna `None` si aún no fue inicializado.

**Retorna:** `SocketIO` o `None`

---

## 3. `init_socketio(app, isProduccion=False, Proyecto="Servex", async_mode=async_mode.GEVENT)`

**Descripción:** Inicializa y configura SocketIO según el entorno. En producción usa Redis como message queue para soporte multi-worker. En desarrollo usa threading simple.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `app` | `Flask` | Instancia de la aplicación Flask |
| `isProduccion` | `bool` | Si `True` configura para producción con Redis |
| `Proyecto` | `str` | Nombre del canal Redis (default: `"Servex"`) |
| `async_mode` | `async_mode` | Modo asíncrono (default: `GEVENT`) |

**En producción:**
- Usa Redis en `redis://localhost:6379/0`
- Canal único por proyecto (leyendo UUID desde archivo `sctkRedis`)
- `ping_timeout=15000`, `ping_interval=5000`
- `async_handlers=True`, `websocket=True`

**En desarrollo:**
- Sin Redis, modo `threading`
- `ping_timeout=5000`, `ping_interval=2000`

**Retorna:** Instancia `SocketIO`

**Ejemplo de uso completo:**
```python
# app.py
from ServexTools.socket_manager import init, init_socketio, async_mode
init()  # Primero hacer patch de gevent

from flask import Flask
from ServexTools.Necesario import ServexApp

app = ServexApp(__name__)
socketio = init_socketio(app, isProduccion=True, Proyecto="MiApp", async_mode=async_mode.GEVENT)

if __name__ == '__main__':
    socketio.run(app)
```

---

# MÓDULO: `ReplicaDb.py`

**Importación:**
```python
from ServexTools.ReplicaDb import ReplicaCluster, ReplicaDB, ReplicaCollection
```

**Descripción General:** Sistema de replicación asíncrona de MongoDB. Permite tener una base de datos primaria y una réplica de respaldo. Las escrituras se ejecutan en el primario inmediatamente y se replican de forma asíncrona usando una cola en la colección `colas_replica`. Los errores de replicación se registran en `errores_replica` y se reintenta sincronizar automáticamente.

---

## Clase `ReplicaCluster`

**Descripción:** Punto de entrada principal. Equivalente a `MongoClient` pero con soporte de réplica. Se usa internamente en `conexion.GetDB()` cuando el archivo `.Replica` contiene `"True"`.

**Constructor:**
```python
ReplicaCluster(conexion_local, conexion_replica, **kwargs)
```

| Parámetro | Tipo | Descripción |
|---|---|---|
| `conexion_local` | `str` | URI de conexión MongoDB principal |
| `conexion_replica` | `str` | URI de conexión MongoDB réplica |
| `**kwargs` | | Opciones de conexión pymongo |

**Métodos:**
- `start_session()` → Inicia sesión en ambas conexiones, retorna sesión local con referencia a sesión réplica.
- `__getitem__(name)` → Retorna un `ReplicaDB` que representa la base de datos.

---

## Clase `ReplicaDB`

**Descripción:** Equivalente a `Database` de pymongo pero con soporte de réplica. Se accede a través de `ReplicaCluster[nombre_db]`.

**Métodos:**
- `list_collection_names()` → Lista colecciones de la BD local.
- `__getitem__(name)` → Retorna un `ReplicaCollection`.

---

## Clase `ReplicaCollection`

**Descripción:** Equivalente a `Collection` de pymongo con replicación asíncrona. Las lecturas siempre van al primario. Las escrituras se ejecutan en el primario y luego se encolan para la réplica.

**Métodos disponibles (compatibles con pymongo Collection):**
| Método | Descripción |
|---|---|
| `find(*args, **kwargs)` | Busca en colección local |
| `find_one(*args, **kwargs)` | Busca un documento en local |
| `aggregate(*args, **kwargs)` | Agrega en local |
| `insert_one(document, ...)` | Inserta en local + replica async |
| `insert_many(documents, ...)` | Inserta múltiples en local + replica async |
| `update_one(filter, update, ...)` | Actualiza uno en local + replica async |
| `update_many(filter, update, ...)` | Actualiza múltiples en local + replica async |
| `delete_one(filter, ...)` | Elimina uno en local + replica async |
| `delete_many(filter, ...)` | Elimina múltiples en local + replica async |
| `create_index(keys, **kwargs)` | Crea índice en local y replica |
| `create_indexes(indexes)` | Crea múltiples índices |
| `list_indexes()` | Lista índices de local |
| `drop()` | Elimina colección en local y replica |

**Flujo de replicación:**
1. Operación ejecutada en colección local (inmediato)
2. Operación encolada en `colas_replica` vía background task (SocketIO)
3. `procesar_cola()` ejecuta la operación en la réplica
4. Si falla, guarda en `errores_replica`
5. `sincronizar_datos()` reintenta periódicamente los errores

---

# GUÍA RÁPIDA DE USO

## Configuración inicial de un proyecto Flask

```python
# app.py
from ServexTools.socket_manager import init, init_socketio
init()  # patch gevent

from ServexTools.Necesario import ServexApp
from ServexTools.EscribirLog import EscribirLog

app = ServexApp(__name__)
app.secret_key = 'mi_clave_secreta'

socketio = init_socketio(app, isProduccion=False)

if __name__ == '__main__':
    socketio.run(app, debug=True)
```

## Ejemplo de ruta CRUD completa

```python
import ServexTools.Tools as Tools
import ServexTools.conexion as conexion
from flask import request, jsonify

@app.route('/clientes/guardar', methods=['POST'])
def guardar_cliente():
    try:
        datos = Tools.OptenerDatos(request)
        result, nuevo_id = conexion.ProcesarDatos(
            'clientes', datos, 'idcliente', ReturnId=True
        )
        return jsonify(Tools.MensajeV2(iddatos=nuevo_id))
    except Exception as e:
        return jsonify(Tools.MensajeV2(e=e))
```

## Ejemplo de consulta con filtro

```python
col, _ = conexion.Get('clientes')
cursor = col.find({'estatus': 'A'})
lista = Tools.IterarDatosToList(cursor)
```

## Ejemplo de rate limiting en login

```python
from ServexTools.Limiter import rate_limit

@app.route('/login', methods=['POST'])
@rate_limit(max_requests=5, window_seconds=60)
def login():
    datos = Tools.OptenerDatos(request)
    # validar credenciales...
```

## Ejemplo de logging

```python
from ServexTools.EscribirLog import EscribirLog, TipoLog

try:
    # operación crítica
    EscribirLog("Operación completada", TipoLog.Success)
except Exception as e:
    EscribirLog(f"Error crítico: {str(e)}", TipoLog.Error)
```
