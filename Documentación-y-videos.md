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

![Diagrama sin título drawio](https://github.com/alvarez-alberto/Galaxyan/assets/111259182/bbfe7e3a-8507-438d-a5b1-550b030ef3bc)

* Transform: Posición, rotación y escala de una entidad en el mundo. 
* Velocity: Velocidad y dirección de movimiento de la entidad. 
* Blink: Parpadeo de las estrellas de fondo y los titulos "Pause", "GameOver" .
* BulletState: Estado de la bala encima de jugador "InCannon".
* CardSlice: Movimiento texto de abajo arriba.
* ScoreText y HighScore: Textos con el puntaje actual y el higscore.
* Input Command: Componente que maneja la entrada del jugador. 
* ExplosionState: Estado explosion.
* Level State: Control de nivel
* Enemy state: Estado del enemigo. 
* Player state: Estado del jugador. 
* Surface: Superficie de las entidades, como debe renderizarse. 
* Enemy Spawner:  Como y cuando se den crear los enemigos. 
* EnemyBulletSpwaner: Creacion de la bala
* Animation: Animaciones de las entidades. 

**Sistemas:**

* Blink: Parpadeo de los textos y las estrellas de fondo.
* CardSlice: Movimiento del intro del juego.
* EnemyScreenBounce: Limite de los enemigos en su movimiento aplicando el movimiento de lado a lado de los enemigos
* EnemyShoot: disparo ocasional de los enemigos
* Input System: Maneja la entrada del jugador y aplica los controles a la nave del jugador. 
* Movement System: Calcula y aplica el movimiento de las entidades basado en sus componentes de movimiento. 
* Collision System: Detecta y resuelve las colisiones entre entidades, aplicando daño y eliminando entidades según corresponda. 
* Health System: Gestiona la salud de las entidades y realiza las acciones correspondientes cuando una entidad queda sin vida. 
* AI System: Controla el comportamiento de los enemigos, como el movimiento en formaciones y los ataques al jugador. 
* Animation System: Controla las transiciones de las animaciones de las entidades. 
* Rendering System: Sistema que controla los renderizados de las entidades. 

## Análisis Patrones Usados

**Entity-Component-System (ECS)**

**Descripción del Patrón ECS**

El patrón ECS (Entity-Component-System) es una arquitectura que separa los datos y comportamientos de las entidades en componentes y sistemas, respectivamente. Es utilizado por su modularidad, flexibilidad y eficiencia en la gestión de entidades.

**Ventajas de ECS en la Creación de Juegos**

1. **Modularidad y Reusabilidad:**
   - La separación de datos (Componentes) y comportamientos (Sistemas) permite una alta modularidad. Cada componente puede ser reutilizado y combinado de diferentes maneras para crear nuevas entidades.
   - Los componentes `Transform`, `Surface`, y `Velocity` pueden ser reutilizados tanto para la nave del jugador como para los enemigos, reduciendo la duplicación de código.

2. **Flexibilidad:**
   - La arquitectura ECS facilita la adición y eliminación de comportamientos sin afectar otras partes del sistema. 
   - Si queremos agregar un nuevo tipo de enemigo o cambiar el comportamiento de las balas, simplemente podemos crear nuevos componentes o sistemas sin modificar el código existente.

3. **Escalabilidad:**
   - ECS maneja eficientemente un gran número de entidades, lo cual es crucial en juegos con múltiples objetos interactuando simultáneamente. 
   - Nuestro juego puede manejar fácilmente muchos enemigos y balas en pantalla sin un impacto significativo en el rendimiento.

4. **Paralelismo:**
   - La separación de datos y comportamientos facilita la implementación de procesamiento paralelo. 
   - Los sistemas pueden procesar entidades en paralelo, mejorando el rendimiento en juegos con alta carga computacional.

**Desventajas de ECS en la Creación de Juegos**

1. **Complejidad Inicial:**
   - La curva de aprendizaje inicial puede ser empinada para desarrolladores que no están familiarizados con el patrón ECS.
   - La necesidad de gestionar múltiples componentes y sistemas puede aumentar la complejidad del código.

2. **Overhead:**
   - La descomposición de entidades en muchos componentes pequeños puede introducir un overhead en términos de gestión de memoria y rendimiento, especialmente si no se maneja adecuadamente.

**Comparación con Otros Patrones en Desarrollo de Juegos**

1. **Orientado a Objetos (OOP):**
   - **Ventajas:** La programación orientada a objetos (OOP) es intuitiva y fácil de entender para muchos desarrolladores. Encapsula datos y comportamientos dentro de objetos, facilitando el modelado de entidades del mundo real.
   - **Desventajas:** En juegos complejos, la herencia y la encapsulación pueden llevar a jerarquías de clases rígidas y difíciles de mantener. La reutilización de código puede ser limitada debido a la alta acoplamiento entre datos y comportamientos.

2. **Modelo-Vista-Controlador (MVC):**
   - **Ventajas:** MVC separa claramente la lógica de la aplicación, la interfaz de usuario y el control de entrada, lo que facilita la gestión y prueba del código.
   - **Desventajas:** Aunque es excelente para aplicaciones empresariales y web, MVC puede no ser tan eficiente o intuitivo para gestionar entidades y comportamientos dinámicos y en tiempo real en juegos.

**Opinión Grupal sobre el Uso de ECS**

Como grupo, creemos que el uso de ECS en el desarrollo de nuestro juego "Galaxian" ha sido altamente beneficioso. A continuación se resumen nuestras opiniones colectivas:

1. **Adaptación al Proyecto:**
   - ECS se adaptó perfectamente a las necesidades de nuestro proyecto, permitiendo una gestión eficiente de múltiples entidades y comportamientos. La flexibilidad y escalabilidad de ECS fueron clave para manejar las diversas mecánicas del juego, como el movimiento sincronizado de enemigos y las colisiones de balas.

2. **Desarrollo Modular y Colaborativo:**
   - La modularidad de ECS facilitó el trabajo colaborativo, ya que los miembros del equipo pudieron trabajar en diferentes componentes y sistemas de manera independiente sin causar conflictos en el código.
   - La clara separación de responsabilidades mejoró la organización del proyecto y permitió una integración más fluida de nuevas funcionalidades y mejoras.

3. **Curva de Aprendizaje:**
   - Aunque algunos miembros del equipo encontraron desafiante la curva de aprendizaje inicial, la inversión de tiempo en comprender ECS valió la pena debido a los beneficios a largo plazo en términos de flexibilidad y rendimiento.

4. **Comparación con OOP:**
   - Comparado con OOP, ECS ofreció una mayor flexibilidad para modificar y ampliar el juego. En OOP, la gestión de herencias y jerarquías de clases podría haberse vuelto complicada y rígida, especialmente al agregar nuevas características o tipos de enemigos.


## Reflexión

El desarrollo de "Galaxian" utilizando la arquitectura Entity-Component-System (ECS) ha sido una experiencia grande para todo el equipo. A través de este proceso, hemos obtenido varios puntos de aprendizaje, La implementación de la arquitectura ECS fue inicialmente desafiante debido a su diferencia fundamental con los enfoques más tradicionales como la programación orientada a objetos. Sin embargo, este desafío se convirtió en una ventaja significativa. Aprendimos a descomponer problemas complejos en sistemas y componentes más manejables, lo que facilitó la depuración y el desarrollo incremental del juego.

La estructura modular de ECS hizo que cada integrante pudo asumir la responsabilidad de diferentes sistemas y componentes, trabajando de manera autónoma sin interferir con el progreso de los demás. Esto no solo optimizó nuestro flujo de trabajo sino que también redujo significativamente los conflictos de código y mejoró la integración de diversas funcionalidades, lo cual es crucial en un juego que maneja un gran número de objetos simultáneamente. Esto nos permitió añadir más entidades y comportamientos al juego sin comprometer su fluidez o estabilidad.

Durante el desarrollo enfrentamos varios retos, especialmente relacionados con la curva de aprendizaje y la gestión inicial de la arquitectura ECS. Solucionamos estos desafíos mediante sesiones de capacitación en equipo, revisión de documentación relevante y ejemplos de código, y consultas frecuentes con nuestro mentor.

En un futuro sera mucho mas sencillo implementar arquitecturas ECS, porque se estudio como implementarlas desde modelos simples, hasta llevarlo a un juego real

 

 