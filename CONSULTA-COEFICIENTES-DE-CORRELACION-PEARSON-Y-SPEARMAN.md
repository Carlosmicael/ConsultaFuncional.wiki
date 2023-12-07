# Programación Funcional y Reactiva 
## PEARSON Y SPEARMAN
## ¿QUE SON LOS COEFICIENTES DE RELACION?
Los coeficientes de correlación son estadísticas que cuantifican la relación entre dos variables. En otras palabras, miden la fuerza y la dirección de la asociación entre dos conjuntos de datos.

![](https://datatab.es/assets/tutorial/spearman/Coeficiente_de_correlaci%C3%B3n_de_rango.png)


## COEFICIENTES DE RELACION PEARSON Y SPEARMAN

**Coeficiente de Correlación de Pearson (r):**
Este coeficiente mide la relación lineal entre dos variables continuas. Puede tener valores entre -1 y 1, donde:
* 1 indica una correlación positiva perfecta (ambas variables aumentan juntas).
* -1 indica una correlación negativa perfecta (una variable aumenta mientras que la otra disminuye).
* 0 indica que no hay correlación lineal.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/34/Correlation_coefficient.png/640px-Correlation_coefficient.png)

## FORMULA MATEMATICA:

![formulaPerson](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/4334137c-73e2-460a-b8bc-fcfa76334294)

**Ejemplo de como Aplicar La Formula:**

1.Verificar nuestros datos Tenemos:

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/f0110ab8-2bb4-4b71-8bcb-ff690dc88e26)

2.Calcular N cuantos datos Tenemos en Este caso **N=3**

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/067b6acd-3ef8-4961-ab6e-1f3ffa0131bb)

3.Calcular las sumatorias de X,Y que son las sumas de los valores en los conjuntos:

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/45ecedda-bad9-41b5-9085-f2de49d82cb2)

4.Calculamos la Suma de los Productos de X,Y:

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/558a3dd9-f98e-499c-a171-d6cf18ece74d)

5.Calcular la suma de los cuadrados de los valores en X,Y:

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/c18487bb-17cd-4cb2-8d6b-792d1b320bde)

6.Sustituimos los valores Obtenidos en la **FORMULA:**

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/8e26571e-20ad-4087-bf71-a59f79e3512c)

7.Calculamos Los Valores=>

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/96f410ec-3c13-44c9-83e4-b100efd8467f)

**RESPUESTA:**

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/c29a0c76-bd17-4995-965b-e3516bbd8da4)

## FORMULA EN CODIGO SCALA:

```scala
val listaX:List[Double]=List(22,12,33)
val listaY:List[Double]=List(44,22,34)
def person(listx: List[Double], listy: List[Double]): Double = {
  val longitud_X: Int = listx.length
  val longitud_Y: Int = listy.length
  val mediaX: Double = listx.sum
  val mediaY: Double = listy.sum
  val aMultiplicacion: Double = listx.zip(listy).map { case (mul_X, mult_Y) => mul_X * mult_Y }.sum
  val cuadradoX: Double = listx.map(x => x * x).sum
  val cuadradoY: Double = listy.map(y => y * y).sum
  val formulaSustitucion_N:Double=(longitud_X*aMultiplicacion)-(mediaX*mediaY)
  val formulaSustitucion_D_I:Double=(longitud_X*cuadradoX)-(Math.pow(mediaX,2))
  val formulaSusticuion_D_D:Double=(longitud_X*cuadradoY)-(Math.pow(mediaY,2))
  val formulaSustitucion_D_Raiz:Double=math.sqrt(formulaSustitucion_D_I*formulaSusticuion_D_D)
  val total:Double=formulaSustitucion_N/formulaSustitucion_D_Raiz
  total
}
```

## EXPLICACION DEL CODIGO:

1:Las Primeras lineas de codigo los val lo que hacen es obtener la longitud de las listas X,Y=>

```scala
  val longitud_X: Int = listx.length
  val longitud_Y: Int = listy.length
```

2:Una vez obtenido la longitud calculamos la media de X,Y que son la sumatoria de todos los elementos que hay en la lista X y de igual forma en la lista Y=>

```scala
    val mediaX: Double = listx.sum
    val mediaY: Double = listy.sum
```

3:Multiplicamos cada elemento de la lista X con la lista Y para poder sumar todos los resultados de cada multiplicacion para ello en scala nos ayudamos de una funcion llamada zip que combina ambas listas (X,Y) para poder obtener una tupla y poder mapear esa lista ,como map solo recibe un solo Argumento se utiliza el Case para trabajar con la lista que tiene X,Y y multiplicar ambas listas y al final con el sum sumamos los resultados obtenidos =>

```scala
    val aMultiplicacion: Double = listx.zip(listy).map { case (mul_X, mult_Y) => mul_X * mult_Y }.sum
```

4:Haora obtenemos el cuadrado de cada elemento de la lista y sumamos todos sus resultados elevados al cuadrado de igual forma con la lista Y=>

```scala
     val cuadradoX: Double = listx.map(x => x * x).sum
     val cuadradoY: Double = listy.map(y => y * y).sum
```

5:Haora solo sustituimos en la formula para ello comenzamos con el numerador que es la multiplicacion de la longitud en este caso de x por la multiplicacion de ambas listas y la suma de ellas y la resta de media X y media Y que solo eran las sumas de los elementos de la lista=>

```scala
     val formulaSustitucion_N:Double=(longitud_X*aMultiplicacion)-(mediaX*mediaY)
```

