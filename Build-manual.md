## Sumário

- [Dependências](https://github.com/TerraMA2/terrama2/wiki/Build-manual#depend%C3%AAncias)
- [Diretórios](https://github.com/TerraMA2/terrama2/wiki/Build-manual#diret%C3%B3rios)
- [Build da Terralib](https://github.com/TerraMA2/terrama2/wiki/Build-manual#build-da-terralib)
- [Build do TerraMA²](https://github.com/TerraMA2/terrama2/wiki/Build-manual#build-do-terrama)
- [Configuração das aplicações web](https://github.com/TerraMA2/terrama2/wiki/Build-manual#configura%C3%A7%C3%A3o-das-aplica%C3%A7%C3%B5es-web)

## Dependências

### Bibliotecas

```bash
sudo apt-get install -y curl libcurl3-dev doxygen build-essential unzip locales supervisor libpython2.7-dev libproj-dev libgeos++-dev libssl-dev libxerces-c-dev screen graphviz gnutls-bin gsasl libgsasl7 libghc-gsasl-dev libgnutls-dev zlib1g-dev debhelper devscripts ssh openssh-server libpq-dev openjdk-8-jdk python-psycopg2
```

### GIT

```
sudo apt-get install -y git
```

### CMake 3.11.4

```bash
wget -c https://github.com/Kitware/CMake/releases/download/v3.11.4/cmake-3.11.4-Linux-x86_64.sh

sudo chmod +x cmake-3.11.4-Linux-x86_64.sh

sudo ./cmake-3.11.4-Linux-x86_64.sh --skip-license --exclude-subdir --prefix=/usr/local
```

### PostgreSQL 11

```bash
sudo touch /etc/apt/sources.list.d/pgdg.list

sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

sudo apt-get update

sudo apt-get install -y postgresql-11-postgis-2.5 postgis postgresql-server-dev-11 pgadmin4
```

### Nodejs 8

```bash
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -

sudo apt-get -y install nodejs
```

### QtCreator

```bash
sudo apt-get -y install qtcreator
```

### VSCode

```bash
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg

sudo install -o root -g root -m 644 microsoft.gpg /etc/apt/trusted.gpg.d/

sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main" > /etc/apt/sources.list.d/vscode.list'

rm -f microsoft.gpg

sudo apt-get install code
```

### Geoserver 2.12.5

```bash
cd /home/${USER}

wget -c https://ufpr.dl.sourceforge.net/project/geoserver/GeoServer/2.12.5/geoserver-2.12.5-bin.zip

unzip geoserver-2.12.5-bin.zip
```

### Terralib 5.4.5

[Passos para instalação da Terralib](https://github.com/TerraMA2/terrama2/wiki/Build-manual#build-da-terralib).

# Diretórios

Crie os seguintes diretórios para armazenar o código fonte e dependências do TerraMA².

```bash
mkdir -p /home/$USER/mydevel/terrama2

mkdir -p /home/$USER/mydevel/terrama2/build

mkdir -p /home/$USER/mydevel/terrama2/3rdparty

mkdir -p /home/$USER/mydevel/terrama2/mylibs

mkdir -p /home/$USER/mydevel/terrama2/codebase
```

Crie os seguintes diretórios para armazenar o código fonte e dependências da Terralib.

```bash
mkdir -p /home/$USER/mydevel/terrama2/terralib

mkdir -p /home/$USER/mydevel/terrama2/terralib/build

mkdir -p /home/$USER/mydevel/terrama2/terralib/3rdparty

mkdir -p /home/$USER/mydevel/terrama2/terralib/mylibs

mkdir -p /home/$USER/mydevel/terrama2/terralib/codebase
```

# Build da Terralib

Siga os passos a seguir para configurar a Terralib. Para maiores informações, acesse [Build and install TerraLib Package](http://www.dpi.inpe.br/terralib5/wiki/doku.php?id=wiki:documentation:devguide#downloading_the_source_code_and_building_instructions):

### Clone do código da Terralib

Faça o `git clone` do repositório da Terralib na pasta `terralib/codebase`

```bash
cd /home/$USER/mydevel/terrama2/terralib/codebase

GIT_SSL_NO_VERIFY=false git clone -o upstream -b 5.4.5 https://gitlab.dpi.inpe.br/terralib/terralib.git .
```

### Download das dependências da Terralib

```bash
cd /home/$USER/mydevel/terrama2/terralib/3rdparty

wget -c http://www.dpi.inpe.br/terralib5-devel/3rdparty/src/terralib-3rdparty-linux-ubuntu-16.04.tar.gz

TERRALIB_DEPENDENCIES_DIR="/home/$USER/mydevel/terrama2/mylibs" /home/$USER/mydevel/terrama2/terralib/codebase/install/install-3rdparty-linux-ubuntu-16.04.sh
```

### Compilação da Terralib

```bash
cd /home/$USER/mydevel/terrama2/terralib/build

cmake -G "CodeBlocks - Unix Makefiles" \
	-DCMAKE_PREFIX_PATH:PATH="/home/$USER/mydevel/terrama2/mylibs" \
	-DTERRALIB_BUILD_AS_DEV:BOOL="ON" \
	-DTERRALIB_BUILD_EXAMPLES_ENABLED:BOOL="OFF" \
	-DTERRALIB_BUILD_UNITTEST_ENABLED:BOOL="OFF" /home/$USER/mydevel/terrama2/terralib/build/cmake

make -j $(($(nproc)/2))
```

# Build do TerraMA²

### Clone do código do TerraMA²

```bash
git clone -b b4.1.1 -o upstream https://github.com/TerraMA2/terrama2.git /home/$USER/mydevel/terrama2/codebase
```

### Download das dependências do TerraMA²

```bash
wget -c http://www.dpi.inpe.br/jenkins-data/terradocs/terrama2-3rdparty.zip

unzip terrama2-3rdparty.zip
```

### Compilação do TerraMA²

```bash
cd /home/$USER/mydevel/terrama2/build

cmake -G "CodeBlocks - Unix Makefiles" \
	-DCMAKE_PREFIX_PATH:PATH="/home/$USER/mydevel/terrama2/mylibs" \
	-DCMAKE_BUILD_TYPE:STRING="Debug" \
	-DCMAKE_SKIP_BUILD_RPATH:BOOL="OFF" \
	-DCMAKE_BUILD_WITH_INSTALL_RPATH:BOOL="OFF" \
	-DCMAKE_INSTALL_RPATH_USE_LINK_PATH:BOOL="ON" \
	-DCMAKE_PREFIX_PATH:PATH="/home/$USER/mydevel/terrama2/mylibs" \
	-Dterralib_DIR:PATH="/home/$USER/mydevel/terrama2/terralib/build" \
	-DBoost_INCLUDE_DIR="/home/$USER/mydevel/terrama2/mylibs/include" \
	-DQUAZIP_INCLUDE_DIR="/home/$USER/mydevel/terrama2/3rdparty/quazip-install/include/quazip" \
	-DQUAZIP_LIBRARIES="/home/$USER/mydevel/terrama2/3rdparty/quazip-install/lib/libquazip.so" \
	-DQUAZIP_LIBRARY_DIR="/home/$USER/mydevel/terrama2/3rdparty/quazip-install/lib" \
	-DQUAZIP_ZLIB_INCLUDE_DIR="/home/$USER/mydevel/terrama2/3rdparty/quazip-install/include" \
	-DVMIME_INCLUDE_DIR="/home/$USER/mydevel/terrama2/3rdparty/vmime-install/include" \
	-DVMIME_LIBRARY="/home/$USER/mydevel/terrama2/3rdparty/vmime-install/lib/libvmime.so" \
	-DVMIME_LIBRARY_DIR="/home/$USER/mydevel/terrama2/3rdparty/vmime-install/lib" /home/$USER/mydevel/terrama2/codebase/build/cmake

make -j $(($(nproc)/2))
```

## Configuração das aplicações web

### Webapp

**NPM**

```bash
cd /home/$USER/mydevel/terrama2/codebase/webapp/

npm install
```

**Grunt**

```bash
cd /home/$USER/mydevel/terrama2/codebase/webapp/

grunt
```

**Arquivos de configuração**

```bash
cd /home/$USER/mydevel/terrama2/codebase/webapp/config

cp db.json.example db.json

cp settings.json.example settings.json
```

### Configuração do Webcomponents

**NPM**

```bash
cd /home/$USER/mydevel/terrama2/codebase/webcomponents/

npm install
```

**Grunt**

```bash
cd /home/$USER/mydevel/terrama2/codebase/webcomponents/

grunt
```

### Configuração do Webmonitor

**NPM**

```bash
cd /home/$USER/mydevel/terrama2/codebase/webmonitor/

npm install
```

**Grunt**

```bash
cd /home/$USER/mydevel/terrama2/codebase/webmonitor/

grunt
```

**Arquivos de configuração**

```bash
cd /home/$USER/mydevel/terrama2/codebase/webmonitor/config

cp -r sample_instances instances/
```

**Utilização**

Para utilizar as aplicações web abra o navegador e digite `http://localhost:36000` para abrir o `Módulo de administração` e `http://localhost:36001` para abrir o `Módulo de monitoramento`. Para abrir o `Geoserver` digite `http://localhost:8080/geoserver`.

Para acessar o `Módulo de administração` é necessário fazer o login. Por padrão o usuário é `admin` e a senha é `admin`. O usuário do `Geoserver` é `admin` e a senha é `geoserver`.