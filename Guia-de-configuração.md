Este guia tem o objetivo de ensinar a configurar e iniciar as duas aplicações web que compõem o `TerraMA²`, chamados de `Módulo de administração` e `Módulo de monitoramento`. 

## Configuração

Independente da forma de instalação escolhida no [manual de instalação](https://github.com/TerraMA2/terrama2/wiki/Instala%C3%A7%C3%A3o), é possível alterar alguns arquivos de configuração no formato `JSON`, encontrados na pasta de instalação do `TerraMA²`. Esses arquivos existem nas duas aplicações web e são criados durante a instalação com as configurações padrão, que são suficientes para que o sistema funcione em uma máquina local.

Os arquivos são encontrados nas pastas `/opt/terrama2/4.1.1/webapp/config` e `/opt/terrama2/4.1.1/webmonitor/config/instances`. Na primeira pasta, referente ao `Módulo de administração`, existem  2 arquivos: `settings.json` e `db.json`. Na segunda pasta, referente ao `Módulo de monitoramento`, também existem 2 arquivos: `default.json` e `user_conf.json`. Caso a forma de instalação escolhida tenha sido [via docker](https://github.com/TerraMA2/terrama2/wiki/Instala%C3%A7%C3%A3o-via-Docker), os arquivos estarão na pasta `conf` junto aos arquivos de configuração do `Docker`. Segue o conteúdo dos arquivos:

**settings.json**

```
{
  "basePath": "/",
  "port": 36000,
  "defaultFilePathList": [
    "/home/<USER>/terrama2"
  ],
  "defaultExecutablePath": "/opt/terrama2/4.1.1/bin",
  "defaultExecutableName": "terrama2_service",
  "disablePDF": true,
  "debug": true,
  "OGR2OGR": "ogr2ogr",
  "SHP2PGSQL": "shp2pgsql",
  "toolsMenu": [
    {
      "textEn": "TerraMA² Homepage",
      "textEs": "TerraMA² Homepage",
      "textFr": "TerraMA² Homepage",
      "textPt": "TerraMA² Homepage",
      "url": "http://www.terrama2.dpi.inpe.br/",
      "openInNewTab": true
    }
  ],
  "webAppId": "default|||$2b$10$olA2TK05Y4ooWaK/kClyaOUylqDg/epXdLgtkwHwjGyFi7u7NENNW"
}

```

- `basePath` - Representa o caminho base da URL do servidor. Altere o valor deste campo quando o `TerraMA²` for disponibilizado sobre um caminho diferente. Exemplo: caso a URL for `http://www.terrama2.dpi.inpe.br/terrama2/admin` o valor deve ser `/terrama2/admin/`;
- `port` - Representa porta de execução do `TerraMA²`. Por padrão, `36000`;
- `defaultFilePathList` - Representa a lista de caminhos base disponíveis para cadastro nos provedores de dados do tipo FILE. Cada caminho representa um diretório base para listagem dos dados. Quando cadastrar um provedor de dados, os diretórios devem estar contidos dentro desse conjunto de caminhos;
- `defaultExecutablePath` - Caminho do executável do `TerraMA²`;
- `defaultExecutableName` - Nome do executável dos serviços do `TerraMA²`;
- `disablePDF` - Desabilitar a geração de PDF;
- `debug` - Informações complementares de debug internamente. Utilizado para a inicialização do serviço do `TerraMA²`;
- `OGR2OGR` - Caminho completo para o executável da ferramenta `ogr2ogr` da `GDAL`;
- `SHP2PGSQL` - Caminho completo para o executável da ferramenta `shp2pgsql` da `GDAL`.

A seção `toolsMenu` define um conjunto de objetos que representam links externos para compor o menu lateral na interface. Em outras palavras, é possível adicionar links de páginas de outros projetos para um rápido acesso. Para isso, é necessário seguir a estrutura abaixo:

- `textEn` - Texto em Inglês;
- `textEs` - Texto em Espanhol;
- `textFr` - Texto em Francês;
- `textPt` - Texto em Português;
- `url` - URL do site;
- `openInNewTab` - Indica se o link deve ser aberto em uma nova aba ou não. Valores aceitos: `true` e `false`.

**db.json.json**

```
{
  "production": {
    "username": "postgres",
    "password": "postgres",
    "database": "terrama2",
    "host": "127.0.0.1",
    "port": 5432,
    "dialect": "postgres",
    "define": {
      "schema": "terrama2"
    },
    "logging": false,
    "migrationStorageTableSchema": "public"
  }
}

```
- `username` - Nome do usuário do PostgreSQL. O valor padrão é `postgres`;
- `password` - Senha de acesso escolhida durante a instalação. O valor padrão é `postgres`;
- `database` - Nome do banco de dados criado na inicialização do `Módulo de administração`. Valor padrão é `terrama2`;
- `host` - IP do computador onde o banco de dados está instalado. O valor padrão é `127.0.0.1`;
- `port` - Porta utilizada. O valor padrão é 5432;
- `dialect` - Indica o banco de dados utilizado. O valor deve ser `postgres`;
- `schema` - Schema representa um agrupamento das tabelas internas do `TerraMA²`. O valor padrão é `terrama2`;
- `logging` - Define mostrar ou esconder os logs associados as operações no banco de dados. O valor padrão é `false`;
- `migrationStorageTableSchema` - Nome do schema utilizado para o armazenamento dos dados gerados. O valor padrão é `public`.

**default.json**

```
{
  "webmonitor": {
    "basePath": "/",
    "port": 36001
  },
  "webadmin": {
    "internal_uri": "http://127.0.0.1:36000",
    "public_uri": "http://127.0.0.1:36000"
  }
}

```

Este arquivo possui duas chaves principais: `webmonitor` e `webadmin`.

**webmonitor**

Possui as configurações do `Módulo de monitoramento`.

- `basePath` - Representa o caminho base da URL do servidor. Altere o valor deste campo quando o `TerraMA²` for disponibilizado sobre um caminho diferente. Exemplo: caso a URL for `http://www.terrama2.dpi.inpe.br/terrama2/monitor` o valor deve ser `/terrama2/monitor/`;

- `port` - Representa porta de execução do `Módulo de monitoramento`. Por padrão, `36001`;

**webadmin**

Possui as configurações do `Módulo de administração`, utilizados para que os dois módulos possam se comunicar.

- `internal_uri` - URL utilizada internamente pelos módulos e deve ser alterada somente se estiver usando o Docker. O valor padrão é `http://127.0.0.1:36000`;

- `public_uri` - URL pública do servidor, exemplo: `http://www.terrama2.dpi.inpe.br/admin`. O valor padrão é `http://127.0.0.1:36000`.

**user_conf.json**

```
{
    "language": "",
    "project": "",
    "latLong": [],
    "zoom": "",
    "zoomToLayer": "",
    "selectedLayers": [],
    "template": "",
    "logo": "",
    "logoLink": "",
    "logoFooter": []
}
```

O arquivo `user_conf` serve para atribuir configurações iniciais no `Módulo de monitoramento`.

- `language` - Língua padrão. Valores aceitos: `"pt"` para português, `"en"` para inglês e `"es"` para espanhol;
- `project` - Nome do projeto que deve estar selecionado, caso exista mais de um;
- `latLong` - Latitude e longitude para utilizados para centralizar o mapa em algum ponto desejado. Os valores devem estar entre colchetes e separados por vírgulas. Exemplo: [-55, -15];
- `zoom` - Nível de zoom do mapa. Valores aceitos: de "1" a "18" e devem estar entre aspas duplas;
- `zoomToLayer` - Nome do layer que deve iniciar centralizado no mapa. Esse layer deve estar no `selectedLayers`;
- `selectedLayers` - Nome dos layers que devem iniciar selecionados. Exemplo: 
```
[
   "layer1",
   "layer2"
]
```
- `template` - Nome do layer base do mapa. Valores aceitos: `"osm"` para Open Street Maps, `"sentinel"` para Sentinel e `"gebco"` para GEBCO,
- `logo` - Nome do logo que aparece no topo da barra lateral. A imagem deve estar na pasta: `/opt/terrama2/4.1.1/webmonitor/public/images/`. Exemplo: "terrama2_logo.png";
- `logoLink` - "Link que deve ser acessado quando o logo for clicado. Exemplo: `"http://www.terrama2.dpi.inpe.br/"`,
- `logoFooter` - Logos e links que aparecem na parte debaixo da barra lateral. Exemplo: 
```
[
    	{ 
    		"link": "http://www.inpe.br/",
    		"path": "inpe.png"
    	},
        { 
    		"link": "http://www.terrama2.dpi.inpe.br/",
    		"path": "terrama2.png"
    	}
]
```

### Configurando acesso externo

Para configurar o `TerraMA²` com acesso externo, basta configurar um servidor web, como `Apache` ou `Nginx`, apontando para o `IP:porta` da aplicação web.

Não se esqueça de alterar a chave `public_uri` do arquivo de configurações do `Módulo de monitoramento` que necessita acessar o `Módulo de administração`. A chave `internal_uri` pode continuar com o valor padrão.

Além disso, acesse o `Módulo de administração` e vá para página de administração de serviços clicando no link `administração` do painel lateral e depois `serviços` e selecione o serviço `Local View`. Na seção `Parâmetros do servidor de mapas`, verifique o IP de acesso do `GeoServer`. Lembre-se de colocar um IP publico (exemplo: `http://www.terrama2.dpi.inpe.br/geoserver`) de acesso pois o `Módulo de monitoramento` realiza requisições no navegador para o `GeoServer`.

### Nginx

O exemplo a seguir demonstra o servidor `Nginx` ouvindo na porta `80` no endereço `www.terrama2.dpi.inpe.br`. As instâncias do `TerraMA²` estão rodando na mesma maquina. Neste caso, o servidor `Nginx` faz apenas um proxy, passando a requisição para o respectivo serviço. Por exemplo: Ao acessar `http://www.terrama2.dpi.inpe.br/adm` será redirecionado internamente para o `Módulo de administração`. Ao acessar `http://terrama2.dpi.inpe.br/monitor`, será redirecionado para o `Módulo de monitoramento`.

Para configurar o `Nginx` o arquivo de configuração `/etc/nginx/site-enabled/default` deve ser editado. Segue o exemplo:

```
server {
  server_name www.terrama2.dpi.inpe.br;
  listen 80;

  # WebApp
  location /adm {
    proxy_pass http://127.0.0.1:36000;

    include proxy_params;
  }

  location /adm/socket.io {
    proxy_pass http://127.0.0.1:36000;
    include proxy_params;

    # Path rewriting
    rewrite ^/adm/socket.io/?(.*) /socket.io/$1 break;
  }

  location /adm/i18n {
    proxy_pass http://127.0.0.1:36000;
    include proxy_params;

    # Path rewriting
    rewrite ^/adm/i18n/?(.*) /i18n/$1 break;
  }

  # WebMonitor
  location /monitor {
    proxy_pass http://127.0.0.1:36001;

    include proxy_params;
  }

  location /monitor/socket.io {
    proxy_pass http://127.0.0.1:36001;
    include proxy_params;

    # Path rewriting
    rewrite ^/monitor/socket.io/?(.*) /socket.io/$1 break;
  }

  location /monitor/i18n {
    proxy_pass http://127.0.0.1:36001;
    include proxy_params;

    # Path rewriting
    rewrite ^/monitor/i18n/?(.*) /i18n/$1 break;
  }

  server_name _;
}
```

Repare também que é necessário aplicar uma medida especial para sobrescrita interna de rotas para o `socket.io` e o pacote de tradução.
