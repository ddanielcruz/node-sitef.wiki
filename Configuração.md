## Configuração

Para configurar a biblioteca para o seu projeto basta adicionar os arquivos de configuração do SiTef e instanciar o client passando o caminho para a DLL.

#### Criando o arquivo de configuração

No **root** do projeto crie o arquivo `CliSiTef.ini`. Este arquivo irá conter as configurações do SiTef. Todas as opções se encontram na documentação da Software Express.

#### Mapeando as DLLs do SiTef

Em um diretório da sua preferência, adicione as DLLs do SiTef de acordo com o seu sistema operacional. A biblioteca irá funcionar com Windows e Linux. Vamos utilizar a pasta `bin` no root do projeto como exemplo.

#### Criando o client

Por fim, basta instanciar o client de interação com o SiTef passando o caminho para as DLLs.

```js
const path = require('path');
const SiTef = require('node-sitef');

// Substitua a pasta bin com o diretório que você colocou as DLLs
const dllPath = path.resolve(__dirname, '..', 'bin', 'libclisitef.so');
const client = new SiTef(dllPath);
```

Após isso, o client está configurado e pode ser utilizado para realizar as funções.
