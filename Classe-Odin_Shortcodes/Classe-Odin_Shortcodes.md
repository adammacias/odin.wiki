## Instalação: ##

Adicione a seguinte linha em seu `functions.php`

```php
require_once get_template_directory() . '/core/classes/class-shortcodes.php';
```

## Bootstrap Shortcodes: ##

O Odin possui o [Bootstrap 3](http://getbootstrap.com) implementado. Preparamos shortcodes com os principais componentes do bootstrap para facilitar o desenvolvimento.

Caso não conheça os componentes em questão, visite a [documentação do Bootstrap](http://getbootstrap.com/getting-started/) para ter uma explicação detalhada sobre cada um deles.

Também é possível utilizar os shortcodes sem o bootsrap, mas lembre-se que neste caso **você precisará implementar as classes do CSS** manualmente.


### Botões ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/buttons/)

```
[button]Text[/button]
```

**Parametros:**
* `type` tipo do botão, aceita os valores: _default_, _primary_, _success_, _info_, _warning_, _danger_ e _link_.
* `size` define o tamanho, aceita os valores: _lg_, _sm_ e _xs_.
* `link` aceita a entrada de uma URL/Link.
* `class` permite que adicione classes no botão.
* `tooltip` permite adicionar um texto que irá aparecer como tooltip.
* `direction` funciona apenas com tooltip e serve para definir a posição que irá aparecer, aceita os valores: _top_, _right_, _left_, _bottom_.

**Exemplo:**

### Grupo de botões ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/button-groups/)

```
[button_group][button]Text[/button][button]Text[/button][/button_group]
```

**Parametros:**
* type` tipo do grupo, aceita os valores: _group_ e _vertical_.
* `size` define o tamanho dos botões, aceita os valores: _lg_, _sm_ e _xs_.
* `justified` faz com que o tamanho dos botões ocupem toda a área na horizontal, é booleano, aceita _true_.

### Alertas: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/alerts/)

```
[alert]Message[/alert]
```

**Parametros:**
* `type` tipo do alerta, aceita os valores: _success_, _info_, _warning_ e _danger_.
* `close` adiciona um botão para fechar o alerta, é booleano, aceita _true_.

### Etiquetas: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/labels/)

```
[label]Message[/label]
```

**Parametros:**
* `type` tipo do label, aceita os valores: _default_, _primary_, _success_, _info_, _warning_ e _danger_.

### Badges: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/badges/)

```
[badge]123[/badge]
```

### Icons: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/icons/)

```
[icon]
```

**Parametros:**
* type tipo do ícone, aceita os valores:
 * _adjust_
 * _align-center_
 * _align-justify_
 * _align-left_
 * _align-right_
 * _arrow-down_
 * _arrow-left_
 * _arrow-right_
 * _arrow-up_
 * _asterisk_
 * _backward_
 * _ban-circle_
 * _barcode_
 * _bell_
 * _bold_
 * _book_
 * _bookmark_
 * _briefcase_
 * _bullhorn_
 * _calendar_
 * _camera_
 * _certificate_
 * _check_
 * _chevron-down_
 * _chevron-left_
 * _chevron-right_
 * _chevron-up_
 * _circle-arrow-down_
 * _circle-arrow-left_
 * _circle-arrow-right_
 * _circle-arrow-up_
 * _cloud_
 * _cloud-download_
 * _cloud-upload_
 * _cog_
 * _collapse-down_
 * _collapse-up_
 * _comment_
 * _compressed_
 * _copyright-mark_
 * _credit-card_
 * _cutlery_
 * _dashboard_
 * _download_
 * _download-alt_
 * _earphone_
 * _edit_
 * _eject_
 * _envelope_
 * _euro_
 * _exclamation-sign_
 * _expand_
 * _export_
 * _eye-close_
 * _eye-open_
 * _facetime-video_
 * _fast-backward_
 * _fast-forward_
 * _file_
 * _film_
 * _filter_
 * _fire_
 * _flag_
 * _flash_
 * _floppy-disk_
 * _floppy-open_
 * _floppy-remove_
 * _floppy-save_
 * _floppy-saved_
 * _folder-close_
 * _folder-open_
 * _font_
 * _forward_
 * _fullscreen_
 * _gbp_
 * _gift_
 * _glass_
 * _globe_
 * _hand-down_
 * _hand-left_
 * _hand-right_
 * _hand-up_
 * _hd-video_
 * _hdd_
 * _header_
 * _headphones_
 * _heart_
 * _heart-empty_
 * _home_
 * _import_
 * _inbox_
 * _indent-left_
 * _indent-right_
 * _info-sign_
 * _italic_
 * _leaf_
 * _link_
 * _list_
 * _list-alt_
 * _lock_
 * _log-in_
 * _log-out_
 * _magnet_
 * _map-marker_
 * _minus_
 * _minus-sign_
 * _move_
 * _music_
 * _new-window_
 * _off_
 * _ok_
 * _ok-circle_
 * _ok-sign_
 * _open_
 * _paperclip_
 * _pause_
 * _pencil_
 * _phone_
 * _phone-alt_
 * _picture_
 * _plane_
 * _play_
 * _play-circle_
 * _plus_
 * _plus-sign_
 * _print_
 * _pushpin_
 * _qrcode_
 * _question-sign_
 * _random_
 * _record_
 * _refresh_
 * _registration-mark_
 * _remove_
 * _remove-circle_
 * _remove-sign_
 * _repeat_
 * _resize-full_
 * _resize-horizontal_
 * _resize-small_
 * _resize-vertical_
 * _retweet_
 * _road_
 * _save_
 * _saved_
 * _screenshot_
 * _sd-video_
 * _search_
 * _send_
 * _share_
 * _share-alt_
 * _shopping-cart_
 * _signal_
 * _sort_
 * _sort-by-alphabet_
 * _sort-by-alphabet-alt_
 * _sort-by-attributes_
 * _sort-by-attributes-alt_
 * _sort-by-order_
 * _sort-by-order-alt_
 * _sound-5-1_
 * _sound-6-1_
 * _sound-7-1_
 * _sound-dolby_
 * _sound-stereo_
 * _star_
 * _star-empty_
 * _stats_
 * _step-backward_
 * _step-forward_
 * _stop_
 * _subtitles_
 * _tag_
 * _tags_
 * _tasks_
 * _text-height_
 * _text-width_
 * _th_
 * _th-large_
 * _th-list_
 * _thumbs-down_
 * _thumbs-up_
 * _time_
 * _tint_
 * _tower_
 * _transfer_
 * _trash_
 * _tree-conifer_
 * _tree-deciduous_
 * _unchecked_
 * _upload_
 * _usd_
 * _user_
 * _volume-down_
 * _volume-off_
 * _volume-up_
 * _warning-sign_
 * _wrench_
 * _zoom-in_
 * _zoom-out_

### Wells: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/wells/)

```
[well]Content[/well]
```

**Parametros:**
* `size` define o tamanho dos botões, aceita os valores: _lg_ e _sm_.

### Tabelas: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/tables/)

```
[table cols="#,Table heading" rows="1,Table cell"]
```

**Parametros:**
* `type` define o tipo de tabela, aceita os valores: _striped_, _hover_, _condensed_ e _responsive_.
* `border` adiciona borda na tabela, é booleano aceitando _border_
* `cols` lista dos títulos das colunas separados por , (virgula)
* `rows` lista de linhas de cada coluna separado por | (pipe) e cada item de lista separado por , (virgula)

### Grids: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/grids/)

```
row]
[col class="col-md-6"]Content left[/col]
[col class="col-md-6"]Content right[/col]
[/row]
```

**Parametros:**
* row **_não recebe parametros_**
* col
 * `class` recebe classes de grids do Twitter Bootstrap

### Progress Bar: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/progress-bar/)

```
[progress]
```

**Parametros:**
* `type` define o tipo de barra, aceita os valores: _success_, _info_, _warning_ e _danger_.
* `class` permite adicionar classes na barra, por exemplo: _progress-striped_ e _active_.
* `value` define o valor em qual a barra deve estar preenchida, o padrão é _50_.
* `max` define o valor máximo de preenchimento da barra, o padrão é _100_.
* `min` define o valor mínimo de preenchimento da barra, o padrão é _0_.

### Painéis: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/panels/)

```
[panel][panel_body]Content[/panel_body][/panel]
```

**Parametros:**
* panel:
 * `type` define o tipo de painel, aceita os valores: _default_, _primary_, _success_, _info_, -warning_ e _danger_.

### Abas: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/tabs/)

```
[tabs]
[tab id="id" active="true"]Title[/tab]
[/tabs]
[tab_contents]
[tab_content id="id" active="true"]
Content
[/tab_content]
[/tab_contents]
```

**Parametros:**
* tabs **_não recebe parametros_**
* tab
 * `title` define o nome do conjunto de abas.
* tab_contents **_não recebe parametros_**
* tab_content
 * `id` define o ID do conteúdo da aba (precisa ser o mesmo adicionado na aba).
 * `active` campo booleano que define qual conteúdo de aba será marcada como ativo.

### Accordion: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/accordions-collapses/)

```
[accordions id="my-accordion"]
[accordion id="my-accordion" title="title"]
Content
[/accordion]
[accordion id="my-accordion" title="title"]
Content
[/accordion]
[/accordions]
```

**Parametros:**
* accordions
 * `id` define ID da sanfona, o padrão é _odin-accordion_.
* accordion
 * `id` deve ser o mesmo ID da sanfona, o padrão é _odin-accordion_.
 * `title` define o título da sanfona.
 * `type` define o tipo de sanfona, aceita os valores: _default_, _primary_, _success_, _info_,  _warning_ e _danger_.
 * `active` campo booleano que define qual aba será marcada como ativa

### Tooltips: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/tooltips/)

```
[tooltip title="Text"]Content[/tooltip]
```

**Parametros:**
* `title` define o conteúdo que será usado no tooltip.
* `link` define o link/URL do tooltip, o padrão é _#_.
* `direction` define a posição que o tooltip irá aparecer, aceita os valores: _top_, _right_, _left_ e _bottom_, o _padrão_ e _top_.

### QR Code: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/qr-codes/)

Cria um QR Code utilizando o goqr.me.

```
[qrcode data="Text"]
```

**Parametros:**
* `data` define o conteúdo que será usado para criar o QR Code, podendo ser um texto ou até mesmo um link.
* `size` define o tamanho do QR Code, o padrão é _150x150_.
* `title` configura um título para a imagem do QR Code.

## Google Shortcodes ##

### Mapas: ###
[Veja exemplos e o demo](http://wpod.in/demo/shortcodes/maps/)

```
[map]
```

**Parametros:**
* id configura o ID do mapa (útil apenas quando é necessário mais de um mapa na mesma página), o padrão é _odin_gmap_.
* `latitude` define a latitude da localização no mapa, o padrão é _0_.
* `longitude` define a longitude da localização no mapa, o padrão é _0_.
* `zoom` define o zoom do mapa, o padrão é _10_.
* `width` define a largura do mapa, o padrão é _600_.
* `height` define a altura do mapa, o padrão é _400_.
* `maptype` define o tipo de mapa, aceita os valores _ROADMAP_, _SATELLITE_, _HYBRID_ e _TERRAIN_, o padrão é _ROADMAP_.
* `address` utilizado no lugar de latitude e longitude, define o endereço no formato de texto.
* `kml` aceita o link/URL de um arquivo em KML.
* `kmlautofit` campo booleano que força o zoom sobrescrever o zoom do arquivo KML.
* `marker` campo booleano que ativa o marcador da posição do mapa, o padrão é _false_.
* `markerimage` usado para definir um link/URL de imagem para ser utilizado como `marcador, funciona apenas com o marker como true.
* `traffic` campo booleano que pode exibir o tráfego no mapa, o padrão é _false_.
* `bike` campo booleano que pode exibir as rodas para bicicletas no mapa, o padrão é _false_.
* `fusion` define um ID de um “Fusion Table Layer“, o padrão é _vazio(null)_.
* `infowindow` define um texto que aparece ao clicar no marcador, funciona apenas com o marker como true.
* `infowindowdefault` campo booleano que abre a caixa de texto de infowindow ao carregar o mapa (sem precisar de clique), o padrão é false, funciona apenas com o marker como true e com o infowindow.
* `hidecontrols` campo booleano que desativa os controles do mapa, o padrão é _false_.
* `scale` campo booleano que desativa a escala do mapa, o padrão é _false_.
* `scrollwheel` opção booleana que ativa ou desativa o scroll do mouse para dar zoom no mata, o padrão é _true_.

## Helpers ##

### Clear: ###
Adiciona um <br class="clear" /> no conteúdo para limpar o efeito do CSS float.

```
[clear]
```



### Código fonte: ###

`Odin_Shortcodes` esta localizado em [core/classes/class-shortcodes.php.](https://github.com/wpbrasil/odin/blob/master/core/classes/class-shortcodes.php)