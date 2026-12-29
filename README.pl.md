<div align="center">

[English](README.md) · [Magyar](README.md#magyar) · [Deutsch](README.md#deutsch) · [Nederlands](README.nl.md) · [Français](README.fr.md) · **Polski** · [Čeština](README.cs.md) · [Español](README.es.md)

# Offline Darts – serwer klubowy

### Gra online i turnieje na własnym komputerze klubu, także bez internetu

[![Najnowsze wydanie](https://img.shields.io/github/v/release/czdanika/offlinedarts-server-releases?label=latest&color=2f81f7)](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)
[![Platformy](https://img.shields.io/badge/platforms-Windows%20%7C%20Mac%20%7C%20Linux%20%7C%20Raspberry%20Pi-22c55e)](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)
[![Języki](https://img.shields.io/badge/languages-English%20%7C%20Magyar%20%7C%20Deutsch%20%7C%20Nederlands%20%7C%20Fran%C3%A7ais%20%7C%20Polski%20%7C%20%C4%8Ce%C5%A1tina%20%7C%20Espa%C3%B1ol-f59e0b)](#)
[![Discord](https://img.shields.io/badge/Discord-help%20and%20news-5865F2)](https://offlinedarts.hu/discord)

**[Pobierz](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)** · **[Poradnik konfiguracji](#poradnik-konfiguracji)** · **[Strona internetowa](https://offlinedarts.hu/pl/)** · **[Discord](https://offlinedarts.hu/discord)**

<img src="img/klubszerver-attekintes.jpg" alt="Club server overview" width="900">

</div>

---

Bezpłatny serwer gry dla programu do automatycznego liczenia wyników **[Offline Darts](https://github.com/czdanika/offlinedarts-releases)**. Klub uruchamia go na własnym komputerze; tarcze łączą się z nim, grają ze sobą i biorą udział w turniejach.

## Co potrafi

| | |
|---|---|
| <img src="img/klubszerver.jpg" alt="Drabinka turniejowa" width="420"> | <h3>Turnieje</h3>System pucharowy, każdy z każdym lub grupy. Dodaj graczy, a serwer przeprowadzi losowanie, pokaże drabinkę i poprowadzi tabelę. |
| <img src="img/kivetito-agrajz.jpg" alt="Drabinka turniejowa na projektorze" width="420"> | <h3>Widok na projektor</h3>Pokaż drabinkę, grupy, mecze i nagrody na telewizorze lub projektorze, z własnym obrazem tła klubu. |
| <img src="img/klubszerver-elo.jpg" alt="Mecz na żywo" width="420"> | <h3>Podgląd na żywo</h3>Śledź w panelu każdy trwający mecz: wyniki, rzuty i legi na bieżąco. |
| <img src="img/klubszerver-meghivo.jpg" alt="Gra prywatna z zaproszeniem QR" width="420"> | <h3>Gry prywatne i zaproszenia</h3>Zabezpiecz grę hasłem i zaproś przeciwnika kodem QR lub linkiem. |
| <img src="img/klubszerver-visszavago.jpg" alt="Rewanż" width="420"> | <h3>Rewanż</h3>Jedno dotknięcie po meczu i zaczyna się następny, a pierwszy rzuca drugi gracz. |
| <img src="img/klubszerver-statisztika.jpg" alt="Statystyki" width="420"> | <h3>Statystyki</h3>Ile gier, kiedy, w jakich trybach, na których tarczach. |
| <img src="img/klubszerver-beallitasok.jpg" alt="Ustawienia" width="420"> | <h3>Ty decydujesz</h3>Główny przełącznik gry online, limity, dozwolone tryby gry, wiadomość do graczy, kilka kont. |

<img src="img/klubszerver-mobil.jpg" alt="The dashboard on a phone" width="220">

**Panel działa też na telefonie**, po polsku, angielsku, niemiecku, francusku, niderlandzku, czesku i węgiersku. Połączenie między tarczami a serwerem jest szyfrowane.

## Pobieranie

| Platforma | Plik |
|---|---|
| **Windows 10 / 11** | `Offline-Darts-Server-Windows-….zip` |
| **Mac – Apple Silicon** (M1 i nowsze) | `Offline-Darts-Server-Mac-….dmg` |
| **Mac – Intel** | `Offline-Darts-Server-Mac-Intel-….dmg` |
| **Komputer z Linuksem** (x64) | `Offline-Darts-Server-Linux-x64-….tar.gz` |
| **Raspberry Pi** (64-bit) | `Offline-Darts-Server-Linux-arm64-….tar.gz` |

**[Pobierz najnowsze wydanie](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)**

## Na początek

1. Pobierz i uruchom serwer, a przy pierwszym uruchomieniu utwórz konto do logowania.
2. Panel pokazuje **adres dla tarcz**, na przykład `192.168.1.50:8095`.
3. Na każdej tarczy otwórz **Ustawienia → Gra online** i dodaj ten adres.

Do gry online na każdej tarczy potrzebny jest Offline Darts z licencją.

## Poradnik konfiguracji

<details>
<summary><b>Instalacja</b></summary>

<h3>Windows</h3><p>Rozpakuj plik i uruchom <code>OfflineDartsServer.exe</code>. Jeśli Windows wyświetli ostrzeżenie: Więcej informacji → Uruchom mimo to. Gdy zapyta zapora, zezwól na sieci prywatne. Serwer działa, dopóki jego okno jest otwarte.</p>
<h3>Mac</h3><p>Przeciągnij Offline Darts Server do folderu Aplikacje i uruchom. Jeśli macOS go zablokuje: Ustawienia systemowe → Prywatność i ochrona → Otwórz mimo to.</p>
<h3>Linux i Raspberry Pi (64-bit)</h3><p>Rozpakuj pobrany plik i uruchom serwer z jego folderu: <code>./offlinedarts-server</code></p><p>Aby uruchamiał się automatycznie razem z komputerem:</p><pre><code>sudo cp offlinedarts-server /usr/local/bin/
sudo cp offlinedarts-server.service /etc/systemd/system/
sudo systemctl enable --now offlinedarts-server</code></pre>
<h3>Pierwsze logowanie</h3><p>Na komputerze z serwerem otwórz <code>http://127.0.0.1:8095/admin</code> i utwórz administratora. Z innego komputera potrzebny jest też kod konfiguracji, który serwer wypisuje w swojej konsoli (jako usługa w Linuksie: <code>journalctl -u offlinedarts-server</code>).</p>
<h3>Aktualizacja</h3><p>Panel powiadamia, gdy pojawi się nowa wersja. Zatrzymaj serwer, podmień program na ten z nowego pakietu i uruchom go ponownie. Konta, turnieje i ustawienia zostają zachowane.</p>

</details>

<details>
<summary><b>W sieci lokalnej (klub lub dom)</b></summary>

<p>Jeśli tarcze i serwer są w tej samej sieci, wystarczy adres IP komputera z serwerem. Internet nie jest potrzebny.</p><ol>
<li><b>Znajdź adres serwera</b><br>Jest na stronie Przegląd w panelu, na przykład: <code>192.168.1.50:8095</code></li>
<li><b>Wpisz go na każdej tarczy</b><br>Ustawienia → Gra online, wpisz go w polu adresu, a potem naciśnij „Dodaj”. Port 8095 możesz pominąć. Jeśli ustawisz inny port, dopisz go po dwukropku.</li>
<li><b>Zezwól na niego w zaporze</b><br>W Windows zezwól serwerowi na sieci prywatne. W Ubuntu z włączoną zaporą: <code>sudo ufw allow 8095/tcp</code></li>
<li><b>Zachowaj stały adres IP</b><br>Zarezerwuj w routerze adres dla komputera z serwerem (rezerwacja DHCP lub statyczny adres IP). W przeciwnym razie może się później zmienić i tarcze nie znajdą serwera.</li></ol>
<p>Aby sprawdzić, otwórz <code>http://192.168.1.50:8095/api/v1/info</code> w przeglądarce na innym komputerze. Jeśli widzisz tekst, serwer jest osiągalny.</p>

</details>

<details>
<summary><b>Przez internet: który sposób wybrać?</b></summary>

<p>Jeśli gracze dołączają z innych miejscowości lub sieci, są dwa sposoby:</p><table>
<thead><tr><th></th><th>Cloudflare Tunnel</th><th>DDNS i przekierowanie portu</th></tr></thead><tbody>
<tr><td>Czego potrzebujesz?</td><td>własnej domeny i bezpłatnego konta Cloudflare</td><td>publicznego adresu IP i dostępu do routera</td></tr>
<tr><td>Ustawienie routera</td><td>niepotrzebne</td><td>potrzebne</td></tr>
<tr><td>Szyfrowany panel</td><td>tak (https)</td><td>nie (http)</td></tr>
<tr><td>Adres na tarczach</td><td><code>play.myclub.com</code></td><td><code>http://myclub.duckdns.org:8095</code></td></tr></tbody></table>
<p>Jeśli masz domenę, polecamy Cloudflare Tunnel. W obu przypadkach panel jest też dostępny z internetu, więc używaj długiego, niepowtarzalnego hasła.</p>

</details>

<details>
<summary><b>Przez internet z Cloudflare Tunnel</b></summary>

<ol>
<li><b>Dodaj swoją domenę do Cloudflare</b><br>Utwórz konto, dodaj domenę i zmień u dostawcy domeny serwery nazw na te, które poda Cloudflare.</li>
<li><b>Utwórz tunel</b><br>W panelu Cloudflare: Networking → Tunnels → Create a tunnel. Nadaj mu nazwę, wybierz system komputera z serwerem i uruchom na tym komputerze otrzymane polecenie.</li>
<li><b>Połącz go z serwerem</b><br>W zakładce Routes tunelu: Add route → Published application. Użyj subdomeny, np. <code>play</code>, a jako Service URL ustaw <code>http://localhost:8095</code></li>
<li><b>Wpisz adres na tarczach</b><br>Ustawienia → Gra online: <code>play.myclub.com</code>. Port i <code>http://</code> nie są potrzebne.</li>
<li><b>Sprawdź</b><br>Przez dane komórkowe otwórz <code>https://play.myclub.com/api/v1/info</code></li></ol>
<p>Jeśli używasz też logowania Cloudflare Access, ustaw je tylko dla ścieżki <code>/admin</code>. Ustawione dla całego adresu zablokowałoby także tarcze.</p>
<p>Menu Cloudflare mogą się zmienić. Aktualny poradnik: <a href="https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/">dokumentacja Cloudflare</a>.</p>

</details>

<details>
<summary><b>Przez internet z DDNS i przekierowaniem portu</b></summary>

<ol>
<li><b>Sprawdź, czy masz publiczny adres IP</b><br>Porównaj zewnętrzny adres IP routera (WAN) z tym, który pokazuje strona typu „jaki jest mój adres IP”. Jeśli się różnią, dostawca daje Ci adres współdzielony (CGNAT) i przekierowanie portu nie zadziała. Poproś o publiczny adres IP albo użyj Cloudflare Tunnel.</li>
<li><b>Załóż nazwę DDNS</b><br>Twój domowy adres IP może się zmieniać, ale nazwa zawsze wskazuje na aktualny. Obsługuje to wiele routerów (menu DDNS lub Dynamic DNS), możesz też użyć bezpłatnej usługi, np. DuckDNS. Nazwa będzie wyglądać tak: <code>myclub.duckdns.org</code></li>
<li><b>Zachowaj stały lokalny adres IP serwera</b><br>W routerze, za pomocą rezerwacji DHCP.</li>
<li><b>Przekieruj port</b><br>W menu Port forwarding routera: port zewnętrzny 8095, TCP → lokalny adres IP komputera z serwerem, port 8095.</li>
<li><b>Wpisz adres na tarczach</b><br>Ustawienia → Gra online: <code>http://myclub.duckdns.org:8095</code>. Tutaj potrzebne są i <code>http://</code> na początku, i port na końcu.</li>
<li><b>Sprawdź</b><br>Przez dane komórkowe otwórz <code>http://myclub.duckdns.org:8095/api/v1/info</code></li></ol>
<p>Ruch między tarczami a serwerem jest nadal szyfrowany, ale panel nie. Loguj się do panelu tylko z sieci lokalnej.</p>
<p>Na tarczach w klubie zostaw lokalny adres IP, bo wiele routerów nie pozwala łączyć się z adresem zewnętrznym od wewnątrz.</p>

</details>

<details>
<summary><b>Gdy coś nie działa</b></summary>

<table><thead><tr><th>Co widzisz</th><th>Co sprawdzić</th></tr></thead><tbody>
<tr><td>Tarcza nie znajduje serwera</td><td>Czy serwer działa, czy adres i port są prawidłowe i czy zapora na to zezwala?</td></tr>
<tr><td>Wczoraj działało, dziś nie</td><td>Mógł się zmienić adres IP komputera z serwerem. Zarezerwuj go w routerze.</td></tr>
<tr><td>Przez kabel działa, przez Wi-Fi nie</td><td>Sieci dla gości zwykle oddzielają urządzenia od siebie. Połącz się z tą samą siecią.</td></tr>
<tr><td>W klubie działa, z zewnątrz nie</td><td>Czy Twój adres IP jest publiczny, a przekierowanie portu wskazuje właściwy komputer?</td></tr>
<tr><td>Nazwa DDNS się nie łączy</td><td>Czy adres zaczyna się od <code>http://</code> i kończy na <code>:8095</code>?</td></tr>
<tr><td>„Port jest zajęty”</td><td>Serwer już działa albo portu używa inny program. Możesz go zmienić w Ustawieniach.</td></tr></tbody></table>

</details>

**Nadal nie działa?** Zapytaj na [Discordzie](https://offlinedarts.hu/discord) albo napisz na [hello@offlinedarts.hu](mailto:hello@offlinedarts.hu).

