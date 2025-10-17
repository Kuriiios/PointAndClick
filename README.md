🏰 La Nuit du Conservateur : Point & Click Escape Game 🗝️

Jeu web interactif d'Escape Game sur le thème du Musée du Louvre, alliant logique, narration et exploration. Développé en PHP/Twig avec une architecture MVC, ce projet full-stack propose une aventure immersive où la progression du joueur est sauvegardée via une base de données SQL.

✨ Aperçu du Jeu

Ce projet est une démonstration d'un jeu Point and Click conçu pour le web, non déployé publiquement. Le jeu est structuré en 3 Salles thématiques, chacune contenant 3 Challenges de logique à résoudre pour progresser.

Écrans Clés (Version Locale)

Voici quelques captures d'écran de l'application en cours d'exécution sur un environnement local :
Écran de Connexion/Inscription	Vue d'une Salle de Jeu (Room 1)	Progression dans un Challenge
		
Permet de sauvegarder la progression.
![Page d'Inscription](register.PNG)
Interface Point & Click.	
![Salle 1 avec Indice en bas de page](room1_indice.PNG)
Exemple d'énigme à résoudre.
![Challenge 6 Puzzle](chall6.PNG)

⚙️ Technologies Utilisées

Catégorie	Technologie	Description
Back-end	PHP	Langage de script principal pour la logique métier et les contrôleurs.
Templating	Twig	Moteur de templates pour la gestion des vues selon le modèle MVC.
Front-end	HTML5 / CSS3	Structure et stylisation de l'interface utilisateur.
Interactivité	JavaScript (Vanilla)	Gestion des interactions Point and Click et de la dynamique front-end.
Base de Données	SQL (MySQL/MariaDB)	Utilisation d'une base de données relationnelle pour : l'authentification (Login/Register) et le suivi de la progression du joueur.
Architecture	MVC (Modèle-Vue-Contrôleur)	Séparation des préoccupations pour une meilleure organisation du code.
Méthodologie	Agile	Gestion du projet de la conception à la présentation finale en local.


🎮 Fonctionnalités Principales

    Système d'Authentification Complet :

        Inscription (Register) : Création de compte pour un nouveau joueur.

        Connexion (Login) : Accès au jeu et chargement de la progression existante.

    Progression Sauvegardée : Le déroulement de la partie (salle actuelle, challenges résolus) est stocké en base de données pour reprendre là où le joueur s'est arrêté.

    Jeu Divisé : L'aventure se décompose en :

        3 Salles (Rooms) thématiques basées sur des lieux ou des œuvres du Louvre.

        Chaque salle comporte 3 Énigmes/Challenges logiques.

    Exploration Interactive : Interface Point and Click permettant d'interagir avec les éléments du décor pour trouver des indices et résoudre les énigmes.

    Architecture MVC : Code bien structuré pour faciliter la maintenance et l'évolution.

👨‍💻 Auteur

    Cyril Leconte - Développeur Full-Stack - https://github.com/Kuriiios
    Anna Gosme - Développeur Full-Stack - https://github.com/AnnaGosme

📄 Licence

Ce projet est réalisé à des fins éducatives et de démonstration.