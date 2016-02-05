Hay una serie de servicios de los que podemos hacer uso y es preferible separar del servidor principal.

¿Para qué?
- Copias de seguridad(incluso del servidor principal)
- Repositorio de Imágenes para clonar
- Ofrecer un servicio web (jefatura, profesores, conserjería)
- Testeo (Probar configuraciones concretas)
- Repositorio de Scripts

IP concreta: `172.19.122.217`

Lugar para documentos

En este caso tenemos las `imágenes`, `scripts`, `copias de seguridad` y todo el material relacionado con el instituto en una carpeta en `/instituto`

API

Dispone de una API para algunas tareas concretas. 

`http://ipservicio/ip/{ip}` Ejecuta el comando who en el terminal con esa ip
`http://ipservicio/df/{ip}` Ejecuta el comando df en el terminal con esa ip
