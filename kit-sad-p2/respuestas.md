# Respuestas · Práctica 2 · Bodegas Atlántico

> Rellena este fichero en tu ordenador. Va en la entrega (`./lab.sh entregar`) y en la defensa te pueden preguntar por él.

## Bloque A · Piensa como un atacante (nmap)

Desde la calle: `./lab.sh cliente` y dentro `nmap -Pn -p 22,80,443,5432,8080 198.51.100.254`. Pega la salida:

root@cliente:/# nmap -Pn -p 22,80,443,5432,8080 198.51.100.254
Starting Nmap 7.95 ( https://nmap.org ) at 2026-11-30 10:38 UTC
Nmap scan report for sad-p2-fw.sad-p2_calle (198.51.100.254)
Host is up (0.000035s latency).

PORT     STATE    SERVICE
22/tcp   filtered ssh
80/tcp   open     http
443/tcp  open     https
5432/tcp filtered postgresql
8080/tcp filtered http-proxy
MAC Address: FA:EA:16:68:80:C4 (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 1.31 seconds

## Bloque A · El contador

Después de `./lab.sh comprobar`, mira `./lab.sh ver`. ¿Cuántos paquetes lleva el contador de A6? ¿Quién los ha mandado?
iifname "dmz" oifname "lan" counter packets 6 bytes 360 drop # handle 18

El contador lleva seis paquetes; los envía de la tienda en la zona DMZ hacia la red de las oficinas en LAN,
el cortafuegos los contabiliza mediante counter y los descarte con drop denegando el tráfico. 
>

## Bloque B · La prueba del cifrado

En el firewall (`./lab.sh fw`): `tcpdump -ni wan host 198.51.100.62 -c 6`. Mientras, en otra terminal, el comercial
(`./lab.sh comercial`) hace `curl http://172.16.10.20:8080`. Pega lo que sale en el firewall:

root@fw:/# tcpdump -ni wan host 198.51.100.62 -c 6
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on wan, link-type EN10MB (Ethernet), snapshot length 262144 bytes
12:14:12.124561 IP 198.51.100.62.60220 > 198.51.100.254.51820: UDP, length 32
12:14:12.681237 IP 198.51.100.62.60220 > 198.51.100.254.51820: UDP, length 96
12:14:12.681392 IP 198.51.100.254.51820 > 198.51.100.62.60220: UDP, length 96
12:14:12.681565 IP 198.51.100.62.60220 > 198.51.100.254.51820: UDP, length 96
12:14:12.681568 IP 198.51.100.62.60220 > 198.51.100.254.51820: UDP, length 176
12:14:12.681655 IP 198.51.100.254.51820 > 198.51.100.62.60220: UDP, length 96
6 packets captured
11 packets received by filter
0 packets dropped by kernel


En dos líneas: ¿qué se ve por la calle y qué NO se ve?

Lo que se puede observar es el tráfico cifrado entre la direccion IP del comercial (192.51.100.62) y la del firewall(192.51.100.254), mediante el puerto UDP 51820.
No existe contenido de peticiones HTTP al ERP, ni direcciones internas ya encapsuladas y cifradas. 

## Bloque C · Para la defensa (C4)

Del **mismo ataque** (la inyección a la web): ¿qué ve el vigilante de la red (el IDS) y qué ve el portero de la web? ¿Por
qué hacen falta los dos?

Suricata analiza tráfico de red y genera alertas al detectar ataques.El WAF analiza la petición web, sus parámetros y su contenido. Si detecta una inyección sql, bloquea la petición devolviendo 403.
Ambos son necesarios porque detectan amenazas y protegen la aplicación web bloqueando ataques.

## Bloque D · La nota del servidor (D0 y D4)

Nota del análisis **antes** de bastionar (D0):

Hardening index: 56/100 antes del bastionado.

Nota **después** (D4). ¿Por qué no llega a 100? ¿Significa que el servidor sigue inseguro? Comenta un aviso que siga saliendo.

Hardening index: 61/100.
No llega a 100 porque todavía existen recomendaciones de seguridad pendientes.Esto no significa necesariamente que el servidor sea inseguro, sino que su bastionado es mejorable.El aviso HTTP-6710 recomienda habilitar HTTPS en Nginx para cifrar las comunicaciones entre cliente y servidor.
