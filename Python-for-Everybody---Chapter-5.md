# Functions
Em Python, uma função é algum código reutilizável que recebe argumentos como entrada, faz alguns cálculos e retorna um resultado ou resultados. Definimos uma função usando a palavra reservada def, chamamos/invocamos a função usando o nome da função, parênteses e argumentos em uma expressão.

## Why functions?
Pode não estar claro por que vale a pena dividir um programa em funções. Existem vários motivos:

* A criação de uma nova função oferece a oportunidade de nomear um grupo de instruções, o que torna seu programa mais fácil de ler, entender e depurar.

* As funções podem tornar um programa menor eliminando o código repetitivo. Mais tarde, se você fizer uma alteração, basta fazê-la em um só lugar.

* Dividir um programa longo em funções permite depurar as partes uma de cada vez e depois montá-las em um todo funcional.

Funções bem projetadas geralmente são úteis para muitos programas. Depois de escrever e depurar um, você pode reutilizá-lo.


## Function calls
Uma chamada de função é uma expressão que passa controle e argumentos (se houver) para uma função e tem a forma: expressão (expressão-listapt) onde expressão é um nome de função ou avalia um endereço de função e lista de expressões é uma lista de expressões, podemos pensar nelas como um adjetivo que vai caraterizar alguma parte da função e nos retornar um valor. Já vimos um exemplo dessa "function call":

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227225720-fe99ed07-a4d5-4156-92a4-3249e1c2859d.png)

Neste caso ela retornar o tipo da declaração, neste exemplo ele retornar que o número "32" é um "int".


## Built-in functions
Python criou um grande número de argumentos para trabalharmos com funções sem ter que fornecer a definição da mesma. Há várias opções mas como utilizar como exemplo o `max` e o `min`, eles fornecem os maiores e menores valores de uma função, respectivamente:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227228216-a9d135ee-c042-457c-abd9-ee19ce01895e.png)

A função `max` nos diz o maior caractere da string (neste caso a letra "w") e a função `min` o menor caractere (neste caso o " " [espaço]). Outra função interna é o `len` que nos mostra quantos iten´s há em uma declaração, vamos ver como ele funciona em um string:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227229102-65ebbb5c-bfb9-4c82-bcc3-d834791ae73b.png)

Neste caso ele retorna o número de caracteres nessa string.

Lembrando que essas funções internas não são limitadas para strings, podemos utiliza-las em qualquer declaração e valores. Uma dica é evitar usar variáveis com os nomes dessas built-in para evitar problemas no seu código.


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


## Adding new functions
Até agora utilizamos funções que já são nativas do Python, mas nós também podemos criar nossas próprias funções, a definição da função específica o nome desta nova função e da sequência das declarações que serão executadas quando está função for chamada. Vejamos este exempo:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227246712-76b58444-2da9-4a85-ad9c-7b358dc3e09b.png)

O `def` é a palavra-chave para indicar que o código a seguir é uma função, neste exemplo o nome da função é `print_lyrics`. As regras para a nomenclatura de funções é a mesma de variáveis: letras, números e alguns caracteres especiais são permitidos mas o primeiro caractere não pode ser um número assim como evitar nomes de váriaveis e funções serem as mesmas.

Os parênteses vazios após o nome indicam que esta função não aceita nenhum argumento. Posteriormente, construiremos funções que recebem argumentos como entrada. A primeira linha da função é chamada de "header" (cabeçalho) e o restante é chamado de "body" (corpo), sendo que o "header" precisa terminar com ":" e o "body" precisa ser identado.

A sintaxe para chamar a nova função é a mesma das funções internas:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227249993-7c1c8ce8-853b-40cb-bae3-98f464a8628e.png)

Assim que a função for definida, você consegue utilizar ela dentro de outra função, por exemplo, criamos a função `repeat_lyrics`:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227250443-1e92c9b3-b6ca-49bf-9f1e-661004ccf440.png)

E então chamar `repeat_lyrics`:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227250510-37bf79a3-be43-45ee-878b-707583620186.png)


## Definitions and uses
As definições de função são executadas como outras instruções, mas o efeito é criar objetos de função. As instruções dentro da função não são executadas até que a função seja chamada e a definição da função não gere nenhuma saída.

