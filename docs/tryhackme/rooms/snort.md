[🏠 Accueil](../../index.md) › [TryHackMe](../index.md) › Snort

# 🐷 TryHackMe — Snort

| | |
|---|---|
| **Plateforme** | TryHackMe |
| **Room** | Snort |
| **Difficulté** | 🟩 Easy |
| **Catégorie** | Blue Team · IDS/IPS · Analyse réseau |
| **Outils** | `snort` · `tcpdump` (lecture de PCAP) · `nano` |
| **Objectif** | Apprendre à utiliser Snort dans ses 4 modes (sniffer, logger, IDS/IPS, PCAP) et à écrire des règles |

> ⚠️ Writeup à but strictement éducatif. Les chemins et les numéros de log (`snort.log.XXXXXXXXXX`) peuvent varier d'une VM à l'autre.

---

## 📖 Contexte

Snort est un IDS/IPS open source (Cisco). Il inspecte le trafic réseau et le compare à un jeu de **règles** pour détecter ou bloquer des comportements suspects.

- **IDS** (Intrusion Detection System) : observe et alerte, ne touche pas au trafic.
- **IPS** (Intrusion Prevention System) : placé *en ligne*, peut aussi **bloquer** ce qu'il détecte.

La room est organisée autour de 4 modes d'utilisation et de la syntaxe des règles :

```mermaid
flowchart LR
    A[Trafic réseau / PCAP] --> B{Mode Snort}
    B -->|-v -d -e -X| C[1. Sniffer<br/>affichage à l'écran]
    B -->|-l -K ASCII| D[2. Packet Logger<br/>écriture sur disque]
    B -->|-c snort.conf -A| E[3. IDS/IPS<br/>règles + alertes]
    B -->|-r / --pcap-*| F[4. PCAP Investigation<br/>analyse hors ligne]
    E --> G[Règles local.rules<br/>alert proto src dst options]
    F --> G
```

---

## 🔎 Task 2 — Mise en place de la VM

### Environnement

La VM est lancée depuis TryHackMe (split view). Les fichiers d'exercices sont dans :

```bash
cd ~/Desktop/Task-Exercises
ls
```

Un **générateur de trafic** est disponible dans `Task-Exercises`. Il sert à produire du trafic pour chaque exercice : on le lance avec `sudo`, un menu s'ouvre, on choisit `TASK-X Exercise`, puis un terminal affiche le flux.

```bash
sudo ./traffic-generator.sh
```

> Chaque flux est prévu pour **un exercice précis** : lance Snort **avant** le script, et ne coupe pas Snort tant que le script n'est pas terminé.

Le dossier `Task-Exercises` contient deux sous-dossiers : `Config-Sample` (exemples de fichiers de configuration, Snort est installé dans `/etc/snort`) et `Exercise-Files` (un dossier par task avec pcap, logs et règles).

---

## 🛡️ Task 3 — Introduction à IDS/IPS

Task de cours avec 7 questions. Les notions à retenir :

| Sigle | Signification | Rôle |
|---|---|---|
| **HIDS** | Host-based IDS | Détecte sur **une machine** |
| **NIDS** | Network-based IDS | Détecte sur **le réseau** |
| **HIPS** | Host-based IPS | Détecte **et bloque** sur une machine |
| **NIPS** | Network-based IPS | Détecte **et bloque** sur le réseau |
| **NBA** | Network Behaviour Analysis | Détecte les **anomalies** par rapport à un comportement normal |

| Question | Réponse |
|---|---|
| Type qui arrête les menaces sur une machine locale | `HIPS` |
| Type qui détecte les menaces sur un réseau local | `NIDS` |
| Type qui détecte les menaces sur une machine locale | `HIDS` |
| Type qui arrête les menaces sur un réseau local | `NIPS` |
| Solution qui détecte les anomalies sur le réseau | `NBA` |
| Selon la description officielle, quel type de NIPS est Snort ? | `full-blown` |
| Autre nom de la période d'entraînement du NBA | `baselining` |

