# Euro ⇄ Dirham

Convertisseur euro ⇄ dirham des Émirats (AED) pour téléphone.

- Taux moyen du marché récupéré à chaque ouverture (source : currency-api, publiée chaque jour), avec repli sur le dernier taux connu hors connexion.
- Option de frais bancaires (1 à 3 %), grille de prix courants, courbe sur 60 jours.
- S'ajoute à l'écran d'accueil comme une application.

Une seule page statique (`index.html`), sans compilation : elle est servie par GitHub Pages.

## Ma journée (`agenda/`)

Agenda du jour pour téléphone : rendez-vous avec notes, tâches à cocher, report des tâches non terminées, semaine en un coup d'œil. Les données restent dans le navigateur du téléphone (localStorage), avec sauvegarde et restauration par fichier.
