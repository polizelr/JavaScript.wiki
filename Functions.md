# Functions #

Em JS, funções são consideradas *First Class Citizens*, *First Class Objects* ou *Higher Order Functions*, ou seja, podem ser tratadas como sendo um dado.

## Declaração literal ##

```
  function soma (a, b){
    return a + b
  }
```

## Armazenar função em uma variável ou constante ##

```
  let soma = function (a,b){ return a + b }
  
```

## Armazenar função em um *array* ##

```
  let array = [soma]
 
  //para invocá-la
  console.log(array[0](2,3))
  
```

## Armazenar função em um atributo de objeto ##

```
  let calculadora = {}
  calculadora.somar = function (a,b) {return a + b}

  //para invocá-la
  calculadora.somar(2,3)
```

## Passar função como parâmetro para outra função ##

```
  function run(imprimir){
     imprimir()
  }

  run(function() {console.log('Executando...')})
```

## Função pode retornar/conter outra função ##

```
  function soma (a,b){
    return function(c){
      console.log(a+b+c)
    }
  }

  soma(2,3)(7)
```


### Observações: ###

1. O retorno de uma função é opcional
2. Em JS, é retornado ***undefined***, caso a função não possua ***return***
3. Não é necessário passar para a função a quantidade exata de parâmetros que foram declarados. Caso a quantidade seja maior, JS ignorará o excesso. 


## *Arguments* ##

*Arguments* é um objeto similar ao *array*, no qual cada posição armazena um parâmetro recebido pela função. Geralmente, é utilizado em funções que recebem um número variado de parâmetros.

```
  function soma(){
    let soma=0
    for(i in arguments)
       soma += arguments[i]
    return soma
  }

  console.log(soma(3,7,5))  
```
