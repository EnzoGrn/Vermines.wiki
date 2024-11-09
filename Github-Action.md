Welcome to the Github Action Documentation of OMGG!

## Section

- [Unity Workflow](https://github.com/EnzoGrn/Vermines/wiki/Github-Action#Unity)

<details>
  <summary><h1>Unity</h1></summary>
  
Dans cette page, nous allons voir comment configurer les workflows Unity pour de futurs projets OMGG. Nous expliquerons également leur fonctionnement et la manière de les maintenir.

## Pré-requis

### Logiciel requis :
- **Github**
    - Disposer d’un compte **GitHub**.
    - Avoir un dépôt contenant un **projet Unity**.
    - Avoir les **permissions** nécessaires pour configurer les workflows, gérer les droits d'accès et configurer les clés secrètes.
- **Unity**
    - Disposer d’un compte **Unity**.
    - Avoir **Unity** installé (la version actuellement utilisée par nos développeurs est la **2022.3.44f1**).
    - Avoir une **clé de licence Unity** valide.

## Configuration initiale du Github action

1. **Configuration du répertoire Github**
    - **Workflows Permissions**

        Pour accorder les droits de lecture et d’écriture aux workflows, suivez les étapes suivantes :
        
        - Accédez aux **Settings** du dépôt.
        - Rendez-vous dans l’onglet **Actions** > **General**.
        - Faites défiler jusqu’à la section **Workflow permissions**.
        
        ![image](https://github.com/user-attachments/assets/db6dd190-bbc9-4d12-8378-a9477a3cd1c0)

        Dans cette section, cochez l’option **Read and write permissions**, puis n'oubliez pas de cliquer sur **Save** pour enregistrer les modifications.

    - **Configuration des clés secrètes**
        Pour configurer des clés secrètes dans un dépôt GitHub, suivez les étapes suivantes :
        
        - Accédez aux **Settings** du dépôt.
        - Rendez-vous dans l'onglet **Secrets and variables** > **Actions**.
        - Faites défiler jusqu’à la section **Repository secrets**.
        
        Une fois dans cette section, cliquez sur le bouton vert **New repository secret** pour ajouter une nouvelle clé secrète.
        
        **Trois** variables secrètes sont nécessaires pour faire fonctionner les workflows :
        
        - **UNITY_EMAIL** : L’adresse email du compte Unity qui détient la licence.
        - **UNITY_PASSWORD** : Le mot de passe de ce même compte Unity.
        - **UNITY_LICENSE** : La clé de licence Unity. Si vous ne savez pas comment la récupérer, allez sur [[Unity Subscriptions](https://id.unity.com/en/subscriptions)](https://id.unity.com/en/subscriptions) pour obtenir la clé de série, puis suivez le guide officiel de Unity ou les étapes sur Unity Hub dans **Preferences > Licenses > Add** pour ajouter la licence.
        
        Une fois toutes ces variables ajoutées, les premières étapes de configuration de votre workflow sont complètes.
2. **Template ‘unity_builder.yaml’**

    Le code fourni dans ce **template** inclut une **pré-documentation** pour aider à diagnostiquer les erreurs les plus courantes dans des cas futurs.

    Ce template permet de **vérifier** la licence Unity, de **compiler** le projet Unity, et d'**exécuter** les tests associés.
    
    - **Code**
        
        ```yaml
        name: Check if Unity Project build correctly🔨
        
        # OMGG Github Action for Unity Project
        # It's a workflow that check the Unity license validity, and build the project.
        # The result of the build can be found in the artifacts of the workflow.
        
        on:
          # Here it's an example, change it for respect OMGG's github convention
          push:
            branches:
              - main
          workflow_dispatch:
        
        env:
          # -- Secrets --
          UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }} # The license of Unity, care the expiration date.
          UNITY_EMAIL: ${{ secrets.UNITY_EMAIL }}
          UNITY_PASSWORD: ${{ secrets.UNITY_PASSWORD }}
        
          # -- Variables --
        
          # ! The expiration date is 2025-09-23 so when it's expired, the build will fail, and it will need an update of license.
          # NOTE: When the UNITY_LICENSE will be update, please add the new expiration date here.
          stopDate: '2025-09-23T16:18:03' # Example of date for a Unity License, you can found it on your own license.
        
          # Path of the project in the repository.
          projectPath: 'project_name' # Change this for the path of your project.
        
          # The version of Unity to use.
          # Note: We currently use 2022.3.44f1 for dev the project, but their is no docker image for this version.
          #       So, we use the latest version that have a docker image.
          unityVersion: '2022.3.42f1'
        
          # ! If the version of Unity change, know that the docker image may need an update.
          # You can found other version: https://hub.docker.com/r/unityci/editor/tags
          dockerImage: 'unityci/editor:windows-2022.3.42f1-windows-il2cpp-3.1.0'
        
        jobs:
          checkLicense:
            name: Check for the Unity license📝
            runs-on: ubuntu-latest
            steps:
              - name: Fail - No license
                if: ${{ !startsWith(env.UNITY_LICENSE, '<') }}
                run: exit 1
              - name: Check license expiration
                run: |
                  currentDate=$(date -u +"%Y-%m-%dT%H:%M:%S")
                  if [[ "$currentDate" > "${{ env.stopDate }}" ]]; then
                    echo "License expired"
                    exit 1
                  fi
          build:
            name: Build Unity Project🔨
            runs-on: windows-latest
            needs: checkLicense
            strategy:
              fail-fast: false
              matrix:
                targetPlatform:
                  # The target platform to build the project for.
                  # Need to add more platform if the project need to be built for more platform.
                  # Example : StandaloneOSX, StandaloneLinux64, WebGL, iOS, Android, etc...
                  - StandaloneWindows64
            steps:
              - name: Checkout repository
                uses: actions/checkout@v4
                with:
                  lfs: true
              - name: Cache Unity
                uses: actions/cache@v4
                with:
                  path: ${{ env.projectPath }}/Library
                  key: Library-${{ env.projectPath }}-${{ matrix.targetPlatform }}
                  restore-keys: |
                    Library-${{ env.projectPath }}-
                    Library-
              - name: Build project
                # This step can failed if the Library folder is exacly the same as the cache.
                # It will say:
                # - Error: Branch is dirty. Refusing to base semantic version on uncommitted changes
                uses: game-ci/unity-builder@v4.2.3
                env:
                  UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }}
                  UNITY_EMAIL: ${{ secrets.UNITY_EMAIL }}
                  UNITY_PASSWORD: ${{ secrets.UNITY_PASSWORD }}
                with:
                  projectPath: ${{ env.projectPath }}
                  unityVersion: ${{ env.unityVersion }}
                  targetPlatform: ${{ matrix.targetPlatform }}
                  buildName: ${{ env.projectPath }}
              - name: Upload build artifacts
                uses: actions/upload-artifact@v3
                with:
                  name: Build-${{ matrix.targetPlatform }}
                  path: build/${{ matrix.targetPlatform }}
        
          testRunner:
            needs:
              - checkLicense
              - build
            strategy:
              matrix:
                targetPlatform:
                  # The target platform to build the project for.
                  # Need to add more platform if the project need to be built for more platform.
                  # Example : StandaloneOSX, StandaloneLinux64, WebGL, iOS, Android, etc...
                  - StandaloneWindows64
            name: Test all modes 🧪
            runs-on: windows-latest
            steps:
              - name: Checkout code
                uses: actions/checkout@v4
              - name: Create LFS file list
                run: git lfs ls-files | cut -d ' ' -f1 | sort > .lfs-asset-id
              - name: Restore LFS cache
                uses: actions/cache@v2
                id: lfs-cache
                with:
                  path: .git/lfs
                  key: ${{ runner.os }}-lfs-${{ hashFiles('.lfs-asset-id') }}
              - name: Git LFS pull
                run: |
                  git lfs pull
                  git add .
                  git reset --hard
              - name: Restore library cache
                uses: actions/cache@v2
                with:
                  path: ${{ env.projectPath }}/Library
                  key: Library-${{ env.projectPath }}-{{ $matrix.targetPlatform }}
                  restore-keys: |
                    Library-${{ env.projectPath }}-
                    Library-
              - name: Run Test
                id: tests
                uses: game-ci/unity-test-runner@v4
                env:
                  UNITY_LICENSE: ${{ env.UNITY_LICENSE }}
                  UNITY_EMAIL: ${{ env.UNITY_EMAIL }}
                  UNITY_PASSWORD: ${{ env.UNITY_PASSWORD }}
                with:
                  projectPath: ${{ env.projectPath }}
                  githubToken: ${{ secrets.GITHUB_TOKEN }}
                  customImage: ${{ env.dockerImage }}
                  checkName: ${{ matrix.testMode }} Test Results
                  coverageOption: 'generateAdditionalMetrics;generateHtmlReport;generateBadgeReport'
              - name: Store test results
                uses: actions/upload-artifact@v3
                if: always()
                with:
                  name: Test results for ${{ matrix.targetPlatform }}
                  path: ${{ steps.tests.outputs.artifactsPath }}
              - name: Code Coverage Report
                uses: actions/upload-artifact@v3
                if: always()
                with:
                  name: Coverage results for ${{ matrix.targetPlatform }}
                  path: ${{ steps.tests.outputs.coveragePath }}
        
          release:
            needs:
              - build
              - testRunner
            runs-on: ubuntu-latest
            strategy:
              matrix:
                targetPlatform:
                  # The target platform to build the project for.
                  # Need to add more platform if the project need to be built for more platform.
                  # Example : StandaloneOSX, StandaloneLinux64, WebGL, iOS, Android, etc...
                  - StandaloneWindows64
            steps:
              - name: Checkout repository
                uses: actions/checkout@v2
              - name: Get last commit message
                id: get_commit_message
                run: |
                  LAST_COMMIT_MESSAGE=$(git log -1 --pretty=%B)
                  echo "LAST_COMMIT_MESSAGE=${LAST_COMMIT_MESSAGE//$'\n'/\\n}" >> $GITHUB_ENV
              - name: Extract version from commit message
                id: version
                run: |
                  TAG=$(echo "${{ env.LAST_COMMIT_MESSAGE }}" | grep -o -E '[0-9]+\.[0-9]+\.[0-9]+(-[a-zA-Z]+)?')
                  echo "Extracted TAG: $TAG"
                  if [ -z "$TAG" ]; then
                    echo "No valid tag found in the commit message."
                    exit 1
                  fi
                  TAG="v$TAG"  # Ajoute le préfixe 'v'
                  echo "TAG=$TAG" >> $GITHUB_ENV
        
              - name: Download binaries
                uses: actions/download-artifact@v3
                with:
                  path: build
              - name: List files in build directory # Debug for showing all the files that contains the Unity build.
                run: ls -R build
              - name: Create a ZIP of the build folder
                run: |
                  zip -r build/Release.zip build/Build-${{ matrix.targetPlatform }}/*
              - name: Create Release
                id: create_release
                uses: softprops/action-gh-release@v1
                with:
                  tag_name: ${{ env.TAG }}
                  body: 'Auto-generated release'
                  files: |
                    build/Release.zip
                env:
                  GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        ```
        
    - **Modifications à apporter au template**
        
        Avant tout, il est important de modifier les variables afin de s’assurer que l’environnement fonctionne dans de bonne condition. Pour cela,  il suffit de les mettre à jour comme suit :
        
        ```yaml
          # -- Variables --
        
          # ! The expiration date is 2025-09-23 so when it's expired, the build will fail, and it will need an update of license.
          # NOTE: When the UNITY_LICENSE will be update, please add the new expiration date here.
          stopDate: '2025-09-23T16:18:03'
        
          # Path of the project in the repository.
          projectPath: 'Vermines'
        
          # The version of Unity to use.
          # Note: We currently use 2022.3.44f1 for dev the project, but their is no docker image for this version.
          #       So, we use the latest version that have a docker image.
          unityVersion: '2022.3.42f1'
        
          # ! If the version of Unity change, know that the docker image may need an update.
          # You can found other version: https://hub.docker.com/r/unityci/editor/tags
          dockerImage: 'unityci/editor:windows-2022.3.42f1-windows-il2cpp-3.1.0'
        ```
        
        - **stopDate** : C'est la date d'expiration associée à la licence contenue dans la clé secrète du dépôt. Il est important de la modifier avec la date réelle pour permettre une vérification de l’expiration à partir du workflow.
            
            ```xml
            <StopDate Value="2025-09-23T16:18:03" />
            ```
            
        - **projectPath** : Chemin vers le projet Unity. Si possible, ne placez pas le projet à la racine du dépôt, mais dans un dossier portant le nom du projet.
        - **unityVersion & dockerImage** : Il ne s'agit pas de la version exacte de l'éditeur Unity utilisée par l'entreprise, mais de la version de l'image Docker la plus récente compatible avec notre version Unity. Si la version de Unity change à l’avenir, il sera nécessaire de mettre à jour ces valeurs. Vous pouvez consulter les versions disponibles sur [[Docker Hub](https://hub.docker.com/r/unityci/editor/tags)](https://hub.docker.com/r/unityci/editor/tags) pour assurer la compatibilité du workflow.
        
        La dernière chose que vous pouvez ajuster, si nécessaire, est la configuration des plateformes sur lesquelles vous souhaitez que le projet soit compilé.
        
        ```yaml
        targetPlatform:
          # The target platform to build the project for.
          # Need to add more platform if the project need to be built for more platform.
          # Example : StandaloneOSX, StandaloneLinux64, WebGL, iOS, Android, etc...
          - StandaloneWindows64
        ```
        
        Attention, cette section se trouve à la fois dans la partie **build** du workflow et dans celle dédiée aux **tests**. Voici quelques exemples de valeurs possibles à utiliser pour cette section :
        
        - **StandaloneWindows64** : Build pour Windows
        - **StandaloneOSX** : Build pour macOS
        - **StandaloneLinux64** : Build pour Linux
        - **WebGL** : Build pour le web
        - **iOS** : Build pour iOS
        - **Android** : Build pour Android
        - etc.
        
        Assurez-vous d'ajuster les plateformes en fonction des besoins spécifiques de votre projet.
## Comment ça fonctionne

Le workflow `Check if Unity Project build correctly🔨` est conçu pour vérifier la validité de la licence Unity et pour construire le projet. Les résultats de la construction sont disponibles dans les artefacts du workflow.

### Déclenchement du workflow

```yaml
on:
  push:
    branches:
      - main
  workflow_dispatch:

```

Le workflow s'exécute lorsqu'un push sur la branch `main`  est fait et seulement si la branch depuis laquelle viens le push s’appelle `release-1.0.0` en remplaçant bien évidemment '1.0.0' par la version. Elle peux aussi être éxécuter manuellement via GitHub. Cela garantit que les builds sont vérifiés avant d'intégrer des modifications.

### Environnement

```yaml
env:
  UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }} # Licence Unity, attention à la date d'expiration.
  UNITY_EMAIL: ${{ secrets.UNITY_EMAIL }}
  UNITY_PASSWORD: ${{ secrets.UNITY_PASSWORD }}
  stopDate: '2025-09-23T16:18:03' # Date d'expiration de la license Unity
  projectPath: 'Vermines'
  unityVersion: '2022.3.42f1' # Version de Unity que le docker doit utiliser
  dockerImage: 'unityci/editor:windows-2022.3.42f1-windows-il2cpp-3.1.0' # Image docker pour build et tester Unity
```

Cette section définit les variables d'environnement nécessaires à l'exécution du workflow, y compris les secrets pour la licence Unity et les informations d'identification du compte Unity. Cela inclut également des variables personnalisées, comme la date d'expiration de la licence et le chemin du projet dans le dépôt.

### Étapes du Workflow

- **Vérification de la Licence Unity**
    
    ```yaml
    jobs:
      checkLicense:
        name: Check for the Unity license📝
        runs-on: ubuntu-latest
        steps:
          - name: Fail - No license
            if: ${{ !startsWith(env.UNITY_LICENSE, '<') }}
            run: exit 1
          - name: Check license expiration
            run: |
              currentDate=$(date -u +"%Y-%m-%dT%H:%M:%S")
              if [[ "$currentDate" > "${{ env.stopDate }}" ]]; then
                echo "License expired"
                exit 1
              fi
    ```
    
    Cette étape vérifie la présence d'une licence Unity valide et s'assure qu'elle n'est pas expirée. Si la licence est manquante ou expirée, le workflow échoue, empêchant la construction du projet.
    
- **Construction du Projet Unity**
    
    ```yaml
    build:
      name: Build Unity Project🔨
      runs-on: windows-latest
      needs: checkLicense
      strategy:
        fail-fast: false
        matrix:
          targetPlatform:
            - StandaloneWindows64
    ```
    
    Le job de construction s'exécute sur un environnement Windows. Il dépend de la réussite de la vérification de la licence. La stratégie de construction utilise une matrice pour spécifier la plateforme cible. Actuellement, seule la construction pour Windows est configurée.
    
    **Étapes de construction :**
    
    1. **Checkout du dépôt :**
        
        ```yaml
        - name: Checkout repository
          uses: actions/checkout@v4
          with:
            lfs: true
        ```
        
    2. **Mise en cache de la bibliothèque Unity :**
        
        ```yaml
        - name: Cache Unity
          uses: actions/cache@v4
          with:
            path: ${{ env.projectPath }}/Library
            key: Library-${{ env.projectPath }}-${{ matrix.targetPlatform }}
            restore-keys: |
              Library-${{ env.projectPath }}-
              Library-
        ```
        
    3. **Construction du projet :**
        
        ```yaml
        - name: Build project
          uses: game-ci/unity-builder@v4.2.3
          env:
            UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }}
            UNITY_EMAIL: ${{ secrets.UNITY_EMAIL }}
            UNITY_PASSWORD: ${{ secrets.UNITY_PASSWORD }}
          with:
            projectPath: ${{ env.projectPath }}
            unityVersion: ${{ env.unityVersion }}
            targetPlatform: ${{ matrix.targetPlatform }}
            buildName: ${{ env.projectPath }}
        ```
        
    4. **Téléversement des artefacts de construction :**
        
        ```yaml
        - name: Upload build artifacts
          uses: actions/upload-artifact@v3
          with:
            name: Build-${{ matrix.targetPlatform }}
            path: build/${{ matrix.targetPlatform }}
        ```
        
    
    Ces étapes permettent de vérifier le code, de mettre en cache les fichiers Unity, de construire le projet et d'upload les artefacts générés.
    
- **Exécution des tests**
    
    ```yaml
    testRunner:
      needs:
        - checkLicense
        - build
      strategy:
        matrix:
          targetPlatform:
            - StandaloneWindows64
      name: Test all modes 🧪
      runs-on: windows-latest
    ```
    
    Le job de test s'exécute après la vérification de la licence et la construction. Il utilise également une matrice pour spécifier les plateformes à tester.
    
    **Étapes de construction :**
    
    1. **Checkout du code :**
        
        ```yaml
        - name: Checkout code
          uses: actions/checkout@v4
        ```
        
    2. **Création d'une liste de fichiers LFS :**
        
        ```yaml
        - name: Create LFS file list
          run: git lfs ls-files | cut -d ' ' -f1 | sort > .lfs-asset-id
        ```
        
    3. **Restauration du cache LFS :**
        
        ```yaml
        - name: Restore LFS cache
          uses: actions/cache@v2
          id: lfs-cache
          with:
            path: .git/lfs
            key: ${{ runner.os }}-lfs-${{ hashFiles('.lfs-asset-id') }}
        ```
        
    4. **Pull des fichiers LFS :**
        
        ```yaml
        - name: Git LFS pull
          run: |
            git lfs pull
            git add .
            git reset --hard
        ```
        
    5. **Restauration du cache de la bibliothèque :**
        
        ```yaml
        - name: Restore library cache
          uses: actions/cache@v2
          with:
            path: ${{ env.projectPath }}/Library
            key: Library-${{ env.projectPath }}-{{ $matrix.targetPlatform }}
            restore-keys: |
              Library-${{ env.projectPath }}-
              Library-
        ```
        
    6. **Exécution des tests :**
        
        ```yaml
        - name: Run Test
          id: tests
          uses: game-ci/unity-test-runner@v4
          env:
            UNITY_LICENSE: ${{ env.UNITY_LICENSE }}
            UNITY_EMAIL: ${{ env.UNITY_EMAIL }}
            UNITY_PASSWORD: ${{ env.UNITY_PASSWORD }}
          with:
            projectPath: ${{ env.projectPath }}
            githubToken: ${{ secrets.GITHUB_TOKEN }}
            customImage: ${{ env.dockerImage }}
            checkName: ${{ matrix.testMode }} Test Results
            coverageOption: 'generateAdditionalMetrics;generateHtmlReport;generateBadgeReport' # Cette ligne peux changer selon si c'est un package Unity ou un jeu (.exe) | -> https://game.ci/docs/github/test-runner/#coverageoptions
        ```

    7. **Téléversement des artefacts de tests :**

        ```yaml
        - name: Store test results
          uses: actions/upload-artifact@v3
          if: always()
          with:
            name: Test results for ${{ matrix.targetPlatform }}
            path: ${{ steps.tests.outputs.artifactsPath }}
        ```

    8. **Téléversement des artefacts de coverage :**

        ```yaml
        - name: Code Coverage Report
          uses: actions/upload-artifact@v3
          if: always()
          with:
            name: Coverage results for ${{ matrix.targetPlatform }}
            path: ${{ steps.tests.outputs.coveragePath }}
        ```

    Cette section exécute les tests automatisés sur le projet, garantissant que le code fonctionne correctement après chaque build.
    
- **Création de la release**
    
    ```yaml
    release:
        needs:
          - build
          - testRunner
        runs-on: ubuntu-latest
        strategy:
          matrix:
            targetPlatform:
              - StandaloneWindows64
    ```
    
    Le job de release s’éxécute à la fin du build et de l’éxécution des test.
    
    Dans les target platforme il s’agit de toute les plateformes que l’on veux mettre dans la release.
    
    **Étapes de construction :**
    
    1. **Checkout du code :**
        
        ```yaml
        - name: Checkout code
          uses: actions/checkout@v4
        ```
        
    2. Récupération de la version de la release souhaité
        
        ```yaml
        - name: Get last commit message
          id: get_commit_message
          run: |
            LAST_COMMIT_MESSAGE=$(git log -1 --pretty=%B)
            echo "LAST_COMMIT_MESSAGE=${LAST_COMMIT_MESSAGE//$'\n'/\\n}" >> $GITHUB_ENV
        - name: Extract version from commit message
          id: version
          run: |
            TAG=$(echo "${{ env.LAST_COMMIT_MESSAGE }}" | grep -o -E '[0-9]+\.[0-9]+\.[0-9]+(-[a-zA-Z]+)?')
            echo "Extracted TAG: $TAG"
            if [ -z "$TAG" ]; then
              echo "No valid tag found in the commit message."
              exit 1
            fi
            TAG="v$TAG"  # Ajoute le préfixe 'v'
            echo "TAG=$TAG" >> $GITHUB_ENV
        ```
        
        Dans la première étape on récupère premièrement le commit du merge de la pull request réaliser vers main, afin de récupérer la version de release souhaité.
        
        Si le format n’est pas correcte le workflow va échouer, il faut donc bien faire attention de ne pas faire de push vers main dans un mauvais format.
        
    3. **Récupération du dossier `build/`, générer par la 'Construction du Projet Unity'**
        
        ```yaml
        - name: Download binaries
          uses: actions/download-artifact@v3
          with:
            path: build
        - name: List files in build directory # Debug for showing all the files that contains the Unity build.
          run: ls -R build
        ```
        
        En plus de récupérer son dossier on affiche aussi son contenu à l’aide de `ls -R build` afin de pouvoir débugger si il y a un éventuel problème.
        
    4. **Création du fichier Release.zip**
        
        ```yaml
        - name: Create a ZIP of the build folder
          run: |
            zip -r build/Release.zip build/Build-${{ matrix.targetPlatform }}/*
        ```
        
    5. **Création de la release (nom, body et attachment)**
        
        ```yaml
        - name: Create Release
          id: create_release
          uses: softprops/action-gh-release@v1
          with:
            tag_name: ${{ env.TAG }}
            body: 'Auto-generated release'
            files: |
              build/Release.zip
          env:
            GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        ```
        
    
    Cette section est exécuter après le build et la réalisation des tests afin de s’assurer de sa stabilité avant de créer une release afin de pouvoir déploier le projet sur une version stable.

Pour la maintenance du workflow, toutes les informations nécessaires ont été expliquées dans cette documentation. Si des informations manquent, veuillez consulter les commentaires disponibles dans le template, qui serviront de guide. Vous pouvez également contacter le développeur responsable du déploiement pour toute question supplémentaire.

[@PharaEthan](https://github.com/PharaEthan/)
</details>