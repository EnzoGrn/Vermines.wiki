# Étude de choix technologiques

## Contexte du projet

Le projet consiste en la création d’un **jeu de deck‑building numérisé**, jouable en **multijoueur en ligne**. Avec des mécaniques moyennement complexe. Recyclage de carte, gestion de deck, boutique et achats de cartes, copie ou réinvocation de cartes... 

Suite à une étude sur l'environnement des technologies qui est à notre disposition, l’utilisation de **Unity 6** comme moteur de jeu à été notre conclusion.

Après une phase initiale d’exploration technologique réseau (environ 3 mois), plusieurs décisions structurantes ont été prises, notamment :
- le passage de **Photon PUN 2** à **Photon Fusion** pour la partie réseau,
- l’intégration future d’un **backend managé Azure PlayFab** (pas encore implémenté à ce jour).

Ce document présente une **étude comparative détaillée** des technologies envisagées (moteur, réseau, backend), leurs avantages, inconvénients, ainsi que la **justification des choix retenus**.

---

## Objectifs techniques

Les contraintes principales du projet sont :
- Multijoueur synchrone et asynchrone
- Compatibilité multiplateforme (PC dans un premier temps)
- Coûts maîtrisés pour un prototype et une montée en charge progressive
- Sécurité minimale côté client et serveur
- Rapidité de prototypage et maintenabilité du code

---

## Choix du moteur de jeu

### Technologies étudiées

| Moteur | Langages | Plateformes | Maturité | Écosystème |
|------|---------|------------|----------|-----------|
| Unity 6 | C# | PC, Mobile, Console, Web | Très élevée | Riche |
| Unreal Engine 5 | C++ / Blueprints | PC, Console | Très élevée | Riche |
| Godot 4 | GDScript / C# / C++ | PC, Mobile, Web | Élevée | Écosystème croissant |

### Unity 6

**Avantages :**
- Langage principal **C#**, accessible et productif
- **C#**: Intégration native avec Unity
- **C#**: Gestion mémoire automatique
- **C#**: Large écosystème .NET
- **C#**: Lisibilité et maintenabilité
- Temps de prototypage rapide
- Excellente intégration des solutions réseau (Photon, Netcode for GameObjects ou encore PUN2)
- Large Asset Store avec certaines ressources du fab de unreal engine compatible unity6
- Forte communauté, documentation et tutoriel abondants
- Très adapté aux jeux 2D/3D / jeux de cartes / jeux systèmes
- Expérience directe via les cours suivis à **Keimyung University** en corée du sud qui constituait le sujet de nos études durant notre 4ème année à Epitech (2024-2025)

**Inconvénients :**
- **C#**: Moins de contrôle bas niveau
- Dépendance à un runtime managé (Mono / IL2CPP)
- Sécurité côté client limitée par nature (reverse engineering possible)
- Historique de vulnérabilités dans l’écosystème (plugins, outils tiers)

### Unreal Engine 5

**Avantages :**
- Performances natives élevées (C++)
- Réseau intégré robuste (Replication System)
- Très haut niveau graphique
- Écosystème extrêmement riche pour des projets AAA

**Inconvénients :**
- Complexité élevée pour un jeu de cartes
- Temps de développement plus long
- **C++**:  moins adapté à un prototypage rapide (inconvénient qui peut être défendue par le visual scripting (aussi présent dans Unity))
- **C++**: Performances maximales
- **C++**: Contrôle mémoire fin
- **C++**: Courbe d’apprentissage plus élevée
- Surdimensionné pour le scope du projet

### Godot 4

**Avantages :**
- Open-source et gratuit
- Très léger et modulable
- Supporte C#, GDScript et C++
- Idéal pour les projets 2D et prototypage rapide

**Inconvénients :**
- Écosystème et Asset Store moins riche que Unity
- Communauté plus restreinte
- Moins d’outils de réseau matures pour le multijoueur en ligne

### Choix retenu : Unity 6

