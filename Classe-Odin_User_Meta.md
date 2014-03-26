Criar **user metas** sempre foi uma tarefa demorada e chata, entretanto no Odin é possível criar de forma bem simples utilizando a classe `Odin_User_Meta`.

## Instalação: ##

Adicione a seguinte linha no functions.php do seu tema:

```php
require_once get_template_directory() . '/core/classes/class-user-meta.php';
```

## Criando um User Meta: ##

Você deve instanciar a classe para criar o *user meta* da seguinte forma:

```php
$adicionais_user_meta = new Odin_User_Meta(
    'adicionais', // Slug/ID do User Meta (obrigatório)
    'Informações Adicionais', // Nome do User Meta  (obrigatório)
);
```

## Adicionando campos User Meta: ##

Adicione os campos utilizando o método `set_fields()` como por exemplo:

```php
$adicionais_user_meta->set_fields(
    array(
        array(
            'id'          => 'test_text',
            'label'       => __( 'Test Text', 'odin' ),
            'type'        => 'text',
            'description' => __( 'Descrição do campo de text', 'odin' )
        )
    )
);
```

Como é possível ver no exemplo, é necessário criar um *array* que irá conter os campos do nosso *User Meta*.  
Tipos de campo:

### Estão disponível os seguintes tipos de campo: ###

