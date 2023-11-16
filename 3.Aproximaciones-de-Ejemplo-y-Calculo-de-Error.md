# Calculo de Aproximaciones 

A continuación se va a calcular el valor de las siguientes integrales definidas usando la función
`integracion` y la función `err` para calcular el margen de error de cada aproximación creadas previamente

```scala
def integracion(num:Double => Double, a: Int, b: Int): Double = 

  val x1 = (a + b) / 2
  ((b - a) * (num(a) + 4 * num(x1) + num(b)) / 6)

def maergenErr(x: Double, y: Double) = Math.abs(x - y)

```

1. $$I = \int_{3}^{5} (-x^2 + 8x - 12)dx ≅ 7.33$$

```scala
val fx = (x: Double) => - Math.pow(x, 2) + 8 * x - 12

val aproximacion = integracion(fx,3,5)

val err = maergenErr(7.33, aproximacion)

```
`resultado = 7.333333333333333`
`margen de error = 0.0033333333333329662`


2. $$I = \int_{0}^{2} 3x^2dx ≅ 8$$

```scala

val fx1 = (x : Double) => 3 * math.pow(x, 2)
val aproximacion1 = integracion(fx1,0,2)
val err1 = maergenErr(8, aproximacion)

```
`resultado = 8.0`
`margen de error = 0.666666666666667`

3. $$I = \int_{0}^{1} (-x + 2x^2 - x^3 + 5x^4)dx ≅ 3.333$$

```scala
val fx2 = (x: Double) =>  x + 2 * math.pow(x, 2) - math.pow(x, 3) + 5 * math.pow(x, 4)
val aproximacion2 = integracion(fx,-1,1)
val err2 = maergenErr(3.333, aproximacion)
```
`resultado = -24.666666666666668`
`margen de error = 4.000333333333333`

4. $$I = \int_{0}^{2} 2x^2 + 1dx ≅ 1.09861$$

```scala
val fx3 = (x: Double) =>  (2*x + 1) / math.pow(x,2) + x
val aproximacion3 = integracion(fx,1,2)
val err3 = maergenErr(1.09861, aproximacion)

```
`resultado = -4.166666666666667`
`margen de error = 6.234723333333333`

5. $$I = \int e^x dx ≅ 1.71828$$

```scala
val fx4 = (x: Double) => math.pow(math.E, x)
val aproximacion4 = integracion(fx,0,1)
val err4 = maergenErr(1.71828, aproximacion)

```
`resultado = -10.833333333333334`
`margen de error = 5.615053333333333`

6. $$I = \int \frac{1}{\sqrt{x - 1}} dx ≅ 0.828427$$

```scala
val fx5 = (x: Double) => 1 / math.sqrt(x-1)
val aproximacion5 = integracion(fx,2,3)
val err5 = maergenErr(0.828427, aproximacion)

```
`resultado = 0.5`
`margen de error = 6.504906333333333`

7. $$I = \int \frac{1}{1 + x^2} dx ≅ 0.785398$$

```scala
val fx6 = (x: Double) => 1 / 1 + math.pow(x,2)
val aproximacion6 = integracion(fx,0,1)
val err6 = maergenErr(0.785398, aproximacion)

```
`resultado = -10.833333333333334`
`margen de error = 6.547935333333333`