---

## 🔎 Task 4 — Première interaction avec Snort

### Vérifier la version de Snort

```bash
snort -V
```

`-V` affiche la version et le numéro de build (ligne `Version 2.9.7.0 GRE (Build ...)`).

### Tester une configuration

```bash
sudo snort -c /etc/snort/snort.conf -T
```

| Option | Rôle |
|---|---|
| `-c` | Fichier de configuration à utiliser |
| `-T` | Mode **test** : valide la config sans lancer l'analyse |

La sortie liste notamment le **nombre de règles chargées**. On refait la même chose avec la seconde config fournie :

```bash
sudo snort -c /etc/snort/snortv2.conf -T
```

### Tableau récapitulatif

| Question | Commande | Réponse |
|---|---|---|
| Numéro de build | `snort -V` | `149` |
| Règles chargées (`snort.conf`) | `snort -c /etc/snort/snort.conf -T` | `4151` |
| Règles chargées (`snortv2.conf`) | `snort -c /etc/snort/snortv2.conf -T` | `1` |

---

## 👃 Task 5 — Mode 1 : Sniffer

Le mode sniffer lit le trafic en direct et l'affiche dans le terminal, comme `tcpdump`.

### Options principales

| Option | Effet |
|---|---|
| `-v` | Verbose : en-têtes TCP/IP uniquement |
| `-d` | Affiche aussi la charge utile (payload) |
| `-e` | Affiche les en-têtes de la couche liaison (Ethernet) |
| `-X` | Affiche le paquet complet en hexadécimal |
| `-i <iface>` | Interface à écouter (ex. `eth0`) |

### Commandes

```bash
# En-têtes TCP/IP
sudo snort -v

# En-têtes + payload
sudo snort -vd

# Tout : en-têtes + payload + couche 2
sudo snort -vde

# Paquet complet en hexa
sudo snort -X

# Spécifier l'interface
sudo snort -v -i eth0
```

On lance Snort, puis on exécute le générateur de trafic pour voir les paquets défiler. `Ctrl+C` arrête la capture et affiche le **résumé** (paquets reçus, par protocole, etc.).

**Réponse :** aucune question à saisir, il suffit de cliquer sur **Check**.

---

## 🗂️ Task 6 — Mode 2 : Packet Logger

Ici Snort **écrit** les paquets sur le disque au lieu de les afficher.

### Options principales

| Option | Effet |
|---|---|
| `-l <dir>` | Répertoire de logs (`-l .` = répertoire courant) |
| `-K ASCII` | Logs lisibles : un dossier par IP, un fichier par flux |
| `-r <fichier>` | **Lire** un fichier de log/PCAP |
| `-n <N>` | S'arrêter après N paquets |
| `-dev` | Raccourci pour `-d -e -v` |

> `sudo` est nécessaire : sans lui, Snort ne peut pas écrire les logs.

### Générer les logs en mode ASCII

```bash
cd ~/Desktop/Task-Exercises/Exercise-Files/TASK-6   # chemin à adapter
sudo snort -dev -K ASCII -l .
```

On lance ensuite le générateur de trafic (`TASK-6 Exercise`), on attend la fin, puis `Ctrl+C`.

```bash
ls
```

Snort a créé un dossier par adresse IP. Dans chaque dossier, un fichier par flux, nommé `PROTO:portsrc-portdst` (par exemple `UDP:3009-53`).

```bash
cd 145.254.160.237
ls
```

**Q1 — Port source utilisé pour joindre le port 53 : `3009`** (fichier `UDP:3009-53`).

### Lire un log binaire

Sans `-K ASCII`, Snort écrit un fichier binaire `snort.log.<timestamp>` lisible avec `-r` :

```bash
sudo snort -r snort.log.1640048004 -n 10
```

`-n 10` limite la lecture aux **10 premiers paquets**, ce qui permet de s'arrêter exactement sur le paquet voulu.

**Q2 — IP ID du 10e paquet**

