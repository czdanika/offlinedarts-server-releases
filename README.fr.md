<div align="center">

[English](README.md) · [Magyar](README.md#magyar) · [Deutsch](README.md#deutsch) · [Nederlands](README.nl.md) · **Français** · [Polski](README.pl.md) · [Čeština](README.cs.md) · [Español](README.es.md)

# Offline Darts – serveur de club

### Jeu en ligne et tournois sur la machine de ton club, même sans internet

[![Dernière version](https://img.shields.io/github/v/release/czdanika/offlinedarts-server-releases?label=latest&color=2f81f7)](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)
[![Plateformes](https://img.shields.io/badge/platforms-Windows%20%7C%20Mac%20%7C%20Linux%20%7C%20Raspberry%20Pi-22c55e)](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)
[![Langues](https://img.shields.io/badge/languages-English%20%7C%20Magyar%20%7C%20Deutsch%20%7C%20Nederlands%20%7C%20Fran%C3%A7ais%20%7C%20Polski%20%7C%20%C4%8Ce%C5%A1tina%20%7C%20Espa%C3%B1ol-f59e0b)](#)
[![Discord](https://img.shields.io/badge/Discord-help%20and%20news-5865F2)](https://offlinedarts.hu/discord)

**[Télécharger](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)** · **[Guide d’installation](#guide-dinstallation)** · **[Site web](https://offlinedarts.hu/fr/)** · **[Discord](https://offlinedarts.hu/discord)**

<img src="img/klubszerver-attekintes.jpg" alt="Club server overview" width="900">

</div>

---

Un serveur de jeu gratuit pour l’application de score automatique **[Offline Darts](https://github.com/czdanika/offlinedarts-releases)**. Ton club le fait tourner sur sa propre machine ; les cibles s’y connectent, jouent les unes contre les autres et participent à des tournois.

## Ce qu’il fait

| | |
|---|---|
| <img src="img/klubszerver.jpg" alt="Tableau du tournoi" width="420"> | <h3>Tournois</h3>Élimination directe, toutes rondes ou poules. Ajoute les joueurs ; le serveur fait le tirage, affiche le tableau et tient le classement. |
| <img src="img/kivetito-agrajz.jpg" alt="Tableau du tournoi sur un projecteur" width="420"> | <h3>Grand écran</h3>Affiche le tableau, les poules, les matchs et le palmarès sur une télé ou un projecteur, avec l’image de fond de ton club. |
| <img src="img/klubszerver-elo.jpg" alt="Match en direct" width="420"> | <h3>Suivi en direct</h3>Suis chaque match en cours depuis le tableau de bord : scores, lancers et legs en temps réel. |
| <img src="img/klubszerver-meghivo.jpg" alt="Partie privée avec invitation par code QR" width="420"> | <h3>Parties privées et invitations</h3>Protège une partie par mot de passe et invite ton adversaire avec un code QR ou un lien. |
| <img src="img/klubszerver-visszavago.jpg" alt="Revanche" width="420"> | <h3>Revanche</h3>Un toucher après le match et le suivant commence, l’autre joueur lançant en premier. |
| <img src="img/klubszerver-statisztika.jpg" alt="Statistiques" width="420"> | <h3>Statistiques</h3>Combien de parties, quand, quels modes, sur quelles cibles. |
| <img src="img/klubszerver-beallitasok.jpg" alt="Réglages" width="420"> | <h3>C’est toi qui décides</h3>Interrupteur principal du jeu en ligne, limites, modes de jeu autorisés, message aux joueurs, plusieurs comptes. |

<img src="img/klubszerver-mobil.jpg" alt="The dashboard on a phone" width="220">

**Le tableau de bord fonctionne aussi sur ton téléphone**, en français, néerlandais, anglais, allemand, polonais, tchèque et hongrois. La connexion entre les cibles et le serveur est chiffrée.

## Téléchargement

| Plateforme | Fichier |
|---|---|
| **Windows 10 / 11** | `Offline-Darts-Server-Windows-….zip` |
| **Mac – Apple Silicon** (M1 et plus récent) | `Offline-Darts-Server-Mac-….dmg` |
| **Mac – Intel** | `Offline-Darts-Server-Mac-Intel-….dmg` |
| **PC Linux** (x64) | `Offline-Darts-Server-Linux-x64-….tar.gz` |
| **Raspberry Pi** (64 bits) | `Offline-Darts-Server-Linux-arm64-….tar.gz` |

**[Télécharger la dernière version](https://github.com/czdanika/offlinedarts-server-releases/releases/latest)**

## Pour commencer

1. Télécharge et lance le serveur, puis crée ton accès au premier démarrage.
2. Le tableau de bord affiche l’**adresse pour les cibles**, par exemple `192.168.1.50:8095`.
3. Sur chaque cible, ouvre **Réglages → Jeu en ligne** et ajoute cette adresse.

Pour le jeu en ligne, chaque cible doit avoir un Offline Darts avec licence.

## Guide d’installation

<details>
<summary><b>Installation</b></summary>

<h3>Windows</h3><p>Décompresse le fichier et lance <code>OfflineDartsServer.exe</code>. Si Windows affiche un avertissement : Informations complémentaires → Exécuter quand même. Quand le pare-feu demande, autorise les réseaux privés. Le serveur tourne tant que sa fenêtre est ouverte.</p>
<h3>Mac</h3><p>Glisse Offline Darts Server dans Applications et lance-le. Si macOS le bloque : Réglages Système → Confidentialité et sécurité → Ouvrir quand même.</p>
<h3>Linux et Raspberry Pi (64 bits)</h3><p>Décompresse le téléchargement et lance le serveur depuis son dossier : <code>./offlinedarts-server</code></p><p>Pour le démarrer automatiquement avec l’ordinateur :</p><pre><code>sudo cp offlinedarts-server /usr/local/bin/
sudo cp offlinedarts-server.service /etc/systemd/system/
sudo systemctl enable --now offlinedarts-server</code></pre>
<h3>Première connexion</h3><p>Sur l’ordinateur du serveur, ouvre <code>http://127.0.0.1:8095/admin</code> et crée l’administrateur. Depuis un autre ordinateur, il te faut aussi le code de configuration, que le serveur écrit dans sa console (comme service Linux : <code>journalctl -u offlinedarts-server</code>).</p>
<h3>Mise à jour</h3><p>Le tableau de bord te prévient quand une nouvelle version est sortie. Arrête le serveur, remplace le programme par celui du nouveau paquet et relance-le. Comptes, tournois et réglages sont conservés.</p>

</details>

<details>
<summary><b>Sur ton réseau local (club ou maison)</b></summary>

<p>Si les cibles et le serveur sont sur le même réseau, l’adresse IP de l’ordinateur du serveur suffit. Pas besoin d’internet.</p><ol>
<li><b>Trouve l’adresse du serveur</b><br>Elle est sur la page Vue d’ensemble du tableau de bord, par exemple : <code>192.168.1.50:8095</code></li>
<li><b>Saisis-la sur chaque cible</b><br>Réglages → Jeu en ligne, écris-la dans le champ d’adresse, puis Ajouter. Tu peux omettre le port 8095. Si tu as choisi un autre port, ajoute-le après un deux-points.</li>
<li><b>Autorise-le dans le pare-feu</b><br>Sur Windows, autorise le serveur sur les réseaux privés. Sur Ubuntu avec le pare-feu activé : <code>sudo ufw allow 8095/tcp</code></li>
<li><b>Garde une adresse IP fixe</b><br>Réserve l’adresse de l’ordinateur du serveur dans ton routeur (réservation DHCP ou IP statique). Sinon, elle risque de changer plus tard et les cibles ne trouveront plus le serveur.</li></ol>
<p>Pour vérifier, ouvre <code>http://192.168.1.50:8095/api/v1/info</code> dans un navigateur sur un autre ordinateur. Si tu vois du texte, le serveur est joignable.</p>

</details>

<details>
<summary><b>Par internet : quelle solution choisir ?</b></summary>

<p>Si des joueurs se connectent depuis d’autres villes ou réseaux, il y a deux solutions :</p><table>
<thead><tr><th></th><th>Cloudflare Tunnel</th><th>DDNS et redirection de port</th></tr></thead><tbody>
<tr><td>De quoi as-tu besoin ?</td><td>de ton propre domaine et d’un compte Cloudflare gratuit</td><td>d’une adresse IP publique et d’un accès au routeur</td></tr>
<tr><td>Réglage du routeur</td><td>pas nécessaire</td><td>nécessaire</td></tr>
<tr><td>Tableau de bord chiffré</td><td>oui (https)</td><td>non (http)</td></tr>
<tr><td>Adresse sur les cibles</td><td><code>play.myclub.com</code></td><td><code>http://myclub.duckdns.org:8095</code></td></tr></tbody></table>
<p>Si tu as un domaine, nous conseillons Cloudflare Tunnel. Dans les deux cas, le tableau de bord est aussi accessible depuis internet ; utilise donc un mot de passe long et unique.</p>

</details>

<details>
<summary><b>Par internet avec Cloudflare Tunnel</b></summary>

<ol>
<li><b>Ajoute ton domaine à Cloudflare</b><br>Crée un compte, ajoute le domaine et, chez ton fournisseur de domaine, remplace les serveurs de noms par ceux que Cloudflare te donne.</li>
<li><b>Crée un tunnel</b><br>Dans le tableau de bord Cloudflare : Networking → Tunnels → Create a tunnel. Donne-lui un nom, choisis le système de l’ordinateur du serveur et exécute sur cet ordinateur la commande que tu reçois.</li>
<li><b>Relie-le au serveur</b><br>Dans l’onglet Routes du tunnel : Add route → Published application. Utilise un sous-domaine, par exemple <code>play</code>, et règle le Service URL sur <code>http://localhost:8095</code></li>
<li><b>Saisis l’adresse sur les cibles</b><br>Réglages → Jeu en ligne : <code>play.myclub.com</code>. Ni port ni <code>http://</code> ne sont nécessaires.</li>
<li><b>Vérifie</b><br>Avec les données mobiles, ouvre <code>https://play.myclub.com/api/v1/info</code></li></ol>
<p>Si tu utilises aussi une connexion Cloudflare Access, applique-la seulement au chemin <code>/admin</code>. Sur toute l’adresse, elle bloquerait aussi les cibles.</p>
<p>Les menus de Cloudflare peuvent changer. Le guide actuel : <a href="https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/">documentation Cloudflare</a>.</p>

</details>

<details>
<summary><b>Par internet avec DDNS et redirection de port</b></summary>

<ol>
<li><b>Vérifie que tu as une adresse IP publique</b><br>Compare l’adresse IP externe (WAN) de ton routeur avec celle qu’affiche une page du type « quelle est mon IP ». Si elles diffèrent, ton fournisseur te donne une adresse partagée (CGNAT) et la redirection de port ne marchera pas. Demande une adresse IP publique ou utilise Cloudflare Tunnel.</li>
<li><b>Prends un nom DDNS</b><br>L’adresse IP de ta connexion peut changer, mais le nom mène toujours à l’adresse actuelle. Beaucoup de routeurs le proposent (menu DDNS ou DNS dynamique), ou tu peux utiliser un service gratuit comme DuckDNS. Ton nom ressemblera à ceci : <code>myclub.duckdns.org</code></li>
<li><b>Garde fixe l’adresse IP locale du serveur</b><br>Dans le routeur, avec une réservation DHCP.</li>
<li><b>Redirige le port</b><br>Dans le menu Redirection de port du routeur : port externe 8095, TCP → adresse IP locale de l’ordinateur du serveur, port 8095.</li>
<li><b>Saisis l’adresse sur les cibles</b><br>Réglages → Jeu en ligne : <code>http://myclub.duckdns.org:8095</code>. Ici, il faut à la fois <code>http://</code> au début et le port à la fin.</li>
<li><b>Vérifie</b><br>Avec les données mobiles, ouvre <code>http://myclub.duckdns.org:8095/api/v1/info</code></li></ol>
<p>Les échanges entre les cibles et le serveur restent chiffrés, mais pas le tableau de bord. Ne te connecte au tableau de bord que depuis le réseau local.</p>
<p>Au club, garde l’adresse IP locale sur les cibles, car beaucoup de routeurs ne permettent pas d’atteindre l’adresse externe depuis l’intérieur.</p>

</details>

<details>
<summary><b>Si ça ne marche pas</b></summary>

<table><thead><tr><th>Ce que tu vois</th><th>Ce qu’il faut vérifier</th></tr></thead><tbody>
<tr><td>La cible ne trouve pas le serveur</td><td>Le serveur tourne-t-il, l’adresse et le port sont-ils bons, et le pare-feu l’autorise-t-il ?</td></tr>
<tr><td>Ça marchait hier, mais plus aujourd’hui</td><td>L’adresse IP de l’ordinateur du serveur a peut-être changé. Réserve-la dans le routeur.</td></tr>
<tr><td>Ça marche par câble mais pas en Wi-Fi</td><td>Les réseaux invités isolent généralement les appareils. Connecte-toi au même réseau.</td></tr>
<tr><td>Ça marche au club mais pas de l’extérieur</td><td>Ton adresse IP est-elle publique, et la redirection de port mène-t-elle au bon ordinateur ?</td></tr>
<tr><td>Le nom DDNS ne se connecte pas</td><td>L’adresse commence-t-elle par <code>http://</code> et finit-elle par <code>:8095</code> ?</td></tr>
<tr><td>« Le port est occupé »</td><td>Un serveur tourne déjà, ou un autre programme utilise ce port. Tu peux le changer dans les Réglages.</td></tr></tbody></table>

</details>

**Toujours un blocage ?** Demande sur [Discord](https://offlinedarts.hu/discord) ou écris à [hello@offlinedarts.hu](mailto:hello@offlinedarts.hu).

