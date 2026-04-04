# ServexTools — Documentación Completa

> **Paquete:** `servextools`  
> **Versión:** PyPI  
> **Descripción:** Librería utilitaria para proyectos Flask + MongoDB desarrollada por Servextex.  

---

## Índice de Módulos

| Módulo | Descripción |
|---|---|
| `Tools.py` | Funciones utilitarias generales (fechas, archivos, mensajes, BD) |
| `conexion.py` | Gestión de conexión MongoDB y SQLite |
| `Necesario.py` | Sesiones, paginación, bloqueos de procesos, middleware Flask |
| `EscribirLog.py` | Sistema de logging con rotación automática |
| `Limiter.py` | Rate limiting con Redis |
| `GetTime.py` | Cálculo de diferencias de tiempo |
| `MTRequest.py` | Metadata de requests HTTP |
| `ReplicaDb.py` | Replicación asíncrona de MongoDB |
| `Enumerable.py` | Enumeraciones y constantes |
| `socket_manager.py` | Gestión de SocketIO |

---

# MÓDULO: `Tools.py`

**Importación:**
```python
import ServexTools.Tools as Tools
```

---

## 1. `OptenerRutaApp()`

**Descripción:** Obtiene la ruta raíz de la aplicación leyendo el archivo `.raiz`. Si no existe, lo crea apuntando al directorio del módulo.

**Parámetros:** Ninguno.

**Retorna:** `str` — ruta absoluta con `/` al final. Ejemplo: `"/home/user/miapp/"`

**Ejemplo de uso:**
```python
ruta = Tools.OptenerRutaApp()
# ruta = "/var/www/miapp/"
```

---

## 2. `AgregarActualizarCampo(coleccion, nombrecampo, defaultval='', conexion=None)`

**Descripción:** Agrega un campo nuevo a todos los documentos de una colección MongoDB con un valor por defecto. Si el campo ya existe, lo actualiza con el valor dado. Usa `update_many` con `$set`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `coleccion` | `str` | Nombre de la colección MongoDB |
| `nombrecampo` | `str` | Nombre del campo a agregar/actualizar |
| `defaultval` | `any` | Valor por defecto (default: `''`) |
| `conexion` | `module` | Módulo de conexión (`ServexTools.conexion`) |

**Retorna:** `None` en éxito, `(False, 0)` en error.

**Ejemplo de uso:**
```python
import ServexTools.conexion as conexion
Tools.AgregarActualizarCampo('clientes', 'activo', True, conexion)
```

---

## 3. `AgregarActualizarCampoEnArray(coleccion, nombrecampo, valor, campoArray, conexion=None)`

**Descripción:** Agrega o actualiza un campo dentro de todos los objetos de un array embebido en los documentos de una colección. Usa un pipeline de agregación con `$map` y `$mergeObjects`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `coleccion` | `str` | Nombre de la colección |
| `nombrecampo` | `str` | Campo a agregar dentro del array |
| `valor` | `any` | Valor por defecto para el campo |
| `campoArray` | `str` | Nombre del campo array en el documento |
| `conexion` | `module` | Módulo de conexión |

**Retorna:** `True` en éxito, `False` en error.

**Ejemplo de uso:**
```python
# Agrega el campo "descuento" con valor 0 dentro del array "detalle"
Tools.AgregarActualizarCampoEnArray('facturas', 'descuento', 0, 'detalle', conexion)
```

---

## 4. `RegistrarAreas(nombre, archivo, visiblepara='T', conexion=None)`

**Descripción:** Registra o actualiza un área del sistema en la colección `areas` de MongoDB. Se usa con el archivo `cambios.py` para registrar nuevas pantallas/módulos.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `nombre` | `str` | Nombre del área |
| `archivo` | `str` | Nombre del archivo HTML/ruta asociada |
| `visiblepara` | `str` | Visibilidad: `'T'`=todos, otros valores=restringido (default: `'T'`) |
| `conexion` | `module` | Módulo de conexión |

**Retorna:** `None` en éxito, `(False, 0)` en error.

**Ejemplo de uso:**
```python
Tools.RegistrarAreas('Clientes', 'Clientes.html', 'T', conexion)
```

---

## 5. `EliminarArea(nombre, conexion=None)`

**Descripción:** Elimina un área del sistema de la colección `areas` buscándola por nombre.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `nombre` | `str` | Nombre del área a eliminar |
| `conexion` | `module` | Módulo de conexión |

**Retorna:** `None` en éxito, `(False, 0)` en error.

---

## 6. `CambiarNombreCampo(coleccion, nombrecampo, newnombre, esArray=False, campoArray=None, conexion=None)`

