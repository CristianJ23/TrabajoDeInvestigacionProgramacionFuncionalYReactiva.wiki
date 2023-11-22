# Programación Funcional y Reactiva
## Trabajo de consulta
## Higher Order Functions
### Simpson 1/3
Este método consiste en la aproximación del cálculo del área plana bajo una curva utilizando
trapecios curvilíneos a partir una interpolación con una función cuadrática:
Esta aproximación es denominada “simple” debido a que utiliza tan solo un polinomio.

![Screenshot from 2023-11-21 20-07-35](https://github.com/CristianJ23/TrabajoDeInvestigacionProgramacionFuncionalYReactiva/assets/116311718/8deacb91-d394-4138-b2a3-4761e321cf13)


En la funcion:
f(x) es llamado el integrand

a = es el límite inferior de integración

b = es el límite superior de integración

La principal ventaja de la regla de Simpson 1/3 es que proporciona una mayor precisión para el cálculo de la integral en comparación con otras técnicas de integración numérica más simples, como la regla del punto medio o la regla del trapecio. Esta regla es especialmente útil cuando se requiere obtener una aproximación más precisa de la integral o cuando la función a integrar presenta curvaturas pronunciadas.

![Screenshot from 2023-11-21 20-19-18](https://github.com/CristianJ23/TrabajoDeInvestigacionProgramacionFuncionalYReactiva/assets/116311718/87f6faf4-97f3-4479-8d9c-d559d093ac9d)


Actividad:
1. Crear una función con nombre (integracion) que use el método de Simpson para
calcular el valor aproximado de cualquier función f (x). Se recomienda analizar lo
siguiente:
1. El tipo de dato que devolverá la función integracion
2. ¿Cuáles son los parámetros que recibe la función?


![Screenshot from 2023-11-21 20-21-40](https://github.com/CristianJ23/TrabajoDeInvestigacionProgramacionFuncionalYReactiva/assets/116311718/60eced55-2959-41b8-803e-50a0ad17b898)

1. El tipo de dato que devolverá la función integracion
La funcion integracion devolvera un tipo de dato Double.

2. ¿Cuáles son los parámetros que recibe la función?
recibira: 
a de tipo Double
b de tipo Double
una funcion que recibe un Double y devuelve un Double

## Explicacion del codigo

```scala
def media(a: Double, b: Double): Double = (a + b) / 2

def Integracion(a: Double, b: Double, fun: Double => Double): Double = ((b - a) /6) * (fun(a) + 4*(fun(media(a, b))) + fun(b))
``` 


3. Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:
![Screenshot from 2023-11-21 20-27-43](https://github.com/CristianJ23/TrabajoDeInvestigacionProgramacionFuncionalYReactiva/assets/116311718/ae84b8e2-b333-4dd7-9d01-6fc128302919)

```scala
def error(valorEsperado: Double, valorObtenido: Double): Double = valorEsperado - valorObtenido
``` 

Referencias:

https://www.freecodecamp.org/espanol/news/la-regla-de-simpson-la-formula-y-como-funciona/

http://www3.fi.mdp.edu.ar/metodos/apuntes/simpson.pdf

https://www.youtube.com/watch?v=_t-E6QGs4Mo&t=474s

https://www.youtube.com/watch?v=j7-JRrGi-Lw&t=2s

