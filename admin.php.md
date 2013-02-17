Este arquivo pode ser encontrado em `core/admin.php`.

#### `odin_admin_css();` ####

Adiciona uma folha de estilos personalizada no admin do WordPress.

#### `odin_admin_adminbar_remove_logo();` ####

Remove o logo do WordPress na barra do admin (Admin Bar).

#### `odin_admin_footer();` ####

Remove o texto do rodapé do admin colocando no lugar o ano corrente e o nome do site.  
Exemplo: 2013 - Site de Testes.

#### `odin_admin_login_logo();` ####

Esta função adiciona uma folha de estilos na tela de login.  
Você pode personalizar o login com ela.  
Já vem pronto css para alterar o logo (o logo customizado deve ser colocado dentro de `inc/images/` no lugar de `logo-login.png`).

#### `odin_admin_logo_url();` ####

Troca a URL do logo no login pelo URL do site.

#### `odin_admin_logo_title()` ####

Troca o title do logo no login pelo nome do site.

#### `odin_admin_remove_dashboard_widgets();` ####

Limpa os widgets do dashboard.

Por padrão é removido os widgets:

* QuickPress;
* Links de entrada;
* Plugins;
* Blog do WordPress;
* Outras notícias do WordPress;
* Rascunhos recentes;
* Yoast WordPress Seo.
