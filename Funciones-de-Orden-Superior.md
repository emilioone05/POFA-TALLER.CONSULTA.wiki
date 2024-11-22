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
## 1. Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:
```scala
   def metodoIntegracion(funcion: Double=> Double, a: Double, b: Double): Double ={
     val x = (a + b) / 2
     (b - a) * ((funcion(a) + 4 * funcion(x) + funcion(b)) / 6)
    }
```
1. El tipo de dato que devolverá la función integracion ```:Double = ```
2. ¿Cuáles son los parámetros que recibe la función?    ```(funcion: Double=> Double, a: Double, b: Double)```
## 2. Calcula el error que se presenta en cada aproximación, se lo obtiene asi:
                                        |ValorEsperado - Valor Obtenido|
### Osea de la siguiente forma: 
```scala
   def calcuError(esp: Double, obt: Double): Double= math.abs(esp-obt)
```
## 3. Aproxima el valor de las siguientes integrales definidas usando la función integracion creada en el paso 1.
### Ecuación 1.
```math
  I = \int_3^5 (-x^2 + 8x - 12) \, dx \approx 7.33 
```
* Limites: a = 3; b = 5
* Valor Obtenido: 7.33
* Valor Esperado: 7.33
* Margen de error: 0.00

### Ecuación 2. 
```math
  I = \int_0^2 3x^2 \, dx \approx 8
```
* Limites: a = 0; b = 2
* Valor Obtenido: 8.0
* Valor Esperado: 8
* Margen de error: 0.00

### Ecuación 3. 
```math
  I = \int_{-1}^1 (x + 2x^2 - x^3 + 5x^4) \, dx \approx 3.333 
```
* Limites: a = -1; b = 1
* Valor Obtenido: 4.666666
* Valor Esperado: 3.3333
* Margen de error: 1.3333

### Ecuación 4.
```math 
  I = \int_1^2 \frac{2x + 1}{x^2 + x} \, dx \approx 1.09861 
```
* Limites: a = 1; b = 2
* Valor Obtenido: 1.09999
* Valor Esperado: 1.09861
* Margen de error: 0.001389

### Ecuación 5.
```math 
  I = \int_0^1 e^x \, dx \approx 1.71828 
```
* Limites: a = 0; b = 1
* Valor Obtenido: 1.71886
* Valor Esperado: 1.71828
* Margen de error: 0.000581

### Ecuación 6.
```math 
  I = \int_2^3 \frac{1}{\sqrt{x - 1}} \, dx \approx 0.828427 
```
* Limites: a = 2; b = 3
* Valor Obtenido: 0.828848
* Valor Esperado: 0.828427
* Margen de error: 0.00042185
### Ecuación 7.
```math  
  I = \int_0^1 \frac{1}{1 + x^2} \, dx \approx 0.785398 
```
* Limites: a = 0; b = 1
* Valor Obtenido: 0.7833333333
* Valor Esperado: 0.785398
* Margen de error: 0.002064666666

# Scala
```scala
//Se definen las funciones de cada una de las ecuaciones que se nos fueron dadas
def f1(x: Double): Double = -math.pow(x, 2)+8*x-12
def f2(x: Double): Double = 3*math.pow(x, 2)
def f3(x: Double): Double = (x + 2*math.pow(x, 2)-math.pow(x, 3)+5*math.pow(x, 4))
def f4(x: Double): Double =(2*x+1)/(math.pow(x, 2)+x)
def f5(x: Double): Double = math.exp(x)
def f6(x: Double): Double = 1/ math.sqrt(x - 1)
def f7(x: Double): Double = 1/(1+ math.pow(x, 2))

//Se define la funcion principal que va a actuar con todas las demas funciones, entrando como parametro principal y sus intervalos
def metodoIntegracion(funcion: Double=> Double, a: Double, b: Double): Double ={
  val x = (a + b) / 2
  (b - a) * ((funcion(a) + 4 * funcion(x) + funcion(b)) / 6)
}

//Se hacen sus pruebas de escritorio respectivas
metodoIntegracion(f1, 3, 5)
metodoIntegracion(f2, 0, 2)
metodoIntegracion(f3, -1, 1)
metodoIntegracion(f4, 1, 2)
metodoIntegracion(f5, 0, 1)
metodoIntegracion(f6, 2, 3)
metodoIntegracion(f7, 0, 1)

//Se define la funcion para obtener el margen de error
def calcuError(esp: Double, obt: Double): Double= math.abs(esp-obt)

calcuError(7.33, metodoIntegracion(f1, 3, 5))
calcuError(8.0, metodoIntegracion(f2, 0, 2))
calcuError(3.333, metodoIntegracion(f3, -1, 1))
calcuError(1.09861, metodoIntegracion(f4, 1, 2))
calcuError(1.71828, metodoIntegracion(f5, 0, 1))
calcuError(0.828427, metodoIntegracion(f6, 2, 3))
calcuError(0.785398, metodoIntegracion(f7, 0, 1))

```