Para verificar a presença do PinPad basta chamar a função `verificarPresenca`, que é um mapeamento da função `VerificaPresencaPinPad`. Ela retorna uma `Promise`, e quando concluída irá retornar o código de retorno da verificação.

```javascript
const response = await client.verificarPresenca();
```

As possíveis respostas do método são as mesmas da função em C++, de acordo com a documentação da Software Express.
