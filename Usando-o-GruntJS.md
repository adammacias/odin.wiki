Guia de como instalar o Grunt.js

# O que é e pra que serve o GruntJS?

O GruntJS é um “Task Runner”(agente de tarefas). Ele roda a partir do Terminal  (quem tem medo do Terminal? xD) e serve para automatizar tarefas como: concatenação de scripts, compilação, minificação, testes unitários, linting, etc. O GruntJS faz praticamente tudo o que você pode imaginar. A vantagem disso é que você não precisa utilizar uma ferramenta pra cada uma dessas tarefas, pois o Grunt dá conta de tudo o/

[Post Volts](http://www.voltsdigital.com.br/labs/gruntjs-por-onde-comecar/)

- primeira coisa a se fazer é instalar o node.js
O Grunt precisa do Node.JS e NPM. Então primeiro baixe e instale o Node.JS: [node.js](http://nodejs.org/download/)

- caso você ja tenha o Grunt instalado remova-o com os seguintes comandos:

```bash
npm uninstall -g grunt
```

- Se por acaso você não tiver permissão para desinstalar, provavelmente vai precisar usar o sudo(para mac) para windows basta iniciar o terminal como administrador:

```bash
sudo npm uninstall -g grunt
```

- Após isso, instale o Grunt com o comando: 

```bash
npm install -g grunt-cli
```

- Agora você já tem o comando grunt disponível no seu terminal o/

Perceba que foi instalado o grunt-cli e não o grunt. Isso permite que você tenha versões diferentes do Grunt rodando para vários projetos sem maiores problemas.

## Tá, mas e como ele funciona?

Para o Grunt funcionar, você vai precisar criar dois arquivos na raiz do seu projeto: package.json e Gruntfile.js. (obs. isso caso você não esteja utilizando o odin, caso esteja estes arquivos ja existem no seguinte caminho:

### wp-content/themes/odin-master/src

- depois de entrar na pasta "src" pelo seu terminal de o seguinte comando para instalar o grunt:

```bash
npm install
```

- após esse processo seu grunt esta instalado.

- lembrando que o arquivo config.rb que esta na pasta src é o arquivo que vai rodar para ser compilado.

- Criando um arquivo css diferente para personalização para ser compilado.
vá até a pasta wp-content/themes/odin-master/assets/sass e crie um arquivo nomedoarquivo.scss lembrando que esse arquivo tem que esta com a mesma estrutura do editor-style.scss, caso você não queira criar um arquivo personalizado, você poderá usar o editor-style.scss.

obs.: para esse arquivo SCSS seja reconhecido no caso do sublime você deve instalar o Package Control [Package Control ](https://sublime.wbond.net/installation) 

- Mais não acabou, para que seu arquivo css faça alterações na página vc precisa chamar ele. Então vamos lá:
vá na pasta wp-content/themes/odin-master/assets/ abra o arquivo "style.scss" e procure o comentário '// Odin Core Styles ' abaixo do @import " adin/core " adicione seu arquivo ex.: @import "seuarquivo"

- após isso é só digitar na linha de comando do terminal:

```bash
grunt watch
```

- e pronto seu arquivo ja esta sendo compilado e sendo observado pelo grunt.

***

caso não esteja usando o odin crie os seguintes arquivos:

## O package.json

O package.json é um arquivo do Node.JS. Nele estarão algumas informações sobre o seu projeto e os plugins que o Grunt vai utilizar.

O seu package.json deve se parecer com isso:

```
{
  "name": "project_name",
  "version": "1.0.0",
  "title": "Project Title",
  "homepage": "http://www.yoursite.com.br"
}
```

Preencha name, version, title e homepage conforme o seu projeto.

## O Gruntfile.js

O Gruntfile.js é o arquivo de configuração do Grunt. Nele você vai dizer tudo o que o Grunt deve fazer. 

Seu arquivo Gruntfile.js deve ter a seguinte estrutura:

```js
module.exports = function( grunt ) {
 
  grunt.initConfig({
    // Tasks que o Grunt deve executar
  });
};
```

Agora que você tem os dois arquivos necessários, vamos ver o Grunt funcionando!

exemplo de como criar um projeto do zero com o grunt, sua estrutura de arquivos para compilação.

# GruntJS na prática

Vamos criar um pequeno projeto para testar algumas funcionalidades do Grunt. Para CSS, vamos utilizar SASS. Ao final deste tutorial, você estará apto a aplicar o uso do Grunt nos seus projetos sem medo!

Crie um diretório onde ficarão todos os arquivos do projeto. Vamos chamá-lo de grunt-test.

Dentro desse diretório, crie os arquivos package.json, Gruntfile.js e index.html.

Crie também um diretório assets (onde ficarão nossos arquivos CSS e JS). Dentro de assets crie 2 diretórios: _js, _sass. Nesses diretórios ficarão os nossos arquivos fonte, que irão gerar os diretórios js e css com os arquivos finais.

No diretório _js, crie um arquivo chamado scripts.js; e em _sass, crie um arquivo com o nome de style.sass.

A estrutura deve ficar assim:

```
grunt-test (dir)
  |_ index.html
  |_ package.json
  |_ Gruntfile.js
  |_ assets (dir)
    |_ _js (dir)
      |_ scripts.js
    |_ _sass (dir)
      |_ style.sass
```

Com os arquivos criados, vamos instalando os plugins do Grunt conforme a nossa necessidade.

PS.: Esses comandos devem ser dados na raiz do seu projeto, onde se encontram os arquivos package.json e o Gruntfile.js.

Comece instalando o grunt:

`npm install grunt --save-dev`

Esse comando instala o grunt localmente para o seu projeto e grava uma referência para ele em devDependencies, no arquivo package.json, que agora está com essa estrutura:

```
{
  "name": "project_name",
  "version": "1.0.0",
  "title": "Project Title",
  "homepage": "http://www.yoursite.com.br",
  "devDependencies": {
    "grunt": "~0.4.1"
  }
}
```

Veja que foi adicionado as linhas 6-8 sem você precisar mexer no arquivo.

Se você perceber, também foi criado um novo diretório na raiz do seu projeto chamado node_modules. Nesse diretório ficarão os arquivos de todos os módulos que você instalar usando o npm (inclusive os plugins do Grunt).

É importante usar o –save-dev, pois se você estiver trabalhando com versionamento no seu projeto, não vai precisar incluir o diretório node_modules. Com os módulos listados no arquivo package.json, se você rodar o comando npm install na raiz do seu projeto, todos os módulos que estiverem listados ali serão automaticamente instalados.

Vamos colocar algum conteúdo nos nossos arquivos para ver o grunt funcionando.

# Estrutura do index.html

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="utf-8">
  <title>Teste com GruntJS</title>
  <link href="assets/css/style.css" rel="stylesheet" />
</head>
<body>
  <h1>Teste com GruntJS</h1>
  <script src="main.js"></script>
</body>
</html>
```

”Mas esses arquivos style.css e main.js nem existem! Tá locão?”

Não, não estou locão. Esses arquivos serão gerados pelo Grunt. Logo veremos isso :)

# Estrutura do arquivo assets/_sass/style.sass

```sass
@charset "utf-8"
 
body
  margin: 0
  padding: 0
 
h1
  font: 13px Arial, sans-serif
  color: #333`
```

# Estrutura do arquivo assets/_js/scripts.js

```js
(function( window, document, undefined ){
  var obj = function() {
    return {
 
      init : function() {
        console.log( this.soma_valor( 3, 5 ) );
      }, // init
 
 
      soma_valor : function( num1, num2 ) {
        return num1 + num2;
      } // soma_valor
 
    }; // return
  }; // obj
 
  obj().init();
})( window, document );
```

Agora vamos configurar o arquivo Gruntfile.js, dizendo a ele o que deve fazer com nossos arquivos fonte.

# Minificação

Vamos dizer ao Grunt que ele deve minificar nosso arquivo scripts.js e gerar um novo arquivo chamado main.js em assets/js/.

O primeiro passo é instalar o plugin que faz a minificação, que chama-se grunt-contrib-uglify (você pode encontrar todos os plugins disponíveis para o Grunt nesse link).

Para instalar o uglify, use o mesmo esquema para instalar o grunt:

```bash
npm install grunt-contrib-uglify --save-dev
```

O uglify também será adicionado ao seu arquivo package.json.

Agora deixe seu arquivo GruntJS dessa forma:

```js
module.exports = function( grunt ) {
 
  grunt.initConfig({
 
    uglify : {
      options : {
        mangle : false
      },
 
      my_target : {
        files : {
          'assets/js/main.js' : [ 'assets/_js/scripts.js' ]
        }
      }
    } // uglify
 
  });
 
 
  // Plugins do Grunt
  grunt.loadNpmTasks( 'grunt-contrib-uglify' );
 
 
  // Tarefas que serão executadas
  grunt.registerTask( 'default', [ 'uglify' ] );
 
};
```

O que está acontecendo aqui?

Muito simples: Dentro de grunt.initConfig(), você vai passar as configurações dos plugins instalados no formato de objeto Javascript (JSON). No caso, só temos o uglify por enquanto. 

Como eu vou saber as opções que eu posso utilizar?

Se você for até o site do Grunt e clicar no link “Plugins”, vai perceber que cada plugin tem um link que leva à uma página com a documentação de como usá-lo. No caso do uglify, a [página é essa.](https://npmjs.org/package/grunt-contrib-uglify)

O “my_target” são as configurações dos arquivos que serão minificados. Não precisa ser “my_target”. Ali você pode colocar o nome que preferir.

Dentro de my_target, em “files”, você passa os arquivos que vai minificar. Primeiro você passa o destino (assets/js/main.js) e depois os arquivos de origem, na ordem em que devem ser minificados, no formato array.

Logo após o grunt.initConfig(), você vai carregar as os plugins do Grunt e criar as tarefas que serão executadas no terminal. O loadNpmTasks carrega o plugin e o registerTask criar a tarefa.

No registerTask, o primeiro parâmetro é o nome da tarefa e o segundo parâmetro é um array com as tarefas que serão executadas ao rodar esse comando.

No nosso exemplo, ao executarmos o comando grunt no terminal, ele vai executar a tarefa “default”, que é padrão dele. Fazendo isso, será criado o arquivo assets/js/main.js, já minificado.

# Compilação do SASS

Para compilar o SASS, vamos usar o plugin grunt-contrib-sass. Para instalar:

```bash
npm install grunt-contrib-sass --save-dev
```

Vamos configurá-lo no Gruntfile.js assim:

```js
module.exports = function( grunt ) {
 
  grunt.initConfig({
 
    uglify : {
      options : {
        mangle : false
      },
 
      my_target : {
        files : {
          'assets/js/main.js' : [ 'assets/_js/scripts.js' ]
        }
      }
    }, // uglify
 
 
 
    sass : {
      dist : {
        options : { style : 'compressed' },
        files : {
          'assets/css/style.css' : 'assets/_sass/style.sass'
        }
      }
    } // sass
 
  });
 
 
  // Plugins do Grunt
  grunt.loadNpmTasks( 'grunt-contrib-uglify' );
  grunt.loadNpmTasks( 'grunt-contrib-sass' );
 
 
  // Tarefas que serão executadas
  grunt.registerTask( 'default', [ 'uglify', 'sass' ] );
 
};
```

Inserimos a tarefa, dizemos que vai gerar o arquivo comprimido (em style : “compressed”), incluímos o plugin e adicionamos a tarefa “sass” na nossa task default.

Rodando novamente o grunt, agora será gerado novamente o main.js minificado e também o assets/css/style.css compilado e comprimido.

“Oooohhhh! Que legaaaaal! Mas toda vez que eu alterar algum arquivo eu vou ter que ficar executando o comando grunt no terminal?”

SIM! Mentira :P O Grunt tem um plugin chamado watch, que fica “assistindo” os arquivos que serão alterados e executa a task que você mandar automaticamente. Vamos ver como ele fuciona!

# Watch

```bash
npm install grunt-contrib-watch --save-dev
```

Configurando a tarefa:

```js
module.exports = function( grunt ) {
 
  grunt.initConfig({
 
    uglify : {
      options : {
        mangle : false
      },
 
      my_target : {
        files : {
          'assets/js/main.js' : [ 'assets/_js/scripts.js' ]
        }
      }
    }, // uglify
 
 
 
    sass : {
      dist : {
        options : { style : 'compressed' },
        files : {
          'assets/css/style.css' : 'assets/_sass/style.sass'
        }
      }
    }, // sass
 
 
 
    watch : {
      dist : {
        files : [
          'assets/_js/**/*',
          'assets/_sass/**/*'
        ],
 
        tasks : [ 'uglify', 'sass' ]
      }
    } // watch
 
  });
 
 
  // Plugins do Grunt
  grunt.loadNpmTasks( 'grunt-contrib-uglify' );
  grunt.loadNpmTasks( 'grunt-contrib-sass' );
  grunt.loadNpmTasks( 'grunt-contrib-watch' );
 
 
  // Tarefas que serão executadas
  grunt.registerTask( 'default', [ 'uglify', 'sass' ] );
 
  // Tarefa para Watch
  grunt.registerTask( 'w', [ 'watch' ] );
 
};
```

Para configurar o watch, fizemos o seguinte: configuramos a tarefa normalmente, passando em files os arquivos que devem ser assistidos (todos os arquivos dentro de assets/_js e assets/_sass) e incluímos o plugin. Mas na hora de configurar a task, fizemos uma magia diferente:

Eu criei uma nova task chamada “w” que vai rodar a task “watch”. Quando eu digitar “grunt w” no terminal, ele vai rodar a task watch, que tem acoplada a ela as tasks “uglify” e “sass”. Olha que doido! E para parar de assistir, pressione Ctrl + C.

Isso é para você ter uma ideia do poder do Grunt. Em uma única ferramenta, você consegue fazer o que quiser. Dei alguns exemplos bem básicos de coisas que se usa no dia-a-dia. Mas o Grunt tem muito mais! Pesquise nos plugins dele. Você vai encontrar plugins para deploy via SSH, FTP, concatenar arquivos, minificar somente CSS, minificar imagens, usar zip, gzip, curl, entre milhões de tarefas que ele pode fazer!