```bash
sudo snort -r snort.log.1640048004 -n 10
```

On lit le champ `ID:` de l'en-tête IP du **dernier** paquet affiché → `49313`.

**Q3 — Referer du 4e paquet**

```bash
sudo snort -r snort.log.1640048004 -n 4 -dv
```

L'option `-d` fait apparaître le payload HTTP, où se trouve l'en-tête `Referer:` → `http://www.ethereal.com/development.html`.

**Q4 — Numéro d'acquittement (Ack) du 8e paquet**

```bash
sudo snort -r snort.log.1640048004 -n 8
```

On lit `Ack:` dans l'en-tête TCP du dernier paquet → `0x38AFFFF3`.

**Q5 — Nombre de paquets TCP port 80**

Snort accepte les filtres **BPF**, comme `tcpdump` :

```bash
sudo snort -r snort.log.1640048004 'tcp and port 80'
```

Le résumé final donne le nombre de paquets TCP traités → `41`.

### Tableau récapitulatif

| Question | Réponse |
|---|---|
| Port source | `3009` |
| IP ID du 10e paquet | `49313` |
| Referer du 4e paquet | `http://www.ethereal.com/development.html` |
| Ack du 8e paquet | `0x38AFFFF3` |
| Paquets TCP port 80 | `41` |

---

## 🚨 Task 7 — Mode 3 : IDS/IPS

On charge un fichier de configuration (donc des règles) et Snort génère des **alertes**.

### Options principales

| Option | Effet |
|---|---|
| `-c <conf>` | Fichier de configuration |
| `-T` | Tester la config |
| `-N` | Désactive le logging des paquets (alertes seules) |
| `-D` | Lance Snort en arrière-plan (daemon) |
| `-A <mode>` | Mode d'alerte |
| `-q` | Quiet : n'affiche pas la bannière |

### Modes d'alerte (`-A`)

| Mode | Comportement |
|---|---|
| `console` | Alerte courte à l'écran |
| `cmg` | Alerte + en-têtes + payload en hexa/texte |
| `fast` | Alerte courte dans un fichier `alert` |
| `full` | Alerte complète dans un fichier `alert` |
| `none` | Pas d'alerte |

### Mode IPS (inline)

```bash
sudo snort -c /etc/snort/snort.conf -q -Q --daq afpacket -i eth0:eth1 -A full
```

- `-Q` : active le mode inline.
- `--daq afpacket` : module d'acquisition de données (DAQ) pour relier deux interfaces.
- Pour **bloquer**, les règles doivent utiliser `drop` / `reject` au lieu de `alert`.

### Exercice

```bash
cd ~/Desktop/Task-Exercises/Exercise-Files/TASK-7   # chemin à adapter
sudo snort -c /etc/snort/snort.conf -A full -l . 
```

Puis on lance le générateur de trafic (`TASK-7 Exercise`) et on exploite le **résumé** et le fichier `alert` produits.

| Question | Réponse |
|---|---|
| Nombre de méthodes HTTP GET détectées | `2` |
| Question suivante | Pas de réponse, **Check** |

---

## 📦 Task 8 — Mode 4 : PCAP Investigation

On rejoue des captures existantes. C'est le mode le plus utile en analyse post-incident.

### Options principales

| Option | Effet |
|---|---|
| `-r <pcap>` | Lire un fichier PCAP |
| `--pcap-list="a.pcap b.pcap"` | Lire **plusieurs** fichiers à la suite |
| `--pcap-show` | Afficher le nom du fichier en cours de lecture |
| `--pcap-dir=<dir>` | Lire tous les PCAP d'un dossier |
| `--pcap-filter="*.pcap"` | Filtrer les fichiers à lire |
| `--pcap-loop <N>` | Rejouer N fois |

### Commande de base

```bash
cd ~/Desktop/Task-Exercises/Exercise-Files/TASK-8   # chemin à adapter
sudo snort -c /etc/snort/snort.conf -A full -l . -r mx-1.pcap
```

