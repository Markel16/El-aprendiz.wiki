# Objetivo técnicos
Implementar un único sistema de “lanzar hechizo” que detecte qué objeto ha sido alcanzado y dispare la reacción exagerada predefinida de ese objeto (partículas, animación, sonido), sin necesidad de un motor de física de partículas generalizado.

# Riesgos técnicos
El mayor riesgo no es técnico sino de diseño del humor: que los efectos exagerados no resulten graciosos o se sientan repetitivos. Se prevé mitigarlo con una sesión de playtesting informal centrada únicamente en si las reacciones provocan risa o sorpresa. Riesgo técnico menor: sincronizar animación + partículas + sonido para que el “golpe cómico” (timing) funcione; se resuelve con un sistema de eventos de animación simple en vez de lógica compleja de
temporizadores.

# Guías y estilos
Blueprint para la lógica de cada objeto reactivo (ya que son pocos y específicos, no necesitan generalizarse en C++); C++ solo para el sistema base de lanzar hechizo y detección de impacto, si el proyecto se hace en Unreal Engine 5. En Unity, en C# con un MonoBehaviour genérico de “objeto reactivo” y overrides por objeto.

# Librerías externas
Ninguna específica necesaria; se apoya en los sistemas de partículas y animación nativos del motor elegido.

# Organización de código UML
Pendiente de detallar; una clase base ObjetoReactivo con un método RecibirHechizo(tipo) que cada objeto del escenario sobrescribe con su reacción específica.

#Política de ramas
Proyecto individual: rama main estable y rama develop para trabajo en curso, con ramas de feature de corta duración integradas por merge.

# Objetivos de rendimiento
Objetivo de 60 FPS estables; al ser un juego con muy pocos objetos reactivos activos a la vez.

# Método de entrega de builds
Build hechas para Windows, distribuida como archivo comprimido a través del repositorio del proyecto.

# Versionado
v0.1: verbo de lanzar hechizo funcional sobre un objeto de prueba. v0.2: escena 1 (bosque) completa y jugable. v0.3: escenas 2 y 3 completas, juego jugable de principio a fin.

# Plataforma y requisitos
PC windows

# Elección de motor
Aún no decidido; al no depender de ningún sistema específico de motor , esta propuesta es igual de viable en Unreal Engine 5 que en Unity. 

# Plan de pruebas
Sesión de playtesting informal centrada exclusivamente en el factor cómico: ¿se ríe o sonríe el jugador con cada efecto? ¿entiende sin texto qué hechizo necesita en cada obstáculo? Se realizará al cerrar la v0.2 (bosque completo), antes de invertir tiempo en las escenas 2 y 3.

