# Mini CDN sur Containerlab (phases 0 à 4)

Un CDN rapproche les contenus des utilisateurs : des serveurs **edge** gardent des copies en **cache**, et l'**origin** (qui possède les fichiers originaux) n'est contacté que si nécessaire. Containerlab fournit seulement le réseau et les conteneurs. **Toute l'intelligence du CDN est dans `app/server.py`.**

## Architecture

```
            10.0.1.0/24                10.0.11.0/24
  client ───────────────── edge1 ───────────────────┐
     │                       │ 10.0.100.0/24         origin
     │                       │                       │
     └───────────────────── edge2 ───────────────────┘
            10.0.2.0/24                10.0.12.0/24
```

| Nœud | IP(s) | Rôle |
|---|---|---|
| `client` | 10.0.1.1, 10.0.2.1 | envoie les requêtes (`wget`) |
| `edge1` | 10.0.1.2 (clients), 10.0.11.2 (origin), 10.0.100.1 (edge2) | serveur CDN |
| `edge2` | 10.0.2.2 (clients), 10.0.12.2 (origin), 10.0.100.2 (edge1) | serveur CDN |
| `origin` | 10.0.11.1, 10.0.12.1 | tous les fichiers originaux |

Le client n'a **aucun lien** vers l'origin : il passe toujours par un edge. Chaque edge a déjà une interface côté clients et des interfaces internes séparées, ce qui prépare la phase 4.

## Pourquoi cette organisation

- **Un seul `server.py`** pour les trois serveurs : le rôle vient de `config/nodes.json`. Chaque phase ajoute une fonction au même programme, comme dans un vrai edge server.
- **La phase est dans `config/phase`**, relue à chaque requête. Pour passer de la phase 1 à la phase 2, on change un chiffre, sans redéployer.
- **`edgeX/files/`** = contenu propre au nœud (dont `default.png`). **`edgeX/cache/`** = copies récupérées ailleurs. Séparer les deux permet de vider le cache sans toucher au contenu.
- **En-têtes `X-Cache` et `X-Source`** : chaque réponse dit d'où elle vient (`LOCAL`, `HIT`, `MISS`, `FALLBACK` / `local`, `cache`, `origin`, `peer:...`). Ça rend le comportement visible en démo.

## Cloner le projet et le faire tourner chez soi

### Prérequis (une seule fois)

Il faut **Linux** ou **WSL2 (Ubuntu)** sous Windows, avec **Docker Engine installé dans Linux/WSL**. Docker Desktop ne convient pas : Containerlab ne voit pas les ponts réseau de sa VM et échoue avec `Failed to lookup link "br-..."`.

```bash
# Git
sudo apt-get install -y git

# Docker Engine
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER      # puis fermer et rouvrir le terminal
sudo service docker start          # WSL sans systemd ; sinon : sudo systemctl start docker

# Containerlab (doc : https://containerlab.dev/install/)
curl -sL https://containerlab.dev/setup | sudo -E bash -s "all"

# Vérifier
docker info | grep -i "operating system"   # doit afficher Ubuntu, pas Docker Desktop
containerlab version
```

### Cloner et lancer

```bash
cd ~                                   # dans ton home Linux, pas dans /mnt/c (droits et fins de ligne Windows)
git clone <URL_DU_DEPOT> cdn-lab
cd cdn-lab
chmod +x phase.sh test.sh
docker pull alpine:latest && docker pull python:3.11-alpine   # optionnel : évite l'attente au 1er déploiement

sudo containerlab deploy -t topo.clab.yml
./phase.sh 0 && ./test.sh              # 5 vérifications réussies = tout fonctionne
```

Ensuite, enchaîne les phases 1, 2, 3 et 4 (voir la section suivante). Le projet ne dépend de rien d'autre : les images de test sont dans le dépôt et les conteneurs sont téléchargés automatiquement.

### Publier le projet (pour celui qui le partage)