**Descripción:** Renombra un campo en todos los documentos de una colección. Soporta renombrar campos dentro de arrays embebidos usando pipeline de agregación.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `coleccion` | `str` | Nombre de la colección |
| `nombrecampo` | `str` | Nombre actual del campo |
| `newnombre` | `str` | Nuevo nombre del campo |
| `esArray` | `bool` | `True` si el campo está dentro de un array (default: `False`) |
| `campoArray` | `str` | Nombre del array contenedor (requerido si `esArray=True`) |
| `conexion` | `module` | Módulo de conexión |

**Retorna:** `True` en éxito, `False` en error.

**Ejemplo de uso:**
```python
# Renombrar campo normal
Tools.CambiarNombreCampo('clientes', 'tel', 'telefono', conexion=conexion)

# Renombrar campo dentro de un array
Tools.CambiarNombreCampo('facturas', 'cant', 'cantidad', esArray=True, campoArray='detalle', conexion=conexion)
```

---

## 7. `CambiarNombreColeccion(coleccion, newnombre, conexion=None)`

**Descripción:** Renombra una colección completa de MongoDB.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `coleccion` | `str` | Nombre actual de la colección |
| `newnombre` | `str` | Nuevo nombre |
| `conexion` | `module` | Módulo de conexión |

**Retorna:** `None` en éxito, `(False, 0)` en error.

---

## 8. `EliminarIndexColeccion(coleccion, nombreIndex, conexion=None)`

**Descripción:** Elimina un índice de una colección MongoDB.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `coleccion` | `str` | Nombre de la colección |
| `nombreIndex` | `str` | Nombre del índice a eliminar |
| `conexion` | `module` | Módulo de conexión |

**Retorna:** `None` en éxito, `(False, 0)` en error.

---

## 9. `EliminarColeccion(coleccion, conexion=None)`

**Descripción:** Elimina (drop) una colección completa de MongoDB. **Acción irreversible.**

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `coleccion` | `str` | Nombre de la colección a eliminar |
| `conexion` | `module` | Módulo de conexión |

**Retorna:** `None` en éxito, `(False, 0)` en error.

---

## 10. `CrearIndexColeccion(coleccion, nombreCampo, nombreIndex, unico=True, conexion=None)`

**Descripción:** Crea un índice en una colección MongoDB, con soporte para índices compuestos (lista de campos).

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `coleccion` | `str` | Nombre de la colección |
| `nombreCampo` | `str` o `list` | Campo o lista de campos para el índice |
| `nombreIndex` | `str` | Nombre identificador del índice |
| `unico` | `bool` | Si el índice es único (default: `True`) |
| `conexion` | `module` | Módulo de conexión |

**Retorna:** `None` en éxito, `(False, 0)` en error.

**Ejemplo de uso:**
```python
# Índice simple
Tools.CrearIndexColeccion('clientes', 'cedula', 'idx_cedula', True, conexion)

# Índice compuesto
Tools.CrearIndexColeccion('facturas', [('idfactura', 1), ('año', -1)], 'idx_factura_año', True, conexion)
```

---

## 11. `ProcesarDetalle(detalle, completar=True, calcular=True)`

**Descripción:** Procesa una lista de detalles (líneas de factura/pedido), separando los registros eliminados (`estatus='E'`) de los activos y calculando el total general.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `detalle` | `list` | Lista de dicts con campo `estatus` y `total` |
| `completar` | `bool` | Si `True`, cambia `estatus` a `'C'` en activos (default: `True`) |
| `calcular` | `bool` | Si `True`, suma el campo `total` (default: `True`) |

**Retorna:** `tuple` — `(detalle_activo: list, detalle_eliminado: list, total_general: float)`

**Ejemplo de uso:**
```python
detalle = [
    {'iditem': 1, 'estatus': 'A', 'total': 500.0},
    {'iditem': 2, 'estatus': 'E', 'total': 200.0},
]
activos, eliminados, total = Tools.ProcesarDetalle(detalle)
# total = 500.0
```

---

## 12. `FormatearDatos(args: dict, ComposNoFormatear: list | None = None)`

**Descripción:** Formatea los valores de un diccionario: convierte `None` a `''`, `Decimal` a `float`, y `date` a formato americano. Los campos en `ComposNoFormatear` se excluyen del formateo.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `args` | `dict` | Diccionario con los datos a formatear |
| `ComposNoFormatear` | `list` | Lista de claves a excluir del formateo |

**Retorna:** `dict` — diccionario formateado.

---

## 13. `OptenerFechaArchivo(rutaArchivo)`

