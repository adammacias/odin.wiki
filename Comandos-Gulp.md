O Odin utiliza o automatizador de tarefas [Gulp](http://gulpjs.com) para compilar arquivos de JS, SASS e etc. 

## Requisitos

Para fazer o uso do [Gulp](http://gulpjs.com) é necessário ter instalado em seu computador:

1. **[Node.js](https://nodejs.org/en)**. Baixe e instale-o.
2. **[Gulp](http://gulpjs.com)**. Instale-o globalmente `$ npm install -g gulp-cli`. _(Responsável por executar tarefas gulp)_
3. **[Browser-sync](https://www.browsersync.io)**. Instale-o globalmente `$ npm install -g browser-sync`. _(Responsável por fazer live reload)_
4. **Dependências local**. Acesse o diretório raiz e instale-os `$ npm install`. _(Dependências definidas no arquivo [package.json](https://github.com/wpbrasil/odin/blob/master/packages.json).)_


## Comandos disponíveis

| Comando          | Descrição                                                                                                     |
| ---              | ---                                                                                                           |
| `$ gulp`         | Compila todos os arquivos. `src/*` para `assets/`                                                             |
| `$ gulp serve`   | Compila todos os arquivos e inicia _serve_ de desenvolvimento com [Browser-sync](https://www.browsersync.io). |
| `$ gulp docs`    | Gera documentação em HTML. `src/docs` para `assets/docs`.                                                     |
| `$ gulp scripts` | Valida e compila arquivos JS. `src/js` para `assets/js`                                                       |
| `$ gulp styles`  | Compila arquivos SASS/SCSS para CSS `src/scss` para `assets/css`                                              |
| `$ gulp images`  | Otimiza arquivos imagens JPG, PNG e GIF. `src/img` para `assets/img`                                          |
| `$ gulp fonts`   | Compila arquivos fonts. `src/fonts` para `assets/fonts`.                                                      |


## Links

* [Por que usar Gulp?](http://imasters.com.br/desenvolvimento/por-que-usar-gulp)
* [Browser-sync, indispensável para desenvolver sites em vários dispositivos](http://blog.caelum.com.br/browser-sync-indispensavel-para-desenvolver-sites-em-varios-dispositivos)