Com a estrutura do nosso projeto criada, vamos agora implementar o componente chave do nosso app, um Tweet.

Primeiro, como não possuímos um servidor para requisitar as informações, vamos embutir dentro do código como queremos que seja um objeto tweet.

No arquivo `App.js`, queremos renderizar o Tweet da seguinte forma:

```jsx
class App extends Component {
  render() {
    return (
      <div className="App">
        <div className="App-header">
          <img src={logo} className="App-logo" alt="logo" />
          <h2>Bem vindo ao React</h2>
        </div>
        
        <Tweet tweet={tweet} />

      </div>
    );
  }
}
```

Entretanto, ainda não definimos nem o componente `Tweet`, nem o objeto `tweet` que estamos passando como propriedade para esse componente. Vamos primeiro definir o objeto tweet. Ainda no `App.js`, vamos criar um objeto javascript que representará o nosso tweet.

```javascript
var tweet = {
  usuario: {
    nome: "Gabriel",
    sobrenome: "Tibúrcio",
    username: "tibuurcio",
    foto: "http://placehold.it/100x100",
  },
  data_publicacao: "20/04/2017",
  texto: "Realmente, Javascript tem cara de futuro.",
  likes: 3
};
    
class App extends Component {
 ...
}
```

Nesse objeto, definimos um usuário com nome, sobrenome e o link para a foto de perfil, uma data de publicação para o tweet, seu texto propriamente dito e a quantidade de likes. Todas essas informações estão sendo simuladas pois ainda não possuímos um servidor para busca-las.

Em seguida, vamos implementar o componente Tweet. Criaremos um novo arquivo Javascript, dentro da pasta `src/`, de nome Tweet.js, e começaremos com a estrutura base de um componente React.

```jsx
import React from 'react';

class Tweet extends React.Component {
  render() {
    return (
        <div>
        </div>
    );
  }
}

export default Tweet;
```

**Atenção**: O processo que foi iniciado pelo comando `npm start` e que está rodando no terminal não consegue identificar a criação de novos arquivos. Para que possamos continuar vendo mudanças no projeto, devemos reiniciar o processo no terminal utilizando `Ctrl + C` para parar e executando o comando `npm start` novamente.

Em seguida, vamos adicionar a foto do usuário, o nome e o texto do tweet ao componente. Todas essas propriedades vem dentro da variável `this.props.tweet` que nós passamos lá no `App.js`.

```jsx
import React from 'react';

class Tweet extends React.Component {
  render() {
    var tweet = this.props.tweet;
    return (
        <div className="tweet-div">
            <img className="img-circle" src={tweet.usuario.foto}/>
            <div>{tweet.usuario.nome + ' ' + tweet.usuario.sobrenome} <b>@{tweet.usuario.username}</b></div>
            <p>{tweet.texto}</p>
        </div>
     
    );
  }
}

export default Tweet;
```

Por fim, lembre-se de importar o componente Tweet no topo do arquivo `App.js`:

```jsx
import React from 'react';
import Tweet from './Tweet.js';
```

Lembrando que no React, utilizamos o JSX para que possamos escrever nossos componentes com a sintaxe parecida com HTML padrão. Entretanto, classes são escritas como `className` ao invés de só `class`.

Vamos agora adicionar um pouco de estilo ao tweet. Crie um arquivo `Tweet.css` na mesma pasta do `Tweet.js` e importe o arquivo no topo do arquivo do componente Tweet.

```jsx
import React from 'react';
import './Tweet.css';

...
```

Em seguida, adicionaremos estilo no arquivo `Tweet.css`:

```css
.img-circle {
    border-radius: 50%;
}

.tweet-div { 
    margin: 10px auto;
    width: 600px;
    padding: 10px 30px;
    border: 1px solid gray;
    border-radius: 5px;
}

.tweet-likes {
    margin-left: 5px;
    display: inline-block;
}
```

Basicamente, dizemos que nossa imagem deve ser arredondada, centralizamos a nossa div principal do componente Tweet e adicionamos borda, margin e padding ao componente. Iremos utilizar a classe  `.tweet-likes` mais a frente.

Lembre-se de mais uma vez executar `Ctrl + C` e `npm start` para que o processo reconheça o novo arquivo.

