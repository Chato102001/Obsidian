Las listas son colecciones que nos permiten almacenar diferentes tipos de datos. Las listas en Python se representan con los corchetes **"[]"** , separando los objetos mediante comas. y trabajar las listas con un solo tipo de dato más no combinadas. Estas listas se le conocen como homogéneas. 
Ejemplo: 

courses = ["Python", "Django", "Flask", "Ruby"] ---> Una lista de 4 strings

- Indices: Es la posición en la que se encuentra un valor en una lista, [[03-Tuplas]] o [[05-Diccionarios]]. Cabe destacar que el primer valor parte de un índice cero. En la lista de "courses" se tienen 4 valores. Siendo "Python" el primer valor.

          0        1        2      3  ---> Como se lee
         -4       -3       -2     -1  ---> Lectura en números negativos.
courses = ["Python", "Django", "Flask", "Ruby"]

len(courses) --> Para saber la cantidad de objetos que tiene la lista

Para imprimir o saber el valor del índice se puede realizar de 2 formas.

1. print(courses[0]) --> Llamando directamente a la lista dentro de la función print e indicando el número del índice.
2. Almacenar el valor de la lista en una variable para posteriormente imprimir en pantalla, Ejemplo: var1 = courses[1] --> print(var1).

# Sub Listas

A partir de la listas podemos generar sublistas, para ello se implementará el método de slicing

Estas son las formas en las cuales podemos crear una nueva lista (sublistas) a partir de otra.

-   [:]Todos los elementos.
- [start:] Todos los elementos desde el índice establecido(start).
- [:end] Todos los elementos desde el índice cero hasta el índice establecido(end).
- [start:end] Todos los elementos de un rango de índices.
- [start:end:step] Todos los elementos de un rango de índices con saltos.

[start:end]  ---> Slicing
 [:]  ---> Shallow copy.
 [::-1] --> Invierte la lista, convirtiendo el último índice en el primero
 
            0      1       2      3
courses = ["Python", "Django", "Flask", "Ruby"] --> 5 strings

Se crea una variable para otorgarle el valor de la sublista y poder imprimirlo en pantalla.
Ejemplo: new_list = courses[:3] --->  Dentro de los corchetes se colocan el valor del índice de inicio hasta el índice seleccionado. Cabe destacar que el índice establecido (end) no es tomado en cuenta en la impresión para que aparezca en el print se le suma una posición más, es decir si el ultimo elemento es el índice 3 se le suma 1 para poder reflejarlo en el print

new_list = courses [:3] ---> new_list = courses[:4]

# Métodos de listas

- lista.append() ----> Adicionará un elemento nuevo al final de la lista, se utilizar la n cantidad de veces que sea necesaria.
- insert() ---> Nos permite insertar un nuevo elemento en la lista utilizando dos argumentos entre los paréntesis . Ejemplo: 
courses = ["Python", "Django", "Flask", "Ruby"] ---- 4 elementos
- courses.insert(0, "PHP") ---> el primer argumento es para indicar donde se almacenará el nuevo elemento y el segundo es el nombre del elemento. Al realizar el print(courses), nos arrojará lo siguiente.
>>> ["PHP", "Python", "Django", "Flask", "Ruby"] ---> El elemento PHP se encuentra en la lista en el índice 0.
- extend() ---> Nos sirve para extender la lista a partir de otra lista. Ejemplo:
courses = ["Python", "Django", "Flask", "Ruby"] 
new_list = ["Laravel", "HTML"] 2da lista

*nombre de la lista a extender + .extend(nombre de la 2da lista)*
- courses.extend(new_courses) ----> Con esto se incrementará la longitud de la lista courses

- index() --- > Para saber en que posición se encuentra el elemento indicado. Ej: print(courses.index("Python")) . La impresión nos devolverá en que indice se encuentra el valor.
- remove() --> Para retornar y remover elementos de la lista.
- pop() --> Nos retornará el ultimo fuera de la lista.
- clear() ---> Reseteará la lista.
- copy() ---> Para copiar la lista. Se guarda en una variable.
- reverse() ---> Nos devuelve la lista de manera inversa, el último elemento pasa a ser el primero de la lista. Este es el equivalente al [::-1]
- sort() ---> Modificará la lista para ordenarlo de manera ascendente.
- count() ---> Devuelve el numero de ocurrencias de un elemento en la lista.
# Matrices
[Matrices](https://rootstack.com/es/blog/introduccion-las-matrices-en-python-operaciones-basicas-y-aplicaciones) 
Las [**matrices en Python**](https://www.geeksforgeeks.org/python-matrix/) son estructuras de datos bidimensionales que almacenan elementos de un mismo tipo en filas y columnas. Se visualizan como tablas rectangulares donde cada elemento se identifica por sus coordenadas de fila y columna. Las matrices se pueden crear de diversas maneras, incluyendo:
- **Listas anidadas:** La forma más básica de crear una matriz en Python es mediante listas anidadas. Cada lista interna representa una fila de la matriz, y los elementos dentro de cada lista representan las columnas.

```python
matriz = [
    #0 #1 #2
	[1, 2, 3], #0
	[4, 5, 6], #1
    [7, 8, 9]  #2
]
```
 El ejemplo mostrado anteriormente es una matriz 3x3. Para acceder a un elemento debemos guiarnos de las coordenadas de los índices… Ejemplo: "elemento = matriz [Fila ]  [Columna ]" 
 