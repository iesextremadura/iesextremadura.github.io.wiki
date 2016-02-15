Para instalar un archivo .deb hay que ejecutar

`dpkg -i /path/to/file.deb`

Es posible que pueda dar algún problema y hay alguna dependencia no instalada, si es así podemos forzar la instalación de la dependncias de las instalaciones manuales fallidas con

`apt-get -f install`