**Descripción:** Obtiene la fecha de creación de un archivo del sistema operativo y la retorna como `datetime`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `rutaArchivo` | `str` | Ruta completa del archivo |

**Retorna:** `datetime` — fecha y hora de creación del archivo.

---

## 14. `convert_size(size_bytes)`

**Descripción:** Convierte un tamaño en bytes a una representación legible (KB, MB, GB, etc.).

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `size_bytes` | `int` | Tamaño en bytes |

**Retorna:** `tuple` — `(valor: float, unidad: str)`. Ejemplo: `(10.5, 'MB')`

**Ejemplo de uso:**
```python
valor, unidad = Tools.convert_size(10485760)
# valor = 10.0, unidad = 'MB'
```

---

## 15. `DateToNombre(dato: datetime)`

**Descripción:** Convierte un `datetime` a nombre de día y mes en español. Ejemplo: `"Lunes 15 Enero"`. Compatible con Linux y macOS.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `datetime` | Fecha a convertir |

**Retorna:** `str` — fecha en formato `"Día DD Mes"`.

---

## 16. `ObtenerNombreMesPorNumero(mes)`

**Descripción:** Retorna el nombre del mes en español dado su número.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `mes` | `int` | Número del mes (1-12) |

**Retorna:** `str` — nombre en mayúsculas. Si está fuera de rango retorna `"TODOS"`.

**Ejemplo de uso:**
```python
Tools.ObtenerNombreMesPorNumero(3)  # "MARZO"
Tools.ObtenerNombreMesPorNumero(13) # "TODOS"
```

---

## 17. `StrToDate(dato, AddDias=0.0, AddHoras=0.0, AddMinutos=0.0, AddSegundo=0.0)`

**Descripción:** Convierte un string en formato `"dd/mm/yyyy"` a `datetime`. Permite sumar días, horas, minutos y segundos al resultado.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `str` | Fecha en formato `"dd/mm/yyyy"` |
| `AddDias` | `float` | Días a agregar (default: 0) |
| `AddHoras` | `float` | Horas a agregar (default: 0) |
| `AddMinutos` | `float` | Minutos a agregar (default: 0) |
| `AddSegundo` | `float` | Segundos a agregar (default: 0) |

**Retorna:** `datetime`

**Ejemplo de uso:**
```python
fecha = Tools.StrToDate("15/03/2025")
fecha_mas_5 = Tools.StrToDate("15/03/2025", AddDias=5)
```

---

## 18. `StrDateDomToAmerican(dato, hora="", FechaDivisor="/")`

**Descripción:** Convierte una fecha en formato dominicano `"dd/mm/yyyy"` (con o sin hora) a un objeto `datetime`. Soporta hora en formato 12h (AM/PM) y 24h.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `str` | Fecha en formato `"dd/mm/yyyy"` |
| `hora` | `str` | Hora opcional `"HH:MM:SS"` o `"HH:MM:SS PM"` |
| `FechaDivisor` | `str` | Divisor de la fecha (default: `"/"`) |

**Retorna:** `datetime`

**Ejemplo de uso:**
```python
dt = Tools.StrDateDomToAmerican("15/03/2025", "02:30:00 PM")
dt = Tools.StrDateDomToAmerican("15/03/2025", "14:30:00")
```

---

## 19. `StrToDateAmerican(dato, AddDias=0.0, AddHoras=0.0, AddMinutos=0.0, AddSegundo=0.0)`

**Descripción:** Convierte un string en formato americano `"yyyy-mm-dd"` a `datetime`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `str` | Fecha en formato `"yyyy-mm-dd"` |
| `AddDias/Horas/Minutos/Segundo` | `float` | Tiempo a agregar |

**Retorna:** `datetime`

---

## 20. `StrToDateTime(dato, AddDias=0.0, AddHoras=0.0, AddMinutos=0.0, AddSegundo=0.0)`

**Descripción:** Convierte un string `"dd/mm/yyyy HH:MM:SS AM/PM"` (formato 12h dominicano) a `datetime`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `str` | Fecha y hora en formato `"dd/mm/yyyy HH:MM:SS AM/PM"` |
| `AddDias/Horas/Minutos/Segundo` | `float` | Tiempo a agregar |

**Retorna:** `datetime`

---

## 21. `StrToDateTimeAmerican(dato, AddDias=0.0, AddHoras=0.0, AddMinutos=0.0, AddSegundo=0.0)`

**Descripción:** Convierte un string `"yyyy-mm-dd HH:MM:SS"` (formato 24h) a `datetime`. Ignora microsegundos si existen.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `str` | Fecha/hora en formato `"yyyy-mm-dd HH:MM:SS"` |
| `AddDias/Horas/Minutos/Segundo` | `float` | Tiempo a agregar |

