O Odin utiliza o automatizador de tarefas [Gulp](http://gulpjs.com) para compilar arquivos de JS, SASS e etc. 

## Requisitos

Para fazer o uso do [Gulp](http://gulpjs.com) é necessário ter instalado em seu computador:

1. **[Node.js](https://nodejs.org/en)**. Baixe e instale-o.
2. **[Gulp](http://gulpjs.com)**. Instale-o globalmente `$ npm install -g gulp-cli`. _(Responsável por executar comandos gulp)_
3. **[Bower](https://bower.io)**. Instale-o globalmente `$ npm install -g bower`. _(Responsável por executar comandos bower)_

Agora é necessário instalar as dependências local, tenha certeza de estar no diretório raiz do projeto antes de executar os seguintes comandos:

4. **Pacotes Node**. `$ npm install`. _(Dependências definidas no arquivo [package.json](https://github.com/wpbrasil/odin/blob/master/packages.json).)_
4. **Pacotes Bower**. `$ bower install`. _(Dependências definidas no arquivo [bower.json](https://github.com/wpbrasil/odin/blob/master/bower.json).)_


## Comandos disponíveis

| Comando          | Descrição                                                                                  |
| ---              | ---                                                                                        |
| `$ gulp`         | Compila todos os arquivos. `src/*` para `assets/`                                          |
| `$ gulp serve`   | Compila todos os arquivos e inicia _serve_ com [Browser-sync](https://www.browsersync.io). |
| `$ gulp dist`    | Gera arquivos para ser distríbudos. `/dist`.                                               |
| `$ gulp docs`    | Gera documentação em HTML. `src/docs` para `assets/docs`.                                  |
| `$ gulp scripts` | Valida e compila arquivos JS. `src/js` para `assets/js`                                    |
| `$ gulp styles`  | Compila arquivos SASS/SCSS para CSS `src/scss` para `assets/css`                           |
| `$ gulp images`  | Otimiza arquivos imagens JPG, PNG e GIF. `src/img` para `assets/img`                       |
| `$ gulp fonts`   | Compila arquivos fonts. `src/fonts` para `assets/fonts`.                                   |

## Links

* [Por que usar Gulp?](http://imasters.com.br/desenvolvimento/por-que-usar-gulp)
* [Browser-sync, indispensável para desenvolver sites em vários dispositivos](http://blog.caelum.com.br/browser-sync-indispensavel-para-desenvolver-sites-em-varios-dispositivos)