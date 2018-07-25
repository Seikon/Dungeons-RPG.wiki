# Bienvenido a la Wiki de the Dungeons-RPG!

## 1. Estructura

El juego estará formado por distintas clases que representarán cada funcionalidad en base al estandar de programación orientada a objetos (POO)

**Character** Representa la clase de la que heredan todos los personajes jugables y monstruos (enemigos). Contiene los atributos básicos para la realización de combates: **ataque**, **defensa**, **velocidad**, **evasión**, **puntos de vida**

**Hero** Representa a los personajes jugables. Además de los atributosde la clase Character (herencia) contendrá la cantidad de **puntos de magia** y el **arma equipada**

**Monster** Representa a los enemigos controlados por el sistema a los que se deberá enfrentar el jugador durante el transcurso del juego

**BattleController** Representa la clase que controla los turnos y las acciones dentro de la batalla

**Battle** Clase utilizada para hacer los cálculos numéricos dentro del combate

## 2. Combate

### 2.1 Funcionamiento

La clase **BattleController** será la encargada de gestionar todo lo que tiene que ver con los combates.

Dicha clase controla los estados de cada personaje para ordenar el sistema dinámico de turnos.

Para ello dispone de dos elementos: la **BattleRequest** y la **BattleAction** de cada Personaje.

Cuando un personaje se dispone a realizar una acción, debe generar una **BattleAction** asociada.

Si dicha acción requiere de selección de elementos dentro del combate, como por ejemplo selección de enemigo como objetivo de un ataque, se deberá generar una **BattleRequest** asociada que será generada con lo que el personaje le solicite.

### 2.2 Ataque Básico

Para una ataque básico cuerpo a cuerpo se diferencian dos elementos fundamentales: **atacante** y **objetivo**

El primero será quien realice la acción de atacar y por lo tanto de infringir daño y el objetivo será quien reciba dicho daño.

Para que se realice un ataque con exito, el atacante deberá realizar un "hit" y además que el objetivo no sea capaz de esquivar el golpe.

#### 2.2.1 Hit

Para realizar el hit se lanzará un dado de **1 a n** valores posibles, siendo **n = 100**. si el valor obtenido es menor o igual al atributo precisión del arma (en caso de no poseer, se comparará con el valor por defecto), el hit se completará con **exito**, en caso contrario **fallará** y el objetivo ni siquiera tendrá que realizar ninguna acción evasiva. 

#### 2.2.2 Acción evasiva

En caso de éxito en el hit, el objetivo tiene la oportunidad de repeler el golpe y realizar una acción evasiva sobre el atacante. Para esto, se lanzará un dado y si el valor resultante es menor o igual al atributo evasión del objetivo, el objetivo habrá conseguido esquivar el golpe sin recibir daño; en caso contrario el objetivo recibirá el golpe y habrá que hacer un cálculo de daños sobre el objetivo.

#### 2.2.2 Cálculo de Daños

Una vez realizado el Hit, y el objetivo no ha esquivado el ataque, el cálculo de daños se realizará de la siguiente forma

**totalDamage = attacker.attack - (attacker.attack * (target.defense / 100));**

finalmente la vida total del objetivo se restara con el daño obtenido.

### 2.2 Objetos

