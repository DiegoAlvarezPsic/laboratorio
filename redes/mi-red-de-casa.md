# Mi red de casa
Fecha: 2026-12-22

## 1. ipconfig: mi IP, máscara y puerta de enlace
```

Configuración IP de Windows


Adaptador de Ethernet Ethernet:

   Estado de los medios. . . . . . . . . . . : medios desconectados
   Sufijo DNS específico para la conexión. . : 

Adaptador de Ethernet Ethernet 2:

   Sufijo DNS específico para la conexión. . : 
   Vínculo: dirección IPv6 local. . . : [IPv6 local oculta]%2
   Dirección IPv4. . . . . . . . . . . . . . : 192.168.56.1
   Máscara de subred . . . . . . . . . . . . : 255.255.255.0
   Puerta de enlace predeterminada . . . . . : 

Adaptador de LAN inalámbrica Conexión de área local* 1:

   Estado de los medios. . . . . . . . . . . : medios desconectados
   Sufijo DNS específico para la conexión. . : 

Adaptador de LAN inalámbrica Conexión de área local* 2:

   Estado de los medios. . . . . . . . . . . : medios desconectados
   Sufijo DNS específico para la conexión. . : 

Adaptador de LAN inalámbrica Wi-Fi:

   Sufijo DNS específico para la conexión. . : 
   Dirección IPv6 . . . . . . . . . . : [IPv6 oculta]
   Dirección IPv6 . . . . . . . . . . : [IPv6 oculta]
   Dirección IPv6 temporal. . . . . . : [IPv6 oculta]
   Dirección IPv6 temporal. . . . . . : [IPv6 oculta]
   Vínculo: dirección IPv6 local. . . : [IPv6 local oculta]%17
   Dirección IPv4. . . . . . . . . . . . . . : 192.168.1.49
   Máscara de subred . . . . . . . . . . . . : 255.255.255.0
   Puerta de enlace predeterminada . . . . . : fe80::1%17
                                       192.168.1.1

Adaptador de Ethernet Conexión de red Bluetooth:

   Estado de los medios. . . . . . . . . . . : medios desconectados
   Sufijo DNS específico para la conexión. . : 

```

## 2. ping: ¿hay conexión?
Router
```

Haciendo ping a 192.168.1.1 con 32 bytes de datos:
Respuesta desde 192.168.1.1: bytes=32 tiempo=4ms TTL=64
Respuesta desde 192.168.1.1: bytes=32 tiempo=5ms TTL=64
Respuesta desde 192.168.1.1: bytes=32 tiempo=2ms TTL=64
Respuesta desde 192.168.1.1: bytes=32 tiempo=2ms TTL=64

Estadísticas de ping para 192.168.1.1:
    Paquetes: enviados = 4, recibidos = 4, perdidos = 0
    (0% perdidos),
Tiempos aproximados de ida y vuelta en milisegundos:
    Mínimo = 2ms, Máximo = 5ms, Media = 3ms

```
Internet por IP
```

Haciendo ping a 8.8.8.8 con 32 bytes de datos:
Respuesta desde 8.8.8.8: bytes=32 tiempo=45ms TTL=108
Respuesta desde 8.8.8.8: bytes=32 tiempo=48ms TTL=108
Respuesta desde 8.8.8.8: bytes=32 tiempo=44ms TTL=108
Respuesta desde 8.8.8.8: bytes=32 tiempo=46ms TTL=108

Estadísticas de ping para 8.8.8.8:
    Paquetes: enviados = 4, recibidos = 4, perdidos = 0
    (0% perdidos),
Tiempos aproximados de ida y vuelta en milisegundos:
    Mínimo = 44ms, Máximo = 48ms, Media = 45ms

```
Internet por nombre
```

Haciendo ping a google.com [142.250.177.14] con 32 bytes de datos:
Respuesta desde 142.250.177.14: bytes=32 tiempo=23ms TTL=114
Respuesta desde 142.250.177.14: bytes=32 tiempo=25ms TTL=114
Respuesta desde 142.250.177.14: bytes=32 tiempo=24ms TTL=114
Respuesta desde 142.250.177.14: bytes=32 tiempo=25ms TTL=114

Estadísticas de ping para 142.250.177.14:
    Paquetes: enviados = 4, recibidos = 4, perdidos = 0
    (0% perdidos),
Tiempos aproximados de ida y vuelta en milisegundos:
    Mínimo = 23ms, Máximo = 25ms, Media = 24ms

```

## 3. tracert: saltos hasta google.com
```

Traza a la dirección google.com [142.250.177.14]
sobre un máximo de 15 saltos:

  1     4 ms     2 ms     2 ms  192.168.1.1 
  2     6 ms     4 ms     5 ms  [IP oculta] 
  3     *        8 ms     4 ms  [IP oculta] 
  4     7 ms     4 ms     4 ms  [IP oculta] 
  5    14 ms    12 ms    12 ms  74.125.48.208 
  6    25 ms    23 ms    22 ms  142.250.177.14 

Traza completa.

```

## 4. nslookup: traducción de nombre a IP
```
Servidor:  UnKnown
Address:  fe80::1

Respuesta no autoritativa:
Nombre:  google.com
Addresses:  2607:f8b0:4012:821::200e
	  142.250.177.14


```

## Cómo diagnosticar
- Falla el router: problema local (Wi-Fi, cable o router).
- Responde el router, pero no 8.8.8.8: probable falla del router o proveedor.
- Responde 8.8.8.8, pero no google.com: probable falla de DNS.

## Qué aprendí
- Mi laptop es 192.168.1.49 y mi router es 192.168.1.1. Con la máscara 255.255.255.0, ambos están en la red 192.168.1.0/24.
- La IP 192.168.56.1 no es de mi Wi-Fi. Corresponde al rango que VirtualBox usa por defecto para su red virtual.
- No perdí paquetes. El router respondió en 3 ms, google.com en 24 ms y 8.8.8.8 en 45 ms.
- Llegué a Google en 6 saltos. El asterisco del salto 3 no fue una falla, porque la ruta continuó.
- Mi router (fe80::1) también atiende mis consultas DNS. "UnKnown" solo indica que no encontró un nombre para esa IP.
- "Respuesta no autoritativa" significa que respondió un servidor intermediario, no el dueño del dominio.
- Antes de publicar un diagnóstico debo ocultar los datos que revelan información de mi red.
