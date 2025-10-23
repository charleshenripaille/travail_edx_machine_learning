# edx_machinelearning



# 👀 A propos

repo pour les différents exercices edx


# 🐍 Configuration de l’environnement Python

Ce projet utilise un environnement virtuel (`venv`) pour isoler les dépendances et assurer la reproductibilité entre environnements.

---

## Résumé des commandes principales

| Action                      | Commande                                                                   |
| --------------------------- | -------------------------------------------------------------------------- |
| Créer un venv               | `python3 -m venv .venv`                                                    |
| Activer (macOS/Linux)       | `source .venv/bin/activate`                                                |
| Activer (Windows)           | `.venv\Scripts\activate`                                                   |
| Installer les libs          | `pip install -r requirements.txt`                                          |
| Ajouter une lib             | `pip install nom_lib && pip freeze > requirements.txt`                     |
| Rendre visible dans Jupyter | `pip install ipykernel && python -m ipykernel install --user --name=.venv` |
| Désactiver venv             | `deactivate`                                                               |

💡 Bonnes pratiques

🔒 Toujours activer ton venv avant de travailler (source .venv/bin/activate)

🧾 Toujours mettre à jour ton requirements.txt après avoir ajouté des dépendances

🚫 Ne versionne jamais ton dossier .venv — ajoute-le dans ton .gitignore

🧩 Utilise un nom clair et standard (.venv) pour ton environnement

✅ Vérifie que ton kernel Jupyter correspond bien à ton environnement actif

## ⚙️ 1️⃣ Créer un environnement virtuel

Depuis la racine du projet :

```bash
python3 -m venv .venv
```

## 🚀 2️⃣ Activer l’environnement virtuel

### 🪟 Sous Windows

```bash
.venv\Scripts\activate
```

### 🍎 Sous macOS / Linux

```bash
source .venv/bin/activate
```

## 📦 3️⃣ Installer les dépendances du projet

S'assurer d’avoir un fichier requirements.txt à la racine du projet, puis installer toutes les dépendances :

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

💡 Cette commande installe toutes les librairies nécessaires (Pandas, Numpy, StepMix, etc.) pour exécuter les notebooks et scripts du projet.

## 🧠 4️⃣ Rendre l’environnement visible dans Jupyter

Si l'environnement n’apparaît pas comme kernel dans VS Code ou Jupyter, installer le package ipykernel :

```bash
pip install ipykernel
python -m ipykernel install --user --name=.venv
```

✅ Cela permet à Jupyter (ou VS Code) de reconnaître ton environnement .venv comme un kernel Python utilisable.

## 🧪 5️⃣ Lancer les notebooks dans VS Code

1. Ouvrir le dossier du projet dans VS Code
1. Activer l'environnement virtuel (voir étape 2)
1. En haut à droite du notebook, cliquer sur Select Kernel
1. Choisir Python (.venv) dans la liste
1. Exécuter les cellules avec Shift + Enter

💡 Au besoin, installer l’extension Jupyter dans VS Code depuis le marketplace.

## ⚠️⚠️ 6️⃣ Ajouter de nouvelles dépendances

1. installer une nouvelle librairie :

```bash
pip install nom_de_la_librairie
```

2. **🚨 mettre à jour le fichier requirements.txt pour que tout le monde ait la même configuration**  :

```bash
pip freeze > requirements.txt
```

## 🧹 7️⃣ Désactiver l’environnement virtuel

```bash
deactivate
```

Cela revient à l’environnement Python global du système.

## 🧱 8️⃣ (Optionnel) Créer l’environnement à partir de zéro

```bash
git clone https://github.com/ton-org/ton-projet.git
cd ton-projet
python3 -m venv .venv
source .venv/bin/activate     # ou .venv\Scripts\activate sur Windows
pip install -r requirements.txt
```

Permet d'exécuter les notebooks comme décrit précédemment.

## ⚡️ 9️⃣ Vérifier l'environnement

```bash
# Vérifie l’interpréteur Python actif
which python

# Vérifie les paquets installés
pip list

# Vérifie le kernel Jupyter disponible
jupyter kernelspec list
```