```bash
cd ~/cdn-lab
git add -A && git commit -m "CDN lab: phases 0 to 3"
git branch -M main
git remote add origin <URL_DU_DEPOT>   # dépôt vide créé sur GitHub
git push -u origin main
```

`.gitignore` exclut les caches et `clab-cdn/`. `.gitattributes` force les fins de ligne Linux (LF) pour que les scripts `.sh` marchent aussi après un clone depuis Windows. Le fichier `config/phase` change à chaque `./phase.sh` : remets `./phase.sh 0` avant de commiter pour ne pas publier une phase au hasard.

## Lancer

```bash
cd cdn-lab
chmod +x phase.sh test.sh

# 1. déployer
sudo containerlab deploy -t topo.clab.yml

# 2. choisir une phase (0, 1, 2 ou 3) et tester
./phase.sh 0 && ./test.sh
./phase.sh 1 && ./test.sh
./phase.sh 2 && ./test.sh
./phase.sh 3 && ./test.sh
./phase.sh 4 && ./test.sh

# 3. voir ce que fait chaque serveur
docker logs clab-cdn-edge1
docker logs clab-cdn-edge2
docker logs clab-cdn-origin

# 4. détruire
sudo containerlab destroy -t topo.clab.yml --cleanup
```

Pour une démo à la main (les en-têtes s'affichent avec `-S`) :

```bash
docker exec clab-cdn-client wget -S -O /dev/null http://10.0.1.2/cat.jpg
docker exec clab-cdn-client wget -S -O /dev/null http://10.0.2.2/cat.jpg
```

## Les phases

### Phase 0 : serveur HTTP local
`GET /hello.txt` : le serveur cherche `files/hello.txt`. Trouvé : `200 OK` + contenu + `Content-Type` déduit de l'extension. Absent : `404`. Le serveur vérifie aussi que le chemin résolu reste dans `files/` (sinon `GET /../../etc/passwd` sortirait du dossier) et refuse les listings de dossier.
*Concepts : HTTP GET, 200/404, lecture de fichiers, path traversal.*

### Phase 1 : image par défaut
Fichier absent : le serveur renvoie `files/default.png` (`X-Cache: FALLBACK`). Le client reçoit toujours une image. Ce n'est pas encore un CDN, seulement une gestion d'erreur plus agréable.

### Phase 2 : cache
Ordre : fichiers locaux, puis `cache/`, puis origin.
- **Cache miss** : absent du cache, l'edge le télécharge depuis l'origin, l'écrit dans `cache/` (écriture atomique : fichier temporaire puis `rename`), puis répond.
- **Cache hit** : présent, l'edge répond sans contacter l'origin. `test.sh` le prouve en comptant les requêtes reçues par l'origin.
- Absent aussi de l'origin : image par défaut. Origin injoignable : `502 Bad Gateway`.

### Phase 3 : plusieurs edges
Ordre : fichiers locaux, cache, puis **stratégie** pour choisir la source.
- **Stratégie par défaut** : demander aux voisins (edges), puis à l'origin. Un voisin qui a le fichier évite un aller-retour jusqu'à l'origin.
- **Table de routes** dans `config/nodes.json` : sur `edge1`, `"/video/": "origin"` impose l'origin pour les vidéos (ex. : gros fichiers qu'on ne veut pas dupliquer entre edges). Valeurs possibles : `origin`, `peers`, ou rien pour le défaut.
- **Pas de boucle** : quand un edge interroge son voisin, il envoie `X-CDN-Internal: 1`. Le voisin ne répond alors qu'avec ses fichiers et son cache, sans interroger personne d'autre et sans image par défaut. Sans cette règle, `edge1` et `edge2` pourraient se renvoyer la même demande indéfiniment.
- Le voisin est interrogé même s'il n'a pas le fichier : c'est un aller-retour de plus quand le fichier est nulle part (compromis simple, à citer à l'oral).

## Réponse type à l'oral

