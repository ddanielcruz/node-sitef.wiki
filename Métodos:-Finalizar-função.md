Para finalizar a função bastar chamar o método `finalizarFuncao`, mapeamento da função `FinalizaFuncaoSiTefInterativo`. Da mesma maneira que o método `iniciarFuncao`, suas únicas diferenças são os parâmetros informados como objeto e o seu retorno encapsulado em uma `Promise`.

```javascript
const params = {
  confirma: "",
  cupomFiscal: "",
  dataFiscal: "",
  horaFiscal: "",
  parametros: ""
};

const response = await client.finalizarFuncao(params);
```

As possíveis respostas do método são as mesmas da função em C++, de acordo com a documentação da Software Express.