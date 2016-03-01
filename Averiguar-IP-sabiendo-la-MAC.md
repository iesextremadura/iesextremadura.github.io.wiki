En muchas ocasiones tenemos listados de MAC a través de Inventarios, pero algunos terminales no están en controlies por cualquier razón.

Encontrar la IP asignada a una MAC es muy sencillo. 

Si por ejemplo quisieras buscar `FF:FF:FF:FF:FF:FF` tan solo tendremos que ejecutar el siguiente comando.

`arp -a | grep FF:FF:FF:FF:FF:FF`

