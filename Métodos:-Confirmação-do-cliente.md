Para requisitar uma confirmação do cliente basta chamar a função `leSimNaoPinPad`, mapeamento da função `LeSimNaoPinPad`. Sua única diferença é que ela é assíncrona e retorna uma `Promise` contendo o resultado da operação.

```javascript
const response = await client.leSimNaoPinPad("Are you sure?");
```

As possíveis respostas do método são as mesmas da função em C++, de acordo com a documentação da Software Express.
