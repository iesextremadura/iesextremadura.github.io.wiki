ControlIES trae por defecto la autenticación segura LDAP. Si vuestro LDAP no está así configurado es posible que no os podáis loguear correctamente. Para corregir esto tenéis que:

- En el fichero `/var/web2py/applications/controlies/models/db.py`, comentar la línea 95 y descomentar la línea 98

- Reiniciar apache2. `service apache2 restart`
