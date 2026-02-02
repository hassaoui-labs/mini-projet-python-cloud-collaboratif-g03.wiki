# Guide de Debugging

Cette section décrit la méthodologie et les outils utilisés pour le debugging
collaboratif des notebooks Python dans le cadre du mini-projet.

---

## Méthodologie de debugging

Le debugging a été réalisé selon une démarche systématique en trois étapes.

| Étape | Description | Actions |
|------|------------|---------|
| **1. Reproduction** | Identifier le scénario qui provoque l’erreur | - Noter les conditions exactes<br>- Reproduire l’erreur de manière fiable<br>- Documenter le contexte |
| **2. Diagnostic** | Analyser le message d’erreur et l’état du programme | - Analyser le message d’erreur<br>- Utiliser `pdb` pour inspecter les variables<br>- Identifier la cause racine |
| **3. Validation** | Appliquer et tester la correction | - Appliquer le correctif<br>- Tester à nouveau<br>- Vérifier l’absence de régression |

---

## Outils utilisés

### Module pdb (Python Debugger)

Le module `pdb`, débogueur natif de Python, a été utilisé pour effectuer un
debugging interactif pas à pas directement dans Google Colab.

Exemple d’utilisation de base :

```python
import pdb

def ma_fonction(x):
    pdb.set_trace()  # Point d’arrêt
    resultat = x ** 2
```
---

### Commandes utiles dans pdb


| Commande | Description |
|---------|-------------|
| `n` (next) | Exécuter la ligne suivante |
| `c` (continue) | Continuer l’exécution jusqu’au prochain point d’arrêt |
| `p variable` | Afficher la valeur d’une variable |
| `pp variable` | Affichage formaté (pretty-print) d’une variable |
| `l` (list) | Afficher le code source autour de la ligne actuelle |
| `s` (step) | Entrer dans une fonction |
| `r` (return) | Continuer jusqu’au retour de la fonction actuelle |
| `q` (quit) | Quitter le débogueur |

---

## Types d’erreurs déboguées

### 1. Erreurs de typage

Problème :
La fonction input() retourne toujours une chaîne de caractères, ce qui peut
entraîner des erreurs lors d’opérations arithmétiques.

Solution :
Conversion explicite des entrées utilisateur et validation des types avant calcul.

```
x = float(input("Entrez un nombre : "))
resultat = x ** 2
```

## 2. Erreurs logiques

Problème :
Division par zéro ou liste vide non gérée.

Solution :
Ajout de contrôles logiques et gestion explicite des exceptions.

```
def moyenne(liste):
    if len(liste) == 0:
        raise ValueError("La liste ne peut pas être vide")
    return sum(liste) / len(liste)
```

## 3. Erreurs liées à l’environnement cloud

Problème :
Fichier introuvable dans Google Colab en raison de l’environnement d’exécution
temporaire.

Solution :
Création explicite du fichier ou gestion de l’exception avant lecture.

```
import os

if not os.path.exists("mon_fichier.txt"):
    with open("mon_fichier.txt", "w") as f:
        f.write("Contenu initial")
```

## 4. Erreurs réseau (API HTTP)

Problème :
URL incorrecte provoquant une erreur HTTP (404 Not Found).

Solution :
Vérification du code de statut HTTP et gestion des exceptions réseau.

```
import requests

try:
    response = requests.get(url)
    response.raise_for_status()
except requests.HTTPError as e:
    print(f"Erreur HTTP : {e}")
except requests.RequestException as e:
    print(f"Erreur réseau : {e}")
```
---

# Bonnes pratiques de debugging

- Valider systématiquement les entrées utilisateur avant toute opération

- Utiliser des blocs try/except adaptés à chaque type d’erreur

- Ajouter des commentaires explicatifs pour documenter les corrections

- Tester avec des cas limites (valeurs extrêmes, entrées invalides, listes vides)

- Documenter les corrections dans les messages de commit

- Utiliser pdb de manière ciblée plutôt que systématique

- Conserver des versions avec et sans erreur à des fins pédagogiques


---






