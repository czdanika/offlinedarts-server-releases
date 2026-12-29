<div align="center">

# Offline Darts – Club Server

### Online play and tournaments on your club's own machine, even without internet

[![Latest release](https://img.shields.io/github/v/release/czdanika/offlinedarts-server-releases?label=latest&color=2f81f7)](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Mac%20%7C%20Linux%20%7C%20Raspberry%20Pi-22c55e)](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)
[![Languages](https://img.shields.io/badge/languages-English%20%7C%20Magyar%20%7C%20Deutsch%20%7C%20Nederlands%20%7C%20Fran%C3%A7ais%20%7C%20Polski%20%7C%20%C4%8Ce%C5%A1tina%20%7C%20Espa%C3%B1ol-f59e0b)](#)
[![Discord](https://img.shields.io/badge/Discord-help%20and%20news-5865F2)](https://offlinedarts.hu/discord)

**[Download](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)** · **[Setup guide](#setup-guide)** · **[Magyar](#magyar)** · **[Deutsch](#deutsch)** · **[Nederlands](README.nl.md)** · **[Français](README.fr.md)** · **[Polski](README.pl.md)** · **[Čeština](README.cs.md)** · **[Español](README.es.md)** · **[Website](https://offlinedarts.hu/en/)** · **[Discord](https://offlinedarts.hu/discord)**

<img src="img/klubszerver-attekintes.jpg" alt="Club server overview" width="900">

</div>

---

A free game server for the **[Offline Darts](https://github.com/czdanika/offlinedarts-releases)** automatic scoring app. Your club runs it on its own machine; the boards connect to it, play each other, and take part in tournaments.

## What it does

| | |
|---|---|
| <img src="img/klubszerver.jpg" alt="Tournament bracket" width="420"> | <h3>Tournaments</h3>Single elimination, round robin or groups. Add the players, and the server makes the draw, shows the bracket and keeps the standings. |
| <img src="img/kivetito-agrajz.jpg" alt="Tournament bracket on a projector" width="420"> | <h3>Projector view</h3>Show the bracket, groups, matches and awards on a TV or projector, with your club's own background picture. |
| <img src="img/klubszerver-elo.jpg" alt="Live match" width="420"> | <h3>Live view</h3>Follow every running match from the dashboard: scores, throws and legs as they happen. |
| <img src="img/klubszerver-meghivo.jpg" alt="Private game with a QR invite" width="420"> | <h3>Private games and invites</h3>Protect a game with a password, and invite your opponent with a QR code or a link. |
| <img src="img/klubszerver-visszavago.jpg" alt="Rematch" width="420"> | <h3>Rematch</h3>One tap after the match and the next one starts, with the other player throwing first. |
| <img src="img/klubszerver-statisztika.jpg" alt="Statistics" width="420"> | <h3>Statistics</h3>How many games, when, which modes, on which boards. |
| <img src="img/klubszerver-beallitasok.jpg" alt="Settings" width="420"> | <h3>You are in control</h3>Main switch for online play, limits, allowed game modes, a message to the players, several accounts. |

<img src="img/klubszerver-mobil.jpg" alt="The dashboard on a phone" width="220">

**The dashboard also works on your phone**, in English, German, Dutch, French, Polish, Czech, Spanish and Hungarian. The connection between the boards and the server is encrypted.

## Download

| Platform | File |
|---|---|
| **Windows 10 / 11** | `Offline-Darts-Server-Windows-….zip` |
| **Mac – Apple Silicon** (M1 and newer) | `Offline-Darts-Server-Mac-….dmg` |
| **Mac – Intel** | `Offline-Darts-Server-Mac-Intel-….dmg` |
| **Linux PC** (x64) | `Offline-Darts-Server-Linux-x64-….tar.gz` |
| **Raspberry Pi** (64-bit) | `Offline-Darts-Server-Linux-arm64-….tar.gz` |

**[Get the latest release](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)**

## Getting started

1. Download and start the server, then create your login on first launch.
2. The dashboard shows the **address for the boards**, for example `192.168.1.50:8095`.
3. On each board, open **Settings → Online play** and add that address.

Online play needs a licensed copy of Offline Darts on each board.

## Setup guide

<details>
<summary><b>Installation</b></summary>

<h3>Windows</h3><p>Unzip the file and start <code>OfflineDartsServer.exe</code>. If Windows shows a warning: More info → Run anyway. When the firewall asks, allow private networks. The server runs as long as its window is open.</p>
<h3>Mac</h3><p>Drag Offline Darts Server into Applications and start it. If macOS blocks it: System Settings → Privacy & Security → Open Anyway.</p>
<h3>Linux and Raspberry Pi (64-bit)</h3><p>Unpack the download and start it from its folder: <code>./offlinedarts-server</code></p><p>To start it automatically with the computer:</p><pre><code>sudo cp offlinedarts-server /usr/local/bin/
sudo cp offlinedarts-server.service /etc/systemd/system/
sudo systemctl enable --now offlinedarts-server</code></pre>
<h3>First login</h3><p>On the server computer, open <code>http://127.0.0.1:8095/admin</code> and create the administrator. From another computer you also need the setup code, which the server prints to its console (as a Linux service: <code>journalctl -u offlinedarts-server</code>).</p>
<h3>Updating</h3><p>The dashboard tells you when a new version is out. Stop the server, replace the program with the new package and start it again. Accounts, tournaments and settings are kept.</p>

</details>

<details>
<summary><b>On your local network (club or home)</b></summary>

<p>If the boards and the server are on the same network, all you need is the server computer's IP address. No internet required.</p><ol>
<li><b>Find the server address</b><br>It is on the Overview page of the dashboard, for example: <code>192.168.1.50:8095</code></li>
<li><b>Enter it on every board</b><br>Settings → Online play, type it into the address field, then Add. You can leave out port 8095. If you set a different port, add it after a colon.</li>
<li><b>Allow it through the firewall</b><br>On Windows, allow the server on private networks. On Ubuntu with the firewall enabled: <code>sudo ufw allow 8095/tcp</code></li>
<li><b>Keep the IP address fixed</b><br>Reserve the address for the server computer in your router (DHCP reservation or static IP). Otherwise it may change later and the boards won't find the server.</li></ol>
<p>To check, open <code>http://192.168.1.50:8095/api/v1/info</code> in a browser on another computer. If you see text, the server is reachable.</p>

</details>

<details>
<summary><b>Over the internet: which way to choose?</b></summary>

<p>If players join from other towns or networks, there are two ways:</p><table>
<thead><tr><th></th><th>Cloudflare Tunnel</th><th>DDNS and port forwarding</th></tr></thead><tbody>
<tr><td>What do you need?</td><td>your own domain and a free Cloudflare account</td><td>a public IP address and access to the router</td></tr>
<tr><td>Router setup</td><td>not needed</td><td>needed</td></tr>
<tr><td>Encrypted dashboard</td><td>yes (https)</td><td>no (http)</td></tr>
<tr><td>Address on the boards</td><td><code>play.myclub.com</code></td><td><code>http://myclub.duckdns.org:8095</code></td></tr></tbody></table>
<p>If you have a domain, we recommend Cloudflare Tunnel. Either way the dashboard can also be reached from the internet, so use a long, unique password.</p>

</details>

<details>
<summary><b>Over the internet with Cloudflare Tunnel</b></summary>

<ol>
<li><b>Add your domain to Cloudflare</b><br>Create an account, add the domain, and change the name servers at your domain provider to the ones Cloudflare gives you.</li>
<li><b>Create a tunnel</b><br>In the Cloudflare dashboard: Networking → Tunnels → Create a tunnel. Name it, choose the server computer's system, and run the command you get on the server computer.</li>
<li><b>Connect it to the server</b><br>On the tunnel's Routes tab: Add route → Published application. Use a subdomain such as <code>play</code>, and set the Service URL to <code>http://localhost:8095</code></li>
<li><b>Enter the address on the boards</b><br>Settings → Online play: <code>play.myclub.com</code>. No port and no <code>http://</code> needed.</li>
<li><b>Check it</b><br>Using mobile data, open <code>https://play.myclub.com/api/v1/info</code></li></ol>
<p>If you also use a Cloudflare Access login, apply it to the <code>/admin</code> path only. On the whole address it would lock out the boards too.</p>
<p>Cloudflare's menus may change. The current guide: <a href="https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/">Cloudflare documentation</a>.</p>

</details>

<details>
<summary><b>Over the internet with DDNS and port forwarding</b></summary>

<ol>
<li><b>Check that you have a public IP address</b><br>Compare your router's external (WAN) IP address with the one a “what is my IP” page shows. If they differ, your provider gives you a shared address (CGNAT) and port forwarding won't work. Ask for a public IP address or use Cloudflare Tunnel.</li>
<li><b>Get a DDNS name</b><br>Your home IP address can change, but the name always points to the current one. Many routers support this (DDNS or Dynamic DNS menu), or you can use a free service such as DuckDNS. Your name will look like this: <code>myclub.duckdns.org</code></li>
<li><b>Keep the server's local IP address fixed</b><br>In the router, with a DHCP reservation.</li>
<li><b>Forward the port</b><br>In the router's Port forwarding menu: external port 8095, TCP → the server computer's local IP address, port 8095.</li>
<li><b>Enter the address on the boards</b><br>Settings → Online play: <code>http://myclub.duckdns.org:8095</code>. Here you need both <code>http://</code> at the start and the port at the end.</li>
<li><b>Check it</b><br>Using mobile data, open <code>http://myclub.duckdns.org:8095/api/v1/info</code></li></ol>
<p>Traffic between the boards and the server is still encrypted, but the dashboard is not. Log in to the dashboard from the local network only.</p>
<p>Keep the local IP address on the boards inside the club, because many routers don't let you reach the external address from inside.</p>

</details>

<details>
<summary><b>If it doesn't work</b></summary>

<table><thead><tr><th>What you see</th><th>What to check</th></tr></thead><tbody>
<tr><td>The board can't find the server</td><td>Is the server running, are the address and port right, and does the firewall allow it?</td></tr>
<tr><td>It worked yesterday but not today</td><td>The server computer's IP address may have changed. Reserve it in the router.</td></tr>
<tr><td>Works by cable but not on wifi</td><td>Guest networks usually keep devices apart. Join the same network.</td></tr>
<tr><td>Works in the club but not from outside</td><td>Is your IP address public, and does the port forwarding point to the right computer?</td></tr>
<tr><td>The DDNS name doesn't connect</td><td>Does the address start with <code>http://</code> and end with <code>:8095</code>?</td></tr>
<tr><td>“The port is in use”</td><td>A server is already running, or another program uses the port. You can change it in Settings.</td></tr></tbody></table>

</details>

**Still stuck?** Ask on [Discord](https://offlinedarts.hu/discord) or write to [hello@offlinedarts.hu](mailto:hello@offlinedarts.hu).

---

## Magyar

**Ingyenes játékszerver kluboknak: online játék a táblák között és tornák, a klub saját gépén, akár internet nélkül.**

1. Töltsd le és indítsd el a szervert, az első indításkor hozz létre egy belépést.
2. A kezelőfelület kiírja a **címet a tábláknak**, például `192.168.1.50:8095`.
3. Minden táblán: **Beállítások → Online játék**, és add hozzá ezt a címet.

Az online játékhoz a táblákon licencelt Offline Darts kell. **[Letöltés](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)** · **[Weboldal](https://offlinedarts.hu)** · **[Discord](https://offlinedarts.hu/discord)**

### Telepítés és elérés lépésről lépésre

<details>
<summary><b>Telepítés</b></summary>

<h3>Windows</h3><p>Csomagold ki a ZIP-et, és indítsd el az <code>OfflineDartsServer.exe</code> fájlt. Ha a Windows figyelmeztet: További információ → Futtatás mindenképpen. A tűzfal kérdésénél engedélyezd a magánhálózatot. A szerver addig fut, amíg az ablaka nyitva van.</p>
<h3>Mac</h3><p>Húzd az Offline Darts Server ikont az Alkalmazások mappába, és indítsd el. Ha a macOS nem engedi: Rendszerbeállítások → Adatvédelem és biztonság → Megnyitás mindenképp.</p>
<h3>Linux és Raspberry Pi (64 bites)</h3><p>Csomagold ki a letöltött fájlt, és a mappájában indítsd el: <code>./offlinedarts-server</code></p><p>Ha azt szeretnéd, hogy a géppel együtt magától induljon:</p><pre><code>sudo cp offlinedarts-server /usr/local/bin/
sudo cp offlinedarts-server.service /etc/systemd/system/
sudo systemctl enable --now offlinedarts-server</code></pre>
<h3>Az első belépés</h3><p>Nyisd meg a szervergépen: <code>http://127.0.0.1:8095/admin</code>, és hozd létre a rendszergazdát. Másik gépről beállítókód is kell, ezt a szerver a konzolra írja (Linux-szolgáltatásnál: <code>journalctl -u offlinedarts-server</code>).</p>
<h3>Frissítés</h3><p>A kezelőfelület szól, ha van új verzió. Állítsd le a szervert, cseréld le a programot az új csomagra, és indítsd el. A fiókok, a tornák és a beállítások megmaradnak.</p>

</details>

<details>
<summary><b>Helyi hálózaton (klubban, otthon)</b></summary>

<p>Ha a táblák és a szerver ugyanazon a hálózaton vannak, elég a szervergép IP-címe. Internet nem kell hozzá.</p><ol>
<li><b>Nézd meg a szerver címét</b><br>A kezelőfelület Áttekintés oldalán látod, például: <code>192.168.1.50:8095</code></li>
<li><b>Írd be minden táblán</b><br>Beállítások → Online játék, a cím mezőbe, majd Hozzáadás. A 8095-ös portot nem kell kiírni. Ha másikat állítottál be, írd a cím mögé kettősponttal.</li>
<li><b>Engedd át a tűzfalon</b><br>Windowson engedélyezd a szervert magánhálózaton. Ubuntun, ha be van kapcsolva a tűzfal: <code>sudo ufw allow 8095/tcp</code></li>
<li><b>Rögzítsd az IP-címet</b><br>A routerben foglald le a címet a szervergépnek (DHCP-foglalás vagy fix IP), különben később megváltozhat, és a táblák nem találják a szervert.</li></ol>
<p>Ellenőrzés egy másik gép böngészőjéből: <code>http://192.168.1.50:8095/api/v1/info</code>. Ha szöveget kapsz, a szerver elérhető.</p>

</details>

<details>
<summary><b>Internetről: melyiket válaszd?</b></summary>

<p>Ha más városból, más hálózatról is csatlakoznának, két út van:</p><table>
<thead><tr><th></th><th>Cloudflare Tunnel</th><th>DDNS és portátirányítás</th></tr></thead><tbody>
<tr><td>Mi kell hozzá?</td><td>saját domain és ingyenes Cloudflare-fiók</td><td>nyilvános IP-cím és hozzáférés a routerhez</td></tr>
<tr><td>Router beállítása</td><td>nem kell</td><td>kell</td></tr>
<tr><td>Titkosított kezelőfelület</td><td>igen (https)</td><td>nem (http)</td></tr>
<tr><td>Cím a táblákon</td><td><code>play.klubom.hu</code></td><td><code>http://klubom.duckdns.org:8095</code></td></tr></tbody></table>
<p>Ha van domained, a Cloudflare Tunnelt ajánljuk. Mindkét esetben a kezelőfelület is elérhető lesz az internetről, ezért adj meg hosszú, egyedi jelszót.</p>

</details>

<details>
<summary><b>Internetről, Cloudflare Tunnellel</b></summary>

<ol>
<li><b>Tedd a domainedet a Cloudflare-re</b><br>Hozz létre fiókot, add hozzá a domaint, és a domain szolgáltatójánál állítsd át a névszervereket a Cloudflare által megadottakra.</li>
<li><b>Hozz létre egy alagutat</b><br>A Cloudflare felületén: Networking → Tunnels → Create a tunnel. Adj neki nevet, válaszd ki a szervergép rendszerét, és a kapott parancsot futtasd le a szervergépen.</li>
<li><b>Kösd össze a szerverrel</b><br>Az alagút Routes lapján: Add route → Published application. Aldomain például <code>play</code>, a Service URL pedig <code>http://localhost:8095</code></li>
<li><b>Írd be a címet a táblákon</b><br>Beállítások → Online játék: <code>play.klubom.hu</code>. Port és <code>http://</code> nem kell elé.</li>
<li><b>Ellenőrizd</b><br>Nyisd meg mobilnetről: <code>https://play.klubom.hu/api/v1/info</code></li></ol>
<p>Ha Cloudflare Access belépést is használsz, csak az <code>/admin</code> útvonalra tedd. A teljes címre téve a táblák sem tudnának csatlakozni.</p>
<p>A Cloudflare menüi változhatnak, a friss leírás: <a href="https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/">Cloudflare-dokumentáció</a> (angolul).</p>

</details>

<details>
<summary><b>Internetről, DDNS-sel és portátirányítással</b></summary>

<ol>
<li><b>Nézd meg, van-e nyilvános IP-címed</b><br>Hasonlítsd össze a router külső (WAN) IP-címét azzal, amit egy „mi az IP-címem” oldal mutat. Ha nem egyezik, a szolgáltatód megosztott címet ad (CGNAT), és a portátirányítás nem fog működni. Kérj nyilvános IP-címet, vagy használd a Cloudflare Tunnelt.</li>
<li><b>Kérj DDNS-nevet</b><br>Az otthoni IP-cím változhat, a név viszont mindig a friss címre mutat. Sok router tudja ezt (DDNS vagy Dinamikus DNS menü), vagy használhatsz ingyenes szolgáltatást, például a DuckDNS-t. A neved ilyen lesz: <code>klubom.duckdns.org</code></li>
<li><b>Rögzítsd a szerver helyi IP-címét</b><br>A routerben, DHCP-foglalással.</li>
<li><b>Irányítsd át a portot</b><br>A router Portátirányítás (Port forwarding) menüjében: külső port 8095, TCP → a szervergép helyi IP-címe, 8095-ös port.</li>
<li><b>Írd be a címet a táblákon</b><br>Beállítások → Online játék: <code>http://klubom.duckdns.org:8095</code>. Itt az elején a <code>http://</code> és a végén a port is kell.</li>
<li><b>Ellenőrizd</b><br>Mobilnetről nyisd meg: <code>http://klubom.duckdns.org:8095/api/v1/info</code></li></ol>
<p>A táblák és a szerver közti forgalom így is titkosított, a kezelőfelület viszont nem. Ezért a kezelőfelületre a helyi hálózatról lépj be.</p>
<p>A klubban lévő táblákon maradjon a helyi IP-cím, mert sok router belülről nem engedi elérni a külső címet.</p>

</details>

<details>
<summary><b>Ha nem megy</b></summary>

<table><thead><tr><th>Mit látsz?</th><th>Mit nézz meg?</th></tr></thead><tbody>
<tr><td>A tábla nem találja a szervert</td><td>Fut-e a szerver, jó-e a cím és a port, és átengedi-e a tűzfal.</td></tr>
<tr><td>Tegnap még ment, ma nem</td><td>Megváltozhatott a szervergép IP-címe. Rögzítsd a routerben.</td></tr>
<tr><td>Wifin nem megy, kábelen igen</td><td>A vendéghálózat általában elzárja egymástól a gépeket. Ugyanarra a hálózatra csatlakozz.</td></tr>
<tr><td>A klubban megy, kívülről nem</td><td>Nyilvános-e az IP-címed, és jó gépre mutat-e a portátirányítás.</td></tr>
<tr><td>DDNS-névvel nem csatlakozik</td><td>Ott van-e a cím elején a <code>http://</code>, a végén a <code>:8095</code>.</td></tr>
<tr><td>„A port foglalt”</td><td>Fut már egy szerver, vagy más program használja a portot. A port a Beállításokban írható át.</td></tr></tbody></table>

</details>

---

## Deutsch

**Kostenloser Spielserver für Vereine: Online-Spiel zwischen Boards und Turniere auf dem eigenen Rechner, auch ohne Internet.**

1. Server herunterladen und starten, beim ersten Start einen Zugang anlegen.
2. Die Oberfläche zeigt die **Adresse für die Boards**, zum Beispiel `192.168.1.50:8095`.
3. An jedem Board: **Einstellungen → Online-Spiel**, diese Adresse hinzufügen.

Für das Online-Spiel braucht jedes Board eine lizenzierte Version von Offline Darts. **[Download](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)** · **[Website](https://offlinedarts.hu/de/)** · **[Discord](https://offlinedarts.hu/discord)**

### Einrichtung und Zugriff Schritt für Schritt

<details>
<summary><b>Installation</b></summary>

<h3>Windows</h3><p>ZIP entpacken und <code>OfflineDartsServer.exe</code> starten. Falls Windows warnt: Weitere Informationen → Trotzdem ausführen. Bei der Frage der Firewall private Netzwerke erlauben. Der Server läuft, solange sein Fenster offen ist.</p>
<h3>Mac</h3><p>Offline Darts Server in den Ordner Programme ziehen und starten. Falls macOS blockiert: Systemeinstellungen → Datenschutz & Sicherheit → Dennoch öffnen.</p>
<h3>Linux und Raspberry Pi (64 Bit)</h3><p>Den Download entpacken und im Ordner starten: <code>./offlinedarts-server</code></p><p>So startet er automatisch mit dem Rechner:</p><pre><code>sudo cp offlinedarts-server /usr/local/bin/
sudo cp offlinedarts-server.service /etc/systemd/system/
sudo systemctl enable --now offlinedarts-server</code></pre>
<h3>Erste Anmeldung</h3><p>Auf dem Serverrechner <code>http://127.0.0.1:8095/admin</code> öffnen und den Administrator anlegen. Von einem anderen Rechner brauchst du auch den Einrichtungscode, den der Server in der Konsole ausgibt (als Linux-Dienst: <code>journalctl -u offlinedarts-server</code>).</p>
<h3>Aktualisieren</h3><p>Die Oberfläche meldet neue Versionen. Server beenden, Programm durch das neue Paket ersetzen und wieder starten. Konten, Turniere und Einstellungen bleiben erhalten.</p>

</details>

<details>
<summary><b>Im lokalen Netzwerk (Verein oder zu Hause)</b></summary>

<p>Sind die Boards und der Server im selben Netzwerk, genügt die IP-Adresse des Serverrechners. Internet ist nicht nötig.</p><ol>
<li><b>Serveradresse nachsehen</b><br>Sie steht in der Oberfläche auf der Seite Übersicht, zum Beispiel: <code>192.168.1.50:8095</code></li>
<li><b>An jedem Board eintragen</b><br>Einstellungen → Online-Spiel, ins Adressfeld eingeben, dann Hinzufügen. Port 8095 kannst du weglassen. Einen anderen Port hängst du mit Doppelpunkt an.</li>
<li><b>In der Firewall erlauben</b><br>Unter Windows den Server für private Netzwerke zulassen. Unter Ubuntu mit aktiver Firewall: <code>sudo ufw allow 8095/tcp</code></li>
<li><b>IP-Adresse fest vergeben</b><br>Reserviere die Adresse im Router für den Serverrechner (DHCP-Reservierung oder feste IP). Sonst kann sie sich ändern, und die Boards finden den Server nicht mehr.</li></ol>
<p>Zum Prüfen auf einem anderen Rechner im Browser öffnen: <code>http://192.168.1.50:8095/api/v1/info</code>. Erscheint Text, ist der Server erreichbar.</p>

</details>

<details>
<summary><b>Über das Internet: welcher Weg?</b></summary>

<p>Wenn Spieler aus anderen Orten oder Netzwerken mitspielen, gibt es zwei Wege:</p><table>
<thead><tr><th></th><th>Cloudflare Tunnel</th><th>DDNS und Portweiterleitung</th></tr></thead><tbody>
<tr><td>Was brauchst du?</td><td>eigene Domain und kostenloses Cloudflare-Konto</td><td>öffentliche IP-Adresse und Zugriff auf den Router</td></tr>
<tr><td>Router einrichten</td><td>nicht nötig</td><td>nötig</td></tr>
<tr><td>Verschlüsselte Oberfläche</td><td>ja (https)</td><td>nein (http)</td></tr>
<tr><td>Adresse an den Boards</td><td><code>play.meinverein.de</code></td><td><code>http://meinverein.duckdns.org:8095</code></td></tr></tbody></table>
<p>Mit eigener Domain empfehlen wir Cloudflare Tunnel. In beiden Fällen ist auch die Oberfläche aus dem Internet erreichbar, wähle deshalb ein langes, einmaliges Passwort.</p>

</details>

<details>
<summary><b>Über das Internet mit Cloudflare Tunnel</b></summary>

<ol>
<li><b>Domain zu Cloudflare hinzufügen</b><br>Konto anlegen, Domain hinzufügen und beim Domain-Anbieter die Nameserver auf die von Cloudflare genannten ändern.</li>
<li><b>Tunnel erstellen</b><br>In der Cloudflare-Oberfläche: Networking → Tunnels → Create a tunnel. Namen vergeben, das System des Serverrechners wählen und den angezeigten Befehl auf dem Serverrechner ausführen.</li>
<li><b>Mit dem Server verbinden</b><br>Im Tab Routes des Tunnels: Add route → Published application. Subdomain zum Beispiel <code>play</code>, als Service URL <code>http://localhost:8095</code></li>
<li><b>Adresse an den Boards eintragen</b><br>Einstellungen → Online-Spiel: <code>play.meinverein.de</code>. Port und <code>http://</code> sind nicht nötig.</li>
<li><b>Prüfen</b><br>Über mobile Daten öffnen: <code>https://play.meinverein.de/api/v1/info</code></li></ol>
<p>Wenn du zusätzlich eine Anmeldung mit Cloudflare Access nutzt, richte sie nur für den Pfad <code>/admin</code> ein. Auf der ganzen Adresse würde sie auch die Boards aussperren.</p>
<p>Die Menüs von Cloudflare können sich ändern. Aktuelle Anleitung: <a href="https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/">Cloudflare-Dokumentation</a> (englisch).</p>

</details>

<details>
<summary><b>Über das Internet mit DDNS und Portweiterleitung</b></summary>

<ol>
<li><b>Prüfen, ob du eine öffentliche IP-Adresse hast</b><br>Vergleiche die externe (WAN-)IP-Adresse des Routers mit der, die eine Seite wie „Wie ist meine IP“ anzeigt. Sind sie verschieden, teilt dein Anbieter die Adresse auf (CGNAT), und die Portweiterleitung funktioniert nicht. Frage nach einer öffentlichen IPv4-Adresse oder nutze Cloudflare Tunnel.</li>
<li><b>DDNS-Namen besorgen</b><br>Die IP-Adresse zu Hause kann sich ändern, der Name zeigt immer auf die aktuelle. Viele Router können das (Menü DDNS oder Dynamisches DNS), oder du nutzt einen kostenlosen Dienst wie DuckDNS. Dein Name sieht dann so aus: <code>meinverein.duckdns.org</code></li>
<li><b>Lokale IP-Adresse des Servers festlegen</b><br>Im Router per DHCP-Reservierung.</li>
<li><b>Port weiterleiten</b><br>Im Router unter Portweiterleitung (Portfreigabe): externer Port 8095, TCP → lokale IP-Adresse des Serverrechners, Port 8095.</li>
<li><b>Adresse an den Boards eintragen</b><br>Einstellungen → Online-Spiel: <code>http://meinverein.duckdns.org:8095</code>. Hier sind <code>http://</code> am Anfang und der Port am Ende nötig.</li>
<li><b>Prüfen</b><br>Über mobile Daten öffnen: <code>http://meinverein.duckdns.org:8095/api/v1/info</code></li></ol>
<p>Der Verkehr zwischen Boards und Server ist auch so verschlüsselt, die Oberfläche aber nicht. Melde dich dort nur aus dem lokalen Netzwerk an.</p>
<p>An den Boards im Verein sollte die lokale IP-Adresse bleiben, denn viele Router lassen die externe Adresse von innen nicht zu.</p>

</details>

<details>
<summary><b>Wenn es nicht klappt</b></summary>

<table><thead><tr><th>Was siehst du?</th><th>Was prüfen?</th></tr></thead><tbody>
<tr><td>Das Board findet den Server nicht</td><td>Läuft der Server, stimmen Adresse und Port, und lässt die Firewall ihn zu?</td></tr>
<tr><td>Gestern ging es, heute nicht</td><td>Die IP-Adresse des Serverrechners hat sich vielleicht geändert. Reserviere sie im Router.</td></tr>
<tr><td>Per Kabel geht es, im WLAN nicht</td><td>Gastnetze trennen die Geräte meist voneinander. Nutze dasselbe Netzwerk.</td></tr>
<tr><td>Im Verein geht es, von außen nicht</td><td>Ist deine IP-Adresse öffentlich, und zeigt die Portweiterleitung auf den richtigen Rechner?</td></tr>
<tr><td>Der DDNS-Name verbindet nicht</td><td>Steht <code>http://</code> am Anfang und <code>:8095</code> am Ende der Adresse?</td></tr>
<tr><td>„Port belegt“</td><td>Es läuft schon ein Server, oder ein anderes Programm nutzt den Port. Du kannst ihn in den Einstellungen ändern.</td></tr></tbody></table>

</details>

---

<sub>This repository contains only released builds – no source code. © Czibolya Dániel. All rights reserved.</sub>
