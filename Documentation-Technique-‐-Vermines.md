Bienvenue dans la documentation technique du jeu vidéo ***Vermines***. Cette documentation a pour objectif de vous guider à travers la structure interne du jeu, du point de vue du développement. Vous y découvrirez les différentes architectures mises en place, ainsi que des explications détaillées sur leur utilisation, leur maintenance, et les opportunités d'amélioration.
Cette documentation évoluera au fil du temps en fonction des ajouts et des modifications dans le développement du jeu. N’hésitez pas à consulter les différentes sections pour une meilleure compréhension du projet ***Vermines***.

### Contenu de cette documentation

- **Structure du jeu** : Description des modules, composants, et systèmes du jeu.
- **Maintenance des structures** : Bonnes pratiques pour maintenir un code robuste, évolutif et facile à comprendre.
- **Utilisation des systèmes** : Explication des différentes fonctionnalités et de leur intégration dans le jeu.
- **Amélioration et optimisation** : Techniques pour améliorer les performances et la stabilité du jeu.

### Modules

- [Building Card System](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#building_card_system)

<details>
  <summary><h1>Building Card System</h1></summary>
  
## Sommaire

- [Introduction](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#introduction)
- [Architecture du module](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#architecture_du_module)
- [Classes principales](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
    - [CardData](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-[Card](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
    - [Card](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
    - [CardBuilder](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
    - [CardFactory](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
    - [CardParser](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
    - [Effets de cartes](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
- [Fonctionnalités](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
- [Extension du module](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)

## Introduction

Ce module représente la structure d'une **"Card Factory"** dans un jeu de cartes.
Le module **Card Factory** offre une architecture extensible et modulaire pour la gestion des cartes dans un jeu de cartes multijoueur. Grâce à l'utilisation de factories, de builders, et de classes abstraites, il est facile d'ajouter de nouvelles fonctionnalités et de maintenir un code propre et réutilisable.

## Architecture du module

Le module repose sur une architecture flexible qui permet d'ajouter facilement de nouveaux types de cartes et d'effets via l'héritage et l'utilisation de **factories** pour gérer la 
création dynamique des effets.

![Building Card System Architecture Schema](https://github.com/user-attachments/assets/c8f32a91-1e4f-43bf-a2b1-5cd3270856f4)

https://lucid.app/lucidchart/e1901c5a-a4bb-413f-8e56-f48b75ac83f6/edit?viewport_loc=-1017%2C-148%2C4490%2C2086%2CHWEp-vi-RSFO&invitationId=inv_9ace11fa-1376-4826-8b02-5d3e0bf40b2f

Les composants principaux sont :

- **CardData** : Stocke les informations de la carte.
- **CardBuilder** : Gère la création et l'initialisation des cartes.
- **CardParser** : Parse un fichier JSON pour configurer les cartes.
- **Effets** : Classes abstraites représentant les effets de carte (ex. : effet passif, effet de début de tour).

L'architecture suit les principes de la programmation orientée objet et permet une extension facile grâce à l'héritage et l'encapsulation des données via des interfaces et des classes abstraites.


</details>