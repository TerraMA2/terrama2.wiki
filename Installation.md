# How to install in a Ubuntu system

## Summary
- [TerraMA2 code](#terrama2-code)
- [Dependencies](#dependencies)
- [Compiling](#compiling)
- [Configuring](#configuring)
- [Web application](#web-application)
- [Executing](#executing)

## TerraMA2 code

Clone [TerraMA2](https://github.com/TerraMA2/terrama2.git) or download the latest [release](https://github.com/TerraMA2/terrama2/releases) to your `TERRAMA2-SRC` folder

## Dependencies

### Terralib
  Download [Terralib 5.2.2](http://www.dpi.inpe.br/terralib5/wiki/doku.php?id=wiki:downloads),
  unpack the `.tar.gz` package and run the `install.sh`.
  ```bash
  ./install.sh
  ```

  It will install the Terralib and it's dependencies to `/opt/terralib`.

### VMime
  Download [VMime 0.9.2](https://github.com/kisli/vmime/archive/v0.9.2.tar.gz) to `TERRAMA2-SRC/packages/debian-package/` and run the commands:
  ```bash
  cd TERRAMA2-SRC/packages/debian-package/
  sudo apt install doxygen graphviz gnutls-bin gsasl libghc-gsasl-dev libgnutls-dev libssl-dev debhelper devscripts cmake
  ./deb-vmime.sh
  sudo dpkg -i terrama2-vmime_0.9.2-ubuntu16.04_amd64.deb
  sudo apt install -f
  ```

### NodeJs
  The [NodeJs](https://nodejs.org/) can be installed with the commands:

  ```bash
  curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
  sudo apt-get install -y nodejs
  ```

### Other dependencies
  Most dependencies can be installed from the **Ubuntu** repositories with the command:

  - **Ubuntu 14.04**
  ```bash
  sudo apt-get install curl git cmake build-essential libcurl3-dev libpython2.7-dev libquazip0-dev screen postgresql-9.3-postgis-2.1 gdal-bin postgis libxerces-c-dev libgeos++-dev libproj-dev
  ```

  - **Ubuntu 16.04**
  ```bash
  sudo apt-get install curl git cmake build-essential libcurl3-dev libpython2.7-dev libquazip-dev screen postgresql-9.5-postgis-2.2 gdal-bin postgis libxerces-c-dev libgeos++-dev libproj-dev
  ```

### GMock (Optional)

ToDo

## Compiling

To compile the **TerraMA2** create a `TERRAMA2_BUILD_PATH` folder and replace the following variables:
```
TERRAMA2_BUILD_PATH = Build path of the TerraMA2
TERRAMA2_SRC_PATH = Source path of the TerraMA2
TERRAMA2_INSTALL_PATH = Install path of the TerraMA2
TERRAMA2_LIB_PATH = Libraries path of the TerraMA2
TERRALIB_PATH = Terralib path
```

then execute the commands:
```bash
cd BTERRAMA2_BUILD_PATH
cmake -G "CodeBlocks - Unix Makefiles" -DCMAKE_BUILD_TYPE:STRING="Release" -DCMAKE_INSTALL_RPATH:PATH="TERRALIB_PATH/3rdparty/lib;TERRAMA2_LIB_PATH" -DCMAKE_SKIP_BUILD_RPATH:BOOL="OFF" -DCMAKE_BUILD_WITH_INSTALL_RPATH:BOOL="OFF" -DCMAKE_INSTALL_RPATH_USE_LINK_PATH:BOOL="ON" -DCMAKE_INSTALL_PREFIX:PATH="TERRAMA2_INSTALL_PATH" -DCMAKE_PREFIX_PATH:PATH="TERRALIB_PATH/;TERRALIB_PATH/3rdparty" TERRAMA2_SRC_PATH/build/cmake -B"TERRAMA2_BUILD_PATH"
make -j 4
```

obs: replace `TERRALIB-PATH` with your `terralib` install path (`/opt/terraliv/5.x.x/` by default)

## Configuring

### PostgreSQL
Configure the `postgres` password with the commands:
```sql
sudo -u postgres psql
ALTER USER postgres WITH PASSWORD '<password>';
\q
```

### TerraMA2 configure file
In the file `TERRAMA2-SRC/webapp/config/config.terrama2` you should set:
  - The `postgres` user and password.
  - The `defaultFilePath` of the data folder.

## Web application
To install the global dependencies:
```bash
sudo npm install -g grunt
```

### Web components
Intal the dependencies of some of the web components with the commands:
```bash
TERRAMA2-SRC/webcomponents
npm install
grunt
```

### Administration interface
To install the dependencies of the administration interface:
```bash
cd TERRAMA2-SRC/webapp
npm install
grunt
```

### Web monitor
To install the dependencies of the web monitor:
```bash
cd TERRAMA2-SRC/webmonitor
npm install
```

## Executing

To execute the administration interface:
```bash
cd TERRAMA2-SRC/webapp
npm start
```

by default you can access at `localhost:36000` with:
- **User** : admin
- **Password** : admin
