## Dependências

### Terralib

```bash
wget http://www.terrama2.dpi.inpe.br/pub/downloads/terralib-5.4.5-ubuntu-16.04.tar.gz
tar -xvzf terralib-5.4.5-ubuntu-16.04.tar.gz
./install.sh
```

### PostgreSQL

```bash
sudo touch /etc/apt/sources.list.d/pgdg.list
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get install -y postgresql-11-postgis-2.5 postgis postgresql-server-dev-11 pgadmin4
sudo -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'postgres'"
```

### NodeJS

```bash
sudo apt-get install -y curl
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get -y install nodejs
```
### Geoserver

```bash
sudo apt-get install -y openjdk-8-jdk
cd /home/${USER}
wget -c https://ufpr.dl.sourceforge.net/project/geoserver/GeoServer/2.12.5/geoserver-2.12.5-bin.zip
unzip geoserver-2.12.5-bin.zip
rm -f geoserver-2.12.5-bin.zip
echo "JAVA_OPTS=\"$JAVA_OPTS -Xms2048m -Xmx4096m -XX:+UseParallelGC\"" | sudo tee -a /etc/environment > /dev/null
source /etc/environment
```

## TerraMA2

sudo dpkg -i TerraMA2-4.1.0-release-linux-x64-Ubuntu-16.04.deb
sudo apt-get install -f -y
sudo dpkg -i terrama2-doc-4.1.0.deb

cd /opt/terrama2/4.1.0/webapp/config/
sudo cp db.json.example db.json
sudo cp settings.json.example settings.json