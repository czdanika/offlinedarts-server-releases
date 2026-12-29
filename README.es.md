<div align="center">

[English](README.md) · [Magyar](README.md#magyar) · [Deutsch](README.md#deutsch) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Polski](README.pl.md) · [Čeština](README.cs.md) · **Español**

# Offline Darts – Servidor del club

### Juego en línea y torneos en el propio equipo de tu club, incluso sin internet

[![Última versión](https://img.shields.io/github/v/release/czdanika/offlinedarts-server-releases?label=latest&color=2f81f7)](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)
[![Plataformas](https://img.shields.io/badge/platforms-Windows%20%7C%20Mac%20%7C%20Linux%20%7C%20Raspberry%20Pi-22c55e)](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)
[![Idiomas](https://img.shields.io/badge/languages-English%20%7C%20Magyar%20%7C%20Deutsch%20%7C%20Nederlands%20%7C%20Fran%C3%A7ais%20%7C%20Polski%20%7C%20%C4%8Ce%C5%A1tina%20%7C%20Espa%C3%B1ol-f59e0b)](#)
[![Discord](https://img.shields.io/badge/Discord-help%20and%20news-5865F2)](https://offlinedarts.hu/discord)

**[Descargar](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)** · **[Guía de configuración](#guía-de-configuración)** · **[Web](https://offlinedarts.hu/es/)** · **[Discord](https://offlinedarts.hu/discord)**

<img src="img/klubszerver-attekintes.jpg" alt="Club server overview" width="900">

</div>

---

Un servidor de juego gratuito para el programa de puntuación automática **[Offline Darts](https://github.com/czdanika/offlinedarts-releases)**. Tu club lo ejecuta en su propio equipo; las dianas se conectan a él, juegan entre sí y participan en torneos.

## Qué hace

| | |
|---|---|
| <img src="img/klubszerver.jpg" alt="Cuadro del torneo" width="420"> | <h3>Torneos</h3>Eliminación directa, todos contra todos o grupos. Añades a los jugadores y el servidor hace el sorteo, muestra el cuadro y lleva la clasificación. |
| <img src="img/kivetito-agrajz.jpg" alt="Cuadro del torneo en un proyector" width="420"> | <h3>Vista de proyector</h3>Muestra el cuadro, los grupos, los partidos y los premios en una TV o un proyector, con la imagen de fondo de tu club. |
| <img src="img/klubszerver-elo.jpg" alt="Partida en vivo" width="420"> | <h3>Vista en vivo</h3>Sigue desde el panel de administración todas las partidas en curso: puntuación, tiros y legs al momento. |
| <img src="img/klubszerver-meghivo.jpg" alt="Partida privada con invitación por QR" width="420"> | <h3>Partidas privadas e invitaciones</h3>Protege una partida con contraseña e invita a tu rival con un código QR o un enlace. |
| <img src="img/klubszerver-visszavago.jpg" alt="Revancha" width="420"> | <h3>Revancha</h3>Un toque después de la partida y empieza la siguiente; esta vez lanza primero el otro jugador. |
| <img src="img/klubszerver-statisztika.jpg" alt="Estadísticas" width="420"> | <h3>Estadísticas</h3>Cuántas partidas, cuándo, en qué modos y en qué dianas. |
| <img src="img/klubszerver-beallitasok.jpg" alt="Ajustes" width="420"> | <h3>Tú tienes el control</h3>Interruptor principal del juego en línea, límites, modos de juego permitidos, un mensaje para los jugadores, varias cuentas. |

<img src="img/klubszerver-mobil.jpg" alt="The dashboard on a phone" width="220">

**El panel de administración también funciona en el teléfono**, en español, inglés, alemán, francés, neerlandés, polaco, checo y húngaro. La conexión entre las dianas y el servidor está cifrada.

## Descargar

| Plataforma | Archivo |
|---|---|
| **Windows 10 / 11** | `Offline-Darts-Server-Windows-….zip` |
| **Mac – Apple Silicon** (M1 y posteriores) | `Offline-Darts-Server-Mac-….dmg` |
| **Mac – Intel** | `Offline-Darts-Server-Mac-Intel-….dmg` |
| **PC con Linux** (x64) | `Offline-Darts-Server-Linux-x64-….tar.gz` |
| **Raspberry Pi** (64 bits) | `Offline-Darts-Server-Linux-arm64-….tar.gz` |

**[Descarga la última versión](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)**

## Primeros pasos

1. Descarga e inicia el servidor, y crea tu acceso la primera vez que lo abras.
2. El panel de administración muestra la **dirección para las dianas**, por ejemplo `192.168.1.50:8095`.
3. En cada diana, abre **Ajustes → Juego en línea** y añade esa dirección.

Para el juego en línea, cada diana necesita una copia de Offline Darts con licencia.

## Guía de configuración

<details>
<summary><b>Instalación</b></summary>

<h3>Windows</h3><p>Descomprime el archivo e inicia <code>OfflineDartsServer.exe</code>. Si Windows muestra una advertencia: Más información → Ejecutar de todas formas. Cuando el firewall pregunte, permite las redes privadas. El servidor funciona mientras su ventana esté abierta.</p>
<h3>Mac</h3><p>Arrastra Offline Darts Server a Aplicaciones e inícialo. Si macOS lo bloquea: Ajustes del Sistema → Privacidad y seguridad → Abrir igualmente.</p>
<h3>Linux y Raspberry Pi (64 bits)</h3><p>Descomprime la descarga e inicia el servidor desde su carpeta: <code>./offlinedarts-server</code></p><p>Para que se inicie automáticamente con el equipo:</p><pre><code>sudo cp offlinedarts-server /usr/local/bin/
sudo cp offlinedarts-server.service /etc/systemd/system/
sudo systemctl enable --now offlinedarts-server</code></pre>
<h3>Primer inicio de sesión</h3><p>En el equipo del servidor, abre <code>http://127.0.0.1:8095/admin</code> y crea el administrador. Desde otro equipo también necesitas el código de configuración, que el servidor muestra en su consola (como servicio de Linux: <code>journalctl -u offlinedarts-server</code>).</p>
<h3>Actualización</h3><p>El panel de administración te avisa cuando hay una versión nueva. Detén el servidor, sustituye el programa por el del paquete nuevo y vuelve a iniciarlo. Las cuentas, los torneos y los ajustes se conservan.</p>

</details>

<details>
<summary><b>En tu red local (club o casa)</b></summary>

<p>Si las dianas y el servidor están en la misma red, solo necesitas la dirección IP del equipo del servidor. No hace falta internet.</p><ol>
<li><b>Busca la dirección del servidor</b><br>Está en la página Resumen del panel de administración, por ejemplo: <code>192.168.1.50:8095</code></li>
<li><b>Introdúcela en cada diana</b><br>Ajustes → Juego en línea, escríbela en el campo de dirección y pulsa Añadir. Puedes omitir el puerto 8095. Si has puesto otro puerto, añádelo después de dos puntos.</li>
<li><b>Permítelo en el firewall</b><br>En Windows, permite el servidor en redes privadas. En Ubuntu con el firewall activado: <code>sudo ufw allow 8095/tcp</code></li>
<li><b>Mantén fija la dirección IP</b><br>Reserva en el router la dirección del equipo del servidor (reserva DHCP o IP estática). De lo contrario, puede cambiar más adelante y las dianas no encontrarán el servidor.</li></ol>
<p>Para comprobarlo, abre <code>http://192.168.1.50:8095/api/v1/info</code> en el navegador de otro equipo. Si ves texto, se puede acceder al servidor.</p>

</details>

<details>
<summary><b>Por internet: ¿qué opción elegir?</b></summary>

<p>Si los jugadores se conectan desde otras ciudades o redes, hay dos opciones:</p><table>
<thead><tr><th></th><th>Cloudflare Tunnel</th><th>DDNS y redirección de puertos</th></tr></thead><tbody>
<tr><td>¿Qué necesitas?</td><td>un dominio propio y una cuenta gratuita de Cloudflare</td><td>una dirección IP pública y acceso al router</td></tr>
<tr><td>Configuración del router</td><td>no hace falta</td><td>necesaria</td></tr>
<tr><td>Panel de administración cifrado</td><td>sí (https)</td><td>no (http)</td></tr>
<tr><td>Dirección en las dianas</td><td><code>play.myclub.com</code></td><td><code>http://myclub.duckdns.org:8095</code></td></tr></tbody></table>
<p>Si tienes un dominio, recomendamos Cloudflare Tunnel. En ambos casos también se puede acceder al panel de administración desde internet, así que usa una contraseña larga y única.</p>

</details>

<details>
<summary><b>Por internet con Cloudflare Tunnel</b></summary>

<ol>
<li><b>Añade tu dominio a Cloudflare</b><br>Crea una cuenta, añade el dominio y, en tu proveedor de dominio, cambia los servidores de nombres por los que te da Cloudflare.</li>
<li><b>Crea un túnel</b><br>En el panel de Cloudflare: Networking → Tunnels → Create a tunnel. Ponle un nombre, elige el sistema del equipo del servidor y ejecuta en ese equipo el comando que recibes.</li>
<li><b>Conéctalo al servidor</b><br>En la pestaña Routes del túnel: Add route → Published application. Usa un subdominio como <code>play</code> y pon <code>http://localhost:8095</code> en Service URL</li>
<li><b>Introduce la dirección en las dianas</b><br>Ajustes → Juego en línea: <code>play.myclub.com</code>. No hace falta ni el puerto ni <code>http://</code>.</li>
<li><b>Compruébalo</b><br>Con datos móviles, abre <code>https://play.myclub.com/api/v1/info</code></li></ol>
<p>Si también usas el inicio de sesión de Cloudflare Access, aplícalo solo a la ruta <code>/admin</code>. En toda la dirección bloquearía también a las dianas.</p>
<p>Los menús de Cloudflare pueden cambiar. La guía actual: <a href="https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/">documentación de Cloudflare</a>.</p>

</details>

<details>
<summary><b>Por internet con DDNS y redirección de puertos</b></summary>

<ol>
<li><b>Comprueba que tienes una dirección IP pública</b><br>Compara la dirección IP externa (WAN) del router con la que muestra una página de «cuál es mi IP». Si son distintas, tu proveedor te da una dirección compartida (CGNAT) y la redirección de puertos no funcionará. Pide una dirección IP pública o usa Cloudflare Tunnel.</li>
<li><b>Consigue un nombre DDNS</b><br>La dirección IP de tu casa puede cambiar, pero el nombre siempre apunta a la actual. Muchos routers lo admiten (menú DDNS o DNS dinámico), o puedes usar un servicio gratuito como DuckDNS. Tu nombre será parecido a este: <code>myclub.duckdns.org</code></li>
<li><b>Mantén fija la dirección IP local del servidor</b><br>En el router, con una reserva DHCP.</li>
<li><b>Redirige el puerto</b><br>En el menú de redirección de puertos (Port forwarding) del router: puerto externo 8095, TCP → la dirección IP local del equipo del servidor, puerto 8095.</li>
<li><b>Introduce la dirección en las dianas</b><br>Ajustes → Juego en línea: <code>http://myclub.duckdns.org:8095</code>. Aquí hacen falta tanto <code>http://</code> al principio como el puerto al final.</li>
<li><b>Compruébalo</b><br>Con datos móviles, abre <code>http://myclub.duckdns.org:8095/api/v1/info</code></li></ol>
<p>El tráfico entre las dianas y el servidor también va cifrado en este caso, pero el panel de administración no. Inicia sesión en él solo desde la red local.</p>
<p>En las dianas de dentro del club, deja la dirección IP local, porque muchos routers no permiten acceder a la dirección externa desde dentro.</p>

</details>

<details>
<summary><b>Si no funciona</b></summary>

<table><thead><tr><th>Qué ves</th><th>Qué comprobar</th></tr></thead><tbody>
<tr><td>La diana no encuentra el servidor</td><td>¿Está en marcha el servidor, son correctos la dirección y el puerto, y lo permite el firewall?</td></tr>
<tr><td>Ayer funcionaba y hoy no</td><td>Puede que haya cambiado la dirección IP del equipo del servidor. Resérvala en el router.</td></tr>
<tr><td>Funciona por cable, pero no por wifi</td><td>Las redes de invitados suelen aislar los dispositivos entre sí. Conéctate a la misma red.</td></tr>
<tr><td>Funciona en el club, pero no desde fuera</td><td>¿Es pública tu dirección IP y apunta la redirección de puertos al equipo correcto?</td></tr>
<tr><td>El nombre DDNS no conecta</td><td>¿Empieza la dirección por <code>http://</code> y termina en <code>:8095</code>?</td></tr>
<tr><td>«El puerto está en uso»</td><td>Ya hay un servidor en marcha u otro programa usa el puerto. Puedes cambiarlo en Ajustes.</td></tr></tbody></table>

</details>

**¿Sigues sin poder?** Pregunta en [Discord](https://offlinedarts.hu/discord) o escribe a [hello@offlinedarts.hu](mailto:hello@offlinedarts.hu).

