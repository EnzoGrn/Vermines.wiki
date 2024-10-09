Bienvenue dans la documentation technique du jeu vidéo ***Vermines***. Cette documentation a pour objectif de vous guider à travers la structure interne du jeu, du point de vue du développement. Vous y découvrirez les différentes architectures mises en place, ainsi que des explications détaillées sur leur utilisation, leur maintenance, et les opportunités d'amélioration.
Cette documentation évoluera au fil du temps en fonction des ajouts et des modifications dans le développement du jeu. N’hésitez pas à consulter les différentes sections pour une meilleure compréhension du projet ***Vermines***.

### Contenu de cette documentation

- **Structure du jeu** : Description des modules, composants, et systèmes du jeu.
- **Maintenance des structures** : Bonnes pratiques pour maintenir un code robuste, évolutif et facile à comprendre.
- **Utilisation des systèmes** : Explication des différentes fonctionnalités et de leur intégration dans le jeu.
- **Amélioration et optimisation** : Techniques pour améliorer les performances et la stabilité du jeu.

### Modules

- [Building Card System](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#Building_Card_System)

<details>
  <summary><h1>Building Card System</h1></summary>
  
## Sommaire

- [[Introduction](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#Building_Card_System#Introduction)
- [[Architecture du module](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
- [[Classes principales](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
    - [[CardData](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-[Card](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
    - [Card](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
    - [[CardBuilder](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
    - [[CardFactory](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
    - [[CardParser](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
    - [[Effets de cartes](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
- [[Fonctionnalités](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)
- [[Extension du module](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)](https://www.notion.so/Building-Card-System-11755ef261d88008a4f2d6e015d53a3a?pvs=21)

## Introduction

Ce module représente la structure d'une **"Card Factory"** dans un jeu de cartes.
Le module **Card Factory** offre une architecture extensible et modulaire pour la gestion des cartes dans un jeu de cartes multijoueur. Grâce à l'utilisation de factories, de builders, et de classes abstraites, il est facile d'ajouter de nouvelles fonctionnalités et de maintenir un code propre et réutilisable.
</details>