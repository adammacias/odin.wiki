![odin-logo-black-hoz](https://cloud.githubusercontent.com/assets/1139893/16431068/273e2ac8-3d55-11e6-8903-8d30e68c64d5.png)

[Odin](https://github.com/wpbrasil/odin) é um framework e tema base de código aberto _(Open Source)_ que chuta bundas e auxilia no desenvolvimento ágil de temas WordPress. Desenvolvido por [colaboradores](https://github.com/wpbrasil/odin/graphs/contributors) da comunidade WordPress Brasil [@wpbrasil](https://github.com/wpbrasil).

* [Website](http://wpod.in/) Página oficial do Odin.
* [Expo](http://expo.wpod.in/) Projetos feitos com Odin.
* [MIV](https://github.com/wpbrasil/odin-miv) Manual de Identidade Visual do Odin.
* [Wiki](https://github.com/wpbrasil/odin/wiki) Documentação do Odin.
* [Issues/Fórum](https://github.com/wpbrasil/odin/issues) Reporte bugs, dúvidas ou sugestões.
* [Changelog](https://github.com/wpbrasil/odin/blob/master/docs/CHANGELOG.md) Histórico de versões e alterações.

## Documentação

Documentação do framework Odin.

### Instalação

Envie a pasta **odin** para o diretório de temas do WordPress `wp-content/themes` ou simplesmente envie o [arquivo zipado](https://github.com/wpbrasil/odin/archive/master.zip) utilizando o instalador de temas do WordPress.

### Comandos

O Odin utiliza o [Gulp.js](http://gulpjs.com) para automatizar suas tarefas. [Veja como utilizar os comandos Gulp](https://github.com/adammacias/odin/wiki/Comandos-Gulp).

### Estrutura

Os principais diretórios do Odin são:

* **assets** Arquivos compilados _(CSS, docs, fonts, imagens, js e etc)_.
* **inc** Arquivos inclusos no tema _(Bibliotecas, shortcodes, widgets e etc)_.
* **languages** Arquivos de traduções do tema.
* **src** Arquivos fonte _(SCSS, docs, fonts, imagens, js e etc)_.

```
├───assets
│   ├───css
│   ├───docs
│   ├───fonts
│   ├───img
│   └───js
├───inc
│   ├───css
│   ├───js
│   ├───libraries
│   ├───shortcodes
│   ├───widgets
│   └───woocommerce
├───languages
├───src
│   ├───docs
│   ├───fonts
│   ├───img
│   ├───js
│   └───scss
└───template-parts
```

### Bibliotecas

* [Boostrap Navabar](#)
* [thumbnail-resizer](https://github.com/wpbrasil/odin/wiki/Redimensionando-a-imagem-destacada-(thumbnail)) Redimensionando Imagens / Redimensionando a imagem destacada (thumbnail)
* [Theme Options](https://github.com/wpbrasil/odin/wiki/Classe-Odin_Theme_Options) Opções personalizadas para o tema.
* [Post Types](https://github.com/wpbrasil/odin/wiki/Classe-Odin_Post_Type) Tipos de posts/páginas personalizados.
* [Taxonomies](https://github.com/wpbrasil/odin/wiki/Classe-Odin_Taxonomy) Taxonomias (Categorias, Tags e etc) personalizadas.
* [Metaboxes](https://github.com/wpbrasil/odin/wiki/Classe-Odin_Metabox) Opções para posts/páginas.
* [Forms](https://github.com/wpbrasil/odin/wiki/Classe-Odin_Contact_Form) Formulários de contato.
* [User Meta](https://github.com/wpbrasil/odin/wiki/Classe-Odin_User_Meta) Opções para perfis de usuários.
* [Post Status](https://github.com/wpbrasil/odin/wiki/Classe-Odin_Post_Status) Status de posts personalizados.
* [Term Meta](https://github.com/wpbrasil/odin/wiki/Classe-Odin_Term_Meta) Opções para termos.

### Shortcodes

* [Shortcodes](https://github.com/wpbrasil/odin/wiki/Classe-Odin_Shortcodes) Shortcodes integrados.

### Widgets

* class-odin-widget-like-box

### Hooks

* [Theme support options.](#/inc/theme-support.php)
* [WP Head and other cleanup functions.](#/inc/cleanup.php)
* [Register scripts and stylesheets.](#/inc/enqueue-scripts.php)
* [Register custom menus and menu walkers.](#/inc/menu.php)
* [Register sidebars/widget areas.](#/inc/sidebar.php)
* [Customize the WordPress admin and login menu.](https://github.com/wpbrasil/odin/wiki/Customizando-o-Admin) Personalizando o Admin do WordPress.
* [Automatically sets the post thumbnail.](#/inc/autoset-featured.php)

### Helpers

* [Custom templates tags.](#/inc/template-tags.php)
* [Custom comments loop.](#/inc/comments-loop.php)
* [Replace 'older/newer' post links with numbered navigation.](#/inc/pagination.php)
* [WooCommerce compatibility files.](#/inc/woocommerce.php)
* [Post functions.](#/inc/post.php)
* [Breadcrumbs function - no need to rely on plugins.](#/inc/breadcrumbs.php)