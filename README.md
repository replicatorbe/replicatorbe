<div align="center">

### Jérôme Fafchamps — `sMug`

**Systèmes & sécurité.** Modération IRC à grande échelle, détection d'abus,
domotique. PHP, Python, Go, Java, Kotlin. Basé à Bruxelles. 🇧🇪

[![Site](https://img.shields.io/badge/fafchamps.be-0a0a0a?style=for-the-badge&logo=hackthebox&logoColor=white)](https://www.fafchamps.be)
[![Jeedom](https://img.shields.io/badge/33_plugins_Jeedom-3ba55d?style=for-the-badge)](https://github.com/replicatorbe/jeedom-plugins)
[![IRC](https://img.shields.io/badge/13_projets_IRC-6d3fbf?style=for-the-badge)](https://github.com/replicatorbe/irc-stack)
[![Wolfplex](https://img.shields.io/badge/Wolfplex-f5a623?style=for-the-badge)](https://www.wolfplex.org)

</div>

---

Deux sujets occupent l'essentiel de ce compte. Chacun a son index, qui présente
les projets un par un plutôt que de vous laisser deviner dans la liste des
dépôts.

### 🏠 [**jeedom-plugins**](https://github.com/replicatorbe/jeedom-plugins) — domotique

Trente-trois plugins libres pour [Jeedom](https://jeedom.com), en PHP pour
l'essentiel. Trente n'installent **rien** ; les trois autres (un terminal,
ESPHome, un pont Matter) ne pouvaient pas faire autrement, et le disent.
Caméras, portier et alarme Ajax, présence, solaire et compteur P1, chauffage et
clim, Shelly et balises Bluetooth par MQTT, ESPHome, Google Home par Matter,
TV, Sonos, LED, lumières et volets qui suivent le soleil, un second dashboard,
des écrans muraux ESP32.

Et cinq plugins **spécifiquement belges**, parce que l'écosystème Jeedom
s'arrête souvent à la frontière : météo officielle de l'IRM/KMI, calendrier des
collectes de déchets, trains SNCB/NMBS pour navetteurs, pannes de courant ORES
et coupures d'eau SWDE.

Autour, un firmware ESP32 et deux applications Android TV en Kotlin : la
maison à la télécommande, et les caméras Dahua sur la TV.

### 🛰️ [**irc-stack**](https://github.com/replicatorbe/irc-stack) — IRC et modération

Treize projets écrits entre 2002 et 2026 pour des tchats francophones ouverts
aux visiteurs anonymes — le contexte le plus exigeant qui soit : pas
d'inscription, donc des bots, des VPN, des multi-comptes et des contenus à
filtrer en continu.

Robots de sécurité branchés comme serveur lié à l'IRCd, détection de
contournement de ban, journalisation et corrélation d'empreintes, BNC qui
transmet la vraie IP, passerelles web, et quelques pièces de musée. Fil
conducteur : **ne jamais perdre l'IP réelle**, et décider avant l'entrée plutôt
que sanctionner après.

---

### Ailleurs sur ce compte

| Projet | De quoi il s'agit |
|:---|:---|
| [**fafchamps.be**](https://github.com/replicatorbe/fafchamps.be) | Mon site : page unique statique, thème terminal, activité GitHub alimentée par un cron PHP |
| [**kiosk-dashboard**](https://github.com/replicatorbe/kiosk-dashboard) | Affichage kiosk Chromium bi-écran sous X11, avec relance auto et reprise après coupure réseau |
| [**ninjaOneScriptPS**](https://github.com/replicatorbe/ninjaOneScriptPS) | Scripts PowerShell pour NinjaOne RMM : supervision, remédiation, automatisation de postes Windows |
| [**disc-cloud-tracker**](https://github.com/replicatorbe/disc-cloud-tracker) | Petit endpoint PHP de télémétrie et position GPS pour routeur Teltonika RUT955 |
| [**pythonKioskWindows**](https://github.com/replicatorbe/pythonKioskWindows) | Snippets de mode kiosk sous Windows |

Deux ancêtres, gardés pour l'histoire : [phpDahuaToJeedomBridge](https://github.com/replicatorbe/phpDahuaToJeedomBridge)
et [phpSolplanetJeedom](https://github.com/replicatorbe/phpSolplanetJeedom) — les
scripts bricolés qui ont fini par devenir de vrais plugins.

---

### Comment je travaille

- **Pas de dépendance si on peut s'en passer.** Un plugin qui exige `pip` ou `composer` à l'installation est un plugin qui cassera un jour. Quand on ne peut vraiment pas, elle s'installe depuis Jeedom, et c'est dit clairement.
- **Les modes de panne se choisissent.** Chaque contrôle échoue dans un sens décidé à l'avance, et documenté : fermé quand un faux négatif coûte plus cher, ouvert quand c'est l'inverse.
- **Rien n'est effacé en cas d'erreur.** Une source indisponible laisse la dernière valeur connue en place. Un plugin ne ment pas par zéro.
- **La logique métier se teste hors ligne.** Sans box, sans base, sans matériel — sinon elle n'est pas testée.
- **Publier plutôt que perdre.** Les services ferment, les réseaux sont démantelés. Le code est nettoyé de ce qui était propre au site, puis publié — y compris quand il est vieux, à condition de le dire.

---

### Hors de ce compte

[**Wolfplex**](https://www.wolfplex.org) — le hackerspace, dont les projets
vivent sous l'organisation [@wolfplex](https://github.com/wolfplex) : l'API du
site, des extensions MediaWiki et le thème du wiki. Le code y est collectif,
pas le mien.

---

<div align="center">

[**www.fafchamps.be**](https://www.fafchamps.be)

</div>
