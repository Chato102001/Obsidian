Las tuplas son una estructuras de datos ==inmutables==, es decir, no puede ser modificada una vez creada. La tuplas se definen usando paréntesis ==**"()"**==  y contienen elementos separados por comas, que pueden ser de diferentes tipos de datos(strings, enteros, flotantes, booleanos y otras tuplas). Su inmutabilidad las hace ideales para almacenar datos que deben permanecer intactos a lo largo del programa, como coordenadas o configuraciones.
				    #string   #int #bool
	Ejemplo:   datos = ("localhost", 3306,  True)

# ¿Para que se usan las tuplas?

- **Garantizar la integridad de los datos:** Son perfectas para datos que no deben ser modificados accidentalmente. 
- **Devolver múltiples valores de una función:** Una función puede devolver varios resultados encapsulados en una tupla. 
- **Representar registros:** Se utilizan para agrupar datos relacionados y estructurados, como los datos de una persona (nombre, edad, año de nacimiento).

### *Nota: Es recomendable que las tuplas almacenen un solo tipo de dato, es decir, se puede crear una tupla de enteros, una tuplas de strings, etc.*

## [Crear tupla Python](https://ellibrodepython.com/tuplas-python) 

Las tuplas en Python o `tuples` son muy similares a las listas, pero con dos diferencias. Son **inmutables**, lo que significa que no pueden ser modificadas una vez declaradas, y en vez de inicializarse con corchetes se hace con `()`. Dependiendo de lo que queramos hacer, **las tuplas pueden ser más rápidas**.

```
tupla = (1, 2, 3)
print(tupla) #(1, 2, 3)
```

También pueden declararse sin `()`, separando por `,` todos sus elementos.

```
tupla = 1, 2, 3
print(type(tupla)) #<class 'tuple'>
print(tupla)       #(1, 2, 3)
```

## Desempaquetado de Tuplas

Las tuplas también se rigen por la regla de los índices, es decir, cada elemento tiene un índice según su posicionamiento. Para aplicar un desempaquetado de tuplas debemos crear las mismas cantidad de variables para poder almacenarlas allí. Por ejemplo:

          0        1        2      3  ---> Como se lee
         -4       -3       -2     -1  ---> Lectura en números negativos.
courses = ["Python", "Django", "Flask", "Ruby"]

var1 = courses[0]      \
var2 = courses[1]        \
var3 = courses[2]        /    >>>> No es código pythonico, pero funciona.
var4 = courses[3]      /

Lo ideal sería: ==***var1, var2, var3, var4 = "Python", "Django", "Flask", "Ruby"***==
al momento de imprimir en pantalla ya la tupla se encontrará desempaquetada.

Para saltar unos elementos de la tupla se puede hacer lo siguiente.

***var1,_ , var3, __ = courses*  ---> print(var1, var3)** : Al realizar print a esta línea de código **"Python"** saltará esos elementos que tienen el carácter "_ "  .

Para agrupar los elementos sería:

**==var1, var2, *variable = courses==**

# **Funciones Zip**

Esta función nos permite trabajar con diferentes colecciones, de tal forma que, se pueda tomar dichas colecciones y a partir de ellas formar tuplas.


