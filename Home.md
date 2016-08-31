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


***

[Kata String calculator:](https://github.com/ssotosm/examples/tree/master/StringCalculator)

1.  Crear una calculadora de Strings con un metodo int Add(strings numbers)
   *  El método puede tener 0 , 1 o 2 números , y volverá su suma (para una cadena
vacía devolverá 0 ) , `por ejemplo, "" o " 1 " o " 1,2"`
   *  Comenzar con el caso de la prueba más simple de una cadena vacía y pasar a 1 y
dos números
   *  Recuerda que debe resolver las cosas lo más simple posible para obligarte a
escribir pruebas que no has pensado
   *  Recuerda refactorizar cuando ya has pasado el test.

2. Permitir que el método Add debe manejar un número indeterminado de operadores.

3. Permitir que el método Add maneje nuevas lineas entre números ( en lugar de comas)
`ej:`
`Introducimos “1\n2,3” y el resultado = 6`
`Introducimos 1,\n” y el resultado no es correcto.`

4. Soportando diferentes delimitadores

 *   Para cambiar un delimitador , el principio de la cadena contendrá una línea separada que
   tiene este aspecto : `"// [ delimitador ] \ n [números ... ] ",`
  `  ej: "// ; \ n 1 ; 2 “ = 3 donde el delimitador es ‘;’`
 *   La primera línea es opcional . todos los escenarios existentes deben ser contemplados

5. Si llamas a la función Add con un numero negativo debe responder con una excepción “Los
números negativos no son permitidos” y especificar el número negativo , si hay mas de un número
negativo debe presentarlos todos.
`ej:`
`“-2,-5” = “Los numeros negativos no son permitidos -2,-5”`

6. Los números mayores de 1000 deben ser ignorados
`ej:`
`1,1001 = 1`

7.  Los delimitadores pueden ser de cualquier longitud siempre que sigan el siguiente formato
`“//[delimiter]\n”`
`ej: “//[***]\n1***2***3” = 6`

8. Permitir multiples delimitadores siempre que sigan el siguiente formato `“//[delim1][delim2]\n”`
`ej: “//[*][%]\n1*2%3” = 6`
Asegurar que los delimitadores multiples pueden aceptar mas de una longitud