**Retorna:** `datetime`

---

## 22. `DateFormat(dato, AddDias=0.0, AddHoras=0.0, AddMinutos=0.0, AddSegundo=0.0)`

**Descripción:** Formatea un `datetime` a string `"dd/mm/yyyy"`. Opcionalmente suma tiempo antes de formatear.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `datetime` | Objeto datetime |
| `AddDias/Horas/Minutos/Segundo` | `float` | Tiempo a agregar antes de formatear |

**Retorna:** `str` — formato `"dd/mm/yyyy"`

---

## 23. `DateFormatAmerican(dato, AddDias=0.0, ...)`

**Descripción:** Igual que `DateFormat` pero retorna formato americano `"yyyy-mm-dd"`.

**Retorna:** `str` — formato `"yyyy-mm-dd"`

---

## 24. `DateTimeFormat(dato, AddDias=0.0, ..., incluirSegundos=False)`

**Descripción:** Formatea un `datetime` a string dominicano con hora `"dd/mm/yyyy HH:MM AM/PM"`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `datetime` | Objeto datetime |
| `incluirSegundos` | `bool` | Si `True` incluye segundos en la hora (default: `False`) |
| `AddDias/Horas/Minutos/Segundo` | `float` | Tiempo a agregar |

**Retorna:** `str` — formato `"dd/mm/yyyy HH:MM AM"` o `"dd/mm/yyyy HH:MM:SS AM"`

---

## 25. `DateTimeFormatAmerican(dato, AddDias=0.0, ...)`

**Descripción:** Igual que `DateTimeFormat` pero retorna formato `"yyyy-mm-dd HH:MM:SS"` en 24 horas.

**Retorna:** `str` — formato `"yyyy-mm-dd HH:MM:SS"`

---

## 26. `DateTimeAdd_D_H_M_S(dato: datetime, AddDias=0.0, AddHoras=0.0, AddMinutos=0.0, AddSegundo=0.0)`

**Descripción:** Suma días, horas, minutos y segundos a un `datetime` y retorna el resultado como `datetime`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `datetime` | Fecha base |
| `AddDias/Horas/Minutos/Segundo` | `float` | Tiempo a agregar |

**Retorna:** `datetime`

---

## 27. `OptenerHora(dato, incluirSegundos=False, Formato24h=False)`

**Descripción:** Extrae la hora de un `datetime` o string y la retorna formateada.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `datetime` o `str` | Fuente de la hora |
| `incluirSegundos` | `bool` | Si incluye segundos (default: `False`) |
| `Formato24h` | `bool` | Si `True` usa formato 24h, default 12h AM/PM |

**Retorna:** `str` — hora formateada. Ej: `"02:30 PM"` o `"14:30:00"`

---

## 28. `OptenerFecha(dato, incluirSegundos=False, Formato24h=False)`

**Descripción:** Extrae solo la fecha de un `datetime` o string.

**Parámetros:** Igual que `OptenerHora`.

**Retorna:** `str` — fecha en `"dd/mm/yyyy"` o `"yyyy-mm-dd"` si `Formato24h=True`.

---

## 29. `FormatoMoneda(dato)`

**Descripción:** Formatea un valor numérico al formato de moneda local (separadores de miles con coma). Compatible con Linux y macOS.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `str`, `float`, `int` | Valor numérico |

**Retorna:** `str` — valor formateado. Ej: `"1,500.00"`

**Ejemplo de uso:**
```python
Tools.FormatoMoneda(1500.5)  # "1,500.50"
```

---

## 30. `StrToInt(dato)`

**Descripción:** Convierte un valor a entero de forma segura. Si falla, retorna `0`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `any` | Valor a convertir |

**Retorna:** `int` — valor entero o `0` si falla.

---

## 31. `StrToFloat(dato)`

**Descripción:** Convierte un valor a `float` eliminando comas. Si falla, retorna `0.0`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `any` | Valor a convertir (acepta strings con comas como `"1,500.00"`) |

**Retorna:** `float` o `0.0` en error.

---

## 32. `TiempoEspera(tiempo, IsGevent=False)`

**Descripción:** Pausa la ejecución por un tiempo determinado. Verifica periódicamente si existe el archivo `.kill` para interrumpir el proceso inmediatamente.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `tiempo` | `float` o `int` | Tiempo en segundos a esperar |
| `IsGevent` | `bool` | Si `True` usa `gevent.sleep` en lugar de `time.sleep` |

