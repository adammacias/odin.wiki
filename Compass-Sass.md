## Instalação ##

Guia de instalação do Compass: [Install The Compass](http://compass-style.org/install/).

## Compilação dos arquivos ##

Para compilar os arquivos em modo de desenvolvimento utilize o comando:

    $ compass compile

Para produção utilize:

    $ compass compile -e production --force

## Arquivos ##

    sass/  
    style.scss (arquivo para desenvolvimento)  
    _base.scss (base com as variáveis que geral todos os estilos do tema)  
    source/  
        _functions.scss (funções para o sass)  
        _global.scss (arquivo com estilos padrões)  
        _helpers.scss (helpers para css)  
        _mixins.scss (mixins para o sass)  
        _normalize.scss ([normalize.css](http://necolas.github.com/normalize.css/))  
        _print.scss (folha de estilos para impressão)  
        _wpcore.scss (estilos para classes padrões do WordPress)  



