**_Closure_** (escopo que abrange a função) é o escopo criado quando uma função é declarada.

Esse escopo permite a função acessar e manipular variáveis externas à função.


**Exemplo:** por conta do contexto léxico (contexto no qual a função foi escrita), será impresso o valor _global_, pois quando uma função é definida, ela carrega consigo a informação do contexto no qual ela foi definida

```
   const valor = 'Global'

   function minhaFuncao(){
       //como dentro da função não há a constante 'valor', procura-se em um contexto maior
       console.log(valor)
   }

   function exec(){
       const valor = 'Local'
       minhaFuncao()
   }

   exec()
```

**Exemplo:** já neste exemplo, será impresso o valor _Local_ por conta do _Closure_

```
   const x = 'Global'

   function fora(){
       const x = 'Local'
       function dentro(){
           return x
       }
       return dentro
   }

   const minhaFuncao = fora()
   console.log(minhaFuncao())
```
**Obs:** o local físico em que uma função é escrita importa 