Para que nosso código fique mais organizado e possamos ver melhor como os componentes se organizam, vamos criar um novo componente `Avatar`, que será responsável por renderizar a imagem e o nome do usuário que publicou o tweet.

Criamos um novo arquivo `Avatar.js` no mesmo diretório do componente Tweet, e inserimos o seguinte código:

```jsx
import React from 'react';

class Avatar extends React.Component {
  render() {
    var usuario = this.props.usuario;
    return (
        <div>
            <img className="img-circle" src={usuario.foto}/>
            <div>{usuario.nome + ' ' + usuario.sobrenome} <b>@{usuario.username}</b></div>
        </div>
    );
  }
}

export default Avatar;
```

Aqui, definimos que uma propriedade **usuario** será passada para o componente, e nessa propriedade teremos a foto, nome, sobrenome e username do usuário.

Vamos agora substituir o código em `Tweet.js` para utilizar nosso novo componente `Avatar`.

```jsx
import React from 'React';
import Avatar from './Avatar.js';
import './Tweet.css';

class Tweet extends React.Component {
  render() {

    var tweet = this.props.tweet;
    return (
        <div className="tweet-div">
            <Avatar usuario={tweet.usuario}/>
            <p>{tweet.texto}</p>
        </div>
    );
  }
}

export default Tweet;
```

Com isso, nosso código fica bem mais legível, e se tivermos um problema no `Avatar`, podemos resolver especificamente em seu determinado componente.

#### Adicionando state

Vamos agora adicionar estado ao nosso componente `Tweet` para que possamos identificar o Like em nosso tweet.

Para adicionar estado, adicionamos a seguinte sintaxe ao componente:

```jsx
import React from 'React';
import Avatar from './Avatar.js';
import './Tweet.css';

class Tweet extends React.Component {
  constructor(props) {
      super(props);
      this.state = {
          likes: 0
      };
  }

  render() {
    var tweet = this.props.tweet;
    return (
        <div className="tweet-div">
            <Avatar usuario={tweet.usuario}/>
            <p>{tweet.texto}</p>
            <button onClick={() => this.like()}>Like</button>
            <p className="tweet-likes">Likes: {this.state.likes}</p>
        </div>
    );
  }
}

export default Tweet;
```

Assim, definimos que o estado inicial de likes do nosso componente será 0 e que a função `like()` será chamada quando clicarmos no botão, precisamos então declarar a função:

```jsx
import React from 'React';
import Avatar from './Avatar.js';
import './Tweet.css';

class Tweet extends React.Component {
  constructor(props) {
      super(props);
      this.state = {
          likes: 0
      };
  }

  like() {
      var likesAtuais = this.state.likes;
      this.setState({ likes: likesAtuais + 1});
  }

  render() {
    var tweet = this.props.tweet;
    return (
        <div className="tweet-div">
            <Avatar usuario={tweet.usuario}/>
            <p>{tweet.texto}</p>
            <button onClick={() => this.like()}>Like</button>
            <p className="tweet-likes">Likes: {this.state.likes}</p>
        </div>
    );
  }
}

export default Tweet;
```

A função `like()` recupera o estado atual do nosso componente, que diz quantos likes o componente possui, e adiciona 1 a esse valor. `this.setState()` é a função de um componente React responsável por modificar o estado desse componente.

Outra coisa que precisamos fazer é modificar o valor inicial dos likes para que seja o valor que está no nosso objeto tweet definido lá no `App.js` e passado como propriedade para o nosso componente `Tweet`.

```jsx
class Tweet extends React.Component {
  constructor(props) {
      super(props);
      this.state = {
          likes: this.props.tweet.likes
      };
  }
```

Ao rodar nosso projeto, podemos ver que a quantidade de likes começa no valor definido em nosso objeto javascript e é incrementada sempre que clicamos no botão, entretanto, queremos deixar que o usuário dê like no tweet apenas uma única vez. Utilizaremos estado novamente para representar se o usuário já deu like naquele tweet específico ou não.

Adicionamos uma variável booleana:

```jsx
class Tweet extends React.Component {
  constructor(props) {
      super(props);
      this.state = {
          likes: this.props.tweet.likes,
          jaDeuLike: false
      };
  }

 ...
}
```

Por fim, só deixamos o usuário dar like caso a variável de estado `jaDeuLike` esteja em false.

