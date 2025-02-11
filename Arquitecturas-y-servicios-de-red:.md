Se utilizo una arquitectura cliente-servidor, donde los dispositivos de Anita funcionan como clientes y los servidores de Netflix y Dinsey plux como servidores de contenido. 


Las arquitecturas que usamos se encuentran el ISP (Internet Service Provider) que en este ejemplo es Claro. 



Los servidores que se encuentran dentro de las oficinas de claro son: 

## Servidor DCHP (Protocolo de configuración dinámica de host): 

Este servidor lo que hace es asignar una dirección IP automáticamente a un usuario cuando se conecta a la red, con esto se logra que se pueda comunicar con los demás dispositivos de la red fácilmente y el usuario no tenga que asignarse manualmente su dirección IP cada vez que quiere ver Dinsey Plux. 
 
## Servidor DNS (Sistema de Nombres de Dominio): 

Este servidor hace que se le asigne a un Dominio una dirección IP, entonces básicamente su funcionamiento consiste en : El usuario hace una solicitud a Netflix, Esta se manda hasta el servidor DNS, este recibe la solicitud y busca dentro de su sistema que dirección IP esta asociada a el Dominio de [www.DinseyPlux.com](https://www.Disneyplus.com/), cuando la encuentra lo que hace el servidor es devolver un paquete el cual contiene esa dirección IP a el computador que hizo la solicitud inicial, ahora cuando el computador sabe donde esta el servidor HTTP de Netflix hace la solicitud directamente ahí, cuando llega la solicitud, el servidor devuelve paquetes con la información solicitada por el usuario 

 

## Servidor HTTP/Web (Protocolo de Transferencia de Hipertexto): 

El servidor HTTP, tiene la información almacenada de por ejemplo Netflix, aquí guarda la estructura de la pagina (Colores, títulos, imágenes...), y esta configurado de tal manera que cuando recibe solicitudes devuelve esa configuración al origen de la solicitud.



Servicios de red: La solución incorporo los siguientes servicios: 

Servicio de Internet: Proporcionado por el ISP. 

Streaming de video: Acceso a plataformas como Netflix y Disnsey+ 

DHCP: Para asignación automática de las direcciones IP. 

DNS: Para la resolución de nombres de dominio. 