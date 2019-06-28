# Algoritmos

* Algoritmo é uma sequência de passos
* Pode-se escolher um passo ou outro
* Suporta o conceito de repetição
* Pode-se repetir um passo uma quantidade determinada de vezes ou até uma determinada condição ocorrer

# Estrutura de Dados

* Estrutura de dados visa organizar e administrar os dados, ou seja, trazer ordem e estrutura

## Tipos:

* Estruturas de dados primárias: inteiros, reais, char, booleanos, string (em algumas linguagens)
* Estruturas de dados: lista, fila, pilha, árvore
* Estruturas de dados personalizadas

## Dados:
 
* Os dados são armazenados em variáveis e constantes
* Operações: atribuição, aritméticas, lógicas, relacionais

# Tipagem Estática e Tipagem Dinâmica

_JavaScript_ e algumas outras linguagens possuem tipagem dinâmica (são fracamente tipada), ou seja, uma variável pode assumir diferentes tipos ao longo da execução do programa

Em linguagens de tipagem estática ou fortemente tipadas, a variável possuirá somente o tipo recebido no momento da declaração

# Como um código em JavaScript é organizado?

* É organizado em sentenças de códigos que possuem uma ou mais linhas e que podem ou não terminar com ;
* Sentenças podem ser agrupadas em blocos que são delimitados por {}
* Pode-se ter um bloco dentro do outro

# Comentários

```
   //Comentário de uma linha
   
   /* Comentário de 
      múltiplas 
      linhas 
   */ 

```

# Constantes

      const nomeConst = valor

# Variáveis

* É recomendado utilizar _let_
* Quando trabalha-se com _var_, embora não faça o menor sentido, pode-se redeclarar uma variável no mesmo escopo

      var nomeVar = valor

      let nomeLet = valor

# _Number_

* _Number_ é uma função, _number_ é um tipo

* Converter para _string_:

```
   let media = 9.5697   
   console.log(media.toString())
```

* Converter para binário:

```
   console.log(media.toString(2))
```

* Formata utilizando a notação de ponto fixo:

```
   console.log(media.toString(2))
```

**Obs:** _toFixed()_ não altera o valor de _media_

## _Numbers_: Alguns Cuidados

* Em JS um número dividido por 0 é _**Infinity**_

```
   console.log(7/0)
```

*  Em JS é possível dividir uma _string_ por um número, desde que dentro do conteúdo da _string_ exista um valor numérico

```
   console.log("10"/2)
```

* Em JS, não haverá soma, haverá a concatenaçao, pois a _string_ tem preferência

```
   console.log('3' + 2)
```

* Em JS,a soma de 0.1 + 0.7 não será 0.8, mas sim 0.79999

```
   console.log(0.1 + 0.7)
```

* A conversão para _string_ é feita em cima do _Number_, mas não em cima do literal. O literal deve estar entre parênteses

```
   console.log((10).toString())
```