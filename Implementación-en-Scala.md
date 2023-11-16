# Documentación del Programa 

Utilizando los conceptos expuestos anteriormente a continuación se va a implementar un algoritmo con el paradigma de programación funcional, en el lenguaje de programación Scala 3, que nos ayudara a resolver problemas de este tipo.

## Creación de Función integracion

Se crea una función con nombre `integracion` que use el método de Simpson 1/3 para calcular el valor aproximado de cualquier expresion matematica que le enviemos.

```scala 3
val fx = (x: Double) => - Math.pow(x, 2) + 8 * x - 12
```

```scala 3
def integracion(num:Double => Double, a: Int, b: Int): Double = 

  val x1 = (a + b) / 2
  ((b - a) * (num(a) + 4 * num(x1) + num(b)) / 6)

```

`val fx` es la expresion matematica que enviaremos a calcular

`def integracion` es la función que emplea la formula de Simpson 1/3 para calcular las aproximaciones 


## Tipo de Dato de la Función

la siguiente función `integracion`

```scala 3
def integracion(num:Double => Double, a: Int, b: Int): Double 
```
es una función que como se visualiza devuelve un valor de tipo Real (Double), tipo de dato nos ayuda a obtener valores más precisos, que nos ayudaran a obtener un margen de error que se obtendrá más adelante

## Parámetros que recibe la función

```scala 3
def integracion(num:Double => Double, a: Int, b: Int)
```
Como podemos observar, la función `integracion` recibe como parámetro una `función lambda` que recibe un Real(Double), también recibe como parámetro un valor (a límite inferior) de tipo Entero (Int) y otro valor (b límite superior) de tipo Entero (Int).


## Creacion de funcion para calcular el margen de error

El método no suele ser muy preciso en casos de que la función matemática presente muchas oscilaciones rápidas o discontinuidades, para ello, crearemos una función que calcule el margen de error de estas expresiones. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido.

Nuestra función `maergenEr` recibirá como parámetros `x` de tipo Real(Double) siendo el valor esperado de la aproximación y el valor `y` de tipo Real(Double) siendo el valor obtenido

```scala 3
def maergenErr(x: Double, y: Double) = Math.abs(x - y)
```

Y su invocación seria tal que: se enviaría el valor esperado por la integración y el valor obtenido de la función `integracion ` el cual se le asigno previamente a la variable inmutable `aproximacion`  
```scala 3
val err = maergenErr(7.33, aproximacion)
```

## Invocación de la función

```scala 3
val aproximacion = integracion(fx,3,5)
```

`integracion(fx,3,5)` Aquí llamaremos a la función integracion y le enviaremos como parámetros una expresión matemática `fx` y 2 valores de tipo Entero (Int) que serán los valores de a y b que son los valores de los límites de la integral definida los cuales nos ayudarán a obtener el resultado de la aproximación 
