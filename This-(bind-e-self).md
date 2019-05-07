# _This_

**_This_ é o objeto que está sendo referenciado no contexto de execução.**

Em JavaScript, quando tem-se uma função definida utilizando a **palavra reservada _function_**, **_this_ pode variar** dependendo do contexto em que a função for invocada. No entanto, quando utiliza-se **arrow function**, **_this_ nunca varia**. _This_ é definido no momento que a função é escrita.

## Alternativas para que o _this_ não varie:

* **Bind()**

Bind faz com que o objeto recebido seja sempre o _this_ independente do contexto em que a função for invocada. 

```
   function Pessoa(){
       this.idade = 0   
       setInterval(function(){
           this.idade++        
           console.log(this.idade)        
       }.bind(this), 1000)
   }
```

****OBS:** _This_ em uma _arrow function_ NÃO varia, mesmo se o bind for utilizado.**


* **Self**

Consiste em criar uma constante, geralmente denominada _self_, e a partir dela acessar os atributos do objeto.

```
function Pessoa(){
    this.idade = 0
    const self = this    
    setInterval(function(){        
        self.idade++       
        console.log(self.idade)
    }, 1000)
}
```