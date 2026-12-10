# Dépôt de paquets de Korin Linux

Les dépôts apt de [Korin Linux](https://github.com/stephaneweg/korin-linux) (Debian Trixie), servis par GitHub
Pages, et les catalogues des logiciels que l'assistant de premier démarrage et la Logithèque proposent. Un dossier
par plateforme, chacun un dépôt apt complet :

| Dossier | Plateforme | Adresse |
|---|---|---|
| `pi4/` | Raspberry Pi 4 (arm64) | `https://stephaneweg.github.io/korin-linux-packages/pi4` |
| `x86_64/` | PC (amd64), à venir | `https://stephaneweg.github.io/korin-linux-packages/x86_64` |

Dans chacun :

| Chemin | Contenu |
|---|---|
| `dists/`, `pool/` | le dépôt apt (signé), les paquets `.deb` des apps de Korin |
| `catalog.ini` | le catalogue : catégories, logiciels, paquets |

`korin-linux.asc`, à la racine : la clé publique qui signe les deux dépôts.

Ce dépôt est **écrit par les scripts de construction de korin-linux** : ne pas l'éditer à la main.
