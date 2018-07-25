# Bienvenido a la Wiki de the Dungeons-RPG!

## 1. Estructura

El juego estará formado por distintas clases que representarán cada funcionalidad en base al estandar de programación orientada a objetos (POO)

**Character** Representa la clase de la que heredan todos los personajes jugables y monstruos (enemigos). Contiene los atributos básicos para la realización de combates: **ataque**, **defensa**, **velocidad**, **evasión**, **puntos de vida**

**Hero** Representa a los personajes jugables. Además de los atributosde la clase Character (herencia) contendrá la cantidad de **puntos de magia** y el **arma equipada**

**Monster** Representa a los enemigos controlados por el sistema a los que se deberá enfrentar el jugador durante el transcurso del juego

**BattleController** Representa la clase que controla los turnos y las acciones dentro de la batalla

**Battle** Clase utilizada para hacer los cálculos numéricos dentro del combate