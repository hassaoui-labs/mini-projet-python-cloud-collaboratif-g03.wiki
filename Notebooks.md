# 1. Présentation générale

Chaque notebook suit la même logique :

* Implémentation initiale

* Introduction d’une erreur volontaire

* Analyse de l’erreur

* Correction

* Versionnement Git

# 2. Structure du dépôt
```
 notebooks/

├── .gitkeep
├── notebook_moyenne.ipynb
├── notebook_carre.ipynb
├── notebook_lire_fichier.ipynb
├── notebook_api_http.ipynb

```
# 3. Documentation détaillée des notebooks

## 3.1 Notebook : Calcul de la moyenne
Fichier : notebook_moyenne.ipynb

* ##  Objectif

Calculer la moyenne d’une liste de valeurs numériques.

* ## Implémentation initiale 

```python

def moyenne(liste):

    return sum(liste) / len(liste)

print(moyenne([]))
```


* ## Problème rencontré

Si la liste est vide, une division par zéro se produit.

* ## Correction 

```python
def moyenne(liste):

    if len(liste) == 0:

        raise ValueError("Liste vide : impossible de calculer la moyenne")

    return sum(liste) / len(liste)

```
## 3.2 Notebook : Lecture de fichier

Fichier : notebook_lire_fichier.ipynb

* ## Objectif

Lire le contenu d’un fichier texte.

* ## Implémentation initiale 

```python
def lire_fichier(fichier):
    
     with open(fichier, "r") as f:
         
        return f.readlines()

print(lire_fichier("fichier.txt"))

```
* ## Problème rencontré

Le fichier peut ne pas exister.

* ## Correction avec gestion d’exception 

```python
def lire_fichier(fichier):
    
    try:
        
        with open(fichier, "r") as f:
            
           return f.readlines()

    except FileNotFoundError:

        return ["Erreur : le fichier n'existe pas."]

```
* ## Création du fichier 

```python
    with open("fichier.txt", "w") as f:
    
       f.write("Ligne 1\nLigne 2\nLigne 3\n")

```
## 3.3 Notebook : Calcul du carré

Fichier : notebook_carre.ipynb

* ## Objectif

Calculer le carré d’un nombre donné par l’utilisateur.

* ## Implémentation initiale 

```python
def carre(x):
    
    return x ** 2

x = input("Entrez un nombre : ")

print(carre(x))

```
* ## Problème rencontré

L’entrée utilisateur est une chaîne de caractères.

* ## Correction avec validation de type 

```python
def carre(x):python

    if not isinstance(x, (int, float, complex)):

        raise TypeError("x doit être un nombre")

    return x ** 2
```
* ## Version avec gestion d’erreurs 
```python
try:

    x = float(input("Entrez un nombre : "))

    print(carre(x))

except ValueError:

    print("Erreur : veuillez entrer un nombre valide.")
```
## 3.4 Notebook : API HTTP

Fichier : notebook_api_http.ipynb

* ## Objectif

Récupérer des données depuis une API REST.

* ## Implémentation initiale avec erreur 
```python
import requests

def fetch_posts(user_id):

    url = "https://jsonplaceholder.typicode.com/posts_wrong"

    r = requests.get(url, params={"userId": user_id})

    r.raise_for_status()

    return r.json()

print(fetch_posts(1))

```
* ## Problème rencontré

L’URL est incorrecte → erreur HTTP 404.

* ## Correction avec gestion d’erreurs 
```python
def fetch_posts(user_id):

    try:

        url = "https://jsonplaceholder.typicode.com/posts"

        r = requests.get(url, params={"userId": user_id})

        r.raise_for_status()

        return r.json()

    except requests.exceptions.HTTPError:

        return [f"Erreur HTTP (status={r.status_code})"]

```
