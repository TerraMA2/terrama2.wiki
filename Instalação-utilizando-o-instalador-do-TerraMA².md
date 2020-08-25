## Sumário

- [Download](https://github.com/TerraMA2/terrama2/wiki/Instala%C3%A7%C3%A3o-utilizando-o-instalador-do-TerraMA%C2%B2/_edit#download)
- [Extração dos arquivos](https://github.com/TerraMA2/terrama2/wiki/Instala%C3%A7%C3%A3o-utilizando-o-instalador-do-TerraMA%C2%B2/_edit#extra%C3%A7%C3%A3o-dos-arquivos-de-instala%C3%A7%C3%A3o)
- [Instalação](https://github.com/TerraMA2/terrama2/wiki/Instala%C3%A7%C3%A3o-utilizando-o-instalador-do-TerraMA%C2%B2/_edit#instala%C3%A7%C3%A3o)

Para instalar o TerraMA² usando o instalador siga os passos a seguir:

## Download

Faça o download do instalador através desse [link](http://www.terrama2.dpi.inpe.br/pub/downloads/terrama2-4.1.1-ubuntu-16.04.tar.gz).

## Extração dos arquivos de instalação

Extraia os arquivos pela interface do Ubuntu ou pelo comando a seguir.

```bash
tar xf terrama2-4.1.1-ubuntu-16.04.tar.gz
```

## Instalação

Acesse a pasta extraída e rode o script `install.sh`.

```bash
cd terrama2-4.1.1-ubuntu-16.04/

./install.sh
```

O script `install.sh` irá instalar o `TerraMA²` e todas a dependências incluindo a `Terralib`.

Os aplicativos web e o `Geoserver` são iniciados automaticamente com o sistema operacional, utilizando a ferramenta [PM2](https://pm2.keymetrics.io/).

Para roda-los, abra o navegador e digite `http://localhost:36000` para abrir o `Módulo de administração` e `http://localhost:36001` para abrir o `Módulo de monitoramento`. Para abrir o `Geoserver` digite `http://localhost:8080/geoserver`.

Para acessar o `Módulo de administração` é necessário fazer o login. Por padrão o usuário é `admin` e a senha é `admin`. O usuário do `Geoserver` é `admin` e a senha é `geoserver`.

Este manual ensinou a instalar o `TerraMA²` com as configurações padrão. Para obter informações sobre a configuração da plataforma acesse o [guia de configuração](https://github.com/TerraMA2/terrama2/wiki/Guia-de-configura%C3%A7%C3%A3o).