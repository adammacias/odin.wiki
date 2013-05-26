Criar [Metabox](http://codex.wordpress.org/Function_Reference/add_meta_box) no Odin é uma tarefa bem simples.

Você deve chamar a classe em seu `functions.php` para que seja possível criar as Metaboxes:

    require_once get_template_directory() . '/core/classes/class-metabox.php';

Devemos instanciar a classe para criar as Metaboxes:

    $videos_metabox = new Odin_Metabox(
        'videos', // Slug/ID do Metabox (obrigatório)
        'Videos Configurações', // Nome do Metabox  (obrigatório)
        'post', // Slug do Post Type (opcional)
        'normal', // Contexto (opções: normal, advanced, ou side) (opcional)
        'high' // Prioridade (opções: high, core, default ou low) (opcional)
    );

Depois basta configurar os campos das Metaboxes da seguinte forma:

    $videos_metabox->set_fields(
        array(
            array(
                'id' => 'test_text', // ID do campo (obrigatório)
                'name' => 'Test Text', // Nome (obrigatório)
                'description' => 'Descrição do campo de text', // Descrição (opcional)
                'type' => 'text', // Tipo de campo (obrigatório)
                'default' => 'Valor padrão opcional' // Valor padrão (opcional)
            ),
            array(
                'id' => 'test_textarea',
                'name' => 'Test Textarea',
                'description' => 'Descrição do campo de textarea',
                'type' => 'textarea'
            ),
            array(
                'id' => 'test_checkbox',
                'name' => 'Test Checkbox',
                'description' => 'Descrição do campo de checkbox',
                'type' => 'checkbox'
            ),
            array(
                'id' => 'test_select',
                'name' => 'Test Select',
                'description' => 'Descrição do campo de select',
                'type' => 'select',
                'options' => array(
                    'opt1' => 'Opção 01',
                    'opt2' => 'Opção 02',
                    'opt3' => 'Opção 03',
                    'opt4' => 'Opção 04',
                    'opt5' => 'Opção 05',
                )
            ),
            array(
                'id' => 'test_radio',
                'name' => 'Test Radio',
                'description' => 'Descrição do campo de radio',
                'type' => 'radio',
                'options' => array(
                    'opt1' => 'Opção 01',
                    'opt2' => 'Opção 02',
                    'opt3' => 'Opção 03',
                    'opt4' => 'Opção 04',
                    'opt5' => 'Opção 05',
                )
            ),
            array(
                'id' => 'test_image',
                'name' => 'Test Image',
                'description' => 'Descrição do campo de image.',
                'type' => 'image'
            ),
            array(
                'id' => 'test_editor',
                'name' => 'Test Editor',
                'description' => 'Descrição do campo de editor.',
                'type' => 'editor'
            ),
            array(
                'id' => 'test_upload',
                'name' => 'Test Upload',
                'description' => 'Descrição do campo de upload.',
                'type' => 'upload'
            ),
            array(
                'id' => 'test_color',
                'name' => 'Test Color',
                'description' => 'Descrição do campo de color.',
                'type' => 'color'
            ),
            array(
                'id' => 'test_image_plupload',
                'name' => 'Test Image Plupload',
                'description' => 'Descrição do campo de image plupload.',
                'type' => 'image_plupload'
            )
        )
    );

Estão disponíveis por padrão os tipos de campos: `text`, `textarea`, `checkbox`, `select`, `radio`, `image`, `editor`, `upload` e `color`.

Para adicionar campos personalizados é necessário usar o hook `odin_metabox_SLUG`. O "SLUG" deve ser o ID da metabox.

Exemplo de como funciona o hook:

    /**
     * Exemplo de campo personalizado no Odin.
     *
     * @param  string $type    Nome do tipo de campo.
     * @param  string $id      ID do campo.
     * @param  string $current Valor salvo
     * @param  string $options Opções (opcional)
     *
     * @return string          HTML do campo.
     */
    function odin_custom_metabox_fields( $type, $id, $current, $options ) {
        // Exemplo HTML5 email:
        if ( 'email' == $type ) {
            echo sprintf( '<input type="email" id="%1$s" name="%1$s" value="%2$s" />', $id, esc_attr( $current ) );
        }
    }

    // Observe como deve ser o hook para o metabox com id "videos":
    add_action( 'odin_metabox_videos', 'odin_custom_metabox_fields', 1, 4 );
    // "1" marca a prioridade do Metaboxs e o valor "4" a quantidade de argumentos do metaboxs.
    // Observe que pegamos 4 argumentos: $type, $id, $current e $options.

**Recuperando a informação de um Metabox**

Para recuperar a informação de um Metabox use `get_post_meta();`

Exemplo para pegar o valor do Metabox `test_text` dentro de um loop:

`get_post_meta(get_the_ID(),'test_text', true);`
