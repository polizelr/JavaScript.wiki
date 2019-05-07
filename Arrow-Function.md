# Arrow Function

## Objetivos:

* Sintaxe reduzida
* _this_ associado ao contexto no qual a função foi escrita

## Características:

* Arrow function é sempre uma função anônima, para invocá-la, é necessário armazená-la em uma variável ou constante

## Sintaxe: 

### Exemplo 1:

```
   let dobro = function (a){
       return 2 * a
   }
```

* Caso a função seja delimitada por chaves { }, _return_ é obrigatório

```
   dobro = (a) => {
      return 2 * a
   }

```

* Caso haja apenas um parâmetro, pode-se remover os parênteses:

```
   dobro = a  => {
      return 2 * a
   }
```

* Caso a função possua apenas uma linha, o retorno é implícito:

```
   dobro = a => 2 * a 
```

### Exemplo 2:

* Caso a função receba nenhum parâmetro, manter os parênteses:

```
   let ola = function () {
      return 'Olá'
   }

   ola = () => 'Olá'

```
