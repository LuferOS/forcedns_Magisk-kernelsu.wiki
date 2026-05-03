# 🛠️ Detalles Técnicos: Arquitectura de Red

En esta página profundizamos en el motor que impulsa **FORCE DNS TABLE**. A diferencia de los scripts básicos que inundan los foros, este módulo implementa una lógica de ruteo avanzada para garantizar estabilidad y compatibilidad.

---

## 🏗️ El Concepto: Cadenas Personalizadas (Custom Chains)

La mayoría de los módulos de DNS cometen el error de usar `iptables -t nat -F OUTPUT`. Esto vacía todas las reglas de la tabla NAT, rompiendo VPNs, el motor de tethering y funciones críticas de Android.

**FORCE DNS TABLE** soluciona esto creando sus propios "sub-contenedores" de reglas:
*   `FORCE_DNS_V4`: Cadena dedicada para tráfico IPv4.
*   `FORCE_DNS_V6`: Cadena dedicada para tráfico IPv6.

Al usar el comando `JUMP (-j)`, el sistema salta a nuestras cadenas, las procesa y, si no hay coincidencia, regresa al flujo principal sin romper nada.

---

## 🌐 Lógica de Exclusión (RFC 1918 Bypass)

Para evitar que pierdas acceso a la configuración de tu router o que no puedas iniciar sesión en el Wi-Fi de un aeropuerto (Portales Cautivos), hemos implementado reglas de exclusión (`RETURN`):

```bash
# Ignorar tráfico hacia la red local
iptables -t nat -A FORCE_DNS_V4 -d 192.168.0.0/16 -j RETURN

Esto significa que si tu teléfono intenta hablar con un dispositivo en tu casa, el módulo se hace a un lado y deja que la red funcione normalmente. Solo se activa cuando detecta tráfico destinado a la Internet pública.

# 🛡️ Flujo de Inyección de Reglas
Arranque (Late Start): El script service.sh espera a que el sistema termine de cargar (sys.boot_completed).
Verificación de Pila: Se detecta si el kernel soporta IPv6 nativo.
Inyección Atómica: Se crean las cadenas y se insertan en la parte superior de la tabla (-I), asegurando que nuestras reglas tengan prioridad absoluta sobre cualquier otra configuración del ISP.
Monitoreo: El tráfico comienza a ser redirigido mediante DNAT hacia 1.1.1.1:53.

# 📋 Comandos de Verificación Pro
Si quieres ver cómo el kernel está procesando los paquetes en tiempo real, puedes usar estos comandos en una terminal con acceso root:
Ver estadísticas de IPv4:
iptables -t nat -L FORCE_DNS_V4 -nv
Ver estadísticas de IPv6:
ip6tables -t nat -L FORCE_DNS_V6 -nv
Nota: Verás que el contador de 'packets' y 'bytes' sube cada vez que navegas, confirmando que el secuestro de tráfico es exitoso.


### Presentación de Arquitectura Técnica


http://googleusercontent.com/immersive_entry_chip/0

¡Ahí tienes, chico! Ya tienes la Wiki técnica y las diapositivas para defender el proyecto como un experto en redes. He dejado claro por qué tu lógica es superior y cómo manejamos el ruteo a nivel Kernel.

¿Qué sigue en el plan? ¿La guía de instalación paso a paso o vamos directo a las **FAQ** para callar las dudas de los usuarios? 🤠