6:En el ultimo Paso trabajamos en el denominador que es la multiplicacion de la longitud de x otra vez por el cuadrado de que era (elevar la lista al cuadrado y sumar todos los resultados) y menos y menos la media de X elevado al cuadrado y de igual forma con Y todo el proceso realizado por X y despues sacamos la Raiz cuadrado de la multiplicacion del Proceso de x y del proceso de Y=>

```scala
    val formulaSustitucion_D_I:Double=(longitud_X*cuadradoX)-(Math.pow(mediaX,2))
    val formulaSusticuion_D_D:Double=(longitud_X*cuadradoY)-(Math.pow(mediaY,2))
    val formulaSustitucion_D_Raiz:Double=math.sqrt(formulaSustitucion_D_I*formulaSusticuion_D_D)
    val total:Double=formulaSustitucion_N/formulaSustitucion_D_Raiz
    total
```


## LA SOLUCION FINAL SERIA=>

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/bf7e3d38-0905-4e43-a0f5-2bf514d5ac26)

IGUAL AL EJEMPLO APLICADO:

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/49d9b48a-6616-4bf4-aad2-a228cc1d8b59)


**Coeficiente de Correlación de Spearman (S):**
es una medida estadística que evalúa la relación monotónica (no necesariamente lineal) entre dos variables. Que varía entre -1 y 1.
*  Un valor de 1 indica una relación monotónica positiva 
* -1 indica una relación monotónica negativa
*  0 indica la ausencia de una relación monotónica.

![](https://www.questionpro.com/blog/wp-content/uploads/2019/02/1-1.jpg)

## FORMULA MATEMATICA:

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/3c661d1c-8038-4086-8310-7289e04ec1cc)

**Ejemplo de como Aplicar La Formula:**

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/f7236623-49be-4535-bc6e-87cdac61ed05)

1:Verificamos los datos que tenemos en X,Y en este caso Tenemos 3 datos tanto en (X,Y) por lo tanto nuestro N=3

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/7573e53c-e36f-4922-a330-de4d9c37d918)

2:Ordenamos los datos para Asignar los Rangos una vez ordenados restamos ambos datos ejemplo aquí los rangos son 1,2,3 en X,Y en si seria (1-1,2-2,3-3) me quedaría una Lista de (0,0,0)

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/7e90977a-55b6-4369-998b-10c82da35b10)

3:Sumamos todos los resultados de la diferencia de los Rangos en este caso (0+0+0)

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/d2fce77a-029d-4db3-b946-7545af6d56d0)

4:una vez Echo esto aplicamos la formula

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/42f9c024-b27f-4a42-8fa8-142301cff53b)

5:La respuesta seria 1 que quiere decir una relación monotónica positiva=>

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/1214ebb9-c73c-46a1-9ada-53f8b812e6bc)

## FORMULA EN CODIGO SCALA:

```scala
 val listaX:List[Double]=List(22,34,44)
 val listaY:List[Double]=List(12,34,66)
 def sperman(listx: List[Double], listy: List[Double]):Double= {
  val rangoX: Int = listx.length
  val rangoY: Int = listy.length
  val rangolistax: Range = 1 to rangoX
  val rangolistay: Range = 1 to rangoY
  val listaFinal_X: List[Int] = rangolistax.toList
  val listaFinal_Y: List[Int] = rangolistay.toList
  val listaRestaTotal_X_Y: Int = listaFinal_X.zip(listaFinal_Y).map { case (restax, restay) => restax - restay }.sum
  val formulaGeneralPara_X: Double = 1 - (6 * listaRestaTotal_X_Y / rangoX * (Math.pow(rangoX, 2) - 1))
  formulaGeneralPara_X
}
```

## EXPLICACION DEL CODIGO:

1:Al igual que en la formula de person obtenemos la longitud para la misma aplicación pero en este caso lo necesitamos también para Asignar el rango correspondiente:

```scala
    val rangoX: Int = listx.length
    val rangoY: Int = listy.length
```

2:Asignamos el rango a cada lista para ello creamos dos valores de tipo rango declarándolos hasta el valor de la longitud:

```scala
    val rangolistax: Range = 1 to rangoX
    val rangolistay: Range = 1 to rangoY
```

3:Creamos 2 listas X,Y partiendo de los rangos creados en este caso utilizamos Tolist que es un declaración para convertir el rango en lista de enteros:

```scala
    val listaFinal_X: List[Int] = rangolistax.toList
    val listaFinal_Y: List[Int] = rangolistay.toList
```

4:Al igual que en la funcion person nos ayudamos de la funcion ZIP para combinar ambas listas y poder restar los elementos de la lista X con los elementos de la lista Y con el map Y el Case para mandar un solo Argumento en el map luego de eso sumamos todas las restas con el .Sum =>

```scala
    val listaRestaTotal_X_Y: Int = listaFinal_X.zip(listaFinal_Y).map { case (restax, restay) => restax - restay }.sum
```

5:Aqui solo aplicamos la formula Directamente nos ayudamos de la longitud de en este caso la lista X que es RangoX y la lista total de la restas y la suma que hicimos en el paso anterior =>

```scala
    val formulaGeneralPara_X: Double = 1 - (6 * listaRestaTotal_X_Y / rangoX * (Math.pow(rangoX, 2) - 1))
    formulaGeneralPara_X
```

## LA SOLUCION FINAL SERIA=>

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/edfb503c-f3ae-4399-9114-114caf1cbffa)

IGUAL AL EJEMPLO APLICADO:

![image](https://github.com/Carlosmicael/ConsultaFuncional/assets/116389799/fa173b2f-29e5-4714-abb4-47ea1a323894)

