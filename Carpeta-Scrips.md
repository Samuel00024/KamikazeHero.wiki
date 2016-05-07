# Carpeta Scrips

_En este documento se definen los scripts usados actualmente en Kamikaze Hero para controlar los aspectos internos del juego, tales como: ataque del personaje, movimiento de los enemigos, control de cámara, etc_


## Control de objetos
### CamController (deprecated)
	Controlador de Cámara. Establece la posición actual y mediante el método Update () transforma la posición de la cámara en función de la variable pública velocidad. 
### BoundaryBoxController
	Calcula la posición del jugador (o cualquier objeto que se le pase como referencia) en Start () y se mueve de la misma forma que lo hace este en LateUpdate (). 

## Control de personajes
### AtaqueArma (deprecated)
	Mirar el script WeaponController
	Detecta la colisión entre el arma del jugador y los enemigos del juego. 
### Health
	Script simple para controlar la vida del que lo porte como componente. Con el método sub se sustrae vida de forma externa para cuando se realizan ataques al personaje.
### KamiController
	Versión actualizada de PlayerController para el personaje Kami.
### PlayerAttack (deprecated)
	Script para definir el ataque del jugador. No está siendo usado ahora mismo. En su lugar, se usa un método definido (de forma idéntica) en PlayerController
### PlayerController (deprecated)
	Mirar el script KamiController
	Permite controlar físicas como velocidad del jugador, altura de salto y afección por la gravedad desde la API mediante variables públicas. 
	En Start () se definen los componentes de animación y la caja de colisiones del arma del personaje.
	En Update() se comprueba que el personaje esté sobre el suelo para poder realizar un salto cuando se pulse el botón establecido para ello (cualquier parte de la pantalla).  Al final del update () se comprueban los estados en los que se encuentra el personaje (atacando, saltando) para reproducir la animación correspondiente y actualizar dichos estados, además de efectuar el movimiento del personaje en función de su velocidad, etc.  
### PlayerHealth
	Versión mejorada del script Health para controlar la vida del jugador. Para algunos aspectos, la simplicidad de Health era oportuna (controlar la vida de los enemigos pequeños y restarles vida al ser golpeados), pero en el caso del jugador es más complejo, ya que el movimiento debe ser detenido al morir el personaje, quise cambiar la interfaz para dar un flashazo rojo que muestra al jugador que está recibiendo daño, y reproducir un sonido de queja para advertir mediante audio de que se está recibiendo daño también de este modo. Obviamente no podemos dar flashazos en pantalla por cada enemigo que ataquemos, y llenar un script de comprobaciones de flags es sucio e ineficiente, por eso la existencia de esta evolución del script exclusiva para el jugador. 
### WeaponController
	Versión mejorada del script AtaqueArma. Detecta la colisión entre el arma del que porta el componente  y el objetivo golpeado. Cuando se detecta la colisión llama a la función de sustraer vida del objetivo pasando como referencia el daño que se va a causar y comprueba si el objetivo ha muerto para generar un efecto de partículas.
	
## Control interno del juego
### CambioPlanos
	Este script se encarga de hacer los giros de cámara cuando llegamos a esquinas en el juego o queremos tomar rutas alternativas. Para ello, detecta una colisión con un objeto invisible en la parte en la que queremos girar y efectúa una interpolación esférica.
### empezarNivel
	Sólo carga el nivel especificado. De momento, el de prueba.
### GameController
	Con este script se controlan los elementos básicos de la interfaz HUD, tales como la vida del jugador, el tiempo de partida, los botones para interactuar con el juego, el menú de pause, etc. Gracias a este script se nos permite también reiniciar el nivel que estamos jugando o salir al menú principal.
### puntoParada
	Establece el punto de parada del personaje cambiando su velocidad a 0. Puede usarse en situaciones en las que queramos mostrar mensajes por pantalla (una conversación entre personajes) o al final de un nivel.
### Spawn 
	Detecta la colisión con una caja envolvente (pensaba para cubrir la pantalla del juego), e instancia un enemigo prefab, en la posición señalada, con un índice de rotación específico (normalmente será la identidad). Explicado de otro modo: Cuando la posición enemiga entra dentro de la caja envolvente se instancia dicho enemigo. La idea de esto es que sólo estén en memoria los enemigos que se van a ver. 

## Destrucción de objetos ( y “colectores de basuras”)
### DestroyByBoundary
	Detecta la salida de un objeto contenido en una caja envolvente (a efectos prácticos definida simulando la propia pantalla de juego). Cuando el objeto sale del margen de la pantalla, lo destruye para ahorrar recursos en memoria. Actualmente sólo elimina enemigos que tengan el tag “Enemy”.
Nota: Los objetos pueden estar en un principio fuera de la caja envolvente sin ningún problema. Sólo serán destruidos una vez que estén dentro (se muestren en pantalla) y la abandonen (se dejen atrás en el juego).
### DestroyByTime
	Destruye un objeto transcurrido el tiempo indicado mediante la variable pública “lifetime”. Útil para instancias con un tiempo de vida limitado como sonidos, efectos visuales, etc.

## Inteligencia Artificial
### e1GoblinController
	Este sencillo script está pensado para el enemigo más débil del juego, el goblin. Sólo hace que el enemigo se mueva en la dirección contraria al jugador para intentar chocarse con él. también tiene una propiedad de gravedad para establecer cómo de rápido caen de las plataformas estos enemigos. 
NOTA: Desde que el enemigo tenía que colisionar con el jugador para quitarle vidas, al activar la propiedad “isTrigger” del Collider la gravedad debería permanecer en 0 para evitar que los enemigos atraviesen el suelo y caigan al vacío.

### EnemyTouch 
	Este script controla si el enemigo que lo tiene como componente entra en contacto con el jugador para hacerle daño y restarle vida al jugador. Para ello, tiene una referencia al script de vida del jugador. Se puede controlar el tiempo que debe transcurrir entre ataque y ataque del enemigo para impedir que cause daños desmesurados en décimas de segundo.