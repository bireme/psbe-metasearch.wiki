# PSBE Metasearch

## Instalação

### Pré-requisitos

* Servidor Web com suporte a PHP 5.x (ex. Apache)
* Git
* [PHP Composer](https://getcomposer.org/)

### Passos

Realize o download da versão atual do repositório de códigos da aplicação abaixo do seu servidor Web (ex. Apache) com suporte a PHP 5 no diretório de páginas (ex. /var/www) :

`git clone git://github.com/bireme/psbe-metasearch`


Instale as dependências da aplicação:

<pre>
$ cd psbe-metasearch
$ cd lib
$ ./install-dependences.sh
</pre>

Crie o arquivo de configuração da aplicação:

<pre>
$ cd psbe-metasearch
$ cd config
$ copy config-SAMPLE.php config.php
</pre>

Edite o arquivo de configuração com os parâmetros necessários de acesso as bases de dados:

<pre>
$ cd psbe-metaserch
$ cd config
$ vi config.php
</pre>

