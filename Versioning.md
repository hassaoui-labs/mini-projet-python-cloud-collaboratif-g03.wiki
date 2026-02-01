# Qu’est-ce que le versioning ?
Le versioning (ou gestion de versions) permet de suivre l’évolution d’un projet logiciel dans le temps. Il offre plusieurs avantages essentiels :
* Suivi de l’évolution du code : chaque modification est enregistrée avec son auteur et sa date
* Historique complet : possibilité de consulter toutes les versions précédentes
* Retour en arrière : restauration d’une version antérieure en cas d’erreur ou de régression
* Collaboration efficace : travail simultané de plusieurs contributeurs
* Compréhension des changements : messages de commit expliquant le pourquoi des modifications
# Structure du dépôt
notebooks/
├── .gitkeep
├── notebook_moyenne.ipynb
├── notebook_carre.ipynb
├── notebook_lire_fichier.ipynb
├── notebook_api_http.ipynb

README.md
COMMIT_JOURNAL.md
Mini_projet_Python_cloud_collaboratif.pdf

# Workflow de versioning
## Avec Google Colab (Cloud)
Le workflow cloud simplifie le processus de versioning grâce à l'intégration directe avec GitHub :
1.Créer/modifier le notebook dans Google Colab
2.Fichier  Enregistrer une copie dans GitHub
3.Sélectionner le dépôt et la branche cible
4.Écrire un message de commit descriptif
5.Valider l'enregistrement
## En local (pour référence)
Pour les développeurs travaillant en local, voici les commandes Git classiques :
* Ajouter les modifications à l'index git add notebook.ipynb
* Créer un commit avec un message descriptif
* git commit -m "Fix: correction division par zéro"
* Pousser les modifications vers GitHub git push origin main
# Convention de messages de commit
## Format recommandé :
[Type] Description courte
Types possibles :
 •Add: Ajout de fonctionnalité
 •Fix: Correction of bug
 •Update: Mise à jour
 •Doc: Documentation
 •Refactor: Refactorisation du code
# Gestion des versions
## Nomenclature des versions
- **v0** : Version initiale avec erreur volontaire (pour démonstration)
- **v1** : Première correction de l’erreur principale
- **v2** : Améliorations supplémentaires (validation, gestion d’exceptions)
- **v3+** : Versions ultérieures avec optimisations et fonctionnalités additionnelles
# Consulter l'historique sur GitHub
1.Sur la page du dépôt GitHub, cliquer sur l'onglet "Commits"
2.Cliquer sur un commit spécifique pour voir les modifications détaillées 
3.Utiliser "Blame" pour voir qui a modifié chaque ligne et quand
4.Comparer deux versions avec l'option "Compare"
# Collaboration avec Git
## Bonnes pratiques collaboratives
      •	Commits fréquents mais significatifs (éviter les micro-commits inutiles)
      •	Messages clairs et descriptifs (expliquer le "pourquoi" pas seulement le "quoi")
      •	Pull avant push en environnement local pour éviter les conflits
      •	Communication régulière avec l'équipe sur les modifications majeures
      •	Documentation systématique des changements importants
      •	Revue de code par les pairs avant intégration (si applicable)


## Éviter les conflits
     •	Travailler sur des fichiers différents autant que possible
     •	Communiquer les modifications majeures avant de les effectuer
     •	Synchroniser régulièrement avec le dépôt distant
     •	Utiliser des branches séparées pour les fonctionnalités majeures


# Qu’est-ce que le versioning ?

Le **versioning** (ou gestion de versions) permet de suivre l’évolution d’un projet logiciel dans le temps.
Il offre plusieurs avantages essentiels :

* **Suivi de l’évolution du code** : chaque modification est enregistrée avec son auteur et sa date
* **Historique complet** : possibilité de consulter toutes les versions précédentes
* **Retour en arrière** : restauration d’une version antérieure en cas d’erreur ou de régression
* **Collaboration efficace** : travail simultané de plusieurs contributeurs
* **Compréhension des changements** : messages de commit expliquant le *pourquoi* des modifications

---

# Structure du dépôt

```
notebooks/
├── .gitkeep
├── notebook_moyenne.ipynb
├── notebook_carre.ipynb
├── notebook_lire_fichier.ipynb
├── notebook_api_http.ipynb

README.md
COMMIT_JOURNAL.md
Mini_projet_Python_cloud_collaboratif.pdf
```

---

# Workflow de versioning

## Avec Google Colab (Cloud)

Le workflow cloud simplifie le processus de versioning grâce à l’intégration directe avec GitHub :

1. Créer ou modifier le notebook dans **Google Colab**
2. Aller dans **Fichier → Enregistrer une copie dans GitHub**
3. Sélectionner le dépôt et la branche cible
4. Écrire un message de commit descriptif
5. Valider l’enregistrement

---

## En local (pour référence)

Pour les développeurs travaillant en local, les commandes Git classiques sont utilisées :

```bash
git add notebook.ipynb
git commit -m "Fix: correction division par zéro"
git push origin main
```

---

# Convention de messages de commit

## Format recommandé

```
[Type] Description courte
```

### Types possibles

* **Add** : Ajout de fonctionnalité
* **Fix** : Correction de bug
* **Update** : Mise à jour
* **Doc** : Documentation
* **Refactor** : Refactorisation du code

---

# Gestion des versions

## Nomenclature des versions

* **v0** : Version initiale avec erreur volontaire (pour démonstration)
* **v1** : Première correction de l’erreur principale
* **v2** : Améliorations supplémentaires (validation, gestion d’exceptions)
* **v3+** : Versions ultérieures avec optimisations et fonctionnalités additionnelles

---

# Consulter l’historique sur GitHub

1. Sur la page du dépôt GitHub, cliquer sur l’onglet **Commits**
2. Cliquer sur un commit spécifique pour voir les modifications détaillées
3. Utiliser **Blame** pour voir qui a modifié chaque ligne et quand
4. Comparer deux versions avec l’option **Compare**

---

# Collaboration avec Git

## Bonnes pratiques collaboratives

* Commits fréquents mais significatifs (éviter les micro-commits inutiles)
* Messages clairs et descriptifs (expliquer le *pourquoi*, pas seulement le *quoi*)
* `Pull` avant `push` en environnement local pour éviter les conflits
* Communication régulière sur les modifications majeures
* Documentation systématique des changements importants
* Revue de code par les pairs avant intégration (si applicable)

---

## Éviter les conflits

* Travailler sur des fichiers différents autant que possible
* Communiquer les modifications majeures avant de les effectuer
* Synchroniser régulièrement avec le dépôt distant
* Utiliser des branches séparées pour les fonctionnalités majeures




