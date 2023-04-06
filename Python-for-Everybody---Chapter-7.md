# String
Na programação de computadores, uma cadeia de caracteres ou string é uma sequência de caracteres, geralmente utilizada para representar palavras, frases ou textos de um programa.


## A string is a sequence
Uma string é uma cadeia/conjunto de caracteres, você consegue acessar cada letra com o seguinte operador:

![image](https://user-images.githubusercontent.com/71404035/228084840-9e9569cf-dfef-45fb-8cbf-b6a6130c2530.png)

A segunda declaração extrai os caracteres da posição "1" da variável `fruta` e a joga para a variável `letter`. A expressão em '[]' é chamada de _index_, ele indica qual  o caractere que você deseja pegar. Em Python o primeiro caracter é '[0]' então no exemplo acima vamos conseguir o seguinte resultado:

![image](https://user-images.githubusercontent.com/71404035/228085575-cb1aa294-9032-47f5-b358-9fce3070e77a.png)

O resultado é a letra "b" pois como o _index_ começa com '0' então a primeira letra é 'b' ([0]) e a segunda é a letra 'a' ([1]). O index deve sempre utilizar um valor "int" para funcionar.


## Getting the length of a string using `len`
`len` é uma função para retornar o número de caracteres em uma string. Para pegar a última letra de uma string você deve ter tentado isso:

![image](https://user-images.githubusercontent.com/71404035/228088685-365c5e17-2b5a-4c3e-8055-980496d087d0.png)

A razão do erro "IndexError" é que  não há uma letra em "banana" com o index 6, pois lembre-se que contamos a partir do "0" e por isso ele consta que a string é de 0 até 5. Para o código funcionar corretamente devemos fazer o `[length-1]`.

![image](https://user-images.githubusercontent.com/71404035/228088914-6602ee83-691f-4447-ac16-45334d276ff5.png)


## Traversal through a string with a loop
Várias códigos envolvem processar uma string letra por letra (processo chamado de Traversal onde todos os dados são acessados), normalmente pelo começo, selecionando uma por turno e fazendo algo com o caractere e continuar até o fim da string. Olhe uma maneira de escrever um utilizando um loop `while`:

![image](https://user-images.githubusercontent.com/71404035/230112506-77f16a90-86a1-41b2-8e67-0eef40730a83.png)

Este loop atravessa a string e mostra cada letra na linha durante seu ciclo. A condição do loop é que se `index > len(fruit)`, então quando o `index` é é igual a extensão da string a condição é falsa e o "corpo" do loop não é executado.
















 