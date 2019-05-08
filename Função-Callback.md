# Função _Callback_

Callback é uma função que é passada para outra função como parâmetro e é invocada quando determinado evento ocorrer.

**Exemplo:** Para cada elemento dentro do array, a função imprimir (que é uma função _callback_) será invocada

```
   const fabricantes = ["Mercedes", "Audi", "BMW"]

   function imprimir(nome, indice){
       console.log(`${indice +1}. ${nome}`)
   }

   fabricantes.forEach(imprimir)
```

**Exemplo:** Usando _arrow function_

```
   const notas = [7.7, 6.5, 5.2, 8.9, 3.6, 7.1, 9.0]

   //sem callback
   const notasBaixas = []
   for(let i in notas){
       if(notas[i]<7){
           notasBaixas.push(notas[i])
       }
   }

   console.log(notasBaixas)


   //com callback
   const notasBaixas2 = notas.filter(nota => nota < 7)

   console.log(notasBaixas2)

```
**Obs:** _filter_ filtra os elementos de um array a partir de um determinado critério