* [text](#wiki-text)
* [textarea](#wiki-textarea)
* [input](#wiki-input)
* [checkbox](#wiki-checkbox)
* [select](#wiki-select)
* [radio](#wiki-radio)
* [editor](#wiki-editor)
* [image](#wiki-image)
* [image_plupload](#wiki-image_plupload)
* [upload](#wiki-upload)
* [color](#wiki-color)
* [title](#wiki-title)
* [separator](#wiki-separator)

#### text ####

Cria um campo comum de texto.

```php
array(
    'id'          => 'your_id_name', // Obrigatório
    'label'       => __( 'Text Example', 'odin' ), // Obrigatório
    'type'        => 'text', // Obrigatório
    'attributes'  => array( // Opcional (atributos para input HTML/HTML5)
        'placeholder' => __( 'Some text here!' )
    ),
    'default'     => 'Default text', // Opcional
    'description' => __( 'Descrition Example', 'odin' ), // Opcional
)
```

#### textarea ####

Cria um campo de múltiplas linhas de texto.

```php
array(
    'id'          => 'your_id_name', // Obrigatório
    'label'       => __( 'Text Example', 'odin' ), // Obrigatório
    'type'        => 'textarea', // Obrigatório
    'attributes'  => array( // Opcional (atributos para input HTML/HTML5)
        'placeholder' => __( 'Some text here!' )
    ),
    'default'     => 'Default text', // Opcional
    'description' => __( 'Descrition Example', 'odin' ), // Opcional
)
```

#### input ####

Cria um campo input em HTML que aceita os tipos do HTML5.

```php
array(
    'id'          => 'your_id_name', // Obrigatório
    'label'       => __( 'Text Example', 'odin' ), // Obrigatório
    'type'        => 'field', // Obrigatório
    'default'     => 'Default text', // Opcional
    'description' => __( 'Descrition Example', 'odin' ), // Opcional
    'attributes'  => array( // Opcional (atributos para input HTML/HTML5)
        'type'     => 'email',
        'required' => 'required',
        'class'    => 'regular-text',
        'styles'   => 'background: #444;'
    )
)
```

#### checkbox ####

Cria um campo de checkbox.

```php
array(
    'id'          => 'your_id_name', // Obrigatório
    'label'       => __( 'Text Example', 'odin' ), // Obrigatório
    'type'        => 'checkbox', // Obrigatório
    // 'attributes' => array(), // Opcional (atributos para input HTML/HTML5)
    'default'     => '', // Opcional (utilize 1 para deixar marcado como padrão)
    'description' => __( 'Descrition Example', 'odin' ), // Opcional
)
```

#### select ####

Cria um campo de select.

```php
array(
    'id'            => 'your_id_name', // Obrigatório
    'label'         => __( 'Text Example', 'odin' ), // Obrigatório
    'type'          => 'select', // Obrigatório
    // 'attributes' => array(), // Opcional (atributos para input HTML/HTML5)
    'default'       => 'three', // Opcional
    'description'   => __( 'Descrition Example', 'odin' ), // Opcional
    'options'       => array( // Obrigatório (adicione aque os ids e títulos)
        'one'   => 'One',
        'two'   => 'Two',
        'three' => 'Three',
        'four'  => 'Four'
    ),
)
```

#### radio ####

Cria um campo de radio.

```php
array(
    'id'          => 'your_id_name', // Obrigatório
    'label'       => __( 'Text Example', 'odin' ), // Obrigatório
    'type'        => 'radio', // Obrigatório
    // 'attributes' => array(), // Opcional (atributos para input HTML/HTML5)
    'default'     => 'three', // Opcional
    'description' => __( 'Descrition Example', 'odin' ), // Opcional
    'options'     => array( // Obrigatório (adicione aque os ids e títulos)
        'one'   => 'One',
        'two'   => 'Two',
        'three' => 'Three',
        'four'  => 'Four'
    ),
)
```

#### editor ####

Cria um campo com editor de texto.

```php
array(
    'id'          => 'your_id_name', // Obrigatório
    'label'       => __( 'Text Example', 'odin' ), // Obrigatório
    'type'        => 'editor', // Obrigatório
    'default'     => 'Default text', // Opcional
    'description' => __( 'Descrition Example', 'odin' ), // Opcional
    'options'     => array( // Opcional (aceita argumentos do wp_editor)
        'textarea_rows' => 10
    ),
)
```

Veja a lista de argumentos aceitos em `'options'` em [`wp_editor`](http://codex.wordpress.org/Function_Reference/wp_editor#Arguments).

Para utilizar este campo no seu tema é necessário utilizar a seguinte função:

```php
<?php echo wpautop( do_shortcode( get_user_meta( $user->ID,'your_id_name', true ); ) ); ?>
```

Desta forma a formação irá aparecer corretamente e também será possível usar shortcodes no editor.

#### image ####

Cria um campo para upload de imagem.

```php
array(
    'id'          => 'your_id_name', // Obrigatório
    'label'       => __( 'Text Example', 'odin' ), // Obrigatório
    'type'        => 'image', // Obrigatório
    'default'     => '', // Opcional (deve ser o id de uma imagem em mídia)
    'description' => __( 'Descrition Example', 'odin' ), // Opcional
)
```

Este campo salva apenas o ID da imagem e não o seu caminho completo. Sendo possível recuperar as informações das imagens utilizando as seguintes funções:

* [wp_get_attachment_image()](http://codex.wordpress.org/Function_Reference/wp_get_attachment_image)
* [wp_get_attachment_image_src()](http://codex.wordpress.org/Function_Reference/wp_get_attachment_image_src)
* [wp_get_attachment_metadata()](http://codex.wordpress.org/Function_Reference/wp_get_attachment_metadata)

Entre outras funções nativas do WordPress.

#### image_plupload ####

Cria um campo para múltiplo upload de imagens.

```php
array(
    'id'          => 'your_id_name', // Obrigatório
    'label'       => __( 'Text Example', 'odin' ), // Obrigatório
    'type'        => 'image_plupload', // Obrigatório
    'default'     => '', // Opcional (deve ser o id de uma imagem em mídias, separe os ids com virtula)
    'description' => __( 'Descrition Example', 'odin' ), // Opcional
)
```

Este campo salva os ids das imagens, separando cada um por virgula.

No seu tema é necessário converter essa informação para um *array* e assim utilizar as funções mostradas no campo image.  
Veja um exemplo de como utilizar:

```php
foreach ( explode( ',', $gallery ) as $image_id ) {
    // Sua mágica aqui!
}
```

#### upload ####

Cria um campo de upload de arquivo.

```php
array(
    'id'          => 'your_id_name', // Obrigatório
    'label'       => __( 'Text Example', 'odin' ), // Obrigatório
    'type'        => 'upload', // Obrigatório
    // 'attributes' => array(), // Opcional (atributos para input HTML/HTML5)
    'default'     => '', // Opcional (url de um arquivo)
    'description' => __( 'Descrition Example', 'odin' ), // Opcional
)
```

Diferente dos campos de `image` e `image_plupload` este campo salva a url do arquivo.

#### color ####

Cria um campo de seleção de cor.

```php
array(
    'id'          => 'your_id_name', // Obrigatório
    'label'       => __( 'Text Example', 'odin' ), // Obrigatório
    'type'        => 'color', // Obrigatório
    // 'attributes' => array(), // Opcional (atributos para input HTML/HTML5)
    'default'     => '#ffffff', // Opcional (cor em hexadecimal)
    'description' => __( 'Descrition Example', 'odin' ), // Opcional
)
```

#### title ####

Cria um campo vazio que possui apenas título (serve para cria uma espécie de sessão dentro dos User Metas).

```php
array(
    'id'   => 'your_id_name', // Obrigatório
    'label'=> __( 'Text Example', 'odin' ), // Obrigatório
    'type' => 'title', // Obrigatório
)
```

#### separator ####

Cria um separador entre os campos (ajuda com a criação de sessões dentro dos User Metas).

```php
array(
    'id'   => 'separator1', // Obrigatório
    'type' => 'separator' // Obrigatório
)
```

## Utilizando os campos de User Meta no seu tema: ##

Para recuperar a informação de um campo do *User Meta* use a função [`get_user_meta()`](https://codex.wordpress.org/Function_Reference/get_user_meta);

Exemplo para pegar o valor do *User Meta* `your_id_name`:

```php
<?php get_user_meta( $user->ID,'your_id_name', true ); ?>
```

## Código fonte: ##

`Odin_User_Meta` está localizado em [`core/classes/class-user-meta.php`](https://github.com/wpbrasil/odin/blob/master/core/classes/class-user-meta.php).
