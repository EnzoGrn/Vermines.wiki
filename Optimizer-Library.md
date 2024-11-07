# Documentation Technique - Optimisation des Méthodes `MonoBehaviour` dans *Unity*.

## 1. Introduction à l'Optimisation

Dans **Unity**, les méthodes `Update`, `FixedUpdate` et `LateUpdate` sont appelées à chaque frame ou selon une fréquence définie. Cependant, chaque appel de ces méthodes implique plusieurs vérifications internes dans le moteur *Unity*, ce qui peut impacter la performance du jeu, particulièrement dans des scénarios complexes ou lorsque plusieurs `GameObjects` sont actifs.

```cs
foreach (var behaviourObject in behaviours) {
    if (behaviourObject != null && !IsDestroyedInCurrentFrame(behaviourObject)) {
        if (IsActive(behaviourObject) && HasStartOccuredAlready(behaviourObject)) {
            if (AreUpdateParamsValid(behaviourObject)) {
                behaviourObject.Update();
            }
        }
    }
}
```
_Exemple de boucle d'éxécution dans le core de Unity pour éxécuter les fonctions `Update()`_

### Problème Identifié :

Ces vérifications, bien qu'indispensables pour garantir le bon fonctionnement du moteur, augmentent la charge de traitement et ralentissent le programme.