**Retorna:** `None`

---

## 33. `TiempoEsperaAsync(tiempo)` *(async)*

**Descripción:** Versión asíncrona de `TiempoEspera`. Usa `asyncio.sleep` y también verifica el archivo `.kill`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `tiempo` | `float` o `int` | Segundos a esperar |

**Retorna:** `None` (coroutine)

**Ejemplo de uso:**
```python
await Tools.TiempoEsperaAsync(5)
```

---

## 34. `IterarDatos(dato)`

**Descripción:** Retorna el primer elemento de un iterable (cursor MongoDB, lista, etc.).

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `iterable` | Cursor o lista |

**Retorna:** Primer elemento del iterable o `"Error"` si falla.

---

## 35. `IterarDatosToList(dato, campoValid=False, DatoValid=False, Simbolo=False)`

**Descripción:** Convierte un cursor MongoDB o iterable a una lista de diccionarios. Permite filtrar por un campo, valor y símbolo de comparación.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `iterable` | Cursor o lista |
| `campoValid` | `str` o `False` | Campo por el cual filtrar (opcional) |
| `DatoValid` | `any` | Valor de comparación |
| `Simbolo` | `str` | Operador: `"="`, `">"`, `">="`, `"<"`, `"<="`, `"!="` |

**Retorna:** `list` de dicts o `"Error"` si falla.

**Ejemplo de uso:**
```python
cursor = db['clientes'].find()
# Sin filtro — todos los documentos
lista = Tools.IterarDatosToList(cursor)

# Con filtro — solo activos
lista = Tools.IterarDatosToList(cursor, campoValid='estatus', DatoValid='A', Simbolo='=')
```

---

## 36. `OptenerDatos(request, remplazar=True)`

**Descripción:** Extrae el JSON del body de una request Flask. Espera que el body tenga la forma `{"data": {...}}`. Si `remplazar=True`, reemplaza el token `<stln>` por saltos de línea reales.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `request` | `flask.Request` | Objeto request de Flask |
| `remplazar` | `bool` | Si reemplaza `<stln>` por `\n` (default: `True`) |

**Retorna:** `dict` con los datos o `str` del error.

**Ejemplo de uso (en Flask route):**
```python
@app.route('/guardar', methods=['POST'])
def guardar():
    datos = Tools.OptenerDatos(request)
    nombre = datos['nombre']
```

---

## 37. `escapar_regex(expresion)`

**Descripción:** Escapa los caracteres especiales de una cadena para usarla de forma segura en expresiones regulares de MongoDB o Python.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `expresion` | `str` | Texto a escapar |

**Retorna:** `str` — cadena con caracteres especiales escapados.

**Ejemplo de uso:**
```python
termino = Tools.escapar_regex("precio (USD)")
# "$regex": termino  → busca literalmente "precio (USD)"
```

---

## 38. `FormarOptionDdl(valor, nombre)`

**Descripción:** Genera un `<option>` HTML para un `<select>` (DDL = DropDownList).

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `valor` | `any` | Valor del `<option>` |
| `nombre` | `str` | Texto visible de la opción |

**Retorna:** `str` HTML. Ej: `"<option value='1'>Cliente A</option>"`

---

## 39. `NoActualizar()`

**Descripción:** Retorna el string centinela `"ELIMINAR"` usado internamente en `ProcesarDatos` para indicar que un campo NO debe ser actualizado en la base de datos.

**Retorna:** `str` — `"ELIMINAR"`

**Ejemplo de uso:**
```python
datos = {
    'nombre': 'Juan',
    'password': Tools.NoActualizar()  # Este campo no se tocará en el update
}
```

---

## 40. `EjecutarComando(comando, clavesudo, opciones=[])`

**Descripción:** Ejecuta un comando de sistema operativo con `sudo` mediante subprocess. Compatible con macOS y Linux.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `comando` | `str` | Comando a ejecutar (con o sin `sudo` al inicio) |
| `clavesudo` | `str` | Contraseña de sudo |
| `opciones` | `list` | Opciones adicionales de stdin (ej: responder a prompts) |

**Retorna:** `tuple` — `(stdout: str, stderr: str)` o `str` de error.

---

## 41. `MensajeErrorMongo(e: Exception)`

**Descripción:** Parsea automáticamente errores `E11000` de MongoDB (clave duplicada) y genera un mensaje amigable en español indicando la colección y los valores duplicados. Funciona con cualquier colección sin necesidad de configuración.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `e` | `Exception` | Excepción capturada |

