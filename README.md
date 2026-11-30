# Template e-Portfolio ENSIBS Cyberdéfense

Modèle de portfolio de compétences pour les apprentis ENSIBS Cyberdéfense. La structure suit déjà les consignes de l'école : il ne reste qu'à le remplir, directement dans le navigateur, sans toucher au HTML.

## Contenu

- **4 pages** : 3e, 4e et 5e année, plus une vue globale.
- **Référentiel BC01 à BC05** avec la liste officielle des sous-compétences, chacune notée sur 4 niveaux (de « Non évaluable » à « Répond aux attentes »).
- **Cartes d'activité** structurées en Contexte / Démarche / Résultat / Régulation, marquées Entreprise, Cours ou Perso (avec un filtre par sphère).
- **Diagramme radar** par année, calculé à partir des notes, et superposé sur la vue globale pour montrer la progression.
- **Frise chronologique** semestre par semestre.
- **Section PFE** (5e année) : les 8 étapes du cadrage, le résumé en anglais et les activités annexes.
- **Tableau des preuves**, avec le type de validation de chaque trace.
- **Conclusion** et perspectives, avec un lien vers la vidéo « mon parcours en 180s ».
- **Indicateur d'avancement** : il compte les champs « À COMPLÉTER » restants.

## Édition

Tout se fait avec la barre d'outils en bas à droite (détail plus bas) : modifier le texte, dupliquer ou supprimer des blocs, ajouter des images et le logo de l'entreprise, ajouter des années, sauvegarder ou importer une page, et exporter la version finale pour le jury.

## Démarrer

1. Téléchargez le dépôt (bouton **Code → Download ZIP**, ou `git clone`) et placez-le dans **votre propre dossier**, en dehors de tout dépôt Git public.
2. Dans ce dossier, lancez un petit serveur local (Python 3 doit être installé) :

   ```
   python -m http.server 8000 --bind 127.0.0.1
   ```

3. Ouvrez <http://127.0.0.1:8000> dans **Chrome ou Edge**.
4. Cliquez sur **✏️ Activer l'édition** et remplissez.

Utilisez **toujours la même adresse** (même port) et **le même navigateur** : c'est là que votre contenu est enregistré.

### Pourquoi un serveur plutôt qu'un double-clic sur `index.html` ?

Votre contenu est enregistré dans le stockage du navigateur (`localStorage`), pas dans les fichiers. En ouvrant les pages directement depuis le disque (`file://`), Chrome utilise **un seul stockage pour tous les fichiers locaux**. Deux copies du portfolio, par exemple le modèle et votre version remplie, partageraient alors et **écraseraient le même contenu**. Avec le serveur, chaque adresse/port a son propre stockage.

Firefox est déconseillé : l'export de la version définitive ne fonctionne qu'avec Chrome ou Edge.

## Barre d'outils

| Bouton | Rôle |
|---|---|
| ✏️ Activer l'édition | Rend le contenu modifiable : texte, duplication/suppression de blocs, images, logo d'entreprise, onglets année. |
| 💾 Télécharger cette page | Sauvegarde la page actuelle dans un fichier `.html`, qui reste éditable. |
| 📦 Exporter le portfolio (version définitive) | Crée un dossier `portfolio-definitif-AAAA-MM-JJ` avec **toutes** les pages : niveaux figés, aucun outil d'édition. C'est la version à remettre au jury. |
| 📂 Importer cette page | Recharge une page depuis un fichier sauvegardé (pour changer de PC ou de navigateur). |
| 🗑️ Réinitialiser | Vide tout le contenu et revient au modèle. Action irréversible. |

## Sauvegardes

Le contenu ne vit que dans votre navigateur. Si vous videz ses données, il disparaît. **Téléchargez régulièrement chaque page** (💾) ou faites un export définitif (📦), et gardez ces fichiers en lieu sûr.

## Mettre à jour son portfolio avec une nouvelle version du modèle

Votre contenu est dans le navigateur, pas dans les fichiers : remplacer le code ne l'efface pas.

1. **Sauvegardez d'abord** : « 💾 Télécharger cette page » sur chaque page, ou un export définitif (📦).
2. Copiez dans votre dossier perso les fichiers de code de la nouvelle version : les `.html`, `edit.js` et `style.css`.
3. Rechargez les pages avec **Ctrl+F5**, pour ne pas garder l'ancienne version en cache.

Ce qui est pris en compte :

- ✅ Le code (`edit.js`, scripts du radar et de la notation), le style (`style.css`), le menu latéral et l'en-tête.
- ⚠️ **Pas** les changements dans le contenu des pages (le bloc `<main>`) : nouvelles sections, textes modifiés, blocs ajoutés. Le navigateur affiche votre version sauvegardée de ce contenu à la place de celle du fichier. Ajoutez ces nouveautés à la main en mode édition.
  - Exception : une nouvelle sous-compétence du référentiel est réinsérée automatiquement, à sa place.

## Confidentialité

- Ne publiez **jamais** votre portfolio rempli sur un dépôt ou un site public : ni GitHub, ni GitHub Pages.
- Rédigez de façon anonymisée et générique : aucun système, produit, site ni donnée sensible (voir les consignes de confidentialité ENSIBS).
- Faites valider les extraits sensibles par votre FSD/RSSI ou votre tuteur avant de les transmettre.
- Remettez la version définitive par un canal privé : e-portfolio ENSIBS, Moodle chiffré, etc.
