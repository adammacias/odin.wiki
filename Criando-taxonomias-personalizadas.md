Para facilitar a criação de Taxonomias criamos uma classe para auxiliar a construção.

É necessário chamar ela no `functions.php` da seguinte forma:

    require_once get_template_directory() . '/core/classes/class-taxonomy.php';

Devemos instanciar a classe para criar as Taxonomias:

    $video = new Odin_Post_Type(
        'Video', // Nome (Singular) da nova Taxonomia.
        'video', // Slug do Taxonomia.
        'post', // Nome do tipo de conteúdo que a taxonomia irá fazer parte.
        'm' // "sexo" da Taxonomia. Isso auxilia nos títulos como por exemplo "novo" ou "nova". Aceita os valores "m" ou "f"
    );

Com apenas isso é possível criar um Taxonomia do tipo "categoria" que tera no final o seguinte formato:

    $args = array(
        'labels'            => $labels,
        'hierarchical'      => true,
        'public'            => true,
        'show_ui'           => true,
        'show_admin_column' => true,
        'show_in_nav_menus' => true,
        'show_tagcloud'     => true,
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
            'hierarchical' => false
        )
    );

No exemplo acima o "hierarchical" foi alterado para `false`, desta forma a nossa taxonomia terá o formato de "tags".  
Você pode utilizar isso para adicionar ou alterar qualquer argumento do Taxonomia.