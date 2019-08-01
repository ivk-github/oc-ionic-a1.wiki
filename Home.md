# Énoncé
Vous allez créer une application basique qui contiendra la liste de vos livres et de vos CD. Cette liste montrera quels livres et CD vous avez prêtés. Pour l'instant, ne précisez pas à qui le livre est prêté : cela fera partie de la prochaine activité. ;)

**Votre application devra comporter les fonctionnalités suivantes :**
* Vous utiliserez des tabs pour passer de la page Livres à la page CD.
* Toucher un livre ou un CD de la liste ouvrira un modal permettant, à l'aide de deux boutons, de prêter ou de rendre l'élément.  
* Dans les pages de liste, les éléments prêtés auront une couleur de fond différente afin de les rendre plus visibles.
* Vous intégrerez également un menu latéral permettant d'accéder à une page de réglages (qui comportera simplement un titre et un texte placeholder).

**Voici la structure que votre application devra présenter :**
* Vous aurez les pages suivantes : TabsPage, BookListPage, CdListPage, LendBookPage, LendCdPage, SettingsPage.
* Les pages de liste passeront les informations nécessaires à la page de prêt correspondante.
* Les pages de prêt auront un bouton pour prêter l'élément, un autre pour le rendre. Ces boutons seront activés ou désactivés selon l'état actuel de l'élément. Par exemple : si le livre choisi est prêté, seul le bouton "rendre" sera actif et vice versa.
* Vous aurez un service qui centralise les données des livres ET des CD (créez deux array séparés, codés en dur, contenant plusieurs éléments), ainsi qu'une seule méthode pour prêter/rendre un élément.
* Le menu latéral sera accessible depuis les pages de liste et la page de réglages.

> Essayez d'optimiser votre code au maximum ! Par exemple : si vous utilisez le CLI pour générer des pages, ne laissez pas de code inutile dans vos fichiers.

# Livrable
Le dossier de votre projet devra être déposé sur un repo public Git (Github, Gitlab etc). Vous mettrez ensuite le lien vers ce Git dans un fichier texte. Enregistrez ce fichier au format pdf, compressez-le et déposez le .zip sur la plateforme. N’oubliez pas que le CLI vous crée automatiquement un repo local !

Pour plus d’informations sur l’utilisation de Git et de Github, n’hésitez pas à consulter le cours à ce sujet.

# Compétences évaluées
Cette activité permet de mettre en œuvre les compétences suivantes. Votre activité sera évaluée par vos pairs en fonction des critères associés à chaque compétence.

## Utiliser des Modal Ionic
### _Critères d'évaluation_
* Les pages LendBook et LendCd s'ouvrent dans des Modal.

## Créer un menu latéral dans une application Ionic
### _Critères d'évaluation_
* Le menu latéral permet l'accès à TabsPage et à SettingsPage.

## Créer une navigation par tab dans une application Ionic
### _Critères d'évaluation_
* Les tabs Livres et CD fonctionnent correctement.

## Passer des données entre pages Ionic
### _Critères d'évaluation_
* Les pages de List passent les bonnes données aux pages de prêt.
* Le service est intégré correctement.

## Afficher des données dans une page Ionic
### _Critères d'évaluation_
* Les données du service sont affichées correctement dans les pages BookList et CdList avec des components adéquats.

## Structurer un projet Ionic basique
### _Critères d'évaluation_
* L'arborescence du projet reste logique et facile à comprendre.
* Si le code est généré avec le CLI, il est ensuite optimisé.

## Générer un projet avec le CLI d’Ionic
### _Critères d'évaluation_
* Le CLI d'Ionic est utilisé pour générer un nouveau projet.