# Lanzar hechizo (verbo central)
* Descripción general: un único botón lanza el hechizo hacia donde apunta el jugador. El efecto "correcto" en teoría (fuego quema, hielo congela, viento empuja) se resuelve siempre de forma desmedida sobre el objeto afectado.
* Objetivos: sostener el pilar de "un solo verbo, muchas consecuencias"; es el único sistema jugable que hay que programar bien para que todo el juego funcione.
* Reglas: apuntar y lanzar son las únicas acciones del jugador; el objeto principal es el elemento del escenario al que apunta el hechizo, no el propio aprendiz.

# Efectos exagerados por escenario
* Descripción general: cada escena define 2-3 objetos con una reacción única y desproporcionada al hechizo (una rama que se incendia entera, un charco que se congela junto a lo que había encima, una copa de árbol que sale volando).
* Objetivos: sostener el pilar de "el chiste es el puzle": el jugador debe reconocer qué efecto exagerado necesita para avanzar.
* Reglas: no introduce verbos nuevos; cada objeto tiene una única reacción predefinida, sin sistema de física generalizado que haya que simular para todo el escenario.

# Obstáculo cómico central (escena 2)
* Descripción general: un troll dormido (u obstáculo similar) al que el jugador despierta sin querer con un hechizo, y al que debe volver a dormir usando la misma mecánica de efectos exagerados.
* Objetivos: dar variedad narrativa a mitad de partida sin añadir un sistema de combate o IA compleja.
* Reglas: el troll no persigue ni ataca; reacciona con animaciones cortas según el hechizo que reciba, de forma similar a un objeto de escenario más.

# Final cómico (escena 3)
* Descripción general: el jugador entrega el frasco al maestro; tras todo el caos previo, un último gag decide si el frasco sobrevive o se rompe de la forma más tonta posible.
* Objetivos: cerrar la experiencia con una única broma de remate, sin ramificaciones ni finales múltiples que aumenten el scope.
* Reglas: no requiere input adicional del jugador más allá de llegar hasta el maestro; es una escena mayormente cinemática corta.
