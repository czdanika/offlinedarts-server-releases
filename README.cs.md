<div align="center">

[English](README.md) · [Magyar](README.md#magyar) · [Deutsch](README.md#deutsch) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Polski](README.pl.md) · **Čeština** · [Español](README.es.md)

# Offline Darts – klubový server

### Online hra a turnaje na vlastním počítači klubu, i bez internetu

[![Nejnovější vydání](https://img.shields.io/github/v/release/czdanika/offlinedarts-server-releases?label=latest&color=2f81f7)](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)
[![Platformy](https://img.shields.io/badge/platforms-Windows%20%7C%20Mac%20%7C%20Linux%20%7C%20Raspberry%20Pi-22c55e)](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)
[![Jazyky](https://img.shields.io/badge/languages-English%20%7C%20Magyar%20%7C%20Deutsch%20%7C%20Nederlands%20%7C%20Fran%C3%A7ais%20%7C%20Polski%20%7C%20%C4%8Ce%C5%A1tina%20%7C%20Espa%C3%B1ol-f59e0b)](#)
[![Discord](https://img.shields.io/badge/Discord-help%20and%20news-5865F2)](https://offlinedarts.hu/discord)

**[Ke stažení](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)** · **[Průvodce nastavením](#průvodce-nastavením)** · **[Web](https://offlinedarts.hu/cs/)** · **[Discord](https://offlinedarts.hu/discord)**

<img src="img/klubszerver-attekintes.jpg" alt="Club server overview" width="900">

</div>

---

Bezplatný herní server pro aplikaci na automatické počítání skóre **[Offline Darts](https://github.com/czdanika/offlinedarts-releases)**. Klub ho provozuje na vlastním počítači; terče se k němu připojují, hrají proti sobě a účastní se turnajů.

## Co umí

| | |
|---|---|
| <img src="img/klubszerver.jpg" alt="Turnajový pavouk" width="420"> | <h3>Turnaje</h3>Vyřazovací systém, každý s každým nebo skupiny. Přidej hráče a server je rozlosuje, ukáže pavouka a vede tabulku. |
| <img src="img/kivetito-agrajz.jpg" alt="Turnajový pavouk na projektoru" width="420"> | <h3>Zobrazení pro projektor</h3>Ukaž pavouka, skupiny, zápasy a vyhlášení na televizi nebo projektoru, s vlastním obrázkem klubu na pozadí. |
| <img src="img/klubszerver-elo.jpg" alt="Živý zápas" width="420"> | <h3>Živé sledování</h3>Sleduj z administrace každý běžící zápas: skóre, hody a legy v reálném čase. |
| <img src="img/klubszerver-meghivo.jpg" alt="Soukromá hra s QR pozvánkou" width="420"> | <h3>Soukromé hry a pozvánky</h3>Chraň hru heslem a pozvi soupeře QR kódem nebo odkazem. |
| <img src="img/klubszerver-visszavago.jpg" alt="Odveta" width="420"> | <h3>Odveta</h3>Jedno klepnutí po zápase a začíná další, první hází druhý hráč. |
| <img src="img/klubszerver-statisztika.jpg" alt="Statistiky" width="420"> | <h3>Statistiky</h3>Kolik her, kdy, jaké typy, na kterých terčích. |
| <img src="img/klubszerver-beallitasok.jpg" alt="Nastavení" width="420"> | <h3>Všechno máš pod kontrolou</h3>Hlavní vypínač online hry, limity, povolené typy her, zpráva hráčům, více účtů. |

<img src="img/klubszerver-mobil.jpg" alt="The dashboard on a phone" width="220">

**Administrace funguje i v telefonu**, česky, anglicky, německy, francouzsky, nizozemsky, polsky a maďarsky. Spojení mezi terči a serverem je šifrované.

## Ke stažení

| Platforma | Soubor |
|---|---|
| **Windows 10 / 11** | `Offline-Darts-Server-Windows-….zip` |
| **Mac – Apple Silicon** (M1 a novější) | `Offline-Darts-Server-Mac-….dmg` |
| **Mac – Intel** | `Offline-Darts-Server-Mac-Intel-….dmg` |
| **PC s Linuxem** (x64) | `Offline-Darts-Server-Linux-x64-….tar.gz` |
| **Raspberry Pi** (64bitové) | `Offline-Darts-Server-Linux-arm64-….tar.gz` |

**[Stáhnout nejnovější vydání](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)**

## Začínáme

1. Stáhni a spusť server a při prvním spuštění si vytvoř přihlášení.
2. Administrace ukáže **adresu pro terče**, například `192.168.1.50:8095`.
3. Na každém terči otevři **Nastavení → Online hra** a tuto adresu přidej.

Online hra vyžaduje na každém terči Offline Darts s licencí.

## Průvodce nastavením

<details>
<summary><b>Instalace</b></summary>

<h3>Windows</h3><p>Rozbal soubor a spusť <code>OfflineDartsServer.exe</code>. Pokud Windows zobrazí varování: Další informace → Přesto spustit. Až se zeptá brána firewall, povol privátní sítě. Server běží, dokud je otevřené jeho okno.</p>
<h3>Mac</h3><p>Přetáhni Offline Darts Server do složky Aplikace a spusť ho. Pokud ho macOS zablokuje: Nastavení systému → Soukromí a zabezpečení → Přesto otevřít.</p>
<h3>Linux a Raspberry Pi (64bitové)</h3><p>Rozbal stažený soubor a spusť server z jeho složky: <code>./offlinedarts-server</code></p><p>Aby se spouštěl automaticky s počítačem:</p><pre><code>sudo cp offlinedarts-server /usr/local/bin/
sudo cp offlinedarts-server.service /etc/systemd/system/
sudo systemctl enable --now offlinedarts-server</code></pre>
<h3>První přihlášení</h3><p>Na počítači se serverem otevři <code>http://127.0.0.1:8095/admin</code> a vytvoř správce. Z jiného počítače potřebuješ i kód pro nastavení, který server vypíše do své konzole (jako linuxová služba: <code>journalctl -u offlinedarts-server</code>).</p>
<h3>Aktualizace</h3><p>Administrace ti řekne, když vyjde nová verze. Zastav server, nahraď program novým balíčkem a znovu ho spusť. Účty, turnaje a nastavení zůstanou.</p>

</details>

<details>
<summary><b>V místní síti (v klubu nebo doma)</b></summary>

<p>Jsou-li terče a server ve stejné síti, stačí IP adresa počítače se serverem. Internet není potřeba.</p><ol>
<li><b>Najdi adresu serveru</b><br>Je v administraci na stránce Přehled, například: <code>192.168.1.50:8095</code></li>
<li><b>Zadej ji na každém terči</b><br>Nastavení → Online hra, napiš ji do pole pro adresu a stiskni Přidat. Port 8095 můžeš vynechat. Pokud používáš jiný port, přidej ho za dvojtečku.</li>
<li><b>Povol server v bráně firewall</b><br>Ve Windows povol server v privátních sítích. Na Ubuntu se zapnutou bránou firewall: <code>sudo ufw allow 8095/tcp</code></li>
<li><b>Ať se IP adresa nemění</b><br>Vyhraď v routeru počítači se serverem pevnou adresu (rezervace DHCP nebo statická IP). Jinak se může později změnit a terče server nenajdou.</li></ol>
<p>Pro kontrolu otevři <code>http://192.168.1.50:8095/api/v1/info</code> v prohlížeči na jiném počítači. Když uvidíš text, server je dostupný.</p>

</details>

<details>
<summary><b>Přes internet: kterou cestu zvolit?</b></summary>

<p>Když se hráči připojují z jiných měst nebo sítí, jsou dvě možnosti:</p><table>
<thead><tr><th></th><th>Cloudflare Tunnel</th><th>DDNS a přesměrování portu</th></tr></thead><tbody>
<tr><td>Co potřebuješ?</td><td>vlastní doménu a bezplatný účet u Cloudflare</td><td>veřejnou IP adresu a přístup k routeru</td></tr>
<tr><td>Nastavení routeru</td><td>není potřeba</td><td>je potřeba</td></tr>
<tr><td>Šifrovaná administrace</td><td>ano (https)</td><td>ne (http)</td></tr>
<tr><td>Adresa na terčích</td><td><code>play.myclub.com</code></td><td><code>http://myclub.duckdns.org:8095</code></td></tr></tbody></table>
<p>Pokud máš doménu, doporučujeme Cloudflare Tunnel. V obou případech je administrace dostupná i z internetu, použij proto dlouhé a jedinečné heslo.</p>

</details>

<details>
<summary><b>Přes internet s Cloudflare Tunnel</b></summary>

<ol>
<li><b>Přidej svou doménu do Cloudflare</b><br>Vytvoř si účet, přidej doménu a u jejího poskytovatele změň jmenné servery na ty, které ti dá Cloudflare.</li>
<li><b>Vytvoř tunel</b><br>V administraci Cloudflare: Networking → Tunnels → Create a tunnel. Pojmenuj ho, vyber systém počítače se serverem a získaný příkaz na tomto počítači spusť.</li>
<li><b>Propoj ho se serverem</b><br>Na kartě Routes u tunelu: Add route → Published application. Použij subdoménu, například <code>play</code>, a jako Service URL nastav <code>http://localhost:8095</code></li>
<li><b>Zadej adresu na terčích</b><br>Nastavení → Online hra: <code>play.myclub.com</code>. Port ani <code>http://</code> nejsou potřeba.</li>
<li><b>Zkontroluj to</b><br>Přes mobilní data otevři <code>https://play.myclub.com/api/v1/info</code></li></ol>
<p>Pokud používáš i přihlášení Cloudflare Access, nastav ho jen pro cestu <code>/admin</code>. Na celé adrese by zablokovalo i terče.</p>
<p>Nabídky Cloudflare se můžou změnit. Aktuální návod: <a href="https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/">dokumentace Cloudflare</a>.</p>

</details>

<details>
<summary><b>Přes internet s DDNS a přesměrováním portu</b></summary>

<ol>
<li><b>Ověř, že máš veřejnou IP adresu</b><br>Porovnej vnější (WAN) IP adresu routeru s tou, kterou ukáže stránka typu „jaká je moje IP“. Pokud se liší, máš od poskytovatele sdílenou adresu (CGNAT) a přesměrování portu fungovat nebude. Požádej o veřejnou IP adresu nebo použij Cloudflare Tunnel.</li>
<li><b>Pořiď si název DDNS</b><br>Domácí IP adresa se může měnit, ale název vždy ukazuje na tu aktuální. Mnoho routerů to podporuje (nabídka DDNS nebo Dynamic DNS), nebo můžeš použít bezplatnou službu, například DuckDNS. Název bude vypadat takto: <code>myclub.duckdns.org</code></li>
<li><b>Ať se místní IP adresa serveru nemění</b><br>V routeru, pomocí rezervace DHCP.</li>
<li><b>Přesměruj port</b><br>V nabídce routeru pro přesměrování portů (Port forwarding): vnější port 8095, TCP → místní IP adresa počítače se serverem, port 8095.</li>
<li><b>Zadej adresu na terčích</b><br>Nastavení → Online hra: <code>http://myclub.duckdns.org:8095</code>. Tady je potřeba <code>http://</code> na začátku i port na konci.</li>
<li><b>Zkontroluj to</b><br>Přes mobilní data otevři <code>http://myclub.duckdns.org:8095/api/v1/info</code></li></ol>
<p>Komunikace mezi terči a serverem je i tak šifrovaná, administrace ale ne. Do administrace se přihlašuj jen z místní sítě.</p>
<p>Na terčích uvnitř klubu nech místní IP adresu, protože mnoho routerů nedovolí otevřít vnější adresu zevnitř.</p>

</details>

<details>
<summary><b>Když to nefunguje</b></summary>

<table><thead><tr><th>Co vidíš</th><th>Co zkontrolovat</th></tr></thead><tbody>
<tr><td>Terč nenajde server</td><td>Běží server, je správná adresa a port a povoluje ho brána firewall?</td></tr>
<tr><td>Včera to fungovalo, dnes ne</td><td>Mohla se změnit IP adresa počítače se serverem. Vyhraď ji v routeru.</td></tr>
<tr><td>Přes kabel to funguje, přes Wi-Fi ne</td><td>Sítě pro hosty zařízení většinou oddělují. Připoj se ke stejné síti.</td></tr>
<tr><td>V klubu to funguje, zvenku ne</td><td>Je tvoje IP adresa veřejná a vede přesměrování portu na správný počítač?</td></tr>
<tr><td>Přes název DDNS se nejde připojit</td><td>Začíná adresa <code>http://</code> a končí <code>:8095</code>?</td></tr>
<tr><td>„Port je obsazený“</td><td>Server už běží, nebo port používá jiný program. Změníš ho v Nastavení.</td></tr></tbody></table>

</details>

**Pořád si nevíš rady?** Zeptej se na [Discordu](https://offlinedarts.hu/discord) nebo napiš na [hello@offlinedarts.hu](mailto:hello@offlinedarts.hu).