```jsx
class Tweet extends React.Component {
  constructor(props) {
      ...
  }

  like() {
      if(!this.state.jaDeuLike) {
        var likesAtuais = this.state.likes;
        this.setState({ likes: likesAtuais + 1, jaDeuLike: true });
      }
  }

 ...
}
```

Perceba que agora, além de incrementar os likes atuais em 1, setamos o valor da variável `jaDeuLike` para `true` para que na próxima vez o usuário não consiga dar like novamente.

Podemos ainda utilizar de renderizações condicionais (utilizando o operador ternário) para que quando a variável `jaDeuLike` esteja em `true`, o botão seja renderizado desabilitado.

```jsx
class Tweet extends React.Component {
  constructor(props) {
      ...
  }

  like() {
      ...
  }

  render() {
    var tweet = this.props.tweet;
    return (
        <div className="tweet-div">
            <Avatar usuario={tweet.usuario}/>

            <p>{tweet.texto}</p>

            { 
                this.state.jaDeuLike ? 
                <button disabled>Like</button> :
                <button onClick={() => this.like()}>Like</button>
            }

            <p className="tweet-likes">Likes: {this.state.likes}</p>
        </div>
    );
  }
 ...
}
```

O operador ternário funciona como um `if` e `else`, `(condicao) ? (se true) : (se false)`, e podemos utilizá-lo dentro do método render do nosso componente React.

#### Renderizando uma lista de Tweets

Devido ao modo como construimos nossa aplicação, renderizar uma lista de tweets agora leva 3 passos:
 - Alterar nosso objeto tweet para representar uma lista de tweets
 - Utilizar a função map para transformar uma lista de objetos tweet em uma lista de componentes
 - Renderizar a lista de componentes no método `render()`

Primeiro, vamos modificar nosso objeto tweet no arquivo `App.js`:

```javascript
var tweets = [{
  usuario: {
    nome: "Gabriel",
    sobrenome: "Tiburcio",
    username: "tibuurcio",
    foto: "http://placehold.it/100x100"
  },
  data_publicacao: "20/04/2017",
  texto: "Javascript parece daora, acho que todos deveriam aprender.",
  likes: 3
}, 
{
  usuario: {
    nome: "Diego",
    sobrenome: "Cabral",
    username: "diegoect",
    foto: "http://placehold.it/100x100"
  },
  data_publicacao: "20/04/2017",
  texto: "Realmente, Javascript tem cara de futuro.",
  likes: 3
}, 
{
  usuario: {
    nome: "Orivaldo",
    sobrenome: "Santana",
    username: "orivaldo",
    foto: "http://placehold.it/100x100"
  },
  data_publicacao: "20/04/2017",
  texto: "Prefiro C++",
  likes: 0
}];
```

Temos agora um array com 3 elementos, cada um sendo um objeto tweet completo. No nosso componente pai, `App.js`, vamos agora utilizar a função map para transformar esse array de tweets e um array de componentes.

```jsx
var listaTweets = tweets.map(function(tweet) {
  return <Tweet tweet={tweet}/>
});
```

Estamos chamando a função `map` no array `tweets`, que são os nossos objetos javascript. A função `map` recebe como parâmetro uma outra função, que será chamada para cada elemento do array inicial `tweets`.

Temos acesso a cada um dos elementos do array inicial através da variável `tweet`, que é o parâmetro da função interna. Confuso? Não se preocupe. :laughing:

A função `map` se encontra no conjunto de recursos de programação funcional de Javascript, e a maioria das pessoas leva um tempo para se acostumar. :grimacing:

Nesse caso, podemos entender que a função map está percorrendo a lista de objetos tweet e criando, para cada objeto, um componente `Tweet` para nós. No fim, ela nos retorna um novo array com esses componentes.

Pra renderizar:
```jsx
class App extends React.Component {
  render() {

    var listaTweets = tweets.map(function(tweet) {
      return <Tweet tweet={tweet}/>
    });

    return (
      <div className="App">
        <div className="App-header" style={{textAlign: 'center'}}>
          <img src={logo} className="App-logo" alt="logo" />
          <h2>Bem vindo ao React</h2>
        </div>

        { listaTweets }
      </div>
    );
  }
}

export default App;
```

Assim, criamos uma lista de componentes `Tweet` a partir da lista de objetos tweet e renderizamos a lista no return do método `render()`.

Com isso, finalizamos o exemplo da Aula 02 do curso.






