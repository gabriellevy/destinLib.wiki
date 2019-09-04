différencier les concepts d'univers de jeu et celui de fenêtre principale : je ne vois asp le rapport. D'où ça a bien pu venir ?

faire des fonctions raccourci dans GenHistoire pour les ajoutereffet histoire de ne pas avoir à écrie m_GenerateurEvt-> tout le temps

intégrer un système de random et de "dé" à destinLib
* au moins pour ne pas recréer de système de random sans arrêt, faire une classe dédiée => fait, classe Aleatoire
* puis mieux : rendre ça visuel et pouvoir simuler des lancer de dés de joueurs

Essayer de clarifier la gestion des caracs. Pistes : 
* faire des accesseurs dans les classes de personnage
* clarifier la fonction de DataPerso : peut-être que ce devrait être une classe non modifiable après sa création (seulement une data, un genre de template) pour rendre plus instinctif le système (et le renommer TemplatePerso??)
* rendre les caracs impossibles à modifier en dehors de histoire (préciser dans la classe Carac que ce sont des caracs à l'échelle de l'histoire)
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

* faire un système de chargement / déchargement de persos (= seulement une liste de caracs cad de paires avec id/valeur)

[Système d'actions de base](Système-d'actions-base)