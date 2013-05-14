Para construir **Opções do Tema** é necessário usar a classe `Odin_Theme_Options` que pode ser encontrada em `core/classes/class-theme-options.php`.

Basta incluir ela no `functions.php` do tema da seguinte forma:

    require_once get_template_directory() . '/core/classes/class-theme-options.php';

#### Criando uma página de Opções do Tema: ####

    $odin_theme_options = new Odin_Theme_Options( 'Título da Página', 'slug' );

#### Criando abas para a página de Opções do Tema: ####

    $odin_theme_options->set_tabs(
        array(
            array(
                'id' => 'odin_general', // ID da aba e nome do banco de dados para as opções.
                'title' => __( 'Configura&ccedil;&otilde;es', 'odin' ), // Título da aba.
            ),
            array(
                'id' => 'odin_adsense',
                'title' => __( 'Adsense', 'odin' )
            )
        )
    );

#### Criando opções para a página de Opções do Tema: ####

    $odin_theme_options->set_fields(
        array(
            'general_section' => array(
                'tab'   => 'odin_general',
                'title' => __( 'Section Example', 'odin' ),
                'options' => array(
                    array(
                        'id' => 'html',
                        'label' => __( '', 'odin' ),
                        'type' => 'html',
                        'description' => __( 'HTML Example', 'odin' ),
                    ),
                    array(
                        'id' => 'text',
                        'label' => __( 'Text Example', 'odin' ),
                        'type' => 'text',
                        'default' => 'Default text',
                        'description' => __( 'Descrition Example', 'odin' )
                    ),
                    array(
                        'id' => 'textarea',
                        'label' => __( 'Textarea Example', 'odin' ),
                        'type' => 'textarea',
                        'default' => 'Default text',
                        'description' => __( 'Descrition Example', 'odin' )
                    ),
                    array(
                        'id' => 'editor',
                        'label' => __( 'Editor example', 'odin' ),
                        'type' => 'editor',
                        'default' => 'Default text',
                        'description' => __( 'Descrition Example', 'odin' )
                    ),
                    array(
                        'id' => 'checkbox',
                        'label' => __( 'Checkbox example', 'odin' ),
                        'type' => 'checkbox',
                        'description' => __( 'Descrition Example', 'odin' )
                    ),
                    array(
                        'id' => 'multicheckbox',
                        'label' => __( 'Multicheckbox Example', 'odin' ),
                        'type' => 'multicheckbox',
                        'description' => __( 'Descrition Example', 'odin' ),
                        'options' => array(
                            'one' => 'One',
                            'two' => 'Two',
                            'three' => 'Three',
                            'four' => 'Four'
                        )
                    ),
                    array(
                        'id' => 'radio',
                        'label' => __( 'Radio example', 'odin' ),
                        'type' => 'radio',
                        'description' => __( 'Descrition Example', 'odin' ),
                        'options' => array(
                            'one' => 'One',
                            'two' => 'Two',
                            'three' => 'Three',
                            'four' => 'Four'
                        ),
                        'default' => 'two'
                    ),
                    array(
                        'id' => 'select',
                        'label' => __( 'Select Example', 'odin' ),
                        'type' => 'select',
                        'description' => __( 'Descrition Example', 'odin' ),
                        'options' => array(
                            'one' => 'One',
                            'two' => 'Two',
                            'three' => 'Three',
                            'four' => 'Four'
                        ),
                        'default' => 'three'
                    ),
                    array(
                        'id' => 'color',
                        'label' => __( 'Color Example', 'odin' ),
                        'type' => 'color',
                        'default' => '#ffffff',
                        'description' => __( 'Descrition Example', 'odin' )
                    ),
                    array(
                        'id' => 'upload',
                        'label' => __( 'Upload Example', 'odin' ),
                        'type' => 'upload',
                        'description' => __( 'Descrition Example', 'odin' )
                    ),
                    array(
                        'id' => 'image',
                        'label' => __( 'Image Example', 'odin' ),
                        'type' => 'image',
                        'description' => __( 'Descrition Example', 'odin' )
                    ),
                )
            ),
            'adsense_section_primary' => array(
                'tab'   => 'odin_adsense',
                'title' => __( 'Section 01 Example', 'odin' ),
                'options' => array(
                    array(
                        'id' => 'text01',
                        'label' => __( 'Text 01 Example', 'odin' ),
                        'type' => 'text',
                        'default' => 'Default text',
                        'description' => __( 'Descrition Example', 'odin' )
                    ),
                    array(
                        'id' => 'textarea01',
                        'label' => __( 'Textarea 01 Example', 'odin' ),
                        'type' => 'textarea',
                        'default' => 'Default text',
                        'description' => __( 'Descrition Example', 'odin' )
                    )
                )
            ),
            'sessao_teste_legal' => array(
                'tab'   => 'odin_adsense',
                'title' => __( 'Section 02 Example', 'odin' ),
                'options' => array(
                    array(
                        'id' => 'text02',
                        'label' => __( 'Text 02 Example', 'odin' ),
                        'type' => 'text',
                        'default' => 'Default text',
                        'description' => __( 'Descrition Example', 'odin' )
                    ),
                    array(
                        'id' => 'textarea02',
                        'label' => __( 'Textarea 02 Example', 'odin' ),
                        'type' => 'textarea',
                        'default' => 'Default text',
                        'description' => __( 'Descrition Example', 'odin' )
                    )
                )
            )
        )
    );



## Utilizando as Theme Options

Para usar as Theme Options crie uma variável que vai armazenar toda a "aba". Basta passar o id da aba da seguinte forma:

    $odin_general_opts = get_option( 'odin_general' );

Depois é só chamar a variável criada com o id do campo desejado:

    $odin_general_opts['editor'];

_**Dica**: Para encontrar tanto o id da aba quanto do campo inspecione o input (ou checkbox ou qualquer outro) e observe a propriedade **name**. Em nosso exemplo o name é:_
> name="odin_general[editor]"

Também é possível chamar as opções utilizando a classe `Odin_Options_Helper`, para isso basta adicionar no `functions.php` a seguinte linha:

    require_once get_template_directory() . '/core/classes/class-options-helper.php';

E depois chamar a opção usando:

    $odin_general_opts = new Odin_Options_Helper( 'odin_general', 'editor' );
