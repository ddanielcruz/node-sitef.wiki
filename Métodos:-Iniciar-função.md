Para iniciar uma função basta chamar o método `iniciarFuncao`, mapeamento da função `IniciaFuncaoSiTefInterativo`. Ela possui o mesmo funcionamento da função em C++, porém recebe os parâmetros em um objeto e retorna uma `Promise`, que quando concluída irá retornar o código de retorno.

```javascript
const params = {
  funcao: 0,
  valor: "100,00",
  cupomFiscal: "",
  dataFiscal: "",
  horaFiscal: "",
  operador: "",
  parametros: ""
};

const response = await client.iniciarFuncao(params);
```

As possíveis respostas do método são as mesmas da função em C++, de acordo com a documentação da Software Express.
