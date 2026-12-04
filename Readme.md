# Atelier Git & GitHub — Club de Développement

Bienvenue sur le dépôt officiel d'entraînement collaboratif du club !  
L'objectif de ce projet est de pratiquer **les bonnes pratiques Git utilisées en entreprise** : travail sur branches dédiées, commits propres, Pull Requests (PR), revue de code et résolution de conflits.

---

## Structure du projet

```text
atelier-git-club/
├── README.md          # Consignes, workflow et règles de contribution
└── membres/
    ├── modele.md      # Modèle de fiche à copier
    └── prenom-nom.md  # Fiche individuelle de chaque membre
```

---

## Prérequis

* **Git** installé et configuré (`git config --global user.name` et `user.email`)
* Un compte **GitHub**

---

## Votre mission (étape par étape)

### 1. Récupérer le dépôt

* **Si vous avez un accès direct (collaborateur) :**
  ```bash
  git clone <URL_DU_DEPOT>
  cd atelier-git-club
  ```

* **Si vous passez par un fork :**
  1. Cliquez sur **Fork** en haut à droite de la page GitHub du dépôt.
  2. Clonez **votre fork** en local :
     ```bash
     git clone <URL_DE_VOTRE_FORK>
     cd atelier-git-club
     ```
  3. Ajoutez le dépôt principal sous le nom `upstream` :
     ```bash
     git remote add upstream <URL_DU_DEPOT_PRINCIPAL>
     ```

---

### 2. Créer votre branche de travail

Ne travaillez **jamais directement sur `main`**. Partez toujours d'une branche `main` à jour et créez une branche dédiée :

```bash
git switch main
git pull origin main
git switch -c feat/fiche-prenom-nom
```
*(Exemple : `git switch -c feat/fiche-awa-kone`)*

---

### 3. Créer votre fiche membre

1. Copiez le fichier modèle `membres/modele.md` et renommez-le avec votre prénom et votre nom :
   ```bash
   cp membres/modele.md membres/prenom-nom.md
   ```
2. Ouvrez `membres/prenom-nom.md` et complétez toutes les rubriques :
   * **Rôle / Spécialité**
   * **Ville**
   * **GitHub**
   * **Outil ou langage préféré**
   * **Objectif dans le club de développement**
   * **Liste des projets que vous voudriez cette année**
   * **Ma citation ou devise**

---

### 4. Committer et pousser votre branche

Contrôlez l'état de vos fichiers, créez un commit clair, puis poussez votre branche sur GitHub :

```bash
git status
git add membres/prenom-nom.md
git commit -m "feat: ajout de la fiche de Prénom Nom"
git push -u origin feat/fiche-prenom-nom
```

---

### 5. Ouvrir une Pull Request (PR)

1. Rendez-vous sur GitHub : cliquez sur **Compare & pull request**.
2. Vérifiez que la branche de destination est bien **`main`**.
3. Renseignez un titre explicite (ex. : `feat: ajout de la fiche de Prénom Nom`) et une courte description de votre ajout.
4. Demandez une **revue (Code Review)** à un responsable ou à un membre du club avant la fusion (`Merge`).

---

## Règles du dépôt (workflow entreprise)

* **Branche `main` protégée** : aucun `push` direct sur `main` n'est autorisé.
* **Ne pas modifier `membres/modele.md`** : ce fichier sert uniquement de base à copier.
* **Convention de branches** :
  * `feat/...` pour un nouvel ajout (ex. : `feat/fiche-prenom-nom`)
  * `fix/...` pour une correction (ex. : `fix/coquille-prenom-nom`)
  * `docs/...` pour une amélioration de documentation
* **Une branche = une PR ciblée** : une seule tâche par Pull Request.
* **Mise à jour régulière** : avant de créer une nouvelle branche, pensez toujours à synchroniser votre branche `main` (`git fetch` puis `git merge`).