# 💬 Mensajero LAN

![Versión 0.9 Beta](https://img.shields.io/badge/Versi%C3%B3n-0.9_Beta-38BDF8?style=flat-square)
![.NET 8.0](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square&logo=.net&logoColor=white)
![Windows 10/11](https://img.shields.io/badge/Plataforma-Windows_10_%2F_11-0078D4?style=flat-square&logo=windows&logoColor=white)
![Seguridad E2EE](https://img.shields.io/badge/Seguridad-E2EE_%2B_AES--256--GCM-red?style=flat-square)
![Licencia Freeware](https://img.shields.io/badge/Licencia-Freeware-brightgreen?style=flat-square)
![Diseñado con IA](https://img.shields.io/badge/Dise%C3%B1ado_con-Asistente_de_IA-8A2BE2?style=flat-square)

**Mensajero LAN** es una aplicación de mensajería instantánea para **red local (LAN)** que funciona **100% sin Internet y sin servidores centrales** (*Serverless P2P*). Ideal para oficinas, laboratorios, clínicas, colegios y redes aisladas que requieren comunicación rápida y privada.

![Captura de Mensajero LAN](img/gui.png)

<p align="center">
  <a href="https://github.com/RuHorRu/MensajeroLAN/releases/latest"><b>⬇️ Descargar la última versión</b></a>
</p>

---

## 📑 Contenido

- [¿Qué incluye?](#-qué-incluye)
- [Descarga e instalación](#-descarga-e-instalación)
- [Puertos, atajos y datos locales](#️-puertos-atajos-y-datos-locales)
- [Solución de problemas](#-solución-de-problemas)
- [Seguridad: cómo funciona](#-seguridad-cómo-funciona)
- [Desarrollo con IA](#-desarrollo-con-ia)
- [Licencia](#-licencia)
- [Autor y comunidad](#-autor-y-comunidad--ruhor-ru)

---

## ✨ ¿Qué incluye?

### 🔍 Conexión Automática en Red Local
- **Autodescubrimiento P2P**: Detecta automáticamente a los usuarios conectados en la misma red local (UDP Broadcast).
- **Conexión por IP manual**: Permite agregar contactos por su dirección IP si están en otra subred o VLAN.
- **Estados de presencia**: En línea, Ausente (automático por inactividad) y Ocupado (No molestar).

### 💬 Chat Completo y Grupos
- **Chats 1 a 1**, **Canal General (`🌐`)** para toda la red y **Grupos personalizados (`👥`)**.
- **Administración de grupos (`👑`)**: El creador puede renombrar el grupo, agregar o expulsar miembros y eliminar el grupo.
- **Funciones modernas de chat**:
  - Reacciones con emojis (`👍 ❤️ 😂 😮 🙏 ✅`), respuestas citadas y reenvío.
  - Edición y eliminación de mensajes para todos.
  - Mensajes fijados (`📌`), encuestas rápidas en vivo (`📊`) y zumbidos (`🔔`).
  - Indicador *"Escribiendo..."* y doble check de lectura (`✓✓`).
  - **Cola Offline**: Si un contacto está desconectado, los mensajes quedan pendientes y se envían solos apenas se conecte.

### 📂 Archivos, Imágenes y Notas de Voz
- **Envío de archivos y carpetas** de hasta **50 MB** (las carpetas se comprimen en `.zip` automáticamente).
- **Vista previa de imágenes y GIFs** estilo WhatsApp con visor ampliado.
- **Pegado directo (`Ctrl + V`)** de capturas o archivos desde el portapapeles.
- **Captura de pantalla integrada (`✂️`)** y **notas de voz (`🎤`)** listas para enviar con un clic.

### 🔒 Seguridad, Respaldo y Recuperación
- **Cifrado de Extremo a Extremo (E2EE)**: Conversaciones protegidas con llaves ECDH P-256 + AES-256-GCM y firmas digitales ECDSA.
- **Clave de Red Corporativa (opcional)**: Permite aislar departamentos o equipos dentro de una misma red física usando una contraseña compartida.
- **Bloqueo con PIN local y Código de Recuperación (`🔑`)**:
  - Protege la aplicación con un PIN o contraseña local.
  - Al crear tu PIN (o desde `⚙ Configuración → 🔒 Seguridad`), se genera un **Código de Recuperación único (`MLAN-XXXX-XXXX-XXXX`)** para restablecer el acceso si olvidas tu clave.
- **Respaldo Portátil (`.zip`)**:
  - Desde `⚙ Configuración → 💾 Respaldo`, exporta e importa todos tus chats, contactos, grupos y archivos multimedia en un único archivo `.zip` cifrado, ideal antes de formatear o cambiar de PC.
- **Exportación de historial**: Guarda conversaciones en `.txt` o `.html` con huella de verificación **SHA-256**.

---

## 🚀 Descarga e instalación

**Requisitos:** Windows 10/11 (64 bits). Es portable: no requiere instalación ni servidores.

1. [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).
2. Ve a la sección [**Releases**](https://github.com/RuHorRu/MensajeroLAN/releases/latest) y descarga `MensajeroLAN.UI.exe` (o el `.zip`, si lo descomprimes primero).
3. Copia el ejecutable a **cada PC** de la red donde quieras usar el chat y ábrelo.
4. Si aparece el **Firewall de Windows**, permite el acceso en **redes privadas**.
5. Si aparece **SmartScreen**, pulsa **Más información → Ejecutar de todas formas** (la aplicación no está firmada con un certificado de pago).
6. Elige tu nombre de usuario y, si quieres, crea un PIN.

### ✅ Verifica la integridad del archivo (opcional)
Cada release incluye el hash **SHA-256** del ejecutable. Para comprobarlo en PowerShell:

```powershell
Get-FileHash .\MensajeroLAN.UI.exe -Algorithm SHA256
```

El resultado debe coincidir con el publicado en las notas de la versión.

---

## ⚙️ Puertos, Atajos y Datos Locales

### Puertos de Red (Firewall)
Asegúrate de permitir la aplicación en el Firewall de Windows para redes privadas:
- **UDP `45454`**: Descubrimiento automático de usuarios en la red.
- **TCP `45455`**: Envío directo de mensajes, estados y archivos (con cambio automático de puerto si está ocupado).

### Atajos de Teclado
| Atajo | Acción |
| :---: | :--- |
| `Enter` | Enviar mensaje |
| `Shift + Enter` | Insertar salto de línea |
| `Ctrl + V` | Pegar imagen o archivo del portapapeles |
| `Esc` | Cerrar ventana modal o salir del chat activo |

### ¿Dónde se guardan los datos o cómo reiniciar de cero?
Todos los datos locales se almacenan cifrados en:
```text
%AppData%\MensajeroLAN
```
*(Puedes abrirlo presionando `Win + R` y escribiendo `%AppData%\MensajeroLAN`).*  
Si deseas **reiniciar la aplicación de fábrica**, cierra Mensajero LAN y elimina esa carpeta.

---

## 🛠️ Solución de problemas

| Problema | Posible solución |
| :--- | :--- |
| **No aparecen otros usuarios** | Verifica que ambos equipos estén en la misma red y que el Firewall permita la app en redes privadas. Revisa que la red de Windows esté marcada como **Privada**. |
| **Wi‑Fi que aísla a los clientes** | Algunos routers o redes de invitados bloquean la comunicación entre equipos. Desactiva el *aislamiento de clientes* o usa la **conexión por IP manual**. |
| **Equipos en otra subred o VLAN** | El descubrimiento por broadcast no cruza subredes. Agrega al contacto por su **dirección IP**. |
| **Un contacto no recibe mis mensajes** | Si está desconectado, el mensaje queda en cola y se enviará cuando vuelva a conectarse. |
| **Olvidé mi PIN** | Usa tu **Código de Recuperación** (`MLAN-XXXX-XXXX-XXXX`). Guárdalo en un lugar seguro. |
| **Cambio de PC o formateo** | Antes de formatear, exporta un **Respaldo** desde `⚙ Configuración → 💾 Respaldo` e impórtalo en el equipo nuevo. |

---

## 🔐 Seguridad: cómo funciona

- Cada usuario genera sus propias llaves **ECDH P-256**; las llaves de sesión se derivan entre los dos extremos y los mensajes se cifran con **AES-256-GCM**.
- Los mensajes llevan **firma digital ECDSA** para verificar su origen.
- Los datos locales (chats, contactos y archivos) se guardan **cifrados** en tu equipo.
- No existe ningún servidor central: la información viaja **directamente entre los equipos de tu red local**.
- La **Clave de Red Corporativa** opcional permite separar grupos de equipos dentro de la misma red física.

> ⚠️ **Importante:** si pierdes tu PIN **y** tu Código de Recuperación, no hay forma de recuperar los datos cifrados.

---

## 🤖 Desarrollo con IA

Mensajero LAN fue **diseñado y desarrollado con la ayuda de un asistente de programación con inteligencia artificial**, bajo la dirección, las pruebas y la publicación de su autor. Es una aplicación en **versión Beta**: si encuentras errores o tienes ideas, compártelos en [Issues](https://github.com/RuHorRu/MensajeroLAN/issues) o en la comunidad de Telegram.

---

## 📄 Licencia

Mensajero LAN es **software gratuito (freeware)**. Puedes usarlo sin costo, pero **no se permite modificarlo, descompilarlo, venderlo ni redistribuirlo** sin autorización del autor. Consulta el archivo [`LICENSE.txt`](LICENSE.txt) para los términos completos.

El software se entrega **"tal cual"**, sin garantía de ningún tipo.

---

## 👨‍💻 Autor y Comunidad — RuHor Ru

| Plataforma | Enlace |
| :--- | :--- |
| **▶️ YouTube** | [@RuHor](https://www.youtube.com/@RuHor) |
| **🐙 GitHub** | [github.com/RuHorRu](https://github.com/RuHorRu/) |
| **✈️ Telegram** | [Comunidad y Actualizaciones](https://t.me/+XOG9my4p_FU5MTQx) |
| **📘 Facebook** | [Página Oficial RuHor](https://www.facebook.com/profile.php?id=61593863458189) |
| **📱 WhatsApp** | [+593 99 980 6462](https://wa.me/593999806462) |
| **💙 PayPal** | [Apoyar el proyecto (Donaciones)](https://www.paypal.com/paypalme/JorgeTene) |

---
*Mensajero LAN v0.9 Beta • Desarrollado en C# y .NET 8 por **RuHor Ru**, con la ayuda de un asistente de programación con IA.*