À la fin, Snort affiche un **résumé** : on y lit le nombre d'alertes, de segments TCP en file, de headers HTTP extraits, etc. Le fichier `alert` généré dans le dossier (`-l .`) permet ensuite de détailler.

### Questions

**Q1 — Alertes sur `mx-1.pcap` (config par défaut) : `170`**

```bash
sudo snort -c /etc/snort/snort.conf -A full -l . -r mx-1.pcap
```

Dans le résumé, on repère la section `Action Stats` → `Alerts`.

**Q2 — TCP Segments Queued : `18`**

Même exécution, on lit la section **Stream** du résumé (`Segments Queued`).

**Q3 — HTTP response headers extraits : `3`**

Même exécution, section **HTTP Inspect** (`HTTP response headers extracted`).

**Q4 — Alertes sur `mx-1.pcap` avec `snortv2.conf` : `68`**

```bash
sudo snort -c /etc/snort/snortv2.conf -A full -l . -r mx-1.pcap
```

> Moins d'alertes qu'avec la config par défaut : `snortv2.conf` charge beaucoup moins de règles.

**Q5 — Alertes sur `mx-2.pcap` (config par défaut) : `340`**

```bash
sudo snort -c /etc/snort/snort.conf -A full -l . -r mx-2.pcap
```

**Q6 — Paquets TCP détectés sur `mx-2.pcap` : `82`**

Même exécution, section de répartition par protocole du résumé.

**Q7 — Alertes sur `mx-2.pcap` + `mx-3.pcap` : `1020`**

```bash
sudo snort -c /etc/snort/snort.conf -A full -l . --pcap-list="mx-2.pcap mx-3.pcap"
```

### Tableau récapitulatif

| Question | Réponse |
|---|---|
| Alertes `mx-1` (défaut) | `170` |
| TCP Segments Queued | `18` |
| HTTP response headers | `3` |
| Alertes `mx-1` avec `snortv2.conf` | `68` |
| Alertes `mx-2` | `340` |
| Paquets TCP `mx-2` | `82` |
| Alertes `mx-2` + `mx-3` | `1020` |

> 💡 Entre deux exécutions, pense à vider les logs (`rm -f alert snort.log.*`), sinon le fichier `alert` s'accumule et on s'emmêle dans les comptes.

---

## ✍️ Task 9 — Structure des règles Snort

### Anatomie d'une règle

```
alert tcp any any <> any 80 (msg:"Exemple"; flags:S; sid:100001; rev:1;)
└─┬─┘ └┬┘ └┬┘ └┬┘ └┬┘ └┬┘ └──────────────────┬───────────────────────┘
action proto IP  port dir IP port         options
```

| Élément | Signification |
|---|---|
| **Action** | `alert`, `log`, `pass`, `drop`, `reject`... |
| **Protocole** | `tcp`, `udp`, `icmp`, `ip` |
| **IP / port source** | `any`, une IP, un CIDR, `!IP` pour exclure |
| **Direction** | `->` (un sens), `<>` (bidirectionnel) |
| **IP / port destination** | idem |
| **Options** | Entre parenthèses, séparées par `;` |

### Options de règle utiles

| Option | Rôle |
|---|---|
| `msg` | Message affiché dans l'alerte |
| `sid` | Identifiant unique : `≤ 99` réservés, `100–999 999` règles livrées avec Snort, `≥ 1 000 000` règles créées par l'utilisateur (la room utilise `100001+` dans ses exemples) |
| `rev` | **Numéro de révision** de la règle (versionnage) |
| `id` | Champ IP ID |
| `flags` | Flags TCP (`S`, `A`, `PA`, `F`...) |
| `content` | Chaîne à rechercher dans le payload |
| `sameip` | Source et destination identiques |
| `dsize` | Taille du payload |

### Où écrire les règles

Dans la room, le dossier `TASK-9` contient déjà un `local.rules` et le `task9.pcap`. On édite ce fichier, puis on teste **uniquement ces règles** sur la capture :

