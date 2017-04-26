Faz parte do ambiente de desenvolvimento tudo que vamos utilizar para desenvolver nosso projeto. Vamos utilizar as seguintes ferramentas:
 - Nodejs
 - npm
 - create-react-app
 - Editor de texto

#### Instalando nodejs e npm

No Windows ou OSX, deve-se baixar o instalador do [site oficial](https://nodejs.org/en/download/) do Nodejs e executar.

No Linux, existem diversas formas de instalar o nodejs e o npm. Fica a sugestão de seguir os seguintes comandos:
    
    apt-get update
    apt-get install build-essential libssl-dev
    curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
    nvm ls-remote
    nvm install node
    nvm use node

Para saber se a instalação foi feita corretamente, **tenha certeza que o comando abaixo retorna a versão do node**:

    node -v

E a versão do npm:

    npm -v

#### create-react-app

Com o nodejs e o npm funcionando, vamos instalador o create-react-app globalmente, para que possamos utilizar o comando em qualquer janela do terminal.

    npm install -g create-react-app

#### Editor de texto

O editor de texto fica como escolha pessoal de cada um. Recomendo o [Sublime Text 3](https://www.sublimetext.com/3) pela facilidade de instalação e funcionalidades.
