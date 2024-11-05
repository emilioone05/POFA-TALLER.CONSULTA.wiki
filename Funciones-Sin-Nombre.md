# Funciones Anonimas
Una función anónima es una función que no tiene un nombre asociado. Se utiliza para definir comportamientos que pueden pasarse como argumentos a otras funciones o ejecutarse en el lugar, sin tener que definir una función con un nombre explícito. Son especialmente útiles para operaciones simples o de corta duración, como funciones de orden superior, donde se requiere una función como parámetro.
##  Definición
    FUNCION ANONIMA: Carlcular el maximo entre dos numeros

    val max = (Int, Int) => Int = (x: Int, y: Int) => {
        if (x > y) x
        else y
    }

    println(max(5, 8)) 
    _Su salida va a ser evidentemente 8._

# Funciones Lambda
Una función lambda es una función anónima que se define en una sola línea de código. Esto significa que no tiene un nombre explícito y se define dentro de la expresión donde se usa. Las funciones lambda son útiles para crear funciones pequeñas y simples que no necesitan un nombre explícito.
## Definición
    FUNCION Lambda: Carlcular el maximo entre dos números

    val max = (x: Int, y: Int) => {
        if (x > y) x
        else y
    }

    println(max(5, 8)) 
    _Su salida va a seguir siendo evidentemente 8._
# Comparación entre Anonima y Lamda
Los términos función anónima y lambda se usan indistintamente, ya que ambos representan funciones sin nombre definidas usando la sintaxis `(parámetro) => expresión`. Técnicamente, una función anónima es cualquier función definida sin un identificador explícito y "lambda" es una forma especial de escribir funciones anónimas con sintaxis simplificada. Una lambda es simplemente una función anónima expresada en una sola línea o con una estructura compacta, y ambas se utilizan para asignar el comportamiento de una función a variables o pasar funciones como argumentos sin la necesidad de definiciones o nombres formales.
# Comparación entre Anonima y Con Nombre
Una función con nombre es una función definida con un identificador, utilizando la sintaxis estándar `def "el nombre asignado a la funcion"("parametros"): Tipo = {cuerpo }`. Esto permite reutilizarlos y hacer referencia a ellos en diferentes partes del código. Por otro lado, las funciones anónimas no tienen identificador y se definen directamente usando la sintaxis `(parametros) => cuerpo`.
# Conversion de Funcion Con Nombre a Anonima
    Funcion Con Nombre Inicial
    def f(n: Int) = (1 to n).product

    Funcion Anonima
    val f = (n: Int) => (1 to n).product

    Funcion Lambda
    val f = (1 to _).product
# Bibliografia
    Odersky, M., Spoon, L., & Venners, B. (2016). Programming in Scala (3rd ed.). Artima Press.
    Scala Documentation. (n.d.). Functions. Scala Documentation. https://docs.scala-lang.org/
    Twitter. (n.d.). Scala School. https://twitter.github.io/scala_school/