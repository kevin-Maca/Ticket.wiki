Welcome to the Ticket wiki!
Clases defininidas dentro del codigo: Carta, Trayecto,Jugador,Tablero
+------------------+
|      Carta       |
+------------------+
| - color: Color   |
+------------------+
| +Carta(color)    |
| +getColor(): Color |
+------------------+

+----------------------------------+
|           Trayecto              |
+----------------------------------+
| - ciudadA: string               |
| - ciudadB: string               |
| - longitud: int                |
| - color: Color                 |
| - jugadorOcupante: int         |
| - otraInfo: int (posible uso) |
+----------------------------------+
| +Trayecto(...)                  |
+----------------------------------+
+----------------------------------+
|            Jugador              |
+----------------------------------+
| - mano: vector<Carta>           |
| - puntos: int                   |
| - trenesDisponibles: int        |
+----------------------------------+
| +agregarCarta(c: Carta): void   |
| +puedeTomarTrayecto(t: Trayecto): bool |
| +usarCartas(color: Color, cantidad: int): void |
+----------------------------------+

+----------------------+
|       Tablero        |
+----------------------+
| (atributos no visibles) |
+----------------------+
| +mostrarTablero(): void |
+----------------------+
 

Las relaciones entre estas son 
Jugador --> usa --> Carta
Jugador --> realiza --> Trayecto
Juego (main) --> contiene --> vector<Jugador>
Juego (main) --> contiene --> vector<Trayecto>
Juego (main) --> usa --> Tablero




