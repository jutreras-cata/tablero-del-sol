# Cartas — Tablero del Sol

Se roba una carta cada vez que el fotón **pasa por** una casilla **¿?** (zona radiativa).
Mazo actual del prototipo: **29 cartas**. Cuando se acaba, se baraja uno nuevo.

## Cartas que se guardan

| Carta | Copias | Cuándo se usa | Efecto |
|---|---|---|---|
| **Interferencia** | 4 | En el turno de otro jugador, después de que lance sus dados | Cambias uno de sus dados (movimiento o dirección) al valor que elijas. |
| **Entrelazamiento** | 4 | Cuando el jugador de turno ya resolvió sus dados y terminó de mover | Copias ese mismo movimiento (movimiento y dirección) con tu propio fotón. |
| **Reflexión** | 4 | En tu turno, después de lanzar | Inviertes tu dirección (1↔4, 2↔5, 3↔6). |
| **Emisión estimulada** | 4 | Al caer en un átomo | Evitas la absorción: no pierdes el turno. |
| **Absorción forzada** | 3 | En tu turno | Otro jugador pierde su próximo turno. |

## Cartas inmediatas

| Carta | Copias | Efecto |
|---|---|---|
| **Dispersión por electrones** | 4 | Si aún te quedan movimientos, tiras de inmediato el dado de dirección y sigues avanzando hacia la nueva dirección. |
| **Intercambio** | 3 | Tiras un dado: si sale el número del puesto de otro jugador, intercambias posición con él. Si sale tu número o un puesto vacío, no pasa nada. |
| **Alta opacidad** | 3 | Los demás jugadores avanzan la mitad (redondeando hacia arriba) hasta que saquen un 6 en el dado de movimiento. |

## Origen de cada carta

- **Definidas por el diseñador:** Interferencia, Entrelazamiento, Reflexión, Emisión estimulada (evitar absorción), Absorción forzada (quitar un turno) y Dispersión por electrones.
- **Propuestas como idea por el diseñador y detalladas en el prototipo:** Intercambio (cambiar posición tirando el dado) y Alta opacidad (reducir pasos, liberarse con un 6).

## Supuestos del prototipo (pendientes de confirmar)

- Cantidad de copias de cada carta en el mazo.
- Interferencia: se elige el valor exacto; el jugador afectado aún puede usar su re-tiro si no lo había usado.
- Entrelazamiento: se copian los dados tal como salieron (si el jugador original cambió de dirección por una Dispersión por electrones, se usa la dirección original). Si quien copia está bajo Alta opacidad, avanza la mitad.
- Intercambio y Alta opacidad se resuelven al terminar el movimiento; la Dispersión por electrones actúa en el acto.
- No hay límite de cartas en la mano (pendiente: posible límite de mano u otro equilibrio, ya que guardar siempre conviene).
