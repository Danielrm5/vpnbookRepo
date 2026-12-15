# Práctica de Seguridad VPN con OpenVPN y VPNBook en Ubuntu 22.04

Documentación técnica completa de la práctica de **Redes Privadas Virtuales (VPN)** realizada en **Ubuntu 22.04** (Módulo: *Seguridad y Alta Disponibilidad* — 2º ASIR), utilizando el servicio gratuito de **VPNBook** ([https://www.vpnbook.com/es/freevpn/openvpn](https://www.vpnbook.com/es/freevpn/openvpn)).

Esta guía integra y comenta paso a paso **todas las capturas de pantalla** de la práctica ([`Practicas Seguridad VPN/`](Practicas%20Seguridad%20VPN/)), complementándolas con la base teórica del documento de laboratorio ([`Laboratorio_OpenVPN_Ubuntu_22.04.pdf`](Laboratorio_OpenVPN_Ubuntu_22.04.pdf)), los archivos de configuración reales incluidos en [`vpnbook-openvpn-ca149.zip`](vpnbook-openvpn-ca149.zip) y la documentación oficial de VPNBook.

---

## Índice

1. [Recursos del repositorio](#1-recursos-del-repositorio)
2. [Fundamentos teóricos: VPN y OpenVPN](#2-fundamentos-teóricos-vpn-y-openvpn)
3. [Anatomía de los archivos `.ovpn` del paquete `vpnbook-openvpn-ca149.zip`](#3-anatomía-de-los-archivos-ovpn-del-paquete-vpnbook-openvpn-ca149zip)
4. [Desarrollo de la práctica: Capturas comentadas paso a paso](#4-desarrollo-de-la-práctica-capturas-comentadas-paso-a-paso)
   - [4.1. Selección de servidor y protocolo en VPNBook (`6.png`)](#41-selección-de-servidor-y-protocolo-en-vpnbook-6png)
   - [4.2. Obtención de credenciales de acceso (`7.png`)](#42-obtención-de-credenciales-de-acceso-7png)
   - [4.3. Importación y activación en Ubuntu mediante NetworkManager (`2.png`)](#43-importación-y-activación-en-ubuntu-mediante-networkmanager-2png)
   - [4.4. Inspección de identidad, pasarela y certificados TLS (`3.png`)](#44-inspección-de-identidad-pasarela-y-certificados-tls-3png)
   - [4.5. Verificación de la IP pública y de la interfaz virtual `tun3` (`1.png` y `8.png`)](#45-verificación-de-la-ip-pública-y-de-la-interfaz-virtual-tun3-1png-y-8png)
   - [4.6. Análisis de la tabla de enrutamiento (`5.png`)](#46-comparativa-y-análisis-de-la-tabla-de-enrutamiento-5png)
   - [4.7. Prueba de conectividad entre compañeros dentro del túnel (`ping con VPN a compañero.png`)](#47-prueba-de-conectividad-entre-compañeros-dentro-del-túnel-ping-con-vpn-a-compañeropng)
   - [4.8. Escaneo de puertos al compañero a través del túnel VPN (`11.png`)](#48-escaneo-de-puertos-al-compañero-a-través-del-túnel-vpn-11png)
   - [4.9. Reconexión, asignación dinámica de IP y desconexión (`9.png`, `9 nueva.png` y `10.png`)](#49-reconexión-asignación-dinámica-de-ip-y-desconexión-9png-9-nuevapng-y-10png)
5. [Conexión alternativa por terminal (CLI) según el laboratorio](#5-conexión-alternativa-por-terminal-cli-según-el-laboratorio)
6. [Resolución de problemas comunes y advertencias de seguridad](#6-resolución-de-problemas-comunes-y-advertencias-de-seguridad)
7. [Comandos de referencia rápida](#7-comandos-de-referencia-rápida)

---

## 1. Recursos del repositorio

| Recurso | Descripción |
| :--- | :--- |
| [`Laboratorio_OpenVPN_Ubuntu_22.04.pdf`](Laboratorio_OpenVPN_Ubuntu_22.04.pdf) | Documento teórico-práctico del laboratorio: arquitectura OpenVPN, directivas `.ovpn`, enrutamiento `def1`, análisis de logs y resolución de problemas. |
| [`vpnbook-openvpn-ca149.zip`](vpnbook-openvpn-ca149.zip) | Paquete oficial de configuración para el servidor **Canada Server 1 (`ca149`)** con 4 variantes (TCP 443, TCP 80, UDP 25000, UDP 53). |
| [`Practicas Seguridad VPN/`](Practicas%20Seguridad%20VPN/) | Carpeta con las 12 capturas de pantalla reales de la ejecución de la práctica en el equipo `2asird@pc204`. |
| [VPNBook OpenVPN](https://www.vpnbook.com/es/freevpn/openvpn) | Portal oficial de VPNBook desde donde se descargan los perfiles `.ovpn` y se consultan las credenciales vigentes. |

---

## 2. Fundamentos teóricos: VPN y OpenVPN

### ¿Qué es una VPN?
Una **Red Privada Virtual (VPN)** crea un túnel cifrado punto a punto entre un dispositivo cliente y un servidor remoto a través de una red pública no confiable (Internet). Sus objetivos principales son:
- **Confidencialidad:** cifrar todo el tráfico para evitar escuchas en redes locales o públicas.
- **Acceso remoto seguro:** permitir la conexión a redes corporativas o privadas como si el equipo estuviera físicamente en ellas.
- **Ocultación de IP y geolocalización:** sustituir la dirección IP pública del ISP por la del servidor VPN de salida.
- **Evasión de bloqueos y restricciones:** sortear cortafuegos restrictivos encapsulando el tráfico en puertos estándar (como TCP 80 o TCP 443).

### ¿Qué es OpenVPN?
**OpenVPN** es una solución VPN de código abierto que implementa túneles de **capa 2 (TAP)** o **capa 3 (TUN)** apoyándose en **OpenSSL** (TLS/SSL):
- Soporta tanto **UDP** (menor sobrecarga y mayor velocidad) como **TCP** (mayor fiabilidad y facilidad para atravesar firewalls que bloquean UDP).
- Permite autenticación mediante certificados X.509, usuario/contraseña o ambos métodos combinados (como hace VPNBook).
- Funciona en Linux, Windows, macOS, Android e iOS, tanto por línea de comandos (`openvpn`) como integrado en gestores gráficos como **NetworkManager**.

---

## 3. Anatomía de los archivos `.ovpn` del paquete `vpnbook-openvpn-ca149.zip`

El archivo comprimido [`vpnbook-openvpn-ca149.zip`](vpnbook-openvpn-ca149.zip) contiene cuatro archivos de configuración para el servidor canadiense `144.217.253.149` (`ca149.vpnbook.com`). Cada archivo cambia el **protocolo**, el **puerto remoto** y el **nombre de interfaz virtual `tun`** asignado:

| Archivo dentro del `.zip` | `dev` | `proto` | `remote` (IP y Puerto) | Uso recomendado |
| :--- | :--- | :--- | :--- | :--- |
| `vpnbook-ca149-udp53.ovpn` | `tun0` | `udp` | `144.217.253.149 53` | Redes restringidas que permiten DNS (UDP 53). |
| `vpnbook-ca149-tcp443.ovpn` | `tun1` | `tcp` | `144.217.253.149 443` | Ideal para evadir cortafuegos (simula tráfico HTTPS). |
| `vpnbook-ca149-udp25000.ovpn` | `tun2` | `udp` | `144.217.253.149 25000` | Puerto alto UDP; mejor rendimiento en redes abiertas. |
| `vpnbook-ca149-tcp80.ovpn` | `tun3` | `tcp` | `144.217.253.149 80` | Alternativa TCP sobre puerto HTTP si el 443 está bloqueado. |

> **Observación clave:** En los archivos de VPNBook, la directiva `dev` viene numerada explícitamente (`tun0`, `tun1`, `tun2`, `tun3`). Por eso, al utilizar el perfil **`tcp80`**, el sistema crea la interfaz **`tun3`**, exactamente como se observa en las capturas de la práctica.

### Directivas principales encontradas en los `.ovpn` del `.zip`

A continuación se detalla el bloque de directivas real de `vpnbook-ca149-tcp80.ovpn`:

```ini
client
dev tun3
proto tcp
remote 144.217.253.149 80
resolv-retry infinite
nobind
persist-key
persist-tun
auth-user-pass
comp-lzo
verb 3
cipher AES-256-CBC
fast-io
pull
route-delay 2
redirect-gateway
```

| Directiva | Función técnica |
| :--- | :--- |
| `client` | Indica a OpenVPN que opera en modo cliente (no servidor). |
| `dev tun3` | Crea una interfaz virtual **TUN** (capa 3, enrutamiento IP). La alternativa `tap` operaría en capa 2 (bridging Ethernet). |
| `proto tcp` / `udp` | Define el protocolo de transporte del túnel. TCP garantiza entrega ordenada (útil tras firewalls), mientras que UDP evita el problema de *TCP-over-TCP*. |
| `remote <IP> <puerto>` | Dirección IP o dominio del servidor VPN y puerto destino. |
| `resolv-retry infinite` | Reintenta indefinidamente la resolución DNS del servidor si falla temporalmente. |
| `nobind` | No fija un puerto local concreto; el sistema operativo asigna uno efímero. |
| `persist-key` / `persist-tun` | Evitan recargar claves privadas o recrear la interfaz `tun` ante reinicios de la sesión (previene errores de permisos si se bajan privilegios). |
| `auth-user-pass` | Solicita usuario y contraseña de forma interactiva (o desde un fichero si se indica una ruta). |
| `comp-lzo` | Habilita compresión LZO *(actualmente desaconsejada por vulnerabilidades como VORACLE; ver sección 6)*. |
| `verb 3` | Nivel estándar de detalle en los logs (`0` silencioso, `9` depuración máxima). |
| `cipher AES-256-CBC` | Cifrado simétrico heredado *(OpenVPN 2.6+ negocia `AES-256-GCM` automáticamente en el canal de datos)*. |
| `fast-io` | Optimiza la escritura en el socket evitando esperas innecesarias (especialmente pensado para UDP). |
| `pull` | Acepta directivas enviadas (*push*) por el servidor tras conectar (IP del túnel, DNS, rutas). |
| `route-delay 2` | Espera 2 segundos tras levantar la interfaz `tun` antes de aplicar las rutas nuevas. |
| `redirect-gateway` | Indica que todo el tráfico saliente debe redirigirse a través del túnel VPN. |

Además, al final de cada archivo `.ovpn` se incluyen incrustados en formato XML los tres elementos criptográficos necesarios para la autenticación TLS:
- `<ca> ... </ca>`: Certificado de la Autoridad Certificadora (`CN=vpnbook.com`) para validar al servidor.
- `<cert> ... </cert>`: Certificado público del cliente (`CN=client.vpnbook.com`).
- `<key> ... </key>`: Clave privada RSA del cliente.

---

## 4. Desarrollo de la práctica: Capturas comentadas paso a paso

En la realización práctica se utilizó el servidor europeo **France Server 2 (`fr231.vpnbook.com`)** con el protocolo **TCP 80**, importando el archivo `.ovpn` en el gestor de red de Ubuntu (**NetworkManager**) en el equipo `2asird@pc204`.

---

### 4.1. Selección de servidor y protocolo en VPNBook (`6.png`)

![Descarga de configuración en VPNBook](Practicas%20Seguridad%20VPN/6.png)

**¿Qué muestra la captura?**
La página oficial de descarga de OpenVPN en [vpnbook.com/es/freevpn/openvpn](https://www.vpnbook.com/es/freevpn/openvpn) dividida en tres pasos:
1. **Seleccionar servidor:** VPNBook ofrece 10 servidores gratuitos repartidos entre EE. UU. (`us16`, `us178`), Canadá (`ca149`, `ca196`), Reino Unido (`uk205`, `uk68`), Alemania (`de20`, `de220`) y Francia (`fr200`, `fr231`). En la captura se selecciona **France Server 2 (`fr231.vpnbook.com`)**.
2. **Seleccionar protocolo:** Se elige **TCP 80** (*"Puerto HTTP: alternativa si el 443 está bloqueado"*).
3. **Descargar configuración:** Confirma el resumen `Server: France Server 2 (fr231.vpnbook.com) • Protocol: TCP 80` y ofrece el botón **Descargar archivo .ovpn**.

**Comentario técnico:**
- Elegir un servidor geográficamente cercano (Francia frente a Canadá) reduce notablemente la latencia base (*RTT*) respecto a servidores transatlánticos como `ca149`.
- El uso de **TCP 80** o **TCP 443** es la estrategia recomendada en redes educativas o corporativas donde los cortafuegos suelen bloquear puertos UDP altos (`25000`) o tráfico UDP saliente distinto de DNS (`53`).

---

### 4.2. Obtención de credenciales de acceso (`7.png`)

![Credenciales VPN en VPNBook](Practicas%20Seguridad%20VPN/7.png)

**¿Qué muestra la captura?**
Justo debajo de la descarga aparece el bloque **Credenciales VPN** (*"Utiliza estas credenciales para todos los servidores VPN"*):
- **Nombre de usuario:** `vpnbook`
- **Contraseña:** `94ewr2x` *(Última actualización: Dec 8, 2026)*

**Comentario técnico:**
- VPNBook utiliza **credenciales universales compartidas** para todos sus servidores gratuitos y rota la contraseña periódicamente (normalmente cada 1 o 2 semanas). Si una conexión falla repentinamente por error de autenticación (`AUTH_FAILED`), el primer paso siempre es comprobar en la web si la contraseña ha cambiado.
- La propia web advierte que, al ser servidores gratuitos compartidos por miles de usuarios, la velocidad puede fluctuar en horas pico —algo que comprobaremos más adelante en la prueba de `ping`.

---

### 4.3. Importación y activación en Ubuntu mediante NetworkManager (`2.png`)

![Configuración de Red en Ubuntu con VPN activa](Practicas%20Seguridad%20VPN/2.png)

**¿Qué muestra la captura?**
La ventana **Configuración > Red** de Ubuntu (GNOME):
- En **Cableado** se muestra la conexión física activa (`Conectado - 1.000 Mb/s`).
- En **VPN** aparece el perfil **`vpnbook-fr231-tcp80`** con el interruptor activado en color naranja.

**Comentario técnico:**
A diferencia del método manual por consola (`sudo openvpn --config ...`), al importar el `.ovpn` en **Configuración > Red > VPN (`+`) > Importar desde archivo...**, Ubuntu delega la gestión del túnel al plugin `NetworkManager-openvpn`. Esto permite activar o desactivar la VPN gráficamente con un clic y gestionar rutas y DNS de forma integrada con el escritorio.

---

### 4.4. Inspección de identidad, pasarela y certificados TLS (`3.png`)

![Detalles de identidad de la conexión VPN en NetworkManager](Practicas%20Seguridad%20VPN/3.png)

**¿Qué muestra la captura?**
La pestaña **Identidad** de las propiedades de `vpnbook-fr231-tcp80` dentro de NetworkManager:
- **Nombre:** `vpnbook-fr231-tcp80`
- **Pasarela:** `5.196.64.231:80`
- **Autenticación — Tipo:** `Contraseña con certificados (TLS)`
- **Nombre de usuario:** `vpnbook`
- **Contraseña:** `•••••••` (los 7 caracteres de `94ewr2x`)
- **Certificado CA:** `vpnbook-fr231-tcp80-ca.pem`
- **Certificado Usuario:** `vpnbook-fr231-tcp80-cert.pem`
- **Clave privada Usuario:** `vpnbook-fr231-tcp80-key.pem`

**Comentario técnico:**
1. La pasarela `5.196.64.231:80` corresponde a la IP pública real del servidor `fr231.vpnbook.com` escuchando en el puerto TCP `80`.
2. **Detalle muy importante:** En el archivo `.ovpn` original los certificados vienen incrustados entre etiquetas `<ca>`, `<cert>` y `<key>`. Cuando NetworkManager importa el `.ovpn`, **extrae automáticamente** esos bloques en tres ficheros `.pem` independientes (`-ca.pem`, `-cert.pem`, `-key.pem`) dentro de `~/.cert/nm-openvpn/` y configura la autenticación como *Contraseña con certificados (TLS)*.

---

### 4.5. Verificación de la IP pública y de la interfaz virtual `tun3` (`1.png` y `8.png`)

![Verificación de IP pública y salida de ip a](Practicas%20Seguridad%20VPN/1.png)

![Detalle ampliado de la interfaz tun3](Practicas%20Seguridad%20VPN/8.png)

**¿Qué muestran ambas capturas?**
- En **`1.png`**, en segundo plano se consulta la web `www.cual-es-mi-ip.net`, que detecta:
  - **Tu dirección IP es:** `5.196.64.231`
  - **Proveedor de Internet:** `OVHcloud`
  En primer plano, la terminal (`2asird@pc204:~/Descargas/vpnbook-openvpn-ca149$`) muestra la salida de `ip a` con las interfaces del sistema (`wlp2s0` en `172.26.10.104/16`, `docker0` en `172.17.0.1/16`, `vboxnet0` en `192.168.59.1/24` y la interfaz virtual `tun3`).
- En **`8.png`** se amplía exclusivamente el bloque de la interfaz `tun3` devuelto por `ip a`:
  ```text
  15: tun3: <POINTOPOINT,MULTICAST,NOARP,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 500
      link/none
      inet 10.102.65.154 peer 10.102.65.153/32 scope global noprefixroute tun3
         valid_lft forever preferred_lft forever
      inet6 fe80::b34c:133d:7840:89b9/64 scope link stable-privacy proto kernel_ll
         valid_lft forever preferred_lft forever
  ```

**Comentario técnico:**
- **Confirmación de salida por el túnel:** La IP pública reportada por el navegador (`5.196.64.231`, propiedad de OVHcloud en Francia) coincide exactamente con la pasarela del servidor VPN configurada en `3.png`. Todo nuestro tráfico web está saliendo cifrado hacia Francia.
- **Análisis de `15: tun3`:**
  - `POINTOPOINT`: Enlace punto a punto de capa 3; no existe capa de enlace Ethernet (`link/none`) ni resolución ARP (`NOARP`).
  - `UP,LOWER_UP`: La interfaz está activa administrativamente y con enlace operativo (`state UNKNOWN` es el estado habitual en dispositivos virtuales TUN en Linux).
  - `mtu 1500`: Tamaño máximo de unidad de transferencia configurado en la interfaz virtual.
  - `inet 10.102.65.154 peer 10.102.65.153/32`: Dirección IP privada asignada dinámicamente a nuestro cliente dentro de la VPN (`10.102.65.154`) y dirección del otro extremo del túnel / gateway VPN (`10.102.65.153`).

---

### 4.6. Comparativa y análisis de la tabla de enrutamiento (`5.png`)

![Tabla de rutas con ip r](Practicas%20Seguridad%20VPN/5.png)

**¿Qué muestra la captura?**
La ejecución del comando `ip r` (abreviatura de `ip route`) en `pc204`:
```text
default via 10.102.65.153 dev tun3 proto static metric 50
default via 172.26.0.1 dev eno1 proto dhcp src 172.26.12.104 metric 100
default via 172.26.0.1 dev wlp2s0 proto dhcp src 172.26.10.104 metric 600
5.196.64.231 via 172.26.0.1 dev eno1 proto static metric 50 ...
```

**Comentario técnico (comparación NetworkManager vs. OpenVPN CLI del PDF):**
1. **Cómo enruta NetworkManager (`5.png`):**
   NetworkManager añade una **nueva ruta `default`** a través del gateway del túnel (`10.102.65.153 dev tun3`) con **`metric 50`**. Como en Linux gana la ruta con **menor métrica**, `metric 50` tiene prioridad sobre la red cableada `eno1` (`metric 100`) y sobre el Wi-Fi `wlp2s0` (`metric 600`).
2. **La ruta de excepción (evitar bucle infinito):**
   En la cuarta línea (parcialmente cortada abajo) se aprecia `5.196.64.231 via 172.26.0.1 dev eno1 proto static metric 50`. Esta ruta host específica (`/32`) es **imprescindible**: obliga a que los paquetes cifrados cuyo destino es el propio servidor VPN (`5.196.64.231`) salgan por la puerta de enlace física local (`172.26.0.1` en `eno1`) en lugar de volver a meterse dentro de `tun3`, lo que provocaría un bucle infinito de encapsulamiento.
3. **Diferencia respecto al modo CLI del PDF (`redirect-gateway def1`):**
   En el documento [`Laboratorio_OpenVPN_Ubuntu_22.04.pdf`](Laboratorio_OpenVPN_Ubuntu_22.04.pdf) (sección 4.2), al ejecutar OpenVPN directamente desde consola, el cliente no toca la ruta `default` (`0.0.0.0/0`), sino que inyecta dos rutas `/1` más específicas:
   - `0.0.0.0/1 via <gateway_vpn> dev tun3` (primera mitad del espacio IPv4: `0.0.0.0` – `127.255.255.255`).
   - `128.0.0.0/1 via <gateway_vpn> dev tun3` (segunda mitad del espacio IPv4: `128.0.0.0` – `255.255.255.255`).
   
   Ambos métodos (métrica menor en `default` por NetworkManager o división `/1 + /1` por `def1`) consiguen el mismo objetivo: enviar todo el tráfico por el túnel sin destruir la ruta `default` original de la red local.

---

### 4.7. Prueba de conectividad entre compañeros dentro del túnel (`ping con VPN a compañero.png`)

![Ping a compañero conectado a la misma VPN](Practicas%20Seguridad%20VPN/ping%20con%20VPN%20a%20compa%C3%B1ero.png)

**¿Qué muestra la captura?**
Desde la terminal de `pc204` (cuya IP de túnel en ese momento era `10.102.65.154`) se ejecuta un `ping` hacia la IP virtual VPN de un compañero conectado al mismo servidor:
```text
2asird@pc204:~/Descargas/vpnbook-openvpn-ca149$ ping 10.102.65.150
PING 10.102.65.150 (10.102.65.150) 56(84) bytes of data.
64 bytes from 10.102.65.150: icmp_seq=1 ttl=63 time=62.0 ms
64 bytes from 10.102.65.150: icmp_seq=2 ttl=63 time=1144 ms
...
64 bytes from 10.102.65.150: icmp_seq=7 ttl=63 time=2003 ms
...
--- 10.102.65.150 ping statistics ---
9 packets transmitted, 9 received, 0% packet loss, time 8118ms
rtt min/avg/max/mdev = 61.680/517.492/2002.581/661.180 ms, pipe 2
```

**Comentario técnico:**
- **Comunicación cliente-a-cliente:** Ambos equipos reciben direcciones IP dentro del rango privado del servidor VPN (`10.102.65.154` y `10.102.65.150`). Al tener el servidor el reenvío entre clientes habilitado, ambos ordenadores pueden comunicarse directamente usando sus IPs del túnel como si estuvieran en la misma red privada virtual.
- **Análisis del TTL (`ttl=63`):** En Linux el TTL inicial por defecto es `64`. Que los paquetes lleguen con `ttl=63` demuestra que hay exactamente **1 salto de enrutamiento** entre ambos clientes: el servidor VPN de Francia (`fr231`), que descifra el paquete de origen, lo enruta internamente y lo vuelve a cifrar hacia el cliente destino.
- **Análisis de la latencia:** Se observa `0%` de pérdida de paquetes, pero un *jitter* muy elevado (`min = 61.68 ms`, `avg = 517.49 ms`, `max = 2002.58 ms`). Esto ilustra dos fenómenos reales: la congestión puntual de un servidor gratuito compartido y la penalización de latencia al encapsular tráfico sobre **TCP** (si se pierde un paquete en la red física, TCP frena el flujo para retransmitirlo).

---

### 4.8. Escaneo de puertos al compañero a través del túnel VPN (`11.png`)

![Escaneo Nmap a través de la VPN hacia 10.102.65.150](Practicas%20Seguridad%20VPN/11.png)

**¿Qué muestra la captura?**
Desde la terminal de `pc204` se ejecuta un escaneo de puertos con **Nmap 7.98** hacia la misma IP virtual del compañero (`10.102.65.150`) comprobada en el paso anterior:
```text
2asird@pc204:~/Descargas/vpnbook-openvpn-ca149$ nmap -Pn 10.102.65.150
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-15 13:56 +0100
Nmap scan report for 10.102.65.150
Host is up (0.13s latency).
Not shown: 993 filtered tcp ports (no-response)
PORT     STATE SERVICE
22/tcp   open  ssh
2222/tcp open  EtherNetIP-1
3000/tcp open  ppp
8000/tcp open  http-alt
8080/tcp open  http-proxy
8081/tcp open  blackice-icecap
8082/tcp open  blackice-alerts

Nmap done: 1 IP address (1 host up) scanned in 72.68 seconds
```

**Comentario técnico y de seguridad:**
- **Uso del flag `-Pn`:** Indica a Nmap que omita la fase previa de descubrimiento por ICMP (*host discovery*) y asuma que el destino está activo. Es muy habitual al escanear a través de túneles VPN o cortafuegos donde los paquetes ping pueden ser filtrados o sufrir latencias altas.
- **Puertos abiertos vs. filtrados:** De los 1000 puertos TCP analizados, **993 aparecen como `filtered` (sin respuesta)** —lo que indica que un firewall está descartando ese tráfico— y **7 puertos figuran como `open`**, destacando `22/tcp` (SSH) y varios puertos habitualmente usados por servicios web/aplicaciones (`2222`, `3000`, `8000`, `8080`, `8081`, `8082`).
- **Implicación crítica en VPNs gratuitas compartidas:** Como VPNBook permite el tráfico entre clientes dentro de la misma subred virtual (`10.102.x.x`), **cualquier otro usuario conectado al mismo servidor (`fr231`) puede descubrir y escanear los servicios que tengas escuchando en tu máquina**. Por ello, en redes VPN públicas o compartidas es fundamental configurar un cortafuegos local (por ejemplo, `ufw` o `nftables`) que bloquee las conexiones entrantes por la interfaz `tun3` si no se desea exponer servicios como SSH.
- **Duración del escaneo (`72.68 s`):** El escaneo tarda más de un minuto debido al enrutamiento a través del servidor en Francia (`0.13s latency` en el sondeo) y al retardo acumulado de esperar *timeouts* en los 993 puertos filtrados.

---

### 4.9. Reconexión, asignación dinámica de IP y desconexión (`9.png`, `9 nueva.png` y `10.png`)

![Estado de interfaces tras reconectar la VPN (16: tun3)](Practicas%20Seguridad%20VPN/9.png)

![Menú rápido de Ubuntu con VPN activa (17: tun3)](Practicas%20Seguridad%20VPN/9%20nueva.png)

![Desactivación de la VPN y desaparición de tun3](Practicas%20Seguridad%20VPN/10.png)

**¿Qué muestran estas tres capturas consecutivas?**
1. **`9.png` (13:40):** Al ejecutar `ip a` tras una reconexión de la VPN, la interfaz aparece con índice **`16: tun3`** y una nueva dirección IP asignada por el servidor:
   `inet 10.102.64.170 peer 10.102.64.169/32` (anteriormente era `10.102.65.154 peer 10.102.65.153/32`).
2. **`9 nueva.png` (13:41):** Muestra el menú rápido del sistema de Ubuntu con el botón **VPN (`vpnbook-fr23...`) activo en naranja** junto a `Cableado` y `WiFi`, y en la terminal la interfaz **`17: tun3`** con `inet 10.102.64.170 peer 10.102.64.169/32`.
3. **`10.png` (13:41):** Al pulsar el botón **VPN** en el menú rápido para desconectar, este cambia a **gris (desactivado)** y desaparece el icono de `VPN` de la barra superior. Al volver a ejecutar `ip a`, la lista termina en `13: vboxnet0`: **la interfaz `tun3` ha sido eliminada del kernel** al cerrarse el túnel.

**Comentario técnico:**
- Cada vez que se destruye y se vuelve a levantar una interfaz virtual en Linux, el kernel incrementa su índice (`15` → `16` → `17`).
- VPNBook asigna las direcciones del túnel de forma dinámica desde un pool (en este caso pasando de la subred `/30` `10.102.65.153–154` a `10.102.64.169–170`), por lo que la IP VPN de un cliente puede cambiar entre sesiones.
- Al desconectar la VPN, NetworkManager elimina la interfaz `tun3` y restaura automáticamente el enrutamiento normal a través de `eno1` (`metric 100`).

---

## 5. Conexión alternativa por terminal (CLI) según el laboratorio

El documento [`Laboratorio_OpenVPN_Ubuntu_22.04.pdf`](Laboratorio_OpenVPN_Ubuntu_22.04.pdf) explica el método manual por consola, especialmente útil en servidores sin entorno gráfico o para depurar el proceso de negociación TLS en tiempo real:

1. **Instalación de OpenVPN:**
   ```bash
   sudo apt update
   sudo apt install openvpn -y
   openvpn --version
   ```
2. **Conexión interactiva (ejemplo con el archivo del `.zip`):**
   ```bash
   unzip vpnbook-openvpn-ca149.zip
   cd vpnbook-openvpn-ca149
   sudo openvpn --config vpnbook-ca149-tcp80.ovpn
   ```
   *(Introducir `vpnbook` como usuario y la contraseña vigente cuando lo solicite).*
3. **Mensajes clave a verificar en el log:**
   - `TUN/TAP device tun3 opened` → Interfaz virtual creada.
   - `Control Channel: TLSv1.3, cipher TLS_AES_256_GCM_SHA384` → Canal de control TLS 1.3 negociado.
   - `Data Channel: cipher 'AES-256-GCM'` → Canal de datos cifrado operativo.
   - `net_route_v4_add: 0.0.0.0/1 via ...` y `128.0.0.0/1 via ...` → Rutas `def1` aplicadas.
   - `Initialization Sequence Completed` → Túnel completamente operativo (no pulsar `Ctrl+C` en esa terminal; abrir otra para hacer pruebas).

### Comparativa: CLI (`openvpn`) vs. GUI (`NetworkManager`)

| Aspecto | Método CLI (`sudo openvpn --config ...`) | Método GUI (`NetworkManager`, usado en las capturas) |
| :--- | :--- | :--- |
| **Gestión de certificados** | Lee `<ca>`, `<cert>` y `<key>` directamente del `.ovpn`. | Extrae los bloques a archivos `.pem` separados (`3.png`). |
| **Redirección de tráfico** | Añade dos rutas `/1` (`0.0.0.0/1` y `128.0.0.0/1`). | Añade una ruta `default` en `tun3` con `metric 50` (`5.png`). |
| **Visibilidad de logs** | Muestra todo el handshake TLS en pantalla en tiempo real. | Oculta el log al usuario (visible con `journalctl -u NetworkManager`). |
| **Uso habitual** | Depuración, aprendizaje y servidores sin entorno gráfico. | Uso diario en escritorio Ubuntu con activación en un clic (`9 nueva.png`). |

---

## 6. Resolución de problemas comunes y advertencias de seguridad

Basado en la sección 5 del [`Laboratorio_OpenVPN_Ubuntu_22.04.pdf`](Laboratorio_OpenVPN_Ubuntu_22.04.pdf):

### Problemas habituales
- **Se queda atascado en `UDPv4 link remote`:** El puerto UDP 53 o 25000 está bloqueado por un firewall, o hay otra VPN activa interfiriendo. **Solución:** Cambiar al perfil `tcp80` o `tcp443` y comprobar conexiones activas con `nmcli connection show --active`.
- **No aparece `tun3` en `ip a`:** La sesión de terminal se cerró con `Ctrl+C`, no terminó con `Initialization Sequence Completed` o quedaron procesos colgados. **Solución:** Limpiar procesos previos (`sudo killall openvpn`) antes de reconectar.
- **Hay `ping 8.8.8.8` pero no navega por dominios:** Fallo de resolución DNS. **Solución:** Probar `dig @8.8.8.8 google.com` y revisar los DNS activos con `resolvectl status`.

### Warnings de seguridad en archivos `.ovpn` antiguos

| Warning habitual | Riesgo / Significado | Solución recomendada en el `.ovpn` |
| :--- | :--- | :--- |
| `Compression for receiving enabled` | `comp-lzo` expone al tráfico a ataques de canal lateral (**VORACLE**). | Sustituir por `compress migrate` y `allow-compression no`. |
| `No server certificate verification` | Sin verificación estricta de uso extendido del certificado del servidor. | En entornos de producción, añadir `remote-cert-tls server`. |
| `Passwords may cache in memory` | Las credenciales podrían permanecer en memoria RAM. | Añadir `auth-nocache`. |

---

## 7. Comandos de referencia rápida

### Gestión de OpenVPN
```bash
sudo openvpn --config archivo.ovpn        # Conectar en modo interactivo
ps aux | grep openvpn                     # Ver procesos OpenVPN activos
sudo killall openvpn                      # Cerrar todas las instancias OpenVPN
sudo systemctl start openvpn-client@nombre # Iniciar como servicio systemd
```

### Verificación de red y diagnóstico
```bash
ip a                                      # Ver interfaces y comprobar tun3
ip route                                  # Ver tabla de rutas y métricas
curl ifconfig.me                          # Comprobar IP pública actual
curl ipinfo.io                            # Ver IP, ASN y geolocalización
ping -c 3 8.8.8.8                         # Probar conectividad IP sin DNS
dig @8.8.8.8 google.com                   # Probar resolución DNS
resolvectl status                         # Ver servidores DNS configurados
sudo tcpdump -i tun3 -n                   # Capturar tráfico dentro del túnel
```
