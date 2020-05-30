Para configurar o client basta chamar o método `configurar`, referente à função `ConfiguraIntSiTefInterativo` da DLL do SiTef. A função recebe os mesmos parâmetros da função em C++, porém através de um objeto JavaScript.

```javascript
// Parâmetro obrigatórios
const params = {
  ip: "0.0.0.0",
  loja: "00000000",
  terminal: "00000000",
  reservado: ""
};

const response = await client.configurar(params);
```

As possíveis respostas do método são as mesmas da função em C++, de acordo com a documentação da Software Express.
