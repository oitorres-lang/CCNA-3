# Ataque de denegación de servicio: Amplificación y Reflexión

## Objetivo 
Los ataques DDoS de Amplificación y Reflexión tienen como objetivo principal el impacto directo sobre la disponibilidad de una red o sistema, significa que el atacante no busca robar datos ni espiar, sino destruir, degradar o interrumpir operaciones.                             

## Reflexión
Este ataque combina dos conceptos clave. Primero, la Reflexión, donde el atacante falsifica su dirección IP (IP Spoofing) para hacerse pasar por la víctima.

![alt text](imagenes/image.png)

## Amplificación 
La amplificación que consiste en enviar una petición muy pequeña que obliga al servidor a devolver una respuesta gigante. Al combinar ambos, el atacante logra un daño masivo con muy pocos recursos y ocultando su rastro. 

![alt text](imagenes/image2.png)

## Arquitectura de flujo

![alt text](imagenes/image3.png)

En este diagrama vemos los tres actores del ataque. A la izquierda, el atacante (generalmente usando una botnet) envía peticiones falsificadas con mínimo esfuerzo. En el centro-derecha está el Servidor Reflector: un servidor legítimo en internet que está mal configurado y actúa como cómplice involuntario. Este servidor recibe la orden y le envía la respuesta gigante directamente a la víctima, saturando su ancho de banda.

## ¿Por qué se utiliza el protocolo UDP?
Estos ataques dependen casi exclusivamente de **UDP (User Datagram Protocol)** porque es un protocolo sin conexión (*connectionless*). A diferencia de TCP, UDP no realiza un intercambio de saludo inicial (*three-way handshake*) para verificar que la dirección IP de origen sea real. Esto permite que el servidor reflector responda de inmediato a la IP falsificada de la víctima sin validar quién envió realmente la solicitud.

## Protocolos vulnerables y factor de amplificación

El impacto del ataque se mide mediante el Factor de Amplificación, que calcula cuántas veces crece el tráfico entre la petición enviada por el atacante y la respuesta que recibe la víctima


Los servicios más explotados como reflectores son:

| Protocolo | Puerto | Mecanismo explotado | Factor de amplificación |
| :--- | :--- | :--- | :--- |
| **DNS** | UDP 53 | Consultas `ANY` o respuestas extensas con registros DNSSEC en servidores abiertos. | 28x a 54x |
| **NTP** | UDP 123 | Comando `monlist` que devuelve los últimos 600 clientes conectados al servidor. | Hasta 556x |
| **SSDP** | UDP 1900 | Peticiones de descubrimiento UPnP en dispositivos domésticos expuestos a internet. | Hasta 30x |
| **CLDAP** | UDP 389 | Consultas de directorio ligero sin validación de origen. | 56x a 70x |
| **Memcached** | UDP 11211 | Servidores de caché en memoria expuestos sin autenticación que devuelven bloques de datos masivos. | 10,000x a 51,000x |

## Impacto en la infraestructura de la víctima
Cuando el tráfico amplificado alcanza a la víctima, se producen tres efectos principales:
* Saturación del ancho de banda: Los enlaces de entrada se llenan por completo, impidiendo que el tráfico legítimo llegue al servidor o red.
* Agotamiento de recursos: Los firewalls, routers y balanceadores de carga colapsan al intentar procesar millones de paquetes por segundo (PPS).
* Indisponibilidad total del servicio: Los usuarios legítimos experimentan tiempos de espera agotados (*timeouts*) y caída completa de aplicaciones o páginas web.

## Medidas de mitigación y prevención
La defensa contra estos ataques requiere acciones tanto en los proveedores de internet (ISP) como en los administradores de servidores:

* Filtrado de origen (BCP 38 / uRPF): Los ISP y routers de borde deben validar que las direcciones IP de origen pertenezcan realmente a la red desde donde salen, bloqueando el *IP Spoofing* en su origen.
* Cierre de reflectores abiertos: Deshabilitar la recursividad abierta en servidores DNS, bloquear el comando monlist en NTP y desactivar el soporte UDP en servicios como Memcached si no es estrictamente necesario.
* Limitación de tasa de respuesta (RRL): Configurar los servidores para restringir cuántas respuestas por segundo pueden enviar a una misma dirección IP.
* Centros de limpieza (*Scrubbing Centers*) y Anycast: Desviar el tráfico entrante hacia redes distribuidas con alta capacidad de absorción para filtrar los paquetes maliciosos antes de que lleguen a la infraestructura de la víctima.

![alt text](imagenes/image4.png)