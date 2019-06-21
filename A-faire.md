Créer un wrapper sur Effet* (ou plutôt un builder GenererEffetSelectionneur) qui gère la création d'un effet qui contient des go to multiples vers divers effets selon le système de proba. Le résultat est un effet normal, juste plus simple à créer car on lui envoie une liste d'effets ou evt (donc de noeuds) qui contiennent au moins une proba et qu'il gère la connexion entre tout ça.
Effet* GenerateurSelectionneurEvt(QVector<Noeud*> noeuds, id etc)
{
// test de noeud doivent être effets et evts et avoir des proba
// création effet
// ajout des go to
// retour effet
}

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

[Système d'actions de base](Système-d'actions-base)