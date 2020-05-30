Para continuar a função basta chamar o método `continuarFuncao`, mapeamento da função `ContinuaFuncaoSiTefInterativo`. O funcionamento é o mesmo da função em C++. Entretanto, existem duas diferenças importantes.

A primeira é que o método recebe os parâmetros como um objeto da mesma forma como os demais métodos. A segunda é que o retorno da `Promise` desta vez não é um literal e sim um objeto.

O motivo de retornar um objeto é porque a função possui parâmetros que são alterados por referência (citados na documentação). Por esse motivo, é retornado um objeto contendo esses valores alterados e o código de retorno da função.

```js
const params = {
  comando = 0,
  tipoCampo = 0,
  tamMinimo = 0,
  tamMaximo = 0,
  buffer = "",
  tamBuffer = 0,
  continua = 0
};

// Campos retornados no objeto, referentes os parâmetros alterados por referência
const {
  retorno,
  comando,
  tipoCampo,
  tamMinimo,
  tamMaximo,
  buffer
} = await client.continuarFuncao(params);
```

As possíveis respostas do método são as mesmas da função em C++, de acordo com a documentação da Software Express.

