## odin_site_title ##

`odin_site_title()` gera um título amigavel para SEO.

Esta função é usada no `<title>` dentro da sessão `<head>` no arquivo `header.php`

Na homepage deixa o título como:
```
Nome do site | Descrição
```

Nos demais é exibido:

```
Nome do post | Nome do site
```

Também insere o número da página atual:
```
Nome da sessão | Nome do site | Página N
```

## odin_head_cleanup ##

`odin_head_cleanup()` limpa a sessão `<head>` do WordPress.

Remove os seguintes itens:

* EditURI;
* wlwmanifest;
* windows live writer;
* WP Version Generator;
* Links de posts adjacentes;
* Link rel para index;
* Link rel de próximo post;
* Link rel de post anterior.

## odin_rss_version ##

`odin_rss_version()` remove o gerador de versão do WordPress no Feed.

## odin_remove_wp_widget_recent_comments_style ##

`odin_remove_wp_widget_recent_comments_style()` remove a injeção de CSS do Widget de comentários recentes.

Estes estilos devem ser inseridos pelo `style.css`.

## odin_remove_recent_comments_style ##

`odin_remove_recent_comments_style()` remove a injeção do Widget de comentários.

Estes estilos devem ser inseridos pelo `style.css`.

## odin_gallery_style ##

`odin_gallery_style()` remove a injeção de CSS das galerias do WordPress dentro dos posts.

Estes estilos já estão presentes no `style.css` compilado ou dentro do arquivo ```/sass/source/wpcore.scss```.

## odin_modify_category_rel ##

`odin_modify_category_rel()` remove o `rel="category tag"` e adiciona `rel="nofollow"` nos links de categorias do `the_category()` e widgets.

`rel="category tag"` não passa nas validações do W3C e por isso foi removido.

## odin_modify_tag_rel ##

`odin_modify_tag_rel()` remove o `rel="tag"` e adiciona `rel="nofollow"` nos links de tags do `the_tag()` e widgets.

rel="tag" não passa nas validações do W3C e por isso foi removido.

## Código Fonte ##

`Optimize` esta localizado em [inc/optimize.php](https://github.com/wpbrasil/odin/blob/master/inc/optimize.php)