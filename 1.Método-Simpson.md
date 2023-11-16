# Descripción

El método de integración de Simpson 1/3 es una técnica numérica utilizada para aproximar el valor numérico de una integral definida. Este método implica la aproximación de una integral definida mediante la evaluación de la función en puntos específicos dentro del intervalo de integración.

La regla de Simpson 1/3 es particularmente efectiva para integrar funciones que son relativamente suaves y que pueden aproximarse bien por polinomios de segundo grado. La idea básica detrás del método es dividir el intervalo de integración en subintervalos pequeños y luego utilizar polinomios de segundo grado (parábolas) para aproximar la función en cada uno de estos subintervalos.

La regla de Simpson es la siguiente:

En ella,

* f(x) es llamado el integrando

* a = es el límite inferior de integración

* b = es el límite superior de integración 

Formula:

El método Simpson establece la siguiente formula: 

$$
\int_{a}^{b} f(x)dx ≅ (b - a) \cdot \frac{{f(a) + 4f(\overline{x}) + f(b)}}{6} 
$$

En donde:

$$
\ \overline{x} = \frac{a + b}{2} \
$$


Ejemplo: 

Un ejemplo de aproximación es el siguiente:

$$
\ I = \int_{3}^{5} (-x^2 + 8x - 12) dx ≅ 7.33 \
$$

