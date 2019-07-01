`npm init -y`: cria o _package.json_

`npm i --save`

**Obs:** --save é usado, pois as dependências do _backend_ serão necessárias tanto no ambiente de desenvolvimento, quanto no ambiente de produção. Diferentemente do _frontend_, em que as dependências serão necessárias apenas no ambiente de desenvolvimento, pois o _build_ será responsável por gerar arquivos _js_, _css_ e _html_, que conterão a aplicação, sem a necessidade de ter o _Node_ instalado. O _backend_ é totalmente dependente do _Node_

`npm i --save -E body-parser@1.15.2`

**npm**: gerenciador de pacotes do node

**i**: instalar

**--save**: salvar as dependências no arquivo _package.json_

**-E**: versão exata

**body-parser@1.15.2**: responsável por fazer o _parser_ do _body_ da requisição (quando uma requisição chega, ela possui o formato _string_ e, as vezes, dentro dos parâmetros da requisição vem um objeto em formato _json_, o _body-parser_ será o responsável por ler esses parâmetros e convertê-los, por exemplo, em um objeto em JS. Também é responsável por fazer o _parser_ dos dados de um formulário)