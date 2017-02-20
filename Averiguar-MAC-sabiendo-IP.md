Encontrar la MAC asignada a una IP es muy sencillo. 

Si por ejemplo quisieras buscar `192.168.100.110` tan solo tendremos que ejecutar el siguiente comando.

`ping 192.168.100.110` 
`arp -a | grep 192.168.100.110`

Es posible que funcione sin hacer le ping, pero haciendo esto nos aseguramos de que aparezca en el listado de arp -a