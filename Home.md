Wiki examples:

***

[Patterns examples in java](https://github.com/ssotosm/examples/tree/master/Patterns)
* [Facade](https://github.com/ssotosm/examples/tree/master/Patterns/src/facade)
* [Factory](https://github.com/ssotosm/examples/tree/master/Patterns/src/factory)
* [Observer example 1](https://github.com/ssotosm/examples/tree/master/Patterns/src/observerone)
* [Observer example 2](https://github.com/ssotosm/examples/tree/master/Patterns/src/observertwo)


***

[Kata Sports:](https://github.com/ssotosm/examples/tree/master/Sports)

Se desea implementar una solución para poder interpretar los nombres de los eventos que nos llegan del proveedor de datos. El "input" es una cadena de texto,en un formato que puede variar dependiendo del deporte, y el "output" es un objeto JSON con cada uno de los elementos que se pueden obtener de la cadena.
 
Se debe poder interpretar la cadena de textos de los siguientes deportes:

* Futbol: F.C. Barcelona 3-2 Real Madrid (<teamAName> <teamAScore>-<teamBScore> <teamBName>)

* Tenis: Anna Karolina Schmiedlova (1) 1 40-Adv 1 (0) *Varvara Lepchenko (<teamAName> (<teamASets>) <teamAGames> <teamAScore>-<teamBScore> <teamBGames> (<teamBSets>) <isServing><teamBName>)

* American Football: Pittsburgh Steelers 3-7 Minnesota Vikings 3rd Quarter (<teamAName> <teamAScore>-<teamBScore> <teamBName> <Period>), period puede ser "[1st|2nd|3rd|4th] Quarter"
 
 
Ejemplo:


**Input:**` "F.C. Barcelona 3-2 Real Madrid"`

**Output:** `{ "teamAName": "F.C. Barcelona", "teamBName": "Real Madrid", "teamAScore": "3", "teamBScore": "2" }`

 
**Input:**` Anna Karolina Schmiedlova (1) 1 40-Adv 1 (0) *Varvara Lepchenko`

**Output:** ` { "teamAName": "Anna Karolina Schmiedlova", "teamBName": "Varvara Lepchenko", "teamAScore": "40", "teamBScore": "Adv", "teamAGames": "1", "teamBGames": "1", "teamBServing": true, "scoreboard": { "elements": [ { "title": "Sets", "teamAScore": "1", "teamBScore": "0" } ] } } `
 

**Input:**` Pittsburgh Steelers 3-7 Minnesota Vikings 3rd Quarter`

**Output:** ` { "teamAName": "Pittsburgh Steelers", "teamBName": "Minnesota Vikings", "teamAScore": "3", "teamBScore": "7", "currentPeriod": "3rd Quarter" }`

