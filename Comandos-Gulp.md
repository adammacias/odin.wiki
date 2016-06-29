O Odin utiliza o automatizador de tarefas [Gulp](http://gulpjs.com) para compilar arquivos de JS, SASS e etc. 

## Requisitos

Para fazer o uso do [Gulp](http://gulpjs.com) é necessário ter instalado em seu computador:

1. **[Node.js](https://nodejs.org/en)**. Instale-o em seu computador.
2. **[Gulp](http://gulpjs.com)**. Instale-o globalmente com o comando `$ npm install -g gulp-cli`. _(Responsável por executar tarefas gulp)_
3. **[Browser-sync](https://www.browsersync.io)**. Instale-o globalmente com o comando `$ npm install -g browser-sync`. _(Responsável por fazer live reload)_
4. **Dependências**. Navegue até o diretório raiz do projeto e instale-os com o comando `$ npm install`. _(Esse comando irá instalar todas as dependências definidas no arquivo [package.json](https://github.com/wpbrasil/odin/blob/master/packages.json).)_


## Comandos disponíveis

| Comando          | Descrição                                                                        |
| ---              | ---                                                                              |
| `$ gulp`         | Compila todos os arquivos e inicia _serve_ de desenvolvimento com _live reload_. |
| `$ gulp compile` | Compila todos os arquivos. `src/*` para `assets/`                                |
| `$ gulp docs`    | Gera documentação em HTML. `src/docs` para `assets/docs`.                        |
| `$ gulp scripts` | Compila com validação arquivos de scripts JS. `src/js` para `assets/js`          |
| `$ gulp styles`  | Compila arquivos SASS/SCSS para CSS `src/scss` para `assets/css`                 |
| `$ gulp images`  | Otimiza arquivos de imagens JPG, PNG ou GIF. `src/img` para `assets/img`         |
| `$ gulp fonts`   | Compila arquivos fonts `src/fonts` para `assets/fonts`.                          |


## Links

* [Por que usar Gulp?](http://imasters.com.br/desenvolvimento/por-que-usar-gulp)
* [Browser-sync, indispensável para desenvolver sites em vários dispositivos](http://blog.caelum.com.br/browser-sync-indispensavel-para-desenvolver-sites-em-varios-dispositivos)