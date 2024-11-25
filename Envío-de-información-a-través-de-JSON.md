En la dinámica de comunicación utilizaremos JSON para el envío sencillo de datos entre el sitio web y el microcontrolador. Seguiremos una sintaxis como la de los siguientes ejemplos.
1. Actualizar el color de todos los LED.
```json
{
  "type": "setting",
  "value": {
    "key": "light"
    "value": {
      "color": "#FFFFFF",
      "brightness": 129,
    }
  }
}
```
2. Encender los LED al detectar movimiento.
```json
{
  "type": "event",
  "value": {
    "event": "movement"
    "params": {
      "threshold": 20,
    }
    "callback": "function_to_be called"
  }
}
```