**Retorna:**
- `str` amigable si es error E11000, ejemplo: `'Ya existe un registro en "Clientes" con los datos: "12345678". Por favor verifique la información antes de guardar.'`
- `str(e)` si NO es un error de duplicado.

**Ejemplo de uso:**
```python
try:
    conexion.ProcesarDatos('clientes', datos, 'idcliente')
except Exception as e:
    return Tools.MensajeV2(e=e, mensaje=Tools.MensajeErrorMongo(e))
```

---

## 42. `Mensaje(iddatos=0, estatus='Exito', mensaje=None, JsonUpdate=False, tipomensaje=TipoMensaje.MSJ, AutoCerrarAlerta=True)`

**Descripción:** Genera una respuesta estándar para las rutas Flask del sistema. Determina automáticamente si es un mensaje de inserción o modificación basado en `iddatos`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `iddatos` | `int` | ID del documento. `≤0` = inserción, `>0` = modificación |
| `estatus` | `str` | `'Exito'` o `'Error'` |
| `mensaje` | `str` | Mensaje personalizado (si `None` usa mensaje automático) |
| `JsonUpdate` | `dict` o `False` | Datos adicionales a incluir en la respuesta |
| `tipomensaje` | `TipoMensaje` | `TipoMensaje.MSJ` (modal) o `TipoMensaje.ALT` (alerta) |
| `AutoCerrarAlerta` | `bool` | Si la alerta se cierra automáticamente |

**Retorna:** `dict` con estructura:
```python
{
    'Estatus': 'Exito',
    'mensaje': 'Registro guardado con exito!.',
    'ismodic': False,       # True si es modificación
    'Mostrar': 'MSJ',
    'AutoCerrar': True
}
```

---

## 43. `MensajeV2(iddatos=0, estatus='Exito', mensaje=None, tipomensaje=TipoMensaje.MSJ, AutoCerrarAlerta=True, e=None, **JsonUpdate)`

**Descripción:** Versión mejorada de `Mensaje`. Si se pasa `e` (excepción), automáticamente setea `estatus='Error'`, llama a `MensajeErrorMongo(e)` y registra en log. Acepta kwargs adicionales directamente.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `iddatos` | `int` | ID del documento |
| `estatus` | `str` | Estado. Se sobreescribe a `'Error'` si se pasa `e` |
| `mensaje` | `str` | Mensaje personalizado |
| `e` | `Exception` | Excepción. Si se provee, activa modo error automático |
| `**JsonUpdate` | `kwargs` | Campos extra a incluir en la respuesta |

**Retorna:** `dict` igual que `Mensaje` más los kwargs adicionales.

**Ejemplo de uso:**
```python
try:
    result = conexion.ProcesarDatos('clientes', datos, 'idcliente')
    return Tools.MensajeV2(iddatos=result)
except Exception as e:
    return Tools.MensajeV2(e=e)
```

---

## 44. `MensajeGeneral(estatus='Exito', mensaje='', **JsonUpdate)`

**Descripción:** Respuesta genérica simple sin lógica de inserción/modificación. Ideal para operaciones que no son CRUD directas.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `estatus` | `str` | Estado de la operación |
| `mensaje` | `str` | Mensaje a mostrar |
| `**JsonUpdate` | `kwargs` | Datos adicionales |

**Retorna:** `dict` `{'Estatus': ..., 'mensaje': ..., ...kwargs}`

---

## 45. `GetHostName(request: Request)`

**Descripción:** Obtiene el hostname base (`protocolo://host`) de una request Flask de forma robusta. Maneja correctamente headers `X-Forwarded-*` duplicados o con múltiples valores separados por coma (problema común detrás de nginx).

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `request` | `flask.Request` | Objeto request de Flask |

**Retorna:** `str` — URL base. Ej: `"https://app.servextex.net"` o `""` si falla completamente.

**Ejemplo de uso:**
```python
base_url = Tools.GetHostName(request)
url_completa = f"{base_url}/api/reporte.pdf"
```

---

## 46. `Base64ToImagen(base64Str: str)`

**Descripción:** Convierte una imagen en formato Base64 (data URL) a un archivo físico en el directorio `Temp/` de la aplicación.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `base64Str` | `str` | String Base64 con prefijo `data:image/jpeg;base64,` o `data:image/png;base64,` |

**Retorna:** `tuple` — `(ruta_archivo: str, formato: str)` o `('', '')` en error.

**Ejemplo de uso:**
```python
ruta, ext = Tools.Base64ToImagen(base64_data)
# ruta = "/var/www/app/Temp/a1b2c3d4.png"
```

---

## 47. `CopiarArchivo(RutaOrigen, RutaDestino, borrar=False)`

