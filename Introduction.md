Ce projet comprend des fichiers Python permettant de jouer au jeu "Des Chiffres et des lettres". Le fichier principal est hello.py. Ces fichiers python sont tous originaux mais les listes de mots et les définitions sont issues du travail colossal mené par Didier Tougard au cours des années. Ces listes ont été récupérées à l'édition 2020 du logiciel "Le Francophone" et ont depuis été enrichies des mots nouveaux de 2021, 2022 et 2023 (en cours) et de définitions provenant pour la plupart du site Wiktionnaire (hhttps://fr.wiktionary.org/wiki/Wiktionnaire:Page_d%E2%80%99accueil). Les sons proviennent aussi des fichiers du Francophone.

Pour l'utilisation, il n'y a pour l'instant pas d'exécutable, il faut donc compiler les sources avec par exemple PyCharm

Ce logiciel présente par rapport à ses concurrents quelques avantages : 
* les sources sont disponibles ici et peuvent être réutilisées (dans un cadre non commercial)
* il est possible de jouer en 11 lettres. La liste de mots a été établie de mon côté sur un seul des dictionnaires de référence (Robert de 2018) et n'est donc pas exhaustive. Elle ne comprend pas non plus les entrées 2019 à 2023.
* le sabot de chiffres peut être ajusté, par exemple en mettant des plaques exotiques ou en cherchant un nombre supérieur à 999
* la possibilité pour l'utilisateur de sauvegarder des tirages pour les rejouer plus tard

Il présente cependant quelques bugs, mais comme ils n'empêchent pas l'utilisation du logiciel et que je n'ai pas non plus trop de temps à y consacrer, ils restent présents : 
* affichage de solutions supplémentaires fausses en chiffres, mais à chaque fois que ce bug se produit il y a au moins une des solutions affichées qui est valide
* certaines définitions parfois absentes en lettres lors de l'appui sur F2
* les fenêtres ont une taille prédéfinie
* le temps d'obtention des solutions n'est pas optimisé et est généralement plus long qu'avec d'autres solveurs
* l'ergonomie n'est parfois pas optimale
* pas d'exécutable, il faut donc avoir Python

