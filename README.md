# Carnet de bord La Réunion 2027

Carnet de voyage (3 → 18 août 2027) : carte interactive de l'île, réservations faites et à faire,
propositions de voitures, plongée et sorties avec liens de réservation. Page HTML autonome
(`carnet-reunion.html` + dossier `img/`), servie par nginx.

## En local (test)

Ouvrir `carnet-reunion.html` dans le navigateur (le dossier `img/` doit rester à côté).

## Sur le serveur (Docker)

```
git pull
docker compose up -d --build
```
Accessible depuis le réseau local sur `http://<ip-du-serveur>:8092` (port modifiable via `HOST_PORT` ; ne pas le rediriger sur la box : la page contient des références de réservation).
