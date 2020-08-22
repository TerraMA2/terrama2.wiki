## Dependências

Para instalar o TerraMA², primeiro é necessário instalar as dependências a seguir.

### Terralib 5.4.5

Para instalar a Terralib é necessário fazer o download do instalador, extrair os arquivos e rodar o script `install.sh`.

```bash
wget http://www.terrama2.dpi.inpe.br/pub/downloads/terralib-5.4.5-ubuntu-16.04.tar.gz

tar -xvzf terralib-5.4.5-ubuntu-16.04.tar.gz

./install.sh
```

### PostgreSQL 11

Para instalar o PostgreSQL, rode os comandos a seguir. 

```bash
sudo touch /etc/apt/sources.list.d/pgdg.list

sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

sudo apt-get update

sudo apt-get install -y postgresql-11-postgis-2.5 postgis postgresql-server-dev-11 pgadmin4

sudo -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'postgres'"
```

### NodeJS 8

Para instalar o NodeJS, rode os comandos a seguir. 

```bash
sudo apt-get install -y curl

curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -

sudo apt-get -y install nodejs
```

### Geoserver 2.12.5

Para instalar o Geoserver, o Java deve ser instalado com o seguinte comando.

```bash
sudo apt-get install -y openjdk-8-jdk
```

A instalação do Geoserver vem configurada com um mínimo de utilização da memória do computador. Como as aplicações da plataforma TerraMA² normalmente demandam muitos dados a serem publicados diariamente, pode ser necessário aumentar os limites de duas variáveis do Java. Para alterar essas variáveis, rode os comandos a seguir.

```bash
echo "JAVA_OPTS=\"$JAVA_OPTS -Xms2048m -Xmx4096m -XX:+UseParallelGC\"" | sudo tee -a /etc/environment > /dev/null

source /etc/environment
```

Para instalar o Geoserver, é necessário fazer o download do arquivo binário e descompactar.

```bash
cd /home/${USER}

wget -c https://ufpr.dl.sourceforge.net/project/geoserver/GeoServer/2.12.5/geoserver-2.12.5-bin.zip

unzip geoserver-2.12.5-bin.zip
```

## Instalando TerraMA²

Para instalar o TerraMA² dois arquivos `.deb` devem ser baixados e depois instalados com os comandos a seguir.

```bash
wget http://www.terrama2.dpi.inpe.br/pub/downloads/terrama2-doc-4.1.0.deb

sudo dpkg -i terrama2-doc-4.1.0.deb

wget http://www.terrama2.dpi.inpe.br/pub/downloads/TerraMA2-4.1.0-release-linux-x64-Ubuntu-16.04.deb

sudo dpkg -i TerraMA2-4.1.0-release-linux-x64-Ubuntu-16.04.deb

sudo apt-get install -f -y
```