# Simpson 1/3
El método de integración numérica conocido como Simpson 1/3 resulta valioso cuando no se puede determinar la integral de manera analítica. Este enfoque se fundamenta en aproximar la función mediante un polinomio de segundo grado y se define de la siguiente manera:
```math
\int_a^b f(x) \, dx \approx (b-a) \frac{f(a) + 4f\left(\bar{x}\right) + f(b)}{6}
```
```math
\bar{x} = \frac{a+b}{2}
```
La aproximación específica es:
```math
I = \int_3^5 (-x^2 + 8x - 12) \, dx \approx 7.33
```
# Utilizando los conceptos expuestos anteriormente debe:
### 1. Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:
```scala
   def metodoIntegracion(funcion: Double=> Double, a: Double, b: Double): Double ={
     val x = (a + b) / 2
     (b - a) * ((funcion(a) + 4 * funcion(x) + funcion(b)) / 6)
    }
```
1. El tipo de dato que devolverá la función integracion ```scala :Double = ```
2. ¿Cuáles son los parámetros que recibe la función?
### 2. Aproxima el valor de las siguientes integrales definidas usando la función integracion creada en el paso 1.

1. Dividir el intervalo en partes iguales:
     El número de subintervalos, n, osea en este caso 2 debe ser \textbf{par}.
     Calcular el tamaño del subintervalo: 
```math
   h = \frac{b-a}{n}.
```


2. Evaluar la función:
     Calcular $f(x)$ en los extremos del intervalo ($x_0$ y $x_n$).
     Evaluar $f(x)$ en los puntos intermedios $x_1, x_2, \dots, x_{n-1}$.


3. Aplicar la fórmula:
     Separar los términos correspondientes a los índices pares e impares.
     Multiplicar los términos impares por 4 y los pares (excepto extremos) por 2.
     Sustituir los valores en la fórmula general.

4. Suma final:
Combinar los valores ponderados, multiplicar por $\frac{h}{3}$, y sumar para obtener la aproximación de la integral.
