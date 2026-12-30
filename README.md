# Bécot House · Lorient

Maquette indépendante de 13 pages. Visuels générés et produits illustratifs. Le formulaire ouvre la messagerie du visiteur. La démo demande aux moteurs de recherche de ne pas l’indexer.

## Modifier le site

Modifier les contenus dans `build.py`, puis lancer `python3 build.py` depuis la racine pour régénérer les pages HTML. Les styles et les images sont dans `dist/`. Conserver les fichiers de licence des polices.

## Aperçu local

Exécuter `python3 -m http.server 8000 --directory dist` et ouvrir http://localhost:8000.

## Cloudflare Pages

Choisir la branche `main`, sans framework, avec `python3 build.py` comme commande de construction et `dist` comme dossier de sortie.