**Descripción:** Copia un archivo de una ruta a otra. Si `borrar=True`, elimina el archivo original después de copiar.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `RutaOrigen` | `str` | Ruta del archivo fuente |
| `RutaDestino` | `str` | Ruta de destino |
| `borrar` | `bool` | Si `True` elimina el original (default: `False`) |

**Retorna:** `True` en éxito, `False` en error.

---

## 48. `ReadFile(nombre, encoding='utf-8')`

**Descripción:** Lee el contenido completo de un archivo de texto.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `nombre` | `str` | Ruta o nombre del archivo |
| `encoding` | `str` | Encoding (default: `'utf-8'`) |

**Retorna:** `str` — contenido del archivo o `""` si no existe/error.

---

## 49. `ReadFileToList(nombre)`

**Descripción:** Lee un archivo y retorna sus líneas como lista.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `nombre` | `str` | Ruta del archivo |

**Retorna:** `list` de strings o `[]` en error.

---

## 50. `WriteFile(nombre, datos)`

**Descripción:** Escribe (sobreescribe) datos en un archivo.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `nombre` | `str` | Ruta del archivo |
| `datos` | `str` | Contenido a escribir |

**Retorna:** `int` (bytes escritos) o `""` en error.

---

## 51. `CreateFile(nombre, datos, reemplace=True)`

**Descripción:** Crea o agrega contenido a un archivo. Si `reemplace=True`, elimina el archivo anterior antes de crearlo.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `nombre` | `str` | Ruta del archivo |
| `datos` | `any` | Contenido a escribir |
| `reemplace` | `bool` | Si elimina primero (default: `True`) |

**Retorna:** `None`

---

## 52. `DeleteFile(nombre)`

**Descripción:** Elimina un archivo. No lanza excepción si no existe.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `nombre` | `str` | Ruta del archivo |

**Retorna:** `None`

---

## 53. `DeleteListFile(nombre=[], tiempoEspera=60.0, IsGevent=True)`

**Descripción:** Espera un tiempo y luego elimina una lista de archivos. Diseñado para usarse con hilos.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `nombre` | `list` | Lista de rutas de archivos a eliminar |
| `tiempoEspera` | `float` | Segundos a esperar antes de eliminar |
| `IsGevent` | `bool` | Si usa gevent sleep |

---

## 54. `ExistFile(nombre)`

**Descripción:** Verifica si un archivo o directorio existe.

**Retorna:** `bool`

---

## 55. `ExisteDirectorio(Ruta)`

**Descripción:** Verifica si un directorio existe.

**Retorna:** `bool`

---

## 56. `CrearDirectorio(Ruta)`

**Descripción:** Crea un directorio si no existe.

**Retorna:** `None` en éxito, `False` en error.

---

## 57. `BorrarDirectorio(Ruta)`

**Descripción:** Elimina un directorio y todo su contenido (equivalente a `rm -rf`).

**Retorna:** `None` en éxito, `False` en error.

---

## 58. `BorrarDirectorioVacio(Ruta)`

**Descripción:** Elimina un directorio solo si está vacío.

**Retorna:** `None` en éxito, `False` en error.

---

## 59. `FechaHora(AddDias=0.0, AddHoras=0.0, AddMinutos=0.0, AddSegundo=0.0)`

**Descripción:** Retorna la fecha y hora actual de la zona `America/Santo_Domingo` como `datetime`. Permite agregar tiempo.

**Retorna:** `datetime`

**Ejemplo de uso:**
```python
ahora = Tools.FechaHora()
en_una_hora = Tools.FechaHora(AddHoras=1)
```

---

## 60. `Fecha(AddDias=0.0, AddHoras=0.0, AddMinutos=0.0, AddSegundo=0.0)`

**Descripción:** Retorna la fecha actual como `str` en formato `"dd/mm/yyyy"`. Zona: `America/Santo_Domingo`.

**Retorna:** `str` — `"31/03/2025"`

---

## 61. `Hora(AddMinutos=0.0, AddSegundo=0.0)`

**Descripción:** Retorna la hora actual como `str` en formato `"HH:MM:SS AM/PM"`. Zona: `America/Santo_Domingo`.

**Retorna:** `str` — `"01:30:00 PM"`

---

## 62. `Encriptar(datos, clave)`

**Descripción:** Encripta datos usando JWT con algoritmo HS256.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `datos` | `any` | Datos a encriptar |
| `clave` | `str` | Clave secreta |

**Retorna:** `str` — token JWT.

---

## 63. `DesEncriptar(datos, clave)`

