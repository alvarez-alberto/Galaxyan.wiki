## Arquitectura utilizada: Entity-Component-System ECS 

Para el desarrollo de este proyecto se utilizará la arquitectura ECS la cual nos permite tener Entidades compuestas por componentes los cuales son modificados por los sistemas. De esta manera tenemos un patrón arquitectónico que prima la composición sobre la herencia, haciendo que los datos de los componentes guíen el paradigma de programación. La separación de entidades y componentes facilita la reutilización de código, mejora el modularidad y permite una mayor flexibilidad en el desarrollo y la iteración del proyecto. 

En nuestro caso específico, para realizar la réplica del juego Galaxian proponemos, en una primera versión, la siguiente arquitectura: 

## Entidades: 

* Player: La nave controlada por el jugador. 
* Enemy: Alienígenas enemigos que vuelan en formaciones y atacan al jugador. 
* Bullet: Disparos tanto del jugador como de los enemigos. 

## Componentes: 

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

## Sistemas: 

* Input System: Maneja la entrada del jugador y aplica los controles a la nave del jugador. 
* Movement System: Calcula y aplica el movimiento de las entidades basado en sus componentes de movimiento. 
* Collision System: Detecta y resuelve las colisiones entre entidades, aplicando daño y eliminando entidades según corresponda. 
* Health System: Gestiona la salud de las entidades y realiza las acciones correspondientes cuando una entidad queda sin vida. 
* AI System: Controla el comportamiento de los enemigos, como el movimiento en formaciones y los ataques al jugador. 
* Animation System: Controla las transiciones de las animaciones de las entidades. 
* Rendering System: Sistema que controla los renderizados de las entidades. 

 

 

 