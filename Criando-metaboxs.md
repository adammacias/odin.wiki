!Preciso terminar de documentar isso depois!

Exemplo de metaboxs:

    $videos_metabox = new Odin_Metabox( 'test', 'Teste' );
    $videos_metabox->set_fields(
        array(
            array(
                'id' => 'test_text',
                'name' => 'Test Text',
                'description' => 'Descrição do campo de text',
                'type' => 'text',
                'default' => 'Valor padrão opcional'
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
            )
        )
    );

Exemplo do Hook para adicionar campos personalizados:

    function odin_custom_metabox_fields( $type, $id, $current, $options ) {
        // Custom fields.
    }

    add_action( 'odin_metabox_test', 'odin_custom_metabox_fields', 1, 4 );
