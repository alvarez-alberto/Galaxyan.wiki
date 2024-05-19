## Proceso de Desarrollo del Proyecto "Galaxian"

**Semana 1: Establecimiento de la Base**

Objetivos:
- División de funcionalidades entre los miembros del equipo.
- Construcción de la arquitectura del juego basada en ECS (Entity-Component-System).
- Implementación de funcionalidades básicas.

Actividades:
1. **División de Funcionalidades:**
   - Se asignaron tareas específicas a cada miembro del equipo, asegurando una distribución equitativa del trabajo.
   - Las principales funcionalidades a implementar fueron:
     - Dibujado y movimiento del fondo de estrellas.
     - Movimiento de la nave del jugador con las flechas.
     - Disparo de la nave del jugador con la tecla Z.
     - Movimiento sincronizado de los enemigos de lado a lado.
     - Disparo ocasional de balas por parte de los enemigos.

2. **Arquitectura ECS:**
   - Se armó el cascarón de la arquitectura en ECS, basándose en un proyecto base proporcionado en el curso.
   - Se creó la estructura básica del juego, incluyendo la inicialización de sistemas, entidades y componentes.

Logros:
- Fondo de estrellas animado.
- Nave del jugador moviéndose con las flechas.
- Disparo de la nave del jugador con una bala visible en la pantalla.
- Movimiento básico sincronizado de los enemigos.
- Implementación inicial del disparo de los enemigos.

**Semana 2: Mejoras y Revisión**
Objetivos:
 - Continuar el desarrollo de las funcionalidades.
 - Revisión y retroalimentación con el profesor.
 - Implementación de mejoras sugeridas.
Actividades:
1. **Desarrollo Continuo:**
   - Se siguió trabajando en las funcionalidades iniciadas en la semana 1, afinando detalles y corrigiendo errores.
2. **Reunión con el Profesor:**
   - Se mostró el avance del proyecto al profesor, quien proporcionó retroalimentación y sugerencias para mejoras.
3. **Implementación de Mejoras:**
   - Revisión de Bordes: Ajustar los límites del movimiento de la nave del jugador.
   - Tamaño del Score: Cambiar el tamaño del texto del puntaje para mejor visibilidad.
   - Posición de los Enemigos: Subir un poco la posición inicial de los enemigos.
   - Nombres de Sistemas: Cambiar el nombre del sistema de movimiento a algo más descriptivo.
   - Texto del Sistema: Modificar la forma en que se actualiza el texto en el sistema.
   - High Score: Establecer un puntaje inicial alto de 5000 de manera global.

Logros:
 - Implementación de las sugerencias del profesor.
 - Mejora en la usabilidad y claridad del juego.

**Semana 3: Finalización y Distribución**
Objetivos:
- Completar todas las funcionalidades restantes.
- Pruebas finales y corrección de errores.
- Distribución y documentación del juego.
Actividades:
1. **Funcionalidades Finales:**
   - Colisiones: Implementación de la detección y respuesta a colisiones entre balas y naves.
   - Pausa del Juego: Añadir la funcionalidad de pausar el juego con un botón de teclado, incluyendo un texto parpadeante que diga "PAUSED".
   - Texto de READY y Sonido: Desplegar el texto "READY" y reproducir un sonido al iniciar el primer nivel.
   - Puntaje y Contador de Nivel: Mostrar el puntaje en la parte superior con el texto "1-UP" y un contador de nivel que se incrementa al eliminar a todos los enemigos.
   - Game Over: Mostrar el mensaje "GAME OVER" y reiniciar el juego cuando el jugador sea alcanzado por una bala enemiga.
   - Sonidos y Animaciones: Implementar sonidos y animaciones para mejorar la experiencia del juego.
2. **Pruebas Finales:**
   - Realización de pruebas exhaustivas para asegurar que todas las funcionalidades funcionen correctamente y que no haya errores significativos.
3. **Distribución:**
   - Subida del juego a la plataforma itch.io.
   - Preparación de la documentación necesaria para el juego, incluyendo instrucciones y notas técnicas.

Logros:
- Juego completo y funcional.
- Distribución exitosa en itch.io.
- Documentación completa y detallada del proyecto.

## Análisis Arquitectura utilizada: Entity-Component-System ECS 

Para el desarrollo de este proyecto se utilizará la arquitectura ECS la cual nos permite tener Entidades compuestas por componentes los cuales son modificados por los sistemas. De esta manera tenemos un patrón arquitectónico que prima la composición sobre la herencia, haciendo que los datos de los componentes guíen el paradigma de programación. La separación de entidades y componentes facilita la reutilización de código, mejora el modularidad y permite una mayor flexibilidad en el desarrollo y la iteración del proyecto. 

En nuestro caso específico, para realizar la réplica del juego Galaxian proponemos, en una primera versión, la siguiente arquitectura: 

**Entidades:**

* Player: La nave controlada por el jugador. 
* Enemy: Alienígenas enemigos que vuelan en formaciones y atacan al jugador. 
* Bullet: Disparos tanto del jugador como de los enemigos. 

**Componentes:**

* Transform: Posición, rotación y escala de una entidad en el mundo. 
* Velocity: Velocidad y dirección de movimiento de la entidad. 
* Health: Puntos de vida de la entidad. 
* Damage: Daño infligido por la entidad. 
* Input Command: Componente que maneja la entrada del jugador. 
* Enemy state: Estado del enemigo. 
* Player state: Estado del jugador. 
* Surface: Superficie de las entidades, como debe renderizarse. 
* Enemy Spawner:  Como y cuando se den crear los enemigos. 
* Animation: Animaciones de las entidades. 

**Sistemas: **

* Input System: Maneja la entrada del jugador y aplica los controles a la nave del jugador. 
* Movement System: Calcula y aplica el movimiento de las entidades basado en sus componentes de movimiento. 
* Collision System: Detecta y resuelve las colisiones entre entidades, aplicando daño y eliminando entidades según corresponda. 
* Health System: Gestiona la salud de las entidades y realiza las acciones correspondientes cuando una entidad queda sin vida. 
* AI System: Controla el comportamiento de los enemigos, como el movimiento en formaciones y los ataques al jugador. 
* Animation System: Controla las transiciones de las animaciones de las entidades. 
* Rendering System: Sistema que controla los renderizados de las entidades. 

## Análisis Patrones Usados

## Reflexión

 

 