# ❓ FAQ y Solución de Problemas

Aquí respondemos las dudas más frecuentes y resolvemos los errores comunes. Si tu problema no está aquí, siéntete libre de abrir un *Issue*.

---

### 1. ¿Por qué el test de DNS me sigue mostrando los servidores de mi ISP?
**Causa más común:** Tienes activado el **DNS Privado** en los ajustes de Android.
* **Solución:** Ve a Ajustes -> Conexión -> Más ajustes de conexión -> DNS Privado y ponlo en **"Desactivado"**.
* **Razón técnica:** El DNS Privado usa DoT (puerto 853), el cual viaja cifrado y esquiva las reglas de iptables del puerto 53.

### 2. ¿Es compatible con VPNs?
Sí, pero con matices. La mayoría de las VPN crean su propio túnel y gestionan su propio DNS. 
* Si la VPN está activa, es probable que use sus propios servidores. 
* Nuestro módulo actúa sobre el tráfico que el sistema intenta sacar por la red física. No hay conflicto de estabilidad, solo de prioridad.

### 3. ¿Puedo usar otros DNS (como AdGuard o Google)?
Este módulo está hardcodeado para **Cloudflare (1.1.1.1)** por su velocidad y privacidad. Si quieres cambiar el servidor, debes editar las variables `DNS1_V4` y `DNS1_V6` en el archivo `service.sh` antes de instalar el módulo.

### 4. ¿Qué pasa si una red Wi-Fi me obliga a iniciar sesión (Portal Cautivo)?
Gracias a nuestra lógica de **Bypass LAN**, el módulo ignora el tráfico dirigido a IPs locales (como `192.168.1.1`). Deberías poder ver la página de inicio de sesión de hoteles o aeropuertos sin problemas. Si falla, intenta entrar directamente a la IP de tu puerta de enlace en el navegador.

---
[⬅️ Volver a la Guía de Instalación](https://github.com/LuferOS/forcedns_Magisk-kernelsu/wiki/Instalacion) | [Inicio 🏠](https://github.com/LuferOS/forcedns_Magisk-kernelsu/wiki/Home)
