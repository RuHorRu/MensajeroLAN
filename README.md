# 💬 Mensajero LAN

![Versión 0.9 Beta](https://img.shields.io/badge/Versi%C3%B3n-0.9_Beta-38BDF8?style=flat-square)
![.NET 8.0](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square&logo=.net&logoColor=white)
![Windows 10/11](https://img.shields.io/badge/Plataforma-Windows_10_%2F_11-0078D4?style=flat-square&logo=windows&logoColor=white)
![Seguridad E2EE](https://img.shields.io/badge/Seguridad-E2EE_%2B_AES--256--GCM-red?style=flat-square)

**Mensajero LAN** es una aplicación de mensajería instantánea para **red local (LAN)** que funciona **100% sin Internet y sin servidores centrales** (*Serverless P2P*). Ideal para oficinas, laboratorios, clínicas, colegios y redes aisladas que requieren comunicación rápida y privada.

![Descripción de la imagen](img/gui.png)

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

## 🚀 Cómo empezar

**Requisitos:** Windows 10/11 y [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

### Opción 1: Usar el ejecutable portable
Si descargaste la versión lista para usar (`publish/MensajeroLAN.UI.exe`), solo ejecútala en cada PC de la red local. No requiere instalación ni servidores.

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
*Mensajero LAN v0.9 Beta • Desarrollado en C# y .NET 8 por **RuHor Ru**.*
