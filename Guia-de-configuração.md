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
  },

  "development": {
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