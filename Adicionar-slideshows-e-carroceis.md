Adicionamos o [bxSlider](http://bxslider.com/) como padrão no tema.  
Com ele é possível fazer Slideshows, Carroceis e outras coisas. Além dele ser responsivo e trazer várias ferramentas incríveis de forma simples.

Ele é totalmente seco, sendo necessário criar CSS para ele!

Para ativar o suporte dele basta descomentar as seguintes linhas no `functions.php`:

    wp_register_script( 'bxslider', $template_url . '/js/jquery.bxslider.min.js', array(), null, true );
    wp_enqueue_script( 'bxslider' );

Depois disso basta adicionar funções para ele no `js/main.js`.

Para conferir a API e exemplos de uso do bxSlider consulte: http://bxslider.com/