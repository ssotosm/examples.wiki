## Apply TDD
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



***




[Source](https://github.com/ssotosm/examples/tree/master/StringCalculator)