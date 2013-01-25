Este arquivo pode ser encontrado em `inc/optimize.php`

#### `odin_site_title()` ####

Gera um título amigavel para SEO.

Esta função é usada no `<title>` dentro da sessão `<head>` no arquivo `header.php`

Na homepage deixa o título como: `Nome do site | Descrição`  
Nos demais é exibido por exemplo como: `Nome do post | Nome do site`  
Também insere o número da página atual como por exemplo: `Nome da sessão | Nome do site | Página N`

#### `odin_head_cleanup()` ####

Limpa a sessão `<head>` do WordPress.

Remove:

* EditURI;
* wlwmanifest;
* windows live writer;
* WP Version Generator;
* Links de posts adjacentes;
* Link rel para index;
* Link rel de próximo post;
* Link rel de post anterior. 

#### `odin_rss_version` ####

Remove o gerador de versão do WordPress no Feed.

#### `odin_remove_wp_widget_recent_comments_style()` ####

Remove a injeção de CSS do Widget de comentários recentes.

Estes estilos devem ser inseridos pelo `style.css`.

#### `odin_remove_recent_comments_style()` ####

Também remove a injeção do Widget de comentários.

Estes estilos devem ser inseridos pelo `style.css`.

**Preciso validar se realmente precisa inserir isso duas vezes...**

#### `odin_gallery_style()` ####

Remove a injeção de CSS das galerias do WordPress dentro dos posts.

Estes estilos já estão presentes no `style.css` compilado ou dentro do arquivo `/sass/source/wpcore.scss`.

#### `odin_modify_category_rel()` ####

Remove o `rel="category tag"` e adiciona `rel="nofollow"` nos links de categorias do `the_category()` e widgets.

`rel="category tag"` não passa nas validações do W3C e por isso foi removido.

#### `odin_modify_tag_rel` ####

Remove o `rel="tag"` e adiciona `rel="nofollow"` nos links de tags do `the_tag()` e widgets.

`rel="tag"` não passa nas validações do W3C e por isso foi removido.
