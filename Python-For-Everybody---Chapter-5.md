# Functions
Em Python, uma função é algum código reutilizável que recebe argumentos como entrada, faz alguns cálculos e retorna um resultado ou resultados. Definimos uma função usando a palavra reservada def, chamamos/invocamos a função usando o nome da função, parênteses e argumentos em uma expressão.


## Function calls
Uma chamada de função é uma expressão que passa controle e argumentos (se houver) para uma função e tem a forma: expressão (expressão-listapt) onde expressão é um nome de função ou avalia um endereço de função e lista de expressões é uma lista de expressões, podemos pensar nelas como um adjetivo que vai caraterizar alguma parte da função e nos retornar um valor. Já vimos um exemplo dessa "function call":

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227225720-fe99ed07-a4d5-4156-92a4-3249e1c2859d.png)

Neste caso ela retornar o tipo da declaração, neste exemplo ele retornar que o número "32" é um "int".


## Built-in functions
Python criou um grande número de argumentos para trabalharmos com funções sem ter que fornecer a definição da mesma. Há várias opções mas como utilizar como exemplo o `max` e o `min`, eles fornecem os maiores e menores valores de uma função, respectivamente:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227228216-a9d135ee-c042-457c-abd9-ee19ce01895e.png)

A função `max` nos diz o maior caractere da string (neste caso a letra "w") e a função `min` o menor caractere (neste caso o " " [espaço]). Outra "build-in" (função embutida) é o `len` que nos mostra quantos iten´s há em uma declaração, vamos ver como ele funciona em um string:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227229102-65ebbb5c-bfb9-4c82-bcc3-d834791ae73b.png)

Neste caso ele retorna o número de caracteres nessa string.

Lembrando que essas "built-in function" não são limitadas para strings, podemos utiliza-las em qualquer declaração e valores. Uma dica é evitar usar variáveis com os nomes dessas built-in para evitar problemas no seu código.


## Type conversion functions
Além de conseguirmos pegar informações de váriaveis, podemos também converte-las para outro tipo de valor, se for possível converter o valor de uma váriavel para outra classe. Por exemplo:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227230521-6606339b-8238-4e74-9922-aa9ac1e9d664.png)

O código tentou alterar o `"Hello"` para um `int`, mas vemos que o terminal retornou um erro pois não podemos alterar um `str` para um `int`. Entretanto o contrário pode ser feito:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227231237-929a4b18-33ae-4ae8-982d-af0debb202c0.png)


## Math functions
O Python possui um módulo de matemática que providencia a maior parte das funções matemáticas, mas antes temos que utilizar o:

 `import math`

Essa definição cria um módulo de objeto chamado "math". Se você tentar fazer um "print" dese módulo, o terminal irá retornar:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227231835-222ba746-44a2-4535-978c-b41427b5e4e3.png)

Esse módulo possui funções e variáveis já definidas, para acessar algumas delas basta especificar o nome do módulo e o nome da função separados por um "." (este formato é chamado de "dot notation"):

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227232783-2081a3de-aa39-41c5-a740-37f97b5d58f4.png)

O primeiro exemplo calcula o logaritmo de "base 10" da relação sinal-ruído. O módulo math também fornece uma função chamada `log` que calcula logaritmos "base e". O segundo exemplo encontra o **sin** (seno) de `radians`. O nome da variável é uma dica de que sin e as outras funções trigonométricas (**cos**, **tan**, etc.) aceitam argumentos em radianos.

**Caso queria ver mais opções acesse o link:** [https://docs.python.org/3/library/math.html](https://docs.python.org/3/library/math.html)


## Random numbers
Tornar um programa verdadeiramente não determinísticonão é tão fácil, mas existem maneiras de fazê-lo pelo menos parecer não determinístico. Uma delas é usar algoritmos que geram números pseudoaleatórios. Os números pseudoaleatórios não são verdadeiramente aleatórios porque são gerados por um cálculo determinístico, mas apenas olhando para os números é praticamente impossível distingui-los do aleatório.

O módulo `random` fornece funções que geram esses números pseudoaleatórios (chamarei eles de "aleatórios" a partir de agora). A função `random` retorna um número aleátorio de números do tipo `float`, vamos utilizar como exemplo um loop:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227237032-e07cdd85-89f9-43bb-90df-b00cb147b127.png)

O programa gera uma lista de 10 números aleátorios entre "0.0" e "0.9", ele não inclui o "1.0". Segue resultado:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227237326-2aa184ab-fb37-48b8-bab5-c9a0d0b0e27a.png)













