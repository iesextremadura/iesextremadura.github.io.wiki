# PUPPET

Pasos para añadir una tarea puppet:

1.- Crear la tarea en un `archivo.pp` y colocarlo en `/etc/puppet/manifests/classes/`

2.- Si tiene archivos auxiliares, colocarlos en `/etc/puppet/files/`

3.- Añadir la tarea con un include `NombreDeLaTarea` en el correspondiente archivo. Por ejemplo, para los workstation wheezy, añadirlo en el archivo `/etc/puppet/manifests/classes/especifica-workstation-wheezy.pp`



* Tarea cambiar repositorios WORKSTATION WHEEZY

Creo la siguiente tarea (workstation-repoLinex.pp):

```
class workstation-repoLinex {

	file { "/etc/apt/sources.list.d/repoLinex.list":

	owner => root, group => root, mode => 644,

	source => "puppet://puppetinstituto/files/repoLinex.list",

	}

}
```

Añado a `/etc/puppet/files/` el archivo `repoLinex.list`

Añado la línea ```include "workstation-repoLinex"``` al archivo ```/etc/puppet/manifests/classes/especifica-workstation-wheezy.pp```