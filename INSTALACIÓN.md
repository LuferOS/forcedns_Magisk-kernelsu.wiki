# 📥 Guía de Instalación

Instalar **FORCE DNS TABLE** es un proceso sencillo, pero requiere precisión. Sigue estos pasos para asegurar que el ruteo de red se aplique correctamente en tu dispositivo.

---

## 🛠️ Requisitos Previos
* **Root:** Magisk (v20.4 o superior) o KernelSU/APatch funcionando.
* **Espacio:** Mínimo 2MB libres en la partición `/data`.
* **Conexión:** Una red Wi-Fi o datos móviles activos para verificar tras el reinicio.

---

## 📲 Paso a Paso

### 1. Descarga el Módulo
Dirígete a la sección de **[Releases](https://github.com/LuferOS/forcedns_Magisk-kernelsu/releases)** y descarga el archivo `.zip` de la versión más reciente. No lo descomprimas.

### 2. Instalación en el Gestor
* **Si usas Magisk:** Abre la app, ve a la pestaña "Módulos", pulsa "Instalar desde el almacenamiento" y selecciona el archivo.
* **Si usas KernelSU/APatch:** Abre la app, ve a "Módulos", pulsa el icono de instalación (`+`) y selecciona el archivo.

### 3. Reinicio Crítico
Una vez finalizada la instalación en la terminal interna, pulsa el botón **Reiniciar**. Las reglas de `iptables` no se activarán hasta que el script `service.sh` se ejecute durante el arranque.

---

## ✅ ¿Cómo saber si funcionó?
No te fíes de tu instinto. Verifica la inyección de red:
1.  Abre una terminal (como Termux).
2.  Escribe `su` y acepta los permisos.
3.  Escribe: `iptables -t nat -L FORCE_DNS_V4 -nv`
4.  Si ves paquetes (`pkts`) contando en la regla de Cloudflare, felicidades: ya eres libre de tu ISP.

---
[⬅️ Volver a Detalles Técnicos](https://github.com/LuferOS/forcedns_Magisk-kernelsu/wiki/Detalles-Tecnicos) | [Solución de Problemas ➡️](https://github.com/LuferOS/forcedns_Magisk-kernelsu/wiki/FAQ)
