Para escrever uma mensagem no PinPad basta chamar a função `escreverMensagem`, referente a função `EscreveMensagemPermanentePinPad`. Ela recebe apenas um parâmetro que é a mensagem que será escrita e retorna uma `Promise`, que quando concluída irá retornar o código de retorno da escrita da mensagem.

```javascript
const response = await client.escreverMensagem("I'm watching you");
```

As possíveis respostas do método são as mesmas da função em C++, de acordo com a documentação da Software Express.