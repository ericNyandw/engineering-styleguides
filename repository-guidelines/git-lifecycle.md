# 🌿 Git : Cycle de vie

Référentiel opérationnel des bonnes pratiques et commandes essentielles pour maîtriser le flux Git au quotidien.

---

## 🔀 Gestion des Branches

Standard opérationnel pour gérer le cycle complet d'une branche (du merge jusqu'au démarrage du ticket suivant) et maîtriser les procédures de retour arrière. Cette gestion est structurée en deux parties :

### 📌 Partie 1 : Cycle complet (Merge, Audit, Nettoyage & Nouveau ticket)

#### 💡 Ce qu'il faut savoir (Logique de base)
* **Pointeur uniquement :** Une branche Git n'est qu'une étiquette sur un commit. La supprimer après un merge efface l'étiquette, jamais le code ni l'historique intégrés dans `main`.
* **Règle d'or :** Ne jamais réutiliser une ancienne branche mergée pour coder un nouveau ticket.

#### 🔄 Étape 1 : Vérifier sa position, Merger et Valider sur le dépôt
Avant de toucher aux branches, s'assurer que le code est bien fusionné et en sécurité sur `main` :

1. **Vérifier sur quelle branche on se trouve** (l'astérisque `*` indique la branche active) et basculer sur `main` :
   ```bash
   git branch
   git checkout main
   git pull
   ```
2. **Fusionner la feature dans `main` et pousser sur GitHub :**
   ```bash
   git merge feature/nom-branche
   git push origin main
   ```
3. **Contrôle visuel (Check) :** Vérifier sur GitHub que les fichiers et le dernier commit sont bien présents dans `main` (et que la compilation/tests passent).

#### 🔍 Étape 2 : Auditer et trier les branches existantes (Vérifications critiques)

* **⚠️ Ce qu'il faut faire attention :**
    * **Ne pas supprimer à l'aveugle :** Vérifier quelles branches sont réellement contenues dans `main`.
    * **Chaîne de merges (Dépendances entre branches) :** Une ancienne branche (ex: `dev-sprint2`) a pu être mergée dans une branche intermédiaire (ex: `feature/manage-dreams`) avant d'arriver dans `main`. 
    * Si le bout de la chaîne est dans `main`, toute la chaîne est sécurisée.

* **🛠️ Commandes de vérification :**
  ```bash
  # 1. Lister toutes les branches locales et distantes existantes
  git branch -a

  # 2. Lister les branches DÉJÀ intégrées dans main (suppression sans risque)
  git branch --merged main

  # 3. Lister les branches NON intégrées dans main (contiennent du code isolé)
  git branch --no-merged main
  ```
* **Inspecter une branche non mergée avant de trancher :**
  ```bash
  git log main..nom-branche --oneline
  ```

#### 🧹 Étape 3 : Appliquer la suppression (Local & Distant)

* **Cas A : Branches validées et mergées (Cas standard)**
    * *Exemple concret (`apiDreamDiary`) :* `feature/manage-dreams` validée et mergée dans `main` (qui contenait déjà `dev-sprint2`), et `dev-add30` déjà intégrée.
  ```bash
  # 1. Supprimer en local (-d sécurisé : Git bloque si la branche n'est pas mergée)
  git branch -d dev-add30 dev-sprint2 feature/manage-dreams

  # 2. Supprimer sur le dépôt distant (GitHub)
  git push origin --delete dev-add30 dev-sprint2 feature/manage-dreams
  ```

* **Cas B : Branches non mergées (Cas particuliers)**
    * **Piste abandonnée / test inutile :** Forcer la suppression avec `-D` majuscule :
      ```bash
      git branch -D nom-branche-abandonnee
      ```
    * **Code à garder en archive ("au cas où") :** Créer un tag figé avant de supprimer la branche :
      ```bash
      git tag archive/nom-branche nom-branche
      git branch -D nom-branche
      ```

#### ✅ Étape 4 : Synchronisation et contrôle final
Nettoyer les références distantes "fantômes" restées en mémoire cache sur le PC et valider que le dépôt est propre :

```bash
# 1. Élaguer les références distantes supprimées sur GitHub
git fetch --prune

# 2. Vérification finale (ne doit afficher que * main et remotes/origin/main)
git branch -a
```

#### 🚀 Étape 5 : Démarrer un nouveau ticket / Sprint (Si occasion)
Toujours repartir d'une base `main` propre et synchronisée pour le ticket suivant :

```bash
git checkout main
git pull
git checkout -b feature/nom-du-nouveau-ticket
```
* **Préfixes standards :** `feature/` (nouvelle fonctionnalité), `fix/` (correction de bug), `refactor/` (nettoyage technique).

---

### 🔙 Partie 2 : Procédures de récupération (Rollback)

#### 1. Annuler un merge défectueux dans `main`
Si le code mergé introduit un bug et doit être retiré proprement de `main` sans réécrire l'historique :

```bash
# 1. Repérer l'identifiant (hash) du commit de merge
git log --oneline

# 2. Créer un commit inverse qui annule tout l'apport de la branche mergée
git revert -m 1 <hash-du-commit-de-merge>
git push origin main
```

#### 2. Restaurer une branche supprimée par erreur
Si une branche a été supprimée trop tôt en local et doit être récupérée telle qu'elle était :

```bash
# 1. Consulter l'historique de sécurité de Git pour retrouver le dernier commit de la branche
git reflog

# 2. Recréer la branche à partir de ce hash
git checkout -b nom-branche-restauree <hash-dernier-commit>
```

---
*Document évolutif — Prochaines sections prévues : Gestion des Commits, Gestion des Conflits, Stash & Rebase.*
