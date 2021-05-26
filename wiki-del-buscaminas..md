CONTENIDO DEL TRABAJO
En este trabajo pretendemos emular en c el juego del buscaminas, colocando un tablero y unas minas aleatoriamente que el jugador debe intentar descubrir.

FUNCIONALIDADES IMPLEMENTADAS
En este programa se coloca un tablero (usando una matriz), en el que en las distintas casillas se colocan minas (de manera aleatoria) con un bucle for.
```
for (m = 0; m <= C; m++) {
    system("color 02");
    printf("____");         
    if (m + 2 == C) {
      printf("_");
    }
```
La cantidad de minas, al igual que las filas y las columnas son variables que uno puede modificar dentro del código. Una vez colocado el tablero seleccionando fila y columna, el jugador debe ir descubriendo donde se encuentran las minas gracias a marcadores numéricos que aparecerán, y quienes indican la distancia a las minas.

Para ganar debes de descubrir todas las casillas que no tienen mina y pierdes si descubres una que si lo tiene.
```
  }
    else if (status == FALLO_MINA) {
      printf("Has perdido\n");
```
GUIA DE USUARIO
Para jugar al buscaminas debes de, seleccionando filas y columnas no pisar ninguna de las 25 minas del tablero de 70 espacios. Y te preguntaras, ¿Cómo se donde están las minas?. Al descubrid un hueco sin mina aparecerá un numero, este numero te indica cuantas minas tiene rodeándole a el, los numeros oscilan desde 0 (una suerte, no hay ninguna), hasta 8, que son el numeros de espacios colindantes a una casilla (tambien es una suerte porque por algun milagro no has caido en ninguna de las minas). Si "pisas" (desbloqueas la casilla) con una mina pierdes, pero si no pisas ninguna ganas.
