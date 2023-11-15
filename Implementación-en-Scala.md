# Documentación del Programa 

Utilizando los conceptos expuestos anteriormente a continuación se va a implementar un algoritmo con el paradigma de programación funcional, en el lenguaje de programación Scala 3, que nos ayudara a resolver problemas de este tipo.

## Creación de Función 

Se crea una función con nombre `integracion` que use el método de Simpson para
calcular el valor aproximado de cualquier función.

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
Como podemos observar, la función `integracion` recibe como parámetro una `función lambda` que recibe un Real(Double) y retorna un valor de tipo Real(Double)
