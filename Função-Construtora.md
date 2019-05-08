# Função Construtora

Uma função construtora funciona como uma classe, ou seja, um molde dos objetos.

* Utiliza-se **_let_** e _**const**_ para criar atributos e métodos privados e **_this_** para criar atributos e métodos públicos

```
   function Carro(velocidadeMaxima = 200, delta = 5){
       //atributo interno
       let velocidadeAtual = 0

       //método público
       this.acelerar = function (){
           if(velocidadeAtual + delta <= velocidadeMaxima){
               velocidadeAtual += delta
           }
           else{
               velocidadeAtual = velocidadeMaxima
           }
       }

       //método público
       this.getVelocidadeAtual = function(){
           return velocidadeAtual
       }
   }
```

* Para instanciar objetos a partir da função construtora, utiliza-se o operador _**new**_

```
   const uno = new Carro()

   //sintaxe alternativa sem os parênteses
   const uno = new Carro
```

* Para acessar atributos ou métodos públicos, utiliza-se: _nomeObjeto.nomeAtributo_ ou _nomeObjeto.nomeMetodo()_

```
   uno.acelerar()

   //acesso ao atributo privado velocidadeAtual, através do método público getVelocidadeAtual
   console.log(uno.getVelocidadeAtual())
```
