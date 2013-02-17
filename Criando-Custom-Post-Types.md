Para facilitar a criação de Post Type criamos uma classe para auxiliar a construção.

É necessário chamar ela no `functions.php` da seguinte forma:

    require_once get_template_directory() . '/core/classes/class-post-type.php';

Devemos instanciar a classe para criar os Post Types:

    $video = new Odin_Post_Type(
        'Video', // Nome (Singular) do Post Type novo.
        'video', // Slug do Post Type.
        'm' // "sexo" do Post Type. Isso auxilia nos títulos como por exemplo "novo" ou "nova". Aceita os valores "m" ou "f"
    );

Com apenas isso é possível criar um Post Type que tera no final o seguinte formato:

    $args = array(
        'labels'              => $labels,
        'hierarchical'        => false,
        'supports'            => array( 'title', 'editor', 'thumbnail', 'comments', 'revisions' ),
        'public'              => true,
        'show_ui'             => true,
        'show_in_menu'        => true,
        'show_in_nav_menus'   => false,
        'publicly_queryable'  => true,
        'exclude_from_search' => false,
        'has_archive'         => true,
        'query_var'           => true,
        'can_export'          => true,
        'rewrite'             => true,
        'capability_type'     => 'post'
    );

É possível alterar os `$labels` utilizando `set_labels()`:

    $video->set_labels(
        array(
            'menu_name' => __( 'Meus Videos', 'odin' )
        )
    );

E também é possível alterar os argumentos utilizando `set_arguments()`:

    $video->set_arguments(
        array(
            'supports' => array( 'title', 'editor', 'thumbnail' )
        )
    );

No exemplo acima os "supports" foram modificados para ter apenas "title", "editor" e "thumbnail".
Você pode utilizar isso para adicionar ou alterar qualquer argumento do Post Type.

Também é possível adicionar suas próprias taxonomias ao CPT que você criou. Ainda no `functions.php` chame a classe de taxonomia da seguinte forma:

    require_once get_template_directory() . '/core/classes/class-taxonomy.php';

Depois basta dizer o tipo de taxonomia que será criada:

    $video = new Odin_Taxonomy( 'Nome da Taxonomy', 'Slug', 'CPT' );

Para mais detalhes sobre como criar Taxonomias consulte: [Criando Taxonomies](https://github.com/wpbrasil/odin/wiki/Criando-Taxonomies)