Como você pode esperar, você precisa criar uma função antes de executá-la. Em outras palavras, a definição da função deve ser executada antes da primeira chamada.


## Flow of execution
Para garantir que a função esteja definida antes de sua execução, você precisa saber como a ordem das declarações são executadas, chamamos isso de "flow of execution". A execução sempre começa com a primeira declaração do código, essas declarações são executadas uma por vez, de cima para baixo.

Quando uma função é chamada, é como se o fluxo da execução do programa tomasse um desvio, ao invés de passar para a próxima declaração, o fluxo "pula" do "corpo" do código para a função chamada e executa todas as declarações da função e após executada, ela volta de onde havia parado.

Para simples agora até que você lembra que uma função pode chamar outra e então enquanto ele executa ela, a função pode estar chamando outra função que assim por diante pode vincular mais outra função e etc. Por sorte o Python é bom em se manter nos trilhos e saber onde ele está exatamente.

**Então qual a lição que pegamos disso? Quando você lê um programa, nem sempre quer ler de cima para baixo. Às vezes faz mais sentido se você seguir o fluxo de execução.**


## Parameters and arguments
Parâmetros para funções são referências à objetos que são passados por valor. Quando se passa uma variável a uma função, o python passa a referência ao objeto ao qual a variável se refere (o valor), e não a variável propriamente dita. Se o valor é imutável, a função não modifica a variável chamada.

Alguns funções internas precisam de argumentos para funcionarem, por exemplo o `math.sin` você precisa inserir um número como argumento. Certas funções requerem mais argumentos que outras, um exemplo é o `math.pow`:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227271210-cfe242d6-1a92-440c-b6e8-ae88c314d2b5.png)

Essa função atribui o argumento para o parametro chamado `bruce`. Quando a função é chamada, ela executa o `print` do valor do parametro (sejá lá qual o seu valor) duas vezes. Essa função funciona com qualquer valor:

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227272579-148d44e6-6ce5-4699-8177-2764153df1d9.png)


## Fruitful functions and void functions
Algumas das funções que estamos usando, como as funções matemáticas, geram resultados; por falta de um nome melhor, eu as chamo de **funções frutíferas**. Outras funções, como `print_twice`, executam uma ação, mas não retornam um valor. Elas são chamadas de **funções vazias**.

Quando você chama uma função frutífera, quase sempre deseja fazer algo com o resultado; por exemplo, você pode atribuí-lo a uma variável ou usá-lo como parte de uma expressão:

![image](https://user-images.githubusercontent.com/71404035/227273082-93314a2d-3dfd-4b30-b800-1f258f2f627c.png)

**Mas em um script, se você chamar uma função frutífera e não armazenar o resultado da função em uma variável, o valor de retorno desaparece na névoa!**

As funções void podem exibir algo na tela ou ter algum outro efeito, mas não têm um valor de retorno. Se você tentar atribuir o resultado a uma variável, obterá um valor especial chamado `None`.

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227273771-16f4a35c-fd71-4a91-9862-4850e1f602d9.png)

O valor None não é o mesmo que a string “None”. É um valor especial que tem seu próprio tipo:

![image](https://user-images.githubusercontent.com/71404035/227273940-23656192-a253-476a-8ba4-6e35ecdf1ea5.png)

Para retornar um resultado de uma função, usamos a instrução `return` em nossa função. Por exemplo, poderíamos criar uma função muito simples chamada addtwo que soma dois números e retorna um resultado.

**Ex:**

![image](https://user-images.githubusercontent.com/71404035/227274074-b4636ccd-6543-4f3b-9bf6-1d538d5de818.png)

Quando esse script for executado, a instrução `print` imprimirá “8” porque a função `addtwo` foi chamada com 3 e 5 como argumentos. Dentro da função, os parâmetros `a` e `b` eram 3 e 5 respectivamente. A função calculou a soma dos dois números e a colocou na variável de função local chamada `added`. Em seguida, ele usou a instrução `return` para enviar o valor calculado de volta ao código de chamada como o resultado da função, que foi atribuído à variável `x` e impresso.









