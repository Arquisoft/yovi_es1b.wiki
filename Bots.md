con el siguiente comando se ejecuta la aplicación por consola con el bot deseado `cargo run -- --mode computer --bot <nombre del bot>`
## Bot Blocker

### Descripción:
El bot opera bajo la premisa de que la mejor defensa es un buen bloqueo. En cada turno, analiza el estado del tablero para identificar las intenciones del oponente y coloca su ficha en la posición que maximice el bloqueo de la conectividad enemiga con el lado al que se dirige.
### Estrategia:
1. Identifica los lados del tablero que al oponente le faltan por conectar.
2. Evalúa las celdas vacías adyacentes a las fichas enemigas.
3. Prioriza bloquear el acceso a los lados faltantes y evita gastar movimientos cerca de los lados que el oponente ya ha conseguido.


## Pro_Bot

### Descripción 
A diferencia de bots que realizan movimientos aleatorios o locales, este bot tiene una visión completa del tablero, evaluando el estado global del juego en cada turno.
Para ello utiliza un sensor de distancia (BFS), que es un algoritmo de búsqueda en anchura para medir la distancia mínima entre cualquier celda y los tres bordes del tablero.
Además, el bot ignora jugadas irrelevantes y se enfoca en las celdas donde la victoria o derrota es inminente.
Adapta su estrategia en tiempo real.

## Estrategia:
Se podría describir como "Defensa preventiva prioritariamente", pues su objetivo no es solo ganar, sino neutralizar sistemáticamente cualquier intento de conexión del usuario.
1. Prioriza el bloqueo: El bot valora 10 veces más frustrar el camino del oponente que avanzar en el suyo propio.
2. Urgencia en situaciones críticas: Mediante la fórmula V=1000/(d^2 + 1) el bot prioriza ir hacia las celdas críticas. De esta manera, cuando el oponente está a 1 o 2 celdas de conectar un borde, el valor de esa posición se dispara.
3. Control del centro: El bot entiende que el centro es el punto con más valor, por lo que intenta hacerse con la zona en las fases iniciales.
4. Detección de uniones: El bot favorece movimientos que unen sus propias fichas. Si una celda le permite unir dos grupos de filas, bonifica dicha celda para fomentarla.