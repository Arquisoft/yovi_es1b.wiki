Para interactuar con la inteligencia artificial, la aplicación se comunica con un microservicio en Rust a través de una interfaz REST.

## Endpoints del servicio

### Descubrimiento de Bots:

- **Endpoint**: `GET /api/bots`
- **Descripción**: Permite listar dinámicamente las estrategias de IA disponibles. Útil para que los clientes externos no tengan que "adivinar" los identificadores válidos.
- **Respuesta**: 
`[`
  `"blocker_bot",`
  `"random_bot",`
  `"edge_bot",`
  `"attacker_bot",`
  `"pro_bot"`
`]`


### Ejecución de Jugada (Play)

- **Endpoint**: `/api/play`
- **Descripción**: Procesa el estado actual del juego y devuelve la mejor respuesta calculada por el motor.
- **Parámetros**: 
   - position: Obligatorio. El tablero en formato YEN (String).
   - bot_id: Opcional. Identificador de estrategia. Por defecto `random_bot`.


## Notación YEN

El tablero se comunica mediante una cadena de texto plana para garantizar la interoperabilidad. Representa un triángulo de celdas donde las filas se delimitan por el carácter /.

- `.`: Celda vacía.
- `B´: Ficha del jugador azul (Player 0).
- ´R´: Ficha del jugador rojo (PLayer 1).

Nota: El tamaño del tablero es dinámico; el motor de Rust infiere las dimensiones contando el número de segmentos separados por /.


## Ejemplo de intercambio

### Petición del cliente:
`{
  "bot_id": "pro_bot",
  "position": "./../.../..../...../......"
}`

### Respuesta del Motor:

Incluye la acción realizada y el nuevo estado resultante para evitar peticiones extra.

`{
  "action": "move(0,0,5)",
  "position": "./../.../..../...../B....."
}`
