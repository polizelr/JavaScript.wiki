# _Function Declaration_

Quando utiliza-se _function declaration_, pode-se invocar a função antes mesmo de declará-la, pois o interpretador do JS
primeiro lê todas as funções do arquivo e as carrega e, posteriormente, executa o código, ou seja, antes da primeira linha de código o interpretador já possui todas as funções carregadas (que foram definidas utilizando _function declaration_).

Quando utiliza-se _function expression_ ou _named function expression_ a função não pode ser invocada antes de ter sido declarada.

```
   function soma(x, y){
       return x + y
   }
```

# _Function Expression_

```
   const subtracao = function (x, y){
       return x - y
   }
```

# _Named Function Expression_

Forma pouco utilizada

```
   const mult = function mult(x, y){
       return x * y
   }
```