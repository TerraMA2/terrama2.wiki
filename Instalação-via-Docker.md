## Dependências

### Docker e Docker compose

Siga os passos da instalação do [`Docker`](https://docs.docker.com/install/) e do [`Docker Compose`](https://docs.docker.com/compose/install/).

### Git

Siga os passos da instalação do [`Git`](https://git-scm.com/downloads).

## Clone do repositório

Faça o clone do repositório com os arquivos de configuração do `Docker`:

```bash
git clone https://github.com/terrama2/docker.git
```

## Estrutura de pastas e arquivos

### Pastas

- `conf` - Pasta com todos os arquivos de configuração das aplicações web;
- `geoserver` - Dockerfile do `Geoserver`;
- `satalertas` - Dockerfiles e `docker-compose-yml` da aplicação `SatAlertas`;
- `terrama2` - Dockerfile e scripts da imagem do `TerraMA²`;
- `webapp` - Dockerfile da imagem do `Módulo de administração`;
- `webmonitor` - Dockerfile da imagem do `Módulo de monitoramento`.

### Scripts

- `backup.sh` - Gera um backup do `Geoserver`, banco de dados e dos documentos gerados pelo aplicativo `SatAlertas`, na pasta configurada no arquivo `.env`;
- `build-images.sh` - Gera as imagens do `TerraMA²`;
- `build-images-satalertas.sh` - Gera as imagens do `SatAlertas`;
- `configure.sh` - Gera os arquivos de configuração (rodando o script `configure-version.sh`) e os containers, incluindo o `Geoserver`;
- `configure-version.sh` - Gera os arquivos de configuração dos projetos, `Dockerfiles` e `docker-compose.yml` usando as variáveis do arquivo `.env`;
- `create-postgres.sh` - Gera o container do `PostgreSQL`;
- `deploy-terrama2.sh` - Atualiza as imagens do `TerraMA²`;
- `deploy-satalertas.sh` - Atualiza as imagens do `SatAlertas`;
- `push-satalertas.sh` - Roda `docker push` nas imagens do `SatAlertas` para o `DockerHub`;
- `push-terrama2.sh` - Roda `docker push` nas imagens do `TerraMA²` para o `DockerHub`;
- `restore.sh` - Restaura o backup gerado pelo script `backup.sh`.

### Arquivo de variáveis de ambiente

O arquivo `.env` contém variáveis configuráveis usadas em todos os scripts e nos arquivos `Dockerfile` e `docker-compose.yml`. Na mesma pasta existe um arquivo de exemplo chamado `.env.example` com os valores padrão, que pode ser utilizado para criar o `.env`.

- `TERRAMA2_PROJECT_NAME` - Nome do projeto usado como parametro do comando `docker-compose`;
- `TERRAMA2_DOCKER_REGISTRY` - Nome do `registry` no `Docker Hub`;
- `TERRAMA2_TAG` - Versão do `TerraMA²`;
- `SATALERTAS_TAG` - Versão do `SatAlertas`;
- `TERRAMA2_CONFIG_DIR` - Caminho para a pasta de arquivos configuração do `TerraMA²` (por padrão, localizada na pasta `./conf`);
- `TERRAMA2_DATA_DIR` - Nome do volume de dados;
- `TERRAMA2_WEBAPP_ADDRESS` - IP e porta para acessar o container do `Módulo de administração`;
- `TERRAMA2_WEBMONITOR_ADDRESS` - IP e porta para acessar o container do `Módulo de monitoramento`;
- `TERRAMA2_GEOSERVER_ADDRESS` - IP e porta para acessar o container do `Módulo de monitoramento`;
- `SATALERTAS_CLIENT_PORT` - Porta para acessar o container cliente do `SatAlertas`;
- `SATALERTAS_SERVER_PORT` - Porta para acessar o container servidor do `SatAlertas`;
- `TERRAMA2_DNS` - DNS do servidor incluindo o protocolo;
- `TERRAMA2_BASE_PATH` - URL base da aplicação, localizada depois do DNS (o padrão é '/');
- `POSTGRES_DATABASE` - Nome do banco de dados;
- `BACKUP_DIR` - Diretório utilizado para armazenar os arquivos de backup;
- `PUBLIC_URI` - DNS do servidor incluindo o protocolo e URL base.

## Uso

Para gerar os containers, configure o arquivo `.env` se necessário e depois rode os scripts a seguir:

### PortgreSQL

Para criar o container do `PostgreSQL`, rode:

```bash
./create-postgres.sh
```

Para alterar a senha do `PostgreSQL`, acesse o container:

```bash
sudo docker exec -it  terrama2_pg bash
```

E depois rode o seguinte comando, substituindo a palavra `SENHA` pela senha desejada:

```bash
psql -U postgres -c "ALTER USER postgres WITH PASSWORD 'SENHA'"
```

Não se esqueça de alterar a senha no arquivo de configuração do banco de dados.

### Geoserver

O `Geoserver` é gerado junto aos containers do `TerraMA²`, caso não precise do `Geoserver`, comente ou remova o serviço `geoserver` (e o volume) que se encontra no final do arquivo `docker-compose.yml`.

### TerraMA²

Para criar os containers, rode o script `./configure.sh`:

```bash
./configure.sh
```



Create a volume `terrama2_shared_vol`:

```bash
docker volume create terrama2_shared_vol
```

### GeoServer

If you don't have a running version of GeoServer or you want to try an experimental version, you can use the built-in TerraMA² GeoServer image.

Create a new volume to store the GeoServer data files:

```bash
docker volume create terrama2_geoserver_vol
```

Pull the GeoServer image and run a new container named `terrama2_geoserver`:

```bash
docker run -d \
           --restart unless-stopped --name terrama2_geoserver \
           -p 127.0.0.1:8080:8080 \
           -e "GEOSERVER_URL=/geoserver" \
           -e "GEOSERVER_DATA_DIR=/opt/geoserver/data_dir" \
           -v terrama2_data_vol:/data \
           -v terrama2_shared_vol:/shared-data \
           -v terrama2_geoserver_vol:/opt/geoserver/data_dir \
           -v ${PWD}/conf/terrama2_geoserver_setenv.sh:/usr/local/tomcat/bin/setenv.sh \
           terrama2/geoserver:2.12
```

The above command will link the host address `127.0.0.1` on port `8080` to the container port `8080` and it will run the container as a daemon in background. You can try the following address in your browser: [http://localhost:8080/geoserver](http://localhost:8080/geoserver).

### PostgreSQL + PostGIS

If you don't have a running version of PostgreSQL with the PostGIS extension or you want to try an experimental version, you can use the image prepared by `mdillon/postgis`.

Create a new volume to store the PostgreSQL data files:

```bash
docker volume create terrama2_pg_vol
```

Pull the PostgreSQL image and run a new container named `terrama2_pg`:

```bash
docker run -d \
           --restart unless-stopped --name terrama2_pg \
           -p 127.0.0.1:5433:5432 \
           -v terrama2_pg_vol:/var/lib/postgresql/data \
           -e POSTGRES_PASSWORD=mysecretpassword \
           mdillon/postgis
```

The above command will link the host address `127.0.0.1` on port `5433` to the container port `5432` and it will run the container as a daemon in background. You can try the following address in psql or pgAdmin:

```bash
psql -U postgres -p 5433 -h localhost -d postgres
```

In the above command use the password: `mysecretpassword`.

## Running TerraMA²

In order to link all the pieces of TerraMA², you can create a network named `terrama2_net`:

```bash
docker network create terrama2_net
```

If you have installed the GeoServer and PostgreSQL as docker containers, as explained in above sections, link them together:

```bash
docker network connect terrama2_net terrama2_geoserver
docker network connect terrama2_net terrama2_pg
```

Edit the file `conf/terrama2_webapp_db.json` with database credentials.

After that, configure files version properly:

```bash
./configure-version.sh
```

This command will generate **conf/terrama2_webapp.json** file. You may edit this file for connection parameters.

Now run the docker-compose in daemon mode:

```bash
docker-compose -p terrama2 up -d
```

## Post Installation Tips

### Run TerraMA² localhost

On unix environment, add in the file `/etc/hosts` with following statements:

```
127.0.0.1       terrama2_geoserver
127.0.0.1       terrama2_webapp_1
127.0.0.1       terrama2_webmonitor_1
```

### Services

We must configure service parameters in [`Web Application`](http://127.0.0.1:36000) to associate with respective container.
On service hosts, unmark the option `Local Service` and then set the respective container name to the service at `Host Address`. For example, in the service `Local Collector`, use address `terrama2_collector_1`. For `Local Analysis`, use `terrama2_analysis_1` and so on.

When registering `Local View`, make sure that you have configured the directive provided on section `Run TerraMA² localhost` and specify the `Maps Server URL` with `terrama2_geoserver`.