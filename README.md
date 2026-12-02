# thomascharlet-portfolio

CV / portfolio de Thomas Charlet-Wilson, technicien électronique (maintenance, essais, systèmes électroniques).
Site statique (HTML/CSS/JS sans dépendance), bilingue FR/EN, publié avec GitHub Pages :
<https://tcwopp.github.io/thomascharlet-portfolio/>

## Structure

```
index.html            page d'accueil (présentation, projets, parcours, compétences, contact)
job.html?id=<slug>    détail d'une expérience (lit data/jobs/<slug>.json)
study.html?id=<slug>  détail d'une formation (lit data/studies/<slug>.json)
photo.jpeg            portrait
data/
  timeline.json       cartes de la frise (expériences + études), FR/EN
  skills.json         langages, outils, domaines, habilitations
  jobs/*.json         une fiche par expérience
  studies/*.json      une fiche par formation
start_server.bat      lance un serveur local (Windows)
update-site.bat       git add / commit / push
```

## Mettre à jour le contenu

Tout le contenu est dans `data/` : il suffit de modifier les fichiers JSON, sans toucher au HTML.

- Nouvelle expérience : créer `data/jobs/<slug>.json`, puis ajouter une entrée avec le même `slug` dans `data/timeline.json` (`work`).
- Nouvelle formation : même principe avec `data/studies/` et `edu`.
- Chaque texte existe en `fr` et `en`.
- Le champ `sort` (format `AAAA-MM`) ordonne la frise du plus récent au plus ancien.

## Tester en local

Les pages chargent les JSON avec `fetch`, il faut donc un petit serveur (l'ouverture directe du fichier ne suffit pas) :

```bash
python3 -m http.server 8000
# puis http://localhost:8000
```

Sous Windows, `start_server.bat` fait la même chose.

## Déploiement

Le site est servi par GitHub Pages depuis la branche principale : un push suffit (`update-site.bat`).

## Contact

Le formulaire envoie les messages via [Formspree](https://formspree.io).
