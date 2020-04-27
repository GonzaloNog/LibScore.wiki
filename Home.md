**Documentación Lib HighScore**

La librería está diseñada para manejar el score de un juego, puede manejarse un score único o una lista con distintos scores

**Elementos Rar**

**Include**
`Score.h`
`ScoreControl.h`
	
**Debug32**
`ScoreLib.lib`

**Release32**
`ScoreLib.lib`

***

**Score**

En caso de necesitar manejar un único scor no será necesario usar ScoreControl


> `#include<Score.h>`

> `#include<iostream>`

> `using namespace std;`

> `int main(){`
   HighScore Score;
> `}`

Funciones

`HighScore score(float sco);`

Crea un score únicamente numérico;

`HighScore score(string name, float sco);`

Crea un score con un nombre y un número

`HighScore score(string name, float sco, bool MaxScore, bool NegativeScore, float MaxSco);`

Crea un Score con las siguientes características:

**name:** Nombre del jugador

**sco:** puntuación con la que arranca el jugador

**MaxScore:** determina si el score tendrá un tope

**NegativeScore:** determina si el score puede tener números negativos

**MaxSco:** determina cuál sería el número máximo que puede alcanzar el score

> **NOTA: en caso de no querer usar un número máximo en este campo puedes poner cualquier numero**


`setName(string _Name);`

Cambia el nombre;

`setSco(float _Sco);`

Cambia el score;

`setMaxScore();`

Cambia el Score máximo y en caso que el score actual sea mayor al nuevo score máximo lo iguala con el nuevo

`getsco();`

Devuelve el score (float)

`getName();`

Devuelve el nombre(string)

`getMaxScore();`

Devuelve el Score Max(float)

`plusSco(float Point)`

Suma la cantidad mandada(point) a la puntuación total

`LessSco(float Point)`

Resta la cantidad mandada(point) a la puntuación total


***


**Score Control**

Cuando queramos tener mas de un score incluiremos `#include<ScoreControl.h>`

**NOTA: si usan `ScoreControl.h` no tienen que incluir `Score.h`**

**Funciones**

`ScoreControl();`

Crea una lista de score

`newScore(float _Sco);`

Agrega un nuevo score a la lista solamente con el puntaje

`newScore(string _Name, float _Sco);`

Agrega un nuevo score con, puntaje y nombre

`newScore(string _Name, float _Sco, bool _MaxScore, bool _NegativeScore, float _MaxSco);`

Agrega un nuevo score con, punaje, nombre, Maximo, negativo, Nuemro maximo

`getScoreId(string _Name)`

Devuelve el Score que tenga el nombre enviado (HighScore)

`PrintScoreList();`

imprime la lista entera con todos los score




