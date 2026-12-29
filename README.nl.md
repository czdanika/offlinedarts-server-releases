<div align="center">

[English](README.md) · [Magyar](README.md#magyar) · [Deutsch](README.md#deutsch) · **Nederlands** · [Français](README.fr.md) · [Polski](README.pl.md) · [Čeština](README.cs.md) · [Español](README.es.md)

# Offline Darts – Clubserver

### Online spelen en toernooien op de eigen computer van je club, ook zonder internet

[![Nieuwste versie](https://img.shields.io/github/v/release/czdanika/offlinedarts-server-releases?label=latest&color=2f81f7)](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Mac%20%7C%20Linux%20%7C%20Raspberry%20Pi-22c55e)](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)
[![Talen](https://img.shields.io/badge/languages-English%20%7C%20Magyar%20%7C%20Deutsch%20%7C%20Nederlands%20%7C%20Fran%C3%A7ais%20%7C%20Polski%20%7C%20%C4%8Ce%C5%A1tina%20%7C%20Espa%C3%B1ol-f59e0b)](#)
[![Discord](https://img.shields.io/badge/Discord-help%20and%20news-5865F2)](https://offlinedarts.hu/discord)

**[Downloaden](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)** · **[Installatiegids](#installatiegids)** · **[Website](https://offlinedarts.hu/nl/)** · **[Discord](https://offlinedarts.hu/discord)**

<img src="img/klubszerver-attekintes.jpg" alt="Club server overview" width="900">

</div>

---

Een gratis spelserver voor de automatische score-app **[Offline Darts](https://github.com/czdanika/offlinedarts-releases)**. Je club draait hem op een eigen computer; de borden maken er verbinding mee, spelen tegen elkaar en doen mee aan toernooien.

## Wat het doet

| | |
|---|---|
| <img src="img/klubszerver.jpg" alt="Toernooischema" width="420"> | <h3>Toernooien</h3>Knock-out, iedereen tegen iedereen of poules. Voeg de spelers toe, en de server loot, toont het schema en houdt de stand bij. |
| <img src="img/kivetito-agrajz.jpg" alt="Toernooischema op een beamer" width="420"> | <h3>Groot scherm</h3>Toon het schema, de poules, de wedstrijden en de prijzen op een tv of beamer, met de eigen achtergrond van je club. |
| <img src="img/klubszerver-elo.jpg" alt="Live wedstrijd" width="420"> | <h3>Live meekijken</h3>Volg elke lopende wedstrijd in het beheerpaneel: scores, worpen en legs op het moment zelf. |
| <img src="img/klubszerver-meghivo.jpg" alt="Privéspel met een QR-uitnodiging" width="420"> | <h3>Privéspellen en uitnodigingen</h3>Beveilig een spel met een wachtwoord en nodig je tegenstander uit met een QR-code of een link. |
| <img src="img/klubszerver-visszavago.jpg" alt="Revanche" width="420"> | <h3>Revanche</h3>Eén tik na de wedstrijd en de volgende begint, waarbij de andere speler eerst gooit. |
| <img src="img/klubszerver-statisztika.jpg" alt="Statistieken" width="420"> | <h3>Statistieken</h3>Hoeveel spellen, wanneer, welke spelvormen, op welke borden. |
| <img src="img/klubszerver-beallitasok.jpg" alt="Instellingen" width="420"> | <h3>Jij hebt de controle</h3>Hoofdschakelaar voor online spelen, limieten, toegestane spelvormen, een bericht aan de spelers, meerdere accounts. |

<img src="img/klubszerver-mobil.jpg" alt="The dashboard on a phone" width="220">

**Het beheerpaneel werkt ook op je telefoon**, in het Nederlands, Engels, Duits, Frans, Pools, Tsjechisch en Hongaars. De verbinding tussen de borden en de server is versleuteld.

## Downloaden

| Platform | Bestand |
|---|---|
| **Windows 10 / 11** | `Offline-Darts-Server-Windows-….zip` |
| **Mac – Apple Silicon** (M1 en nieuwer) | `Offline-Darts-Server-Mac-….dmg` |
| **Mac – Intel** | `Offline-Darts-Server-Mac-Intel-….dmg` |
| **Linux-pc** (x64) | `Offline-Darts-Server-Linux-x64-….tar.gz` |
| **Raspberry Pi** (64-bits) | `Offline-Darts-Server-Linux-arm64-….tar.gz` |

**[Naar de nieuwste versie](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)**

## Aan de slag

1. Download en start de server en maak bij de eerste start je login aan.
2. Het beheerpaneel toont het **adres voor de borden**, bijvoorbeeld `192.168.1.50:8095`.
3. Open op elk bord **Instellingen → Online spelen** en voeg dat adres toe.

Voor online spelen heeft elk bord een Offline Darts met licentie nodig.

## Installatiegids

<details>
<summary><b>Installatie</b></summary>

<h3>Windows</h3><p>Pak het bestand uit en start <code>OfflineDartsServer.exe</code>. Geeft Windows een waarschuwing: Meer informatie → Toch uitvoeren. Vraagt de firewall om toestemming, sta dan privénetwerken toe. De server draait zolang het venster open is.</p>
<h3>Mac</h3><p>Sleep Offline Darts Server naar Apps en start het programma. Blokkeert macOS het: Systeeminstellingen → Privacy en beveiliging → Open toch.</p>
<h3>Linux en Raspberry Pi (64-bits)</h3><p>Pak de download uit en start de server vanuit de map: <code>./offlinedarts-server</code></p><p>Om hem automatisch met de computer te starten:</p><pre><code>sudo cp offlinedarts-server /usr/local/bin/
sudo cp offlinedarts-server.service /etc/systemd/system/
sudo systemctl enable --now offlinedarts-server</code></pre>
<h3>Eerste aanmelding</h3><p>Open op de servercomputer <code>http://127.0.0.1:8095/admin</code> en maak de beheerder aan. Vanaf een andere computer heb je ook de instelcode nodig, die de server in zijn console toont (als Linux-service: <code>journalctl -u offlinedarts-server</code>).</p>
<h3>Bijwerken</h3><p>Het beheerpaneel laat weten wanneer er een nieuwe versie is. Stop de server, vervang het programma door het nieuwe pakket en start het weer. Accounts, toernooien en instellingen blijven behouden.</p>

</details>

<details>
<summary><b>In je lokale netwerk (club of thuis)</b></summary>

<p>Zitten de borden en de server in hetzelfde netwerk, dan heb je alleen het IP-adres van de servercomputer nodig. Internet is niet nodig.</p><ol>
<li><b>Zoek het adres van de server op</b><br>Het staat op de pagina Overzicht van het beheerpaneel, bijvoorbeeld: <code>192.168.1.50:8095</code></li>
<li><b>Vul het in op elk bord</b><br>Instellingen → Online spelen, typ het in het adresveld en kies Toevoegen. Poort 8095 mag je weglaten. Heb je een andere poort ingesteld, zet die er dan na een dubbele punt achter.</li>
<li><b>Sta het toe in de firewall</b><br>Sta de server op Windows toe op privénetwerken. Op Ubuntu met ingeschakelde firewall: <code>sudo ufw allow 8095/tcp</code></li>
<li><b>Houd het IP-adres vast</b><br>Reserveer het adres voor de servercomputer in je router (DHCP-reservering of vast IP-adres). Anders kan het later veranderen en vinden de borden de server niet meer.</li></ol>
<p>Open ter controle <code>http://192.168.1.50:8095/api/v1/info</code> in een browser op een andere computer. Zie je tekst, dan is de server bereikbaar.</p>

</details>

<details>
<summary><b>Via internet: welke manier kies je?</b></summary>

<p>Doen er spelers mee vanuit andere plaatsen of netwerken, dan zijn er twee manieren:</p><table>
<thead><tr><th></th><th>Cloudflare Tunnel</th><th>DDNS en port forwarding</th></tr></thead><tbody>
<tr><td>Wat heb je nodig?</td><td>een eigen domein en een gratis Cloudflare-account</td><td>een publiek IP-adres en toegang tot de router</td></tr>
<tr><td>Router instellen</td><td>niet nodig</td><td>nodig</td></tr>
<tr><td>Versleuteld beheerpaneel</td><td>ja (https)</td><td>nee (http)</td></tr>
<tr><td>Adres op de borden</td><td><code>play.myclub.com</code></td><td><code>http://myclub.duckdns.org:8095</code></td></tr></tbody></table>
<p>Heb je een domein, dan raden we Cloudflare Tunnel aan. In beide gevallen is ook het beheerpaneel via internet bereikbaar, dus gebruik een lang, uniek wachtwoord.</p>

</details>

<details>
<summary><b>Via internet met Cloudflare Tunnel</b></summary>

<ol>
<li><b>Voeg je domein toe aan Cloudflare</b><br>Maak een account aan, voeg het domein toe en vervang de nameservers bij je domeinprovider door die van Cloudflare.</li>
<li><b>Maak een tunnel</b><br>In het dashboard van Cloudflare: Networking → Tunnels → Create a tunnel. Geef hem een naam, kies het systeem van de servercomputer en voer de opdracht die je krijgt uit op de servercomputer.</li>
<li><b>Verbind hem met de server</b><br>Op het tabblad Routes van de tunnel: Add route → Published application. Gebruik een subdomein zoals <code>play</code> en stel de Service URL in op <code>http://localhost:8095</code></li>
<li><b>Vul het adres in op de borden</b><br>Instellingen → Online spelen: <code>play.myclub.com</code>. Poort en <code>http://</code> zijn niet nodig.</li>
<li><b>Controleer het</b><br>Open via mobiele data <code>https://play.myclub.com/api/v1/info</code></li></ol>
<p>Gebruik je ook een Cloudflare Access-login, pas die dan alleen toe op het pad <code>/admin</code>. Op het hele adres zou hij ook de borden buitensluiten.</p>
<p>De menu’s van Cloudflare kunnen veranderen. De actuele gids: <a href="https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/">documentatie van Cloudflare</a>.</p>

</details>

<details>
<summary><b>Via internet met DDNS en port forwarding</b></summary>

<ol>
<li><b>Controleer of je een publiek IP-adres hebt</b><br>Vergelijk het externe (WAN-)IP-adres van je router met het adres dat een “wat is mijn IP”-pagina toont. Zijn ze verschillend, dan krijg je van je provider een gedeeld adres (CGNAT) en werkt port forwarding niet. Vraag om een publiek IP-adres of gebruik Cloudflare Tunnel.</li>
<li><b>Neem een DDNS-naam</b><br>Je IP-adres thuis kan veranderen, maar de naam wijst altijd naar het huidige adres. Veel routers ondersteunen dit (menu DDNS of Dynamic DNS), of je gebruikt een gratis dienst zoals DuckDNS. Je naam ziet er dan zo uit: <code>myclub.duckdns.org</code></li>
<li><b>Houd het lokale IP-adres van de server vast</b><br>In de router, met een DHCP-reservering.</li>
<li><b>Stuur de poort door</b><br>In het menu Port forwarding van de router: externe poort 8095, TCP → het lokale IP-adres van de servercomputer, poort 8095.</li>
<li><b>Vul het adres in op de borden</b><br>Instellingen → Online spelen: <code>http://myclub.duckdns.org:8095</code>. Hier heb je zowel <code>http://</code> aan het begin als de poort aan het eind nodig.</li>
<li><b>Controleer het</b><br>Open via mobiele data <code>http://myclub.duckdns.org:8095/api/v1/info</code></li></ol>
<p>Het verkeer tussen de borden en de server is nog steeds versleuteld, maar het beheerpaneel niet. Meld je alleen vanuit het lokale netwerk aan bij het beheerpaneel.</p>
<p>Houd op de borden in de club het lokale IP-adres aan, want via veel routers kun je het externe adres van binnenuit niet bereiken.</p>

</details>

<details>
<summary><b>Als het niet werkt</b></summary>

<table><thead><tr><th>Wat je ziet</th><th>Wat je controleert</th></tr></thead><tbody>
<tr><td>Het bord vindt de server niet</td><td>Draait de server, kloppen het adres en de poort, en laat de firewall het toe?</td></tr>
<tr><td>Gisteren werkte het, vandaag niet</td><td>Het IP-adres van de servercomputer is misschien veranderd. Reserveer het in de router.</td></tr>
<tr><td>Werkt met een kabel, maar niet via wifi</td><td>Gastnetwerken houden apparaten meestal van elkaar gescheiden. Gebruik hetzelfde netwerk.</td></tr>
<tr><td>Werkt in de club, maar niet van buitenaf</td><td>Is je IP-adres publiek, en wijst de port forwarding naar de juiste computer?</td></tr>
<tr><td>De DDNS-naam maakt geen verbinding</td><td>Begint het adres met <code>http://</code> en eindigt het op <code>:8095</code>?</td></tr>
<tr><td>“De poort is in gebruik”</td><td>Er draait al een server, of een ander programma gebruikt de poort. Je kunt hem wijzigen bij Instellingen.</td></tr></tbody></table>

</details>

**Kom je er nog niet uit?** Vraag het op [Discord](https://offlinedarts.hu/discord) of schrijf naar [hello@offlinedarts.hu](mailto:hello@offlinedarts.hu).

