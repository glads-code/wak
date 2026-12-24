# Repères pour Claude (wak)

Ce fichier est public, comme tout le dépôt : n'y écrire aucun détail interne (noms de machines, adresses, chemins personnels, dépôts privés, secrets).

awk portable, le même sous Linux et sous Windows 11 : wak de Ray Gardner en un seul fichier (`wak.c`), avec nos correctifs. Dépôt fonctionnel, publié tel quel, sans support (issues et pull requests non suivies). Tout est expliqué dans [README.md](README.md) : ne pas le recopier ici.

## Où sont les choses
- `wak.c` : source d'origine (commit `c757c495efdc` de raygard/wak) plus les correctifs décrits dans la section « Correctifs » du README.
- `regex/` : regex de musl 1.2.5 adaptée pour Windows (pas de `regex.h` dans le msvcrt) ; `windows/` : ce qui manque au msvcrt (`getopt_long`, `getline`).
- `essai.rc` : vérification d'un binaire ; `paquets.rc` et `paquets/` : paquets `.deb` et `.rpm`.

## Construire et vérifier
- Linux : `./compiler.rc` compile avec tcc, lance `essai.rc` puis installe par `sudo` dans `/usr/local/bin/wak`. Pour essayer sans installer : `./essai.rc <binaire>`.
- Regex de musl sous Linux : `tcc -std=c99 -D_POSIX_C_SOURCE=200809L -Iregex wak.c regex/*.c -o wak-musl -lm`, puis `./essai.rc ./wak-musl`.
- Windows : commande tcc du README (`C:\tcc-dev`), puis `cmd /c "rcsh essai.rc wak.exe < NUL"`.
- Paquets : `./paquets.rc [version]` (conteneurs Docker jetables, résultat dans `dist/`).

## Règles
- Un correctif s'accompagne de sa description dans le README et d'un point dans `essai.rc` ; le `%check` de `paquets/wak.spec` refait les mêmes points en sh : garder les trois d'accord.
- Les binaires (`wak.exe`, `wak-musl`, `wak.nouveau`, `dist/`) restent hors git ; ils se publient dans les Releases GitHub, empreinte SHA-256 dans les notes de version, seulement à la demande de l'utilisateur.
- Licences : 0BSD (`LICENSE`), MIT pour `regex/` (`regex/COPYRIGHT`).
