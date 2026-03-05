con el siguiente comando se ejecuta la aplicación por consola con el bot deseado `cargo run -- --mode computer --bot <nombre del bot>`
## Bot Blocker

### Descripción:
El bot opera bajo la premisa de que la mejor defensa es un buen bloqueo. En cada turno, analiza el estado del tablero para identificar las intenciones del oponente y coloca su ficha en la posición que maximice el bloqueo de la conectividad enemiga con el lado al que se dirige.
### Estrategia:
1. Identifica los lados del tablero que al oponente le faltan por conectar.
2. Evalúa las celdas vacías adyacentes a las fichas enemigas.
3. Prioriza bloquear el acceso a los lados faltantes y evita gastar movimientos cerca de los lados que el oponente ya ha conseguido.