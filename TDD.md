# Objetivos técnicos
Implementar un único sistema de "lanzar hechizo" que detecte qué objeto ha sido alcanzado y dispare la reacción exagerada predefinida de ese objeto (partículas, animación, sonido).
# Tutorialización
La primera escena (el bosque) introduce el único verbo del juego mediante diseño de nivel: el primer obstáculo solo tiene una solución posible y evidente, sin texto de tutorial. Los controles serán reconfigurables desde el menú de opciones desde el primer momento.



# Riesgos técnicos
* El mayor riesgo no es técnico sino de diseño del humor: que los efectos exagerados no resulten graciosos o se sientan repetitivos. Mitigarlo con una sesión de playtesting centrada únicamente en si las reacciones provocan risa o sorpresa. 
* Riesgo técnico menor: sincronizar animación + partículas + sonido para que el "golpe cómico" funcione; se resuelve con un sistema de eventos de animación simple en vez de lógica compleja.

* Guías de estilo
Blueprint para la lógica de cada objeto reactivo (ya que son pocos y específicos, no necesitan generalizarse en C++); C++ solo para el sistema base de lanzar hechizo y detección de impacto, si el proyecto se hace en Unreal Engine 5. En Unity, equivalente en C# con un MonoBehaviour genérico de "objeto reactivo" y overrides por objeto.

* Organización de código (UML)
Pendiente de detallar.

#  Política de ramas (git)

# Objetivos de rendimiento
Objetivo de 60 FPS estables; al ser un juego con muy pocos objetos reactivos activos a la vez.

# Método de entrega de builds
Build hecha para Windows.

# Elección de Motor
Aún no decidido; al no depender de ningún motor (a diferencia de GRIP con el Chaos Vehicle System), esta propuesta es igual de viable en Unreal Engine 5 que en Unity.

# Playtesting
Playtesting centrada en le factor cómico.¿Se ríe o sonríe el jugador con cada efecto? ¿Entiende sin texto qué hechizo necesita en cada obstáculo?