```bash
cd ~/Desktop/Task-Exercises/Exercise-Files/TASK-9   # chemin à adapter
sudo nano local.rules
sudo snort -c local.rules -A full -l . -r task9.pcap
```

(En production, le fichier est `/etc/snort/rules/local.rules`.)

Entre deux questions, l'énoncé demande de **vider le fichier `alert`** et de **commenter l'ancienne règle** avec `#`, pour ne pas mélanger les résultats :

```bash
rm -f alert snort.log.*
```

### Q1 — Filtrer l'IP ID `35369`

```
alert icmp any any <> any any (msg:"IPID 35369"; id:35369; sid:100001; rev:1;)
```

```bash
sudo snort -c local.rules -A full -l . -r task9.pcap
```

L'alerte (fichier `alert`) indique le type de paquet (ICMP) → **`TIMESTAMP REQUEST`**.

### Q2 — Paquets avec le flag SYN

```
alert tcp any any <> any any (msg:"SYN"; flags:S; sid:100002; rev:1;)
```

→ **`1`** paquet détecté (lu dans le résumé : `Alerts`).

### Q3 — Paquets avec Push-Ack

```
alert tcp any any <> any any (msg:"PUSH-ACK"; flags:PA; sid:100003; rev:1;)
```

→ **`216`** paquets.

### Q4 — Paquets UDP avec même IP source et destination

```
alert udp any any <> any any (msg:"Same IP"; sameip; sid:100004; rev:1;)
```

→ **`7`** paquets.

### Q5 — Option à changer après modification d'une règle

Énoncé : *un analyste a modifié avec succès une règle existante, quelle option doit-il changer ensuite ?* C'est le numéro de révision : **`rev`**.

### Tableau récapitulatif

| Question | Règle | Réponse |
|---|---|---|
| Q1 | `id:35369` | `TIMESTAMP REQUEST` |
| Q2 | `flags:S` | `1` |
| Q3 | `flags:PA` | `216` |
| Q4 | `sameip` (UDP) | `7` |
| Q5 | option à changer après modification | `rev` |

---

## 🧠 Task 10 — Snort2 Operation Logic : points à retenir

Task de cours, sans question.

### Composants de Snort

| Composant | Rôle |
|---|---|
| **Packet Decoder** | Collecte les paquets et les prépare |
| **Pre-processors** | Organisent et modifient les paquets pour le moteur de détection |
| **Detection Engine** | Analyse les paquets en appliquant les règles |
| **Logging and Alerting** | Génère les logs et les alertes |
| **Outputs and Plugins** | Modules de sortie (syslog, MySQL...) et plugins |

### Types de règles

- **Community Rules** : gratuites (GPLv2), sans inscription.
- **Registered Rules** : gratuites, avec inscription, avec 30 jours de retard.
- **Subscriber Rules** : payantes, mises à jour deux fois par semaine.