« Quand un client demande `/cat.jpg` à edge1, l'edge cherche d'abord dans ses fichiers locaux, puis dans son cache. En cas de miss, il applique sa stratégie : il demande à edge2 (requête interne, sans récursion), puis à l'origin. Il enregistre la réponse dans son cache avant de répondre. La requête suivante est un hit et ne génère aucun trafic interne. »

## Dépannage

| Symptôme | Cause probable | Action |
|---|---|---|
| `Connection refused` | le serveur n'a pas démarré ou a planté | `docker logs clab-cdn-edge1` |
| `No such container` | lab non déployé ou autre nom de lab | `docker ps`, le préfixe doit être `clab-cdn-` |
| `Failed to lookup link "br-..."` | Docker Desktop au lieu de Docker Engine dans WSL | installer Docker Engine dans Ubuntu |
| Les fichiers de `edgeX/cache/` appartiennent à root | normal (écrits depuis le conteneur) | `./phase.sh N` les vide |
| `permission denied ... docker.sock` | ton utilisateur n'est pas dans le groupe `docker` | `sudo usermod -aG docker $USER`, puis rouvrir le terminal |
| `bad interpreter: /usr/bin/env bash^M` | fins de ligne Windows (CRLF) dans les scripts | `sed -i 's/\r$//' *.sh`, ou recloner depuis WSL |
| `./phase.sh: Permission denied` | bit d'exécution absent | `chmod +x phase.sh test.sh` |
| `lab ... already deployed` | un déploiement précédent tourne encore | `sudo containerlab destroy -t topo.clab.yml --cleanup` |
| Conflit de sous-réseau `172.20.20.0/24` | ce réseau est déjà utilisé sur la machine | `sudo containerlab destroy -t topo.clab.yml --cleanup` puis `docker network rm clab`, et ajouter sous `name: cdn` les lignes `mgmt:` et `  ipv4-subnet: 172.20.30.0/24` |
| `apt-get update` échoue (dépôt non signé) | un dépôt tiers cassé (ex. Jenkins) | désactiver ce dépôt dans `/etc/apt/sources.list.d/` |

Note : tous les nœuds ont aussi une interface de management Docker (`eth0`, 172.20.20.0/24) créée par Containerlab. Elle sert à Docker, pas au CDN : les tests utilisent uniquement les IP du plan ci-dessus.

## Phase 4 : séparation des interfaces réseau

L'objectif est de séparer le trafic des utilisateurs
du trafic interne de récupération des contenus.

Chaque edge dispose de trois interfaces :

- eth1 : réception des requêtes des clients.
- eth2 : récupération des contenus depuis l'origin.
- eth3 : échange de contenus entre les edges.

### Implémentation

Le fichier `config/nodes.json` définit l'adresse IP
publique de chaque edge ainsi que les adresses IP
sources utilisées pour joindre les serveurs internes.

En phase 4, les connexions HTTP sortantes sont
établies avec `http.client.HTTPConnection` en utilisant
le paramètre `source_address`.

Cette configuration permet de sélectionner
explicitement l'adresse IP source de la connexion TCP.

Les stratégies de récupération et de mise en cache
de la phase 3 sont conservées.

### Validation

Pour activer et tester la phase 4 :

    ./phase.sh 4
    ./test.sh

Les tests vérifient les fonctionnalités du CDN
ainsi que les interfaces utilisées pour joindre
l'origin et les edges voisins.

Les journaux HTTP confirment également les adresses
IP sources des requêtes internes.

### Résultats des tests

| Phase | Tests réussis | Échecs |
|---|---:|---:|
| 0 - Mickey | 5 | 0 |
| 1 - Minnie | 3 | 0 |
| 2 - Donald | 7 | 0 |
| 3 - Pluto | 8 | 0 |
| 4 - Huey, Dewey, Louie | 12 | 0 |
| Total | 35 | 0 |

Cette séparation des interfaces prépare
l'architecture à une future utilisation d'Anycast.