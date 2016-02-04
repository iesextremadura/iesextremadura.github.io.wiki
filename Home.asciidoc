# Servidor Unificado
¿Cómo se instala controlies?

# Servidores (NFS/LDAP)
Configuración Básica - Conceptos

# SIATIC
[Instrucciones puesta en marcha SIATIC - GDocs, Documento Colaborativo](https://docs.google.com/document/d/17lpxH8RlM5cRrEQoTyEhxcsh2Xt6v4N0MpxJ23BIKwk/edit)

# INFOLAB
[Instrucciones puesta en marcha INFOLAB - GDocs, Documento Colaborativo](https://docs.google.com/document/d/1AMTh1QWE3UYNyIdyqVvw_v4l15ES0rNnyHV6K0BVxsw/edit?usp=sharing)

# DOCUMENTO COLABORATIVO ADMINISTRACIONSI LTSP-XUBUNTU
[Instrucciones ltsp-xubuntu - GDocs, Documento Colaborativo](https://docs.google.com/document/d/1TrS38zcE-7VquW_s-UWz9RmLygkAyZBaaLzKlSLY6QE/edit?usp=sharing)


# Servidor de Aula
Configuración Básica - Conceptos

[LTSP Imágenes servidas por servidor de Aula](https://iesextremadura.github.io/2016/01/18/LTSP-Images-servidas-por-Servidor-de-Aula.html)

# LTSP
Configuración Básica - Conceptos

[LTSP Imágenes servidas por servidor de Aula](https://iesextremadura.github.io/2016/01/18/LTSP-Images-servidas-por-Servidor-de-Aula.html)

# WORKSTATION WHEEZY

Nuevos repositorios después de instalar el nuevo servidor (hemos eliminado el mirror)
Nuevo contenido del archivo /etc/apt/sources.list.d/repoLinex.list

```deb http://security.debian.org/ wheezy/updates main contrib non-free```

```deb http://ftp.es.debian.org/debian/ stable main contrib non-free```

```deb http://linex.educarex.es/wheezy/ wheezy linex```

```deb http://desarrollo.educarex.es/solointranet/wheezy/ wheezy linex```

```deb http://www.deb-multimedia.org wheezy main non-free```

Hecho a través de puppet (ir a sección PUPPET)


# PUPPET

Pasos para añadir una tarea puppet:

1.- Crear la tarea en un archivo.pp y colocarlo en /etc/puppet/manifests/classes/

2.- Si tiene archivos auxiliares, colocarlos en /etc/puppet/files/

3.- Añadir la tarea con un include "NombreDeLaTarea" en el correspondiente archivo. Por ejemplo, para los workstation wheezy, añadirlo en el archivo /etc/puppet/manifests/classes/especifica-workstation-wheezy.pp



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

Añado a /etc/puppet/files/ el archivo repoLinex.list

Añado la línea ```include "workstation-repoLinex"``` al archivo ```/etc/puppet/manifests/classes/especifica-workstation-wheezy.pp```

# Tareas rutinarias

# Scripts