Unity 6 offre le **meilleur compromis entre complexité, productivité et fonctionnalités**, avec une communauté large, un support pédagogique existant, et la possibilité de prototyper rapidement, ce qui correspond parfaitement aux besoins du projet et à l’expérience de l’équipe.

---

## Choix de la technologie réseau

### Technologies étudiées

| Solution | Modèle | Hébergement | Coût | Intégration Unity |
|-------|--------|------------|------|------------------|
| Photon PUN 2 | Client‑authoritative | Cloud Photon | Payant | Excellente |
| Photon Fusion | Client/Server hybride | Cloud Photon | Gratuit (selon quotas) | Excellente |
| Netcode for GameObjects | Client/Server | Auto‑hébergé | Gratuit | Native |

### Photon PUN 2

**Avantages :**
- Simplicité d’intégration
- Solution éprouvée

**Inconvénients :**
- Modèle réseau limité
- Scalabilité restreinte
- Coûts rapides à grande échelle

### Photon Fusion

**Avantages :**
- Modèle réseau moderne (Tick‑based)
- Meilleure synchronisation
- Prédiction et rollback intégrés
- Déploiement gratuit pour prototypes
- Très bon support Unity

**Inconvénients :**
- Courbe d’apprentissage plus élevée
- Architecture plus complexe

### Netcode for GameObjects

**Avantages :**

- Intégré nativement à Unity
- Contrôle total sur la logique serveur
- Gratuit et open-source
- Supporte les architectures client/server et host

**Inconvénients :**

- Moins mature que Photon pour la synchronisation multijoueur en ligne
- Documentation et communauté plus restreintes
- Nécessite plus de développement pour features comme matchmaking ou rollback

### Choix retenu : Photon Fusion

Après 3 mois d’expérimentation avec PUN 2, le projet a migré vers **Photon Fusion**, offrant une **meilleure scalabilité, un modèle réseau plus robuste** et un coût initial nul pour le prototypage.

---

## Backend et services en ligne

### Technologies étudiées

| Backend | Fonctionnalités | Hébergement | Intégration |
|-------|----------------|------------|------------|
| Azure PlayFab | Auth, data, matchmaking | Managé | Unity native |
| Node.js custom | Libre | Auto‑hébergé | API REST |

### Azure PlayFab

**Avantages :**
- Backend clé en main
- Gestion des joueurs
- Statistiques et données persistantes
- Sécurité managée
- Scalabilité automatique

**Inconvénients :**
- Dépendance à un fournisseur
- Coûts à grande échelle

### Node.js custom

**Avantages :**
- Flexibilité totale
- Indépendance

**Inconvénients :**
- Temps de développement élevé
- Sécurité à gérer manuellement

### Choix retenu : Azure PlayFab (à terme)

PlayFab n’est pas encore utilisé, mais il est identifié comme **solution cible** pour la persistance, l’authentification et la gestion des joueurs.

---

## Sécurité

### Constats

- Les moteurs clients (Unity) sont **intrinsèquement vulnérables**
- Des vulnérabilités ont déjà été observées dans l’écosystème Unity (élévation de privilèges, RCE via outils tiers)
- Les infrastructures cloud (Azure) ont également connu des failles (DoS, RCE, privilege escalation)

### Mesures envisagées

- Limiter la logique critique côté client
- Validation serveur via Photon Fusion
- Backend managé pour la persistance
- Prototypage sécurisé avant montée en charge

---

## Conclusion

Les choix technologiques effectués (Unity 6, C#, Photon Fusion, PlayFab à terme) sont le résultat d’une **analyse approfondie**, de tests concrets et de retours d’expérience.

Ils offrent un équilibre entre :
- rapidité de développement,
- maîtrise des coûts,
- évolutivité,
- et sécurité raisonnable pour un jeu multijoueur indépendant.

---

## Références

- https://docs.unity.com/en-us
- https://www.photonengine.com/pun/
- https://www.photonengine.com/fusion/
- https://playfab.com/
- Retour de tests pour les technologies network et unity

