User story (EPIC) : En tant qu'étudiant je souhaite consulter la liste de mes entrées, accéder au détail d'une entrée et filtrer par date afin de suivre mes habitudes quotidiennes.

Conversation : c'est une EPIC, trop grande pour une seule story, on la découpe en 3 user stories. Quelles entrées on affiche (sport, nutrition, bien-être)? Dans quel ordre? Quelles informations dans la liste et lesquelles dans le détail? On filtre sur un jour précis ou sur une période?

---

1. Consulter la liste des entrées

1bis: En tant qu'étudiant je souhaite consulter la liste de mes entrées de sport, de nutrition et de bien-être afin d'avoir une vue d'ensemble de mes habitudes.

Critères d'acceptation :
Étant donné que l'utilisateur a déjà enregistré des entrées, quand il ouvre la vue d'un journal (sport, nutrition ou bien-être), alors il voit la liste de ses entrées triées de la plus récente à la plus ancienne.

-Il existe une vue liste pour chaque journal : sport, nutrition et bien-être.
La liste est triée par date, de la plus récente à la plus ancienne.
Chaque ligne affiche la date et les informations principales (ex : type de sport et durée / moment et catégorie du repas / humeur).
Si aucune entrée n'existe, la liste est vide sans erreur.
L'utilisateur peut passer d'un journal à l'autre facilement (menu de navigation).

---

2. Accéder au détail d'une entrée

1bis: En tant qu'étudiant je souhaite accéder au détail d'une entrée afin de voir toutes les informations que j'ai saisies.

Critères d'acceptation :
Étant donné que l'utilisateur se trouve dans la liste d'un journal, quand il clique sur une entrée, alors une vue détail s'ouvre avec toutes les informations de cette entrée.

-L'utilisateur peut cliquer sur une entrée de la liste.
La vue détail affiche tous les champs de l'entrée, y compris le commentaire s'il existe.
Depuis le détail, l'utilisateur peut modifier ou supprimer l'entrée.
L'utilisateur peut revenir à la liste.

---

3. Filtrer par date

1bis: En tant qu'étudiant je souhaite filtrer mes entrées par date afin de retrouver rapidement ce que j'ai fait un jour ou sur une période donnée.

Critères d'acceptation :
Étant donné que l'utilisateur se trouve dans la liste d'un journal, quand il choisit une date de début et une date de fin, alors seules les entrées comprises entre ces deux dates s'affichent.

-L'utilisateur peut choisir une date de début et une date de fin.
Pour voir un seul jour, il met la même date au début et à la fin.
Seules les entrées dans la période choisie sont affichées.
Si aucune entrée ne correspond, la liste est vide sans erreur.
L'utilisateur peut enlever le filtre pour revoir toutes les entrées.
