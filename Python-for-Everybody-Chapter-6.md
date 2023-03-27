# Loops and Iterations

## Updating variables
Um padrão comum que é bastante utilizado em atribuição de definições é quando uma variável é atualizada, em outras palavras, um novo valor da váriavel irá depender do valor antigo.

![image](https://user-images.githubusercontent.com/71404035/227939755-bb25bd05-5395-4184-9b1c-936f7e4f6239.png)

A expressão acima significa que o valor de "x" é igual á o "valor atual de x" mais o valor "1", e assim o valor de "x" será atualizado. Para atualizar uma variável você precisa primeiramente criar uma:

![image](https://user-images.githubusercontent.com/71404035/227940003-a664d87a-60d0-47cf-89d4-d72e0e10bbc6.png)

Atualizar o valor de uma variável adicionando o valor "1" é chamado de "increment" e a atualização de subtração pelo valor "1" é chamado de "decrement".


## The `while` statement
Os computadores são normalmente utilizados para tarefas automáticas e repetitivas. A repetição de tarefas iguais ou similares sem a possibilidade de erro é algo que o computador consegue realizar sem dificuldades e devido a repetição ser bem comum o Python oferece alguns recuros para facilitar este tipo de operação.

Uma das formas de "loops" ou ciclo de repetições é a instrução `while`. Abaixo será demonstrado um exemplo de como usar essa instrução que irá contar de "5" e então printar a palavra "Blastoff!".

Ex:

![image](https://user-images.githubusercontent.com/71404035/227945268-5791ffa6-9d3c-40ee-afbe-a022a041e19b.png)

Você pode ler a definição "while" no seu significado em inglês, vamos usar o exemplo acima: "Enquanto `n` é maior que '0', mostre o valor de 'n' e o reduza pelo valor '1'. Quando chegar ao valor '0', saia do `while` e mostre a palavra 'Blastoff!'.

O ciclo do loop consiste em 3 etapas principais:
* Avaliar a condição `True` ou `False`.
* Se a condição é `False`, saia do loop e continue a execução da próxima definição.
* Se a condição é `True`, execute o "corpo" do loop e volte para a primeira etapa da definição.

Esses fluxos do ciclos são chamadas de "loop" pois o terceiro passo volta para o topo, chamamos esse processo de execução do "corpo" do loop de "iteration". No exemplo acima podemos dizer que houveram 5 iterações.

O corpo do loop deve alterar o valor de uma ou mais variáveis para que, eventualmente, a condição seja considerada `False` e o loop termine, caso não haja uma variável para ser alterada o **loop ficaria executando infinitamente**.


## Infinite loops
Uma fonta infinita de diversão para os programadores é a indicação de como usar um shampoo, pois elas normalmente dizem: 
* Ensaboe, enxágue, repita.

Essas intruções na programação causaria um ciclo infinito durante a execução dessa declaração, pois ela não indica em nenhuma etapa que você deve parar.

No caso do `countdown`, podemos provar que um llop termina, pois sabemos que o valor de "n" é finito e que podemos ver o valor de "n" ficar menor toda vez que o loop é executado e que eventualmente chegará a "0". Algumas vezes não sabemos se é hora de parar um loop até que você chegue na metade de sua operação, nesses casos podemos escrever um loop infinito de propósito e usar a expressão`break` para sair do loop.

O loop abaixo é claramente infinito pois a expressão lógica dentro de `while` sempre está constando como `True`.

Ex:

![image](https://user-images.githubusercontent.com/71404035/227948492-c56a7ba1-c6e5-4947-92a8-06c646125f78.png)

Caso o código acima seja rodado, você aprenderá rapidamente como para execução do código de Python ou onde achar o botão "power-off" de seu computador. O programa irá rodar para sempre e só vai parar quando a energia de sua máquina parar ou quando você solicitar que o Python para de executar, isso porque a expressão está constando sempre como `True`.

Por mais que isso seja um loop infinito disfuncional, ainda podemos usar esse tipo de estrutura para construir um loop útil contanto que utilizemos um código no corpo do loop que explicitamente defina a saída do loop usando o `break` quando chegarmos a saída da condição. 

Ex:

![image](https://user-images.githubusercontent.com/71404035/227959912-7352e2fc-4215-44ae-86dc-826dd5f82145.png)

A condição do loop acima é `True` e que a mesma é sempre verdadeira, então o loop é executado até que a condição do `break` seja verdadeira. Em cada ciclo executado, o usuário tem de colocar um input


## Finishing iterations with `continue`
Certas vezes quando você está em uma repetição de um loop e deseja finalizar a iteração atual e pular para a próxima, neste caso podemos utilizar a expressão `continue` para pular a iteração sem precisar terminar o loop da iteração atual.

Ex:

![image](https://user-images.githubusercontent.com/71404035/227963700-c5da019e-20a2-44cf-a85e-a19f1d88e6ed.png)


## Definite loops using `for`
Em algumas ocasiões nós queremos um ciclo que passe por certas "coisas", por exemplo uma lista de palavras, quando temos uma lista para um ciclo repetir em cima desta lista podemos criar  um loop definitivo usando a expressão `for`. Nós usamos o `while` como um loop indefinido pois o loop depende da condição virar "False", enquanto o `for` é um loop que está percorrendo um conjunto conhecido de itens, de modo que executa tantas iterações quantos os itens no conjunto.

Em termos de Python, a variável `friends` é uma lista¹ de três strings e o `for` loop for percorre a lista e executa o corpo uma vez para cada uma das três strings na lista. Traduzir esse loop `for` para o inglês não é tão direto quanto o `while`, mas se você pensar em `friends` como um conjunto, será mais ou menos assim: “Execute as instruções no corpo do loop `for` uma vez para cada `friend` no conjunto chamado `friends`”.

O termo `friend` é a variável de iteração para o loop `for`. A variável `friend` muda para cada iteração do loop e controla quando o loop `for` é concluído. A variável de iteração percorre sucessivamente as três strings armazenadas na variável `friends`.


## Loop patterns
Nós usamos periodicamente o `for` e o `while` por uma lista de itens ou conteúdo de um arquivo e procuramos pror algo como o valor mais alto ou mais baixo do conteúdo que podemos scanear dessa fonte. Os loops são geralmente construidos por:
* Inicializando uma ou mais variáveis ​​antes do início do loop;
* Executar algum cálculo em cada item no corpo do loop, possivelmente alterando as variáveis ​​no corpo do loop;
* Observando as variáveis ​​resultantes quando o loop é concluído.


## Counting and summing loops
Um exemplo para contar o número de itens em uma lista, podemos escrever o seguinte código usando o loop `for`:

![image](https://user-images.githubusercontent.com/71404035/227985171-98955a8a-661d-4ab6-97ce-9da99c1ed13d.png)


Neste exemplo é definido uma variável `count` que é atribuido o valor inicial como "0", assim definimos o loop `for` que irá passar por uma lista de número. A nossa variável de iteração se chama `itervar` e apesar de não há utilizarmos no corpo de nosso loop, ela controla o loop e causa faz com que o corpo seja executado uma vez a cada valor da lista. O valor da variável `count` é somado por "1" por cada item da lista, isto é, o valor de `count` é o número de valores que vimos “até agora”.

Uma vez completado o loop, o valor `count` printa o número total de valores da lista. Um outro exemplo similar ao anterior é um loop que computa a soma dos números de uma lista:

![image](https://user-images.githubusercontent.com/71404035/227989398-e59c0f10-15ae-4e0b-a739-fe874f870e81.png)

Neste loop nós usamos a variável de iteração, mas ao invés de adicionar um valor par `count` como no exemplo anterior, nós adicionamos o valor que está dentro da lista (3, 41, 12 e etc) para o `total` que é repetido a cada iteração do loop. Portanto, antes do início do loop, o `total` é zero porque ainda não vimos nenhum valor, durante o loop `total` é o total em execução e no final do loop `total` é o total geral de todos os valores da lista.


À medida que o loop é executado, total acumula a soma dos elementos; uma variável usada dessa maneira às vezes é chamada de _accumulator_.


## Maximum and minimum loops
Para achar o maior valor de uma lista, nós montamos a seguinte estrutura de código:

![image](https://user-images.githubusercontent.com/71404035/227991864-7acad3c8-255c-41d3-be8d-0c8cbeb74257.png)

A variável `largest` é melhor enterpretada como o “maior valor que vimos até agora”. Antes do loop, definimos o `largest` como a constante `None`. `None` é um valor constante especial que podemos armazenar em uma variável para marcar a variável como “vazia”.

Antes do início do loop, o maior valor que vimos até agora é `None`, pois ainda não vimos nenhum valor. Enquanto o loop está em execução, se o maior for `None`, então pegamos o primeiro valor que vemos como o maior até agora. Você pode ver na primeira iteração quando o valor de `itervar` é 3, já que o `largest` é `None`, imediatamente definimos o `largest` como 3.

Após a primeira iteração, o `largest` não é mais `None`, então a segunda parte da expressão lógica composta que verifica `itervar > largest` dispara somente quando vemos um valor maior que o “maior até agora”. Quando vemos um novo valor “ainda maior”, consideramos esse novo valor como `largest`. Você pode ver na saída do programa que o maior progride de 3 para 41 para 74.


## Debugging
Ao começar a escrever programas maiores, você pode passar mais tempo depurando. Mais código significa mais chances de cometer um erro e mais lugares para esconder bugs.

Uma maneira de reduzir o tempo de depuração é “depurar por bisseção”. Por exemplo, se houver 100 linhas em seu programa e você as verificar uma de cada vez, serão necessários 100 passos. Em vez disso, tente dividir o problema pela metade. Procure no meio do programa, ou perto dele, um valor intermediário que você possa verificar. Adicione uma instrução print (ou outra coisa que tenha um efeito verificável) e execute o programa.

Se a verificação do ponto médio estiver incorreta, o problema deve estar na primeira metade do programa. Se estiver correto, o problema está no segundo tempo.

Cada vez que você executa uma verificação como essa, reduz pela metade o número de linhas que precisa pesquisar. Depois de seis etapas (que é muito menos que 100), você teria uma ou duas linhas de código, pelo menos em teoria.

Na prática, nem sempre fica claro qual é o “meio do programa” e nem sempre é possível verificá-lo. Não faz sentido contar linhas e encontrar o ponto médio exato. Em vez disso, pense nos locais do programa onde pode haver erros e nos locais onde é fácil marcar. Em seguida, escolha um local onde você acha que as chances são as mesmas de que o bug esteja antes ou depois da verificação.





