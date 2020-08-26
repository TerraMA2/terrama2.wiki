## Fluxo de trabalho



- **master** - 
- **develop** - 
- **beta** - 
- **feature** - 
- **hotfix** - 


# TerraMA²

## Criando a branch beta

git checkout develop

git pull upstream develop

git checkout -b b4.1.2-beta

git push origin b4.1.2-beta

git push upstream b4.1.2-beta


## Criando a branch nova

git checkout b4.1.2-beta

git pull upstream b4.1.2-beta

git checkout -b b4.1.2

git push origin b4.1.2

git push upstream b4.1.2

git checkout master

git merge b4.1.2

git checkout develop

git merge b4.1.2

Alterar a versão nos seguintes arquivos:

- webcomponents/package.json - "version": "4.1.2-release",
- webcomponents/package-lock.json - "version": "4.1.2-release"
- webapp/config/settings.json.example - "defaultExecutablePath": "/opt/terrama2/4.1.2/bin"
- webapp/locales/en_US.json - "ABOUT-TEXT-4": "TerraMA² Version: 4.1.2"
- webapp/locales/es_ES.json - "ABOUT-TEXT-4": "TerraMA² Versión: 4.1.2"
- webapp/locales/pt_BR.json - "ABOUT-TEXT-4": "Versão da TerraMA²: 4.1.2"
- webapp/package-lock.json - "version": "4.1.2-release"
- webapp/package.json - "version": "4.1.2-release"
- webmonitor/locales/en.json - "ABOUT-TEXT-4": "TerraMA² Version: 4.1.2",
- webmonitor/locales/es.json - "ABOUT-TEXT-4": "TerraMA² Versión: 4.1.2"
- webmonitor/locales/pt.json - "ABOUT-TEXT-4": "Versão da TerraMA²: 4.1.2"
- webmonitor/package.json - "version": "4.1.2-release"
- webmonitor/package-lock.json - "version": "4.1.2-release"
- install/release-install.sh - 4.1.2-release
- install/terrama2-ubuntu-16-04-config.sh - b4.1.2
- packages/debian-package/deb-helper.sh - export TMVERSION=4.1.2
- packages/debian-package/deb-terrama2.sh - export TM_INSTALL=/opt/terrama2/4.1.2