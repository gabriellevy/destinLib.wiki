faire fonctionner correctement le système ModeDeroulement
*  en bloquant bien le déroulement en mode fini
* en faisant qu'en mode Automatique il n'y a pas de bouton continuer, pas d'effaçage du texte précédent


------

sécuriser l'ajout d'effets et d'évts en surveillant que les ids ne sont pas déjà utilisés

-----

voir si on peut utiliser les lambdas pour simplifier utilisation des callback (une seule liste de params et les params connus à la génération passés via la lambda)
=> d'ailleurs pourquoi est-ce qu'il y a des params dans la liste de callbacks ?
 - pour le lancer de dé c'est un calcul fait au runtime donc en param ok
 - pour les caracs de persos en params c'est sans intérêt : on peut les récupérer en statique via GestionnaireCarac
 -* et les params de contexte "génération" boark => autant les ajouter en params via la lambda
=> le problème seraient les appels stockés en bdd => comment lui passer des params sans ces tableaux de params ?

---
problème avec GestionTransition : 
est-ce que ce n'est appelé que quand on veut passer au noeud suivant ?
dans ce cas ça devrait être à un seul endroit au lieu d'être disséminé non ?

des fois ça semble être appelé juste pour savoir si il y a transition auto sans que ce soit encore le moment de la transition...
----
Faire que par défaut le nom et image de personnage est caché sauf si on leur affecte quelque chose => pareil pour les caracs

------
Système de sauvegarde de personnage/histoire dans un fichier
* faire un système de chargement / déchargement de persos (= seulement une liste de caracs cad de paires avec id/valeur)

------------------------
* passer les pointeurs en smart pointers
* ajouter les destructeurs
* détruire les classes de génération lors du lancement
* trier en 3 dossiers (gen, abs, exec) et ptêtre en faire un beau schéma final à garer et mettre dans le wiki

* Réparer le fonctionnement des événements : 
conditionnels
aléatoires
des effets avec conditions while true.... (bof peut-être pas si utile..?)

* Faire en sorte qu'on puisse voir plus de caractéristiques à la fois (avec un moyen de faire défiler les caracs à gauche ?)

* ajouter un menu (désactivable mais prêt à être utiisé pour accéder à plusieurs utilisations de l'application). Menu d'accueil ou barre de menu je ne sais pas.

* Mode plein écran ?

[Système d'actions de base](Système-d'actions-de-base)