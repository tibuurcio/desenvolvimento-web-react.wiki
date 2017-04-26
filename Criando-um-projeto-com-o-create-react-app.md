Com o ambiente de desenvolvimento configurado, vamos criar nosso projeto com o create-react-app.

O create-react-app foi criado pelo facebook para que possamos criar um projeto react sem a necessidade de configuração. Basta utilizar o comando uma vez e o projeto está pronto para desenvolvimento.

Abra uma janela do terminal e execute o seguinte comando:

    create-react-app meu-projeto

Substituia meu-projeto pelo nome que você deseja utilizar para o projeto. O create-react-app criará toda a estrutura do projeto para nós dentro da pasta meu-projeto. Vamos entrar na página e começar a desenvolver:

    cd meu-projeto
    npm start

Isso irá abrir uma janela do navegador com o projeto rodando.

Em seguida, deixe a janela do terminal aberta para que o create-react-app consiga identificar quando fizermos mudanças nos arquivos do projeto. Se você precisar parar o processo do create-react-app alguma hora, aperte `Ctrl + C`.

Para começar a desenvolver, abra o editor de texto na pasta onde seu projeto foi criado.

O create-react-app cria a seguinte estrutura para nós:

    meu-projeto/
      README.md
      node_modules/
      package.json
      .gitignore
      public/
        favicon.ico
        index.html
      src/
        App.css
        App.js
        App.test.js
        index.css
        index.js
        logo.svg

Dentro da pasta public/ podemos ver o arquivo HTML que é gerado:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="shortcut icon" href="%PUBLIC_URL%/favicon.ico">
    <title>React App</title>
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>
```

Seguindo o padrão de Single Page Apps, podemos ver que há apenas uma div na nossa página, com o id **root**. É nessa div que nosso App vai ser injetado pelo react.

O ponto inicial da nossa aplicação é o arquivo `src/index.js`

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import './index.css';

ReactDOM.render(
  <App />,
  document.getElementById('root')
);
```

Aqui ocorre a importação das bibliotecas do React, bem como do componente **App**, que é o componente pai da nossa aplicação. Utilizando a função `ReactDOM.render` o react renderiza o componente App no elemento do documento HTML cujo id é **root**.

O arquivo que vamos modificar é o `src/App.js`, que é o arquivo do nosso componente **App**. Vamos começar apenas editando de inglês para português e ver se tudo está funcionando corretamente.

```jsx
class App extends Component {
  render() {
    return (
      <div className="App">
        <div className="App-header">
          <img src={logo} className="App-logo" alt="logo" />
          <h2>Bem vindo ao React</h2>
        </div>
        <p className="App-intro">
          Olá mundo!
        </p>
      </div>
    );
  }
}
```

Lembre sempre de salvar o arquivo (Ctrl + S) e verifique se as mudanças ocorreram corretamente no navegador.

Em seguida, vamos [Implementar o componente Tweet](https://github.com/tibuurcio/desenvolvimento-web-react/wiki/Implementando-o-componente-Tweet)
