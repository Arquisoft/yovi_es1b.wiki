Para interactuar con la inteligencia artificial, la aplicación se comunica con un microservicio en Rust a través de una interfaz REST.

Comunicación Principal
Endpoint: /api/play

Método: POST

Descripción: Envía el estado actual del tablero y recibe el movimiento sugerido por la IA.

Formato de Datos (Notación YEN)
El tablero se representa como un triángulo de tamaño 6 (21 casillas) mediante una cadena de texto donde cada fila se separa con /.

.: Casilla vacía.

B: Ficha del jugador azul.

R: Ficha del jugador rojo.

Ejemplo de Petición (Payload):
{
  "bot_id": "easy",
  "position": {
    "layout": "./../.../..../...../......",
    "players": ["B", "R"],
    "size": 6,
    "turn": 0
  }
}