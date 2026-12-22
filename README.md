# Formation Moodle → CSV

`TraitementInscrits-Progression.html` — page HTML autonome (100 % navigateur, aucun envoi de fichier vers un serveur) qui fusionne deux exports d'une formation Moodle en un unique fichier CSV.

## Utilisation

1. Ouvrez `TraitementInscrits-Progression.html` dans votre navigateur.
2. Zone **1. Inscrits** : déposez le tableau « Participants » du cours Moodle (liste des inscrits avec cases à cocher).
3. Zone **2. Progression** : déposez le tableau « Progression des participants » (bloc Completion progress).
4. Les deux jeux de données sont fusionnés par identifiant utilisateur (`userXXX`), avec repli sur le nom complet.
5. Cliquez sur **Télécharger le CSV**.

## Colonnes du CSV produit

`id ; Prénom ; Nom ; Adresse de courriel ; Rôles ; Groupes ; Dernier accès au cours ; Statut ; Dernière visite ; Progression`

Options : séparateur (`;` ou `,`), décomposition Prénom/Nom, colonne Statut, tri alphabétique, BOM UTF-8 (accents corrects dans Excel).

Les participants présents dans un seul des deux fichiers sont également inclus dans le CSV (champs vides pour la source manquante).
