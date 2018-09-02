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

#### 2.2.3 Ataque crítico
Existe la posibilidad de realizar un golpe más fuerte de lo normal. Cuando un personaje realiza un ataque, hay una probabilidad por defecto (o si tiene arma de su arma) de que la fuerza del atacante se multiplique por un **modificador**. Dicho modificador se obtendrá del **arma** y en su defecto saldrá de una **modificador **por defecto.

### 2.3 Ataque Mágico.

#### 2.3.1 Funcionamiento de la mágia
La magia se divide en distintos tipos, los cuales producen un tipo de daño distinto.

Por el momento los tipos de magia que existen son los siguientes: **Agua**, **Fuego**, **Electricidad**, **Tierra**, **Viento**, **Oscuridad **y **Luz**.

Cada personaje tendrá un tipo de defensa asociado a cada tipo y con esto se calculará el balance de daños asociado a un tipo de magia distinta.

### 2.4 Objetos
Durante el combate se pueden utilizar distintos objetos para: recuperar puntos de vida / magia, curar estados alterados, modificar temporalmente los parámetros de los aliados o los enemigos...

Para utilizar objetos, cada personaje generará una **BattleRequest** para seleccionar de una bolsa compartida el objeto que se desea utilizar. Una vez especificado, el personaje deberá seleccionar un aliado o un enemigo que recibirá el efecto del objeto una vez el personaje que lo utiliza le llegue su turno.