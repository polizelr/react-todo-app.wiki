Cria o _package.json_: 

```
   npm init -y
```

```
npm i --save
``` 

**Obs:** --save é usado, pois as dependências do _backend_ serão necessárias tanto no ambiente de desenvolvimento, quanto no ambiente de produção. Diferentemente do _frontend_, em que as dependências serão necessárias apenas no ambiente de desenvolvimento, pois o _build_ será responsável por gerar arquivos _js_, _css_ e _html_, que conterão a aplicação, sem a necessidade de ter o _Node_ instalado. O _backend_ é totalmente dependente do _Node_

```
npm i --save -E body-parser@1.15.2 express@4.14.0 mongoose@4.7.0 node-restful@0.2.5 pm2@2.1.5
```

**npm**: gerenciador de pacotes do node

**i**: instalar

**--save**: salvar as dependências no arquivo _package.json_

**-E**: versão exata

**body-parser@1.15.2**: responsável por fazer o _parser_ do _body_ da requisição (quando uma requisição chega, ela possui o formato _string_ e, as vezes, dentro dos parâmetros da requisição vem um objeto em formato _json_, o _body-parser_ será o responsável por ler esses parâmetros e convertê-los, por exemplo, em um objeto em JS. Também é responsável por fazer o _parser_ dos dados de um formulário)

**express@4.14.0**: _framework_ web 

**mongoose@4.7.0**: biblioteca responsável por acessar o banco de dados. Possui tanto a parte de conexão com o db, quanto o _framework_ que faz o mapeamento dos objetos em JS em documentos do MongoDB 

**node-restful@o.2.5**: biblioteca utilizada para simplificar a construção da api

**pm2@2.1.5**: _laucher_ responsável por inicializar a aplicação (quando inicia-se uma aplicação em Node, basta chamar o comando node e o arquivo em que a aplicação é inicializada. No entanto, isto torna a aplicação muito frágil, pois qualquer erro o node fecha e a aplicação para de funcionar. O _PM2_ é um disparador, que vai inicializar a aplicação no ambiente de produção, isso faz com que ele monitore memória, processamento, restarta a aplicação caso haja algum erro)

# Instalação de dependências apenas no modo de desenvolvimento

```
   npm i --save-dev -E nodemon@1.11.0
```

# Configurações

1. Alterar o arquivo inicial

```
   "main": "src/loader.js"
```

2. Alterar os _scripts_ 

```
 "scripts": {
    "dev": "nodemon",
    "production": "pm2 start src/loader.js --name todo-app"
  },
```

Obs: deste modo, há duas formas para inicializar a aplicação:

*  O comando abaixo invocará o _nodemon_ que é um _launcher_. O _nodemon_, além de reinicializar a aplicação quando ocorrer um erro, ele também reinicializa a aplicação sempre que houver mudança no arquivo

```
   npm run dev
``` 

*  O comando abaixo invocará o _PM2_ que é um _launcher_ mais apropriado para o ambiente de produção

```
   npm run production
``` 

3. Criar o .gitignore

```
  node_modules
  *.log
```

# Configuração do Servidor com o Express

1. Criar a pasta _src_ em 'todo-app/backend'
2. Criar o arquivo _loader.js_ em 'todo-app/backend/src'. O _loader_ é o arquivo que vai carregar os principais arquivos de configuração
 
```
   require('./config/server')
```

3. Criar a pasta _config_ em 'todo-app/backend/src'
4. Criar o arquivo _server.js_ em 'todo-app/backend/src/config'

```
   const port = 3003

   //faz o parser do corpo da requisição
   const bodyParser =  require('body-parser')

   const express = require('express')

   //inicializa o express
   const server = express()

   //aplicação de middlewares para a requisição

  //todas as requisições que chegarem no servidor que usam o padrão urlencoded, que é o padrão utilizado para a submissão 
  //de formulários, independente da url, vão passar por esse middleware
  //extended true significa que ele suporta mais tipos de dados do que o padrão do urlencoded  
  server.use(bodyParser.urlencoded({extended: true}))
  
  server.use(bodyParser.json())

  //registro da porta declarada
  server.listen(port, function(){
      console.log(`Backend is running on port ${port}`)
  })
```

**Obs:** o _express_ é baseado no padrão _chain of responsability_

# Conexão com o banco de Dados

1. Instalar o MongoDB
2. Criar a pasta "_C:\data\db_"
3. Adicionar o arquivo _database.js_ em "src/config"

```
   //mongoose é utilizado para fazer a conexão e o mapeamento dos objetos em js para os documentos que irão para o mongo 
   const mongoose = require('mongoose')

   //mongoose utilizará a api de promises do node
   mongoose.Promise = global.Promise

   module.exports = mongoose.connect('mongodb://localhost/todo')
```

4. Adicionar no arquivo "_src/loader.js_":

```
   require('./config/database')
```





