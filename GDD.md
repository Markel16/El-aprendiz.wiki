# Overview
El jugador es el aprendiz más torpe de la academia de magos. Su examen final consiste en cruzar el bosque, llegar a la torre del maestro y entregarle un frasco sin romperlo. El problema es que su magia nunca hace exactamente lo que se supone que debe hacer: cada hechizo tiene el efecto correcto en teoría, pero se le va la mano de forma exagerada y cómica. Sesión de juego de 10-15 minutos.
# Pilares del proyecto
* Un solo verbo, muchas consecuencias. Toda la experiencia se apoya en un único botón de lanzar hechizo; la variedad no viene de añadir más verbos, sino de cómo reacciona cada objeto del escenario. Este pilar mantiene el scope mínimo y viable en solitario.
* El chiste es el puzle. El efecto exagerado del hechizo no es solo un gag visual: es la herramienta que el jugador necesita para avanzar. Nunca hay humor "de relleno" separado de la mecánica.
* Comedia sin palabras. El humor se apoya en física, partículas y animaciones cortas, no en diálogo extenso ni voces. Esto mantiene el coste de producción bajo y evita depender de un guion largo.

# Sobre el proyecto

## Objetivos.
Desarrollar un prototipo corto de fantasía cómica en el que un único sistema jugable lanzar un hechizo efecto se exagera de forma descontrolada sirva a la vez de mecánica de puzle y de fuente de humor, evitando depender de diálogos largos o de un guion escrito extenso para generar la comedia.
## Origen de la idea.
Un juego de fantasía corto con un tono distinto al de la fantasía melancólica o épica habitual: un tono ligero y cómico, donde el chiste nace de la propia mecánica (los efectos exagerados de la magia) y no de texto o cinemáticas.
# Objetivos de usuario
El objetivo del jugador es llegar a la torre del maestro y entregar el frasco. No hay condición de derrota: el tono cómico se apoya en que el jugador nunca puede "perder", solo generar situaciones más o menos caóticas de camino a la meta.
# Features y sistemas
## Lanzar hechizo (verbo central)
* Descripción general: un único botón lanza el hechizo hacia donde apunta el jugador. El efecto "correcto" en teoría (fuego quema, hielo congela, viento empuja) se resuelve siempre de forma desmedida sobre el objeto afectado.
* Objetivos: sostener el pilar de "un solo verbo, muchas consecuencias"; es el único sistema jugable que hay que programar bien para que todo el juego funcione.
* Reglas: apuntar y lanzar son las únicas acciones del jugador; el objeto principal es el elemento del escenario al que apunta el hechizo, no el propio aprendiz.

## Efectos exagerados por escenario
* Descripción general: cada escena define 2-3 objetos con una reacción única y desproporcionada al hechizo (una rama que se incendia entera, un charco que se congela junto a lo que había encima, una copa de árbol que sale volando).
* Objetivos: sostener el pilar de "el chiste es el puzle": el jugador debe reconocer qué efecto exagerado necesita para avanzar.
* Reglas: no introduce verbos nuevos; cada objeto tiene una única reacción predefinida, sin sistema de física generalizado que haya que simular para todo el escenario.

## Obstáculo cómico central (escena 2)
* Descripción general: un troll dormido (u obstáculo similar) al que el jugador despierta sin querer con un hechizo, y al que debe volver a dormir usando la misma mecánica de efectos exagerados.
* Objetivos: dar variedad narrativa a mitad de partida sin añadir un sistema de combate o IA compleja.
* Reglas: el troll no persigue ni ataca; reacciona con animaciones cortas según el hechizo que reciba, de forma similar a un objeto de escenario más.

## Final cómico (escena 3)
* Descripción general: el jugador entrega el frasco al maestro; tras todo el caos previo, un último gag decide si el frasco sobrevive o se rompe de la forma más tonta posible.
* Objetivos: cerrar la experiencia con una única broma de remate, sin ramificaciones ni finales múltiples que aumenten el scope.
* Reglas: no requiere input adicional del jugador más allá de llegar hasta el maestro; es una escena mayormente cinemática corta.
# Controles
Accion Teclado Mando Moverse WASD Stick izquierdo Apuntar Raton Stick derecho Lanzar hechizo Click izquierdo Gatillo derecho