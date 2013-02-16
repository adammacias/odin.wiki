O tema vem preparado para usar [Socialite.js](http://socialitejs.com/) com botões do Twitter, Google Plus, Pinterest e Facebook.

Para instalar o suporte é necessário incluir o arquivo dele no `functions.php`:

    require_once get_template_directory() . '/core/socialite/socialite-init.php';

E dentro do loop de post utilizar:

    <?php echo odin_socialite_horizontal( get_the_title(), get_permalink(), get_the_post_thumbnail( $post->ID, 'thumbnail' ) ); ?>

Ou

    <?php echo odin_socialite_vertical( get_the_title(), get_permalink(), get_the_post_thumbnail( $post->ID, 'thumbnail' ) ); ?>