**Descripción:** Desencripta un token JWT generado con `Encriptar`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `datos` | `str` | Token JWT |
| `clave` | `str` | Clave secreta |

**Retorna:** Los datos originales desencriptados o `""` en error.

---

## 64. `BorrarArchivo(nombre, tiempoEspera=60.0, IsGevent=True)`

**Descripción:** Espera un tiempo y luego elimina un archivo. Usar con hilos/greenlets para limpieza diferida.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `nombre` | `str` | Ruta del archivo |
| `tiempoEspera` | `float` | Segundos a esperar |
| `IsGevent` | `bool` | Si usa gevent |

---

## 65. `BorrarArchivoHoraCreado(nombre, NumeroHoras=1, IsGevent=True)`

**Descripción:** Borra un archivo cuando ha existido al menos `NumeroHoras` horas. Corre en un bucle infinito — **solo usar en un hilo separado**.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `nombre` | `str` | Ruta del archivo |
| `NumeroHoras` | `int` | Horas mínimas de vida del archivo |
| `IsGevent` | `bool` | Si usa gevent |

---

## 66. `IterarDatosSQliteToList(dato)`

**Descripción:** Convierte el resultado de un cursor SQLite a una lista de diccionarios.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `dato` | `sqlite3.Row list` | Resultado de `cursor.fetchall()` |

**Retorna:** `list` de `dict` o `"Error"`.

---

## 67. `Progressbar(data, ncols=100, color='#7AFF7A')`

**Descripción:** Envuelve un iterable con una barra de progreso visual en consola usando `tqdm`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `data` | `iterable` | Datos a iterar |
| `ncols` | `int` | Ancho de la barra (default: 100) |
| `color` | `str` | Color hex de la barra |

**Retorna:** Iterador `tqdm`.

**Ejemplo de uso:**
```python
for item in Tools.Progressbar(lista_datos):
    procesar(item)
```

---

## 68. `OptenerDatoApi(url, ruta, parametro={}, TiempoEspera=60, metodo=Metodo.GET, headers=None)`

**Descripción:** Realiza una petición HTTP (GET o POST) a una API externa usando `httpx`.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `url` | `str` | URL base del servicio |
| `ruta` | `str` | Ruta/endpoint |
| `parametro` | `dict` | Body para POST |
| `TiempoEspera` | `int` | Timeout en segundos (default: 60) |
| `metodo` | `Metodo` | `Metodo.GET` o `Metodo.POST` |
| `headers` | `dict` | Headers HTTP opcionales |

**Retorna:** `dict` — respuesta JSON parseada.

**Ejemplo de uso:**
```python
from ServexTools.Enumerable import Metodo
data = Tools.OptenerDatoApi("https://api.ejemplo.com", "clientes/1")
data = Tools.OptenerDatoApi("https://api.ejemplo.com", "guardar", {"nombre": "Juan"}, metodo=Metodo.POST)
```

---

## 69. `DesComprimir(RutaZip, RutaDescomprimir, eliminar=False)`

**Descripción:** Descomprime un archivo ZIP en una ruta destino.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `RutaZip` | `str` | Ruta del archivo ZIP |
| `RutaDescomprimir` | `str` | Directorio de destino |
| `eliminar` | `bool` | Si `True` elimina el ZIP después (default: `False`) |

**Retorna:** `str` — ruta del directorio descomprimido.

---

## 70. `EscribirLog(texto, tipo="Error")`

**Descripción:** Escribe en el archivo de log (`Error.log` o `Success.log`) dentro del directorio `Log/`. Elimina el log si tiene más de 30 días o supera 10MB.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `texto` | `str` | Mensaje a loguear |
| `tipo` | `str` | `"Error"` (default) o cualquier otro valor para `Success.log` |

**Retorna:** `None`

---

## 71. `CalDias(fechaInicial, FechaActual=datetime.now(), tiempoGratis=0)`

**Descripción:** Calcula la diferencia en días entre dos fechas, redondeando hacia arriba.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `fechaInicial` | `datetime` | Fecha de inicio |
| `FechaActual` | `datetime` | Fecha de comparación (default: ahora) |
| `tiempoGratis` | `int` | Minutos de gracia antes de contar (default: 0) |

**Retorna:** `int` — número de días.

---

## 72. `ProcesoEsActivo(pid)`

**Descripción:** Verifica si un proceso del sistema operativo está activo y no es zombie. Si es zombie, lo mata con SIGKILL.

**Parámetros:**
| Parámetro | Tipo | Descripción |
|---|---|---|
| `pid` | `int` | PID del proceso |

**Retorna:** `bool` — `True` si activo y no zombie, `False` en cualquier otro caso.