Fichiers importants : `snort.conf` (configuration principale) et `local.rules` (règles de l'utilisateur).

> Ne jamais remplacer sa configuration existante : on la **modifie à la main** ou on met à jour les règles avec des outils dédiés, pour éviter erreurs et plantages.

### Lecture de `snort.conf`

```bash
sudo gedit /etc/snort/snort.conf
```

| Étape | Contenu | Exemples |
|---|---|---|
| **#1 Network variables** | Périmètre de détection et chemins | `HOME_NET`, `EXTERNAL_NET`, `RULE_PATH` |
| **#2 Decoder** | Mode IPS et DAQ | `config daq: afpacket`, `config daq_mode: inline` |
| **#6 Output plugins** | Format des logs et alertes | `config logdir: /var/logs/snort` |
| **#7 Ruleset** | Fichiers de règles à inclure | `include $RULE_PATH/local.rules` |

Un `#` commente une ligne : il faut le retirer pour activer une règle ou une inclusion.

### Modules DAQ

Libraries d'entrée/sortie des paquets : **PCAP** (mode sniffer par défaut), **Afpacket** (mode inline/IPS), **Ipq**, **Nfq**, **Ipfw**, **Dump**. Les deux plus utilisés sont `pcap` et `afpacket`.

**Réponse :** aucune, cliquer sur **Check**.

## 🏁 Task 11 — Conclusion

Aucune question. À retenir :

- Maîtriser les bases avant de créer des règles avancées.
- Ajouter les options **une par une** pour repérer les erreurs de syntaxe.
- Ne pas réinventer la roue : réutiliser ou adapter une règle existante.
- **Sauvegarder** les fichiers de configuration avant de les modifier.
- Ne jamais supprimer une règle qui marche : la **commenter**.
- **Tester** une règle avant de la passer en production.

La room propose aussi la **Snort cheat sheet** officielle (PDF) et enchaîne sur *Snort Challenge – The Basics*.

---

## 🗝️ Récapitulatif des réponses

| Task | Question | Réponse |
|---|---|---|
| 3 | Machine locale (stop) | `HIPS` |
| 3 | Réseau local (détection) | `NIDS` |
| 3 | Machine locale (détection) | `HIDS` |
| 3 | Réseau local (stop) | `NIPS` |
| 3 | Détection d'anomalies | `NBA` |
| 3 | Type de NIPS (description officielle) | `full-blown` |
| 3 | Période d'entraînement NBA | `baselining` |
| 4 | Numéro de build | `149` |
| 4 | Règles chargées (`snort.conf`) | `4151` |
| 4 | Règles chargées (`snortv2.conf`) | `1` |
| 5 | — | *(Check)* |
| 6 | Port source | `3009` |
| 6 | IP ID du 10e paquet | `49313` |
| 6 | Referer | `http://www.ethereal.com/development.html` |
| 6 | Ack du 8e paquet | `0x38AFFFF3` |
| 6 | Paquets TCP port 80 | `41` |
| 7 | Méthodes HTTP GET | `2` |
| 8 | Alertes `mx-1` | `170` |
| 8 | TCP Segments Queued | `18` |
| 8 | HTTP response headers | `3` |
| 8 | Alertes `mx-1` + `snortv2` | `68` |
| 8 | Alertes `mx-2` | `340` |
| 8 | Paquets TCP `mx-2` | `82` |
| 8 | Alertes `mx-2` + `mx-3` | `1020` |
| 9 | IP ID `35369` | `TIMESTAMP REQUEST` |
| 9 | SYN | `1` |
| 9 | Push-Ack | `216` |
| 9 | `sameip` UDP | `7` |
| 9 | Option à changer après modification | `rev` |
| 10 · 11 | — | *(Check)* |

---

## 🎯 Points clés

- **`-r` + `-n N`** est la méthode la plus fiable pour répondre aux questions du type "le N-ième paquet" : on limite la lecture et on regarde le dernier paquet affiché.
- **Les filtres BPF** (`'tcp and port 80'`) marchent avec Snort comme avec `tcpdump`, sans toucher aux règles.
- **Config ≠ règles** : `-c snort.conf` charge toute la chaîne (préprocesseurs, règles communautaires...), alors que `-c local.rules` ne teste que tes propres règles. D'où l'écart énorme d'alertes entre `snort.conf` (170) et `snortv2.conf` (68) sur le même PCAP.
- **Vider les logs entre deux essais** : un fichier `alert` qui s'accumule fausse les comptes.
- **`sid` unique** pour chaque règle locale, et **`rev`** à incrémenter à chaque modification.
- **`-A console`** pour itérer vite sur une règle, **`-A full -l .`** quand on veut un fichier d'alertes détaillé.
- **IDS vs IPS** : la détection n'est qu'une action (`alert`). Le blocage demande le mode inline (`-Q`) et des actions `drop`/`reject`.

---

[⬅️ Précédent](../index.md) · [🏠 Index TryHackMe](../index.md) · [➡️ Suivant](../index.md)
