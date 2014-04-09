## Instalação ##

Toda a estrutura do Odin foi preparada para ser utilizada juntamente com o SASS e o Compass.
Se você não tem o SASS e Compass instalado, leia o [Guia de instalação do Compass](http://compass-style.org/install/).

Após concluir a instalação para rodar o Compass navegue até a pasta `/src/` e rode os comandos a partir dela.

## Compilando Arquivos: ##

Compile todos os arquivos usando `compass compile` direto no terminal.

### Compilando em Produção: ###

Para compilar os arquivos direto em produção rode `compass compile -e production --force` no terminal.

## Estrutura de Arquivos: ##

Os arquivos do Odin no SASS estão estruturados da seguinte forma

```
sass/
├── style.scss (arquivo para desenvolvimento)
├── bootstrap/ (Arquivos do Bootstrap SASS)
├── partials/
│   └── _print.scss (folha de estilos para impressão)
└── utilities/
    ├── _comments.scss (estilos básicos para comentários do WordPress)
    └── _core.scss (estilos para classes padrões do WordPress)
```

## Código Fonte ##

Os arquivos SASS estão localizados em [/assets/sass/](https://github.com/wpbrasil/odin/tree/master/assets/sass).