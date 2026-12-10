# Dépôt de paquets de Korin Linux

Le dépôt apt de [Korin Linux](https://github.com/stephaneweg/korin-linux) (Debian Trixie arm64 pour le
Raspberry Pi 4), servi par GitHub Pages, et le catalogue des logiciels que l'assistant de premier démarrage et la
Logithèque proposent.

Ce dépôt est **écrit par les scripts de construction de korin-linux** : ne pas l'éditer à la main.

| Chemin | Contenu |
|---|---|
| `dists/`, `pool/` | le dépôt apt (signé), les paquets `.deb` des apps de Korin |
| `catalog.ini` | le catalogue : catégories, logiciels, paquets |
| `korin-linux.asc` | la clé publique qui signe le dépôt |
