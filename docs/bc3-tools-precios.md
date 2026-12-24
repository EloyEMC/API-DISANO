# BC3 Tools: consultar descuentos y netos de DISANO

Desde el backend de BC3 Tools, usá `GET /api/productos/bc3/v1/{codigo}/pricing` para leer las condiciones comerciales de **una referencia**. El detalle público no devuelve estos cuatro campos. Esta consulta no modifica precios ni sustituye el PVP.

## Primera consulta

Configurá `DISANO_API_BASE_URL` con el origen HTTPS de la API (sin `/api`) y `DISANO_BC3_API_KEY` con la clave dedicada de lectura BC3 del gestor de secretos. Son nombres propuestos para el consumidor. **No uses el token de GitHub**, una clave general de la API ni una credencial de aprobación. No envíes la clave al navegador ni registres cabeceras o precios privados en logs.

Usá el `codigo` completo que devuelve el catálogo, como texto. Conservá ceros iniciales y sufijos. Si Presto usa un identificador abreviado, resolvelo primero contra la correspondencia con el código completo; si es ambiguo, no consultes un producto por aproximación.

```python
import os
from decimal import Decimal
from urllib.parse import quote

import requests


def consultar_precios(codigo: str):
    origen = os.environ["DISANO_API_BASE_URL"].rstrip("/")
    ruta = f"/api/productos/bc3/v1/{quote(codigo, safe='')}/pricing"
    respuesta = requests.get(
        origen + ruta,
        headers={"X-API-Key": os.environ["DISANO_BC3_API_KEY"]},
        timeout=(3, 10),
        allow_redirects=False,
    )
    if respuesta.status_code == 404:
        return None  # Referencia no encontrada; no equivale a precio cero.
    if respuesta.status_code != 200:
        raise RuntimeError(f"Consulta de precios DISANO: HTTP {respuesta.status_code}")
    datos = respuesta.json()
    if datos["codigo"] != codigo:
        raise ValueError("La respuesta no corresponde al código solicitado")
    campos = ("descuento_1", "descuento_2", "neto", "neto_especial")
    return {k: Decimal(datos[k]) if datos[k] is not None else None for k in campos}
```

## Interpretar la respuesta

Ejemplo ficticio de `200 OK`:

```json
{"codigo":"DEMO-001","descuento_1":"40","descuento_2":"10","neto":"54.00","neto_especial":null}
```

- `descuento_1` y `descuento_2` son porcentajes. Si calculás un descuento equivalente, aplicalos sucesivamente: 40 % y 10 % equivalen a 46 %, no a 50 %.
- `neto` y `neto_especial` son importes distintos. No vuelvas a descontar un neto, no deduzcas un neto especial ausente y no sobrescribas el PVP.
- Los cuatro valores son **cadenas decimales o `null`**. `"0"` es un cero explícito; `null` significa que el dato no está cargado. Conservá la precisión sin convertir a `float`.

| Resultado | Acción en BC3 Tools |
|---|---|
| `200`, incluso con cuatro `null` | El producto existe. Mostrar los campos ausentes como «sin dato»; no activar un fallback por esos `null`. |
| `404` | No se encontró ese código. Solo en este caso usar una fuente alternativa si el cliente la tiene configurada. |
| `401` | Revisar la clave dedicada BC3 y la cabecera `X-API-Key`. No sustituir por precios de otra fuente. |
| Timeout, `5xx` u otro error inesperado | Indicar que la consulta falló. No confundir un fallo del servicio con ausencia de precio. |