![tabl](https://github.com/user-attachments/assets/80574d2d-320c-455d-8ad9-793689a0dade)

### Solution Proposée :

Pour contourner ce problème, nous avons adopté une approche basée sur le **Observer Design Pattern**, où les objets qui nécessitent des mises à jour récurrentes s'abonnent à un gestionnaire central. Ce gestionnaire simule les appels `Update`, `FixedUpdate`, et `LateUpdate`, en évitant les surcoûts associés aux méthodes traditionnelles de **Unity**.

## 2. Observer Design Pattern

Le **Observer Design Pattern** est un patron de conception qui permet à un sujet (ici, le `UpdateManager`, `FixedUpdateManager` et `LateUpdateManager`) de notifier automatiquement les observateurs (les objets nécessitant des mises à jour) des changements d'état.

[Pour en savoir plus sur le Observer Design Pattern.]((https://fr.wikipedia.org/wiki/Observateur_(patron_de_conception)))

## 3. Structure des Gestionnaires

Avant toute choses pour utilisés tous ce qui suivra dans cette page il faudra en haut des fichiers `.cs`, inclure le package OMGG:
`using OMGG.Optimizer;`

#### UpdateManager.cs

- **Fonctionnalité** : Gère les abonnements aux mises à jour Update.
- **Méthodes Clés** :
    - `RegisterObserver(IUpdateObserver observer)`: Enregistre un observateur.
    - `UnregisterObserver(IUpdateObserver observer)`: Désenregistre un observateur (en différé).
    - `Update()`: Appelle `ObservedUpdate` pour chaque observateur.

#### FixedUpdateManager.cs

- **Fonctionnalité** : Gère les abonnements aux mises à jour `FixedUpdate`.
- **Méthodes Clés** :
    - `RegisterObserver(IFixedUpdateObserver observer)`: Enregistre un observateur.
    - `UnregisterObserver(IFixedUpdateObserver observer)`: Désenregistre un observateur (en différé).
    - `FixedUpdate()`: Appelle `ObservedFixedUpdate` pour chaque observateur.

#### LateUpdateManager.cs

- **Fonctionnalité** : Gère les abonnements aux mises à jour `LateUpdate`.
- **Méthodes Clés** :
    - `RegisterObserver(ILateUpdateObserver observer)`: Enregistre un observateur.
    - `UnregisterObserver(ILateUpdateObserver observer)`: Désenregistre un observateur (en différé).
    - `LateUpdate()`: Appelle `ObservedLateUpdate` pour chaque observateur.

## 4. Création d'un MonoBehaviour Optimisé

Pour utiliser cette mécanique et optimiser votre code :

#### 1. Créer une classe qui implémente l'une des interfaces suivantes selon le type de mise à jour nécessaire :

- `IUpdateObserver`
- `IFixedUpdateObserver`
- `ILateUpdateObserver`

#### 2. Enregistrer l'objet auprès du gestionnaire approprié :

```cs
void Start() // Peux aussi être un Awake(), ou un OnEnable(), etc...
{
    UpdateManager.Instance.RegisterObserver(this); // Ici vu qu'on veut un Update optimiser on utilise l'UpdateManager.
}
```

#### 3. Implémenter la méthode d'observation requise :

- Pour `IUpdateObserver`, implémentez `ObservedUpdate()`.
- Pour `IFixedUpdateObserver`, implémentez `ObservedFixedUpdate()`.
- Pour `ILateUpdateObserver`, implémentez `ObservedLateUpdate()`.

#### 4. Désenregistrer l'objet à sa destruction ou quand il n'a plus besoin d'être mis à jour :

```cs
void OnDestroy() // Peux aussi être la fonction OnDisable(), etc...
{
    UpdateManager.Instance.UnregisterObserver(this);
}
```

#### Exemple

```cs
public class OptimizedBehaviour : MonoBehaviour, IUpdateObserver {

    void Start()
    {
        UpdateManager.Instance.RegisterObserver(this);
    }

    public void ObservedUpdate()
    {
        // Code à exécuter à chaque frame
    }

    void OnDestroy()
    {
        UpdateManager.Instance.UnregisterObserver(this);
    }
}
```

## 5. Avantages

- **Réduction de la charge du CPU** : Moins de vérifications internes à chaque frame.
- **Meilleure organisation** : Centralisation des mises à jour dans un gestionnaire unique.
- **Flexibilité** : Les observateurs peuvent être ajoutés ou retirés dynamiquement.

Avec cette approche, la performance du jeu est significativement améliorée, surtout dans les projets à grande échelle ou avec de nombreux objets actifs nécessitant des mises à jour fréquentes.

## 6. Utilisation de RuntimeOptimizerManager

Pour simplifier l'intégration de cette optimisation, un **prefab** nommé `RuntimeOptimizerManager` est disponible. Ce prefab gère automatiquement toutes les opérations liées aux mises à jour (`Update`, `FixedUpdate`, et `LateUpdate`).

#### Fonctionnement du RuntimeOptimizerManager :

#### 1. Ajout Manuel dans la Scène :
- Si vous ajoutez le prefab **RuntimeOptimizerManager** directement dans votre scène, il prendra automatiquement en charge la gestion des observateurs pour _Update_, _FixedUpdate_, et _LateUpdate_.

#### 2. Création Dynamique :
- Si le prefab **RuntimeOptimizerManager** n'est pas présent dans la scène, un `GameObject` sera créé dynamiquement au runtime dès qu'un **OptimizedBehaviour** (implémentant l'une des interfaces _IUpdateObserver_, _IFixedUpdateObserver_, ou _ILateUpdateObserver_) s'enregistre pour la première fois.
- Ce **GameObject** contiendra les gestionnaires nécessaires (_UpdateManager_, _FixedUpdateManager_, _LateUpdateManager_) via la mécanique de **MonoBehaviourSingleton**, qui va créer un object du nom de `Auto-generated {class_name}` ([Plus d'information ici](https://github.com/EnzoGrn/Vermines/wiki/Design-Pattern-Library#3-singleton-pour-monobehaviour-et-classes-non-monobehaviour)).

#### Exemple d'Utilisation :

#### - Scénario sans prefab dans la scène :
1. Un script utilisant OptimizedBehaviour appelle `UpdateManager.Instance.RegisterObserver(this);`.
2. Le `RuntimeOptimizerManager` est automatiquement instancié, créant un GameObject qui contiendra les gestionnaires.

#### Avantages :

- **Flexibilité** : Aucun besoin de configuration spécifique si vous oubliez d'ajouter le prefab, le système s’auto-configure.
- **Simplicité** : Une gestion centralisée dès le début ou à la volée selon les besoins du projet.

En utilisant le `RuntimeOptimizerManager`, vous assurez une intégration fluide de cette optimisation, que ce soit en développement ou en production.
