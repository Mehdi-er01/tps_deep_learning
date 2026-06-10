# Travaux Pratiques (TP) de Deep Learning

Ce dépôt contient les travaux, notebooks et le rapport final pour une série de sessions pratiques de Deep Learning. Le projet se concentre sur l'amélioration et l'optimisation de modèles de base à travers différents domaines, incluant la classification basique, la vision par ordinateur et la prévision de séries temporelles.

## Structure du Projet

* `original/` - Contient les notebooks Jupyter initiaux, non modifiés, fournis au début des sessions.
* `tp/` - Contient les notebooks Jupyter améliorés, corrigés et optimisés avec tous les exercices complétés.
* `rapport/` - Contient la version finale PDF du rapport détaillant la méthodologie, les architectures des modèles, les résultats et l'analyse de l'ensemble des sessions pratiques.

## Contenu des Sessions Pratiques

Le projet est divisé en quatre sessions pratiques principales, toutes disponibles dans le répertoire `tp/` :

1. **Bases de la Classification (TP1)**
   * Fichier : `02_classification_improved.ipynb`
   * Se concentre sur les techniques fondamentales de classification, le prétraitement des données et les concepts introductifs des réseaux de neurones.

2. **Vision par Ordinateur et Transfer Learning (TP2)**
   * Fichier : `FashionMNIST_CNN_DenseNet_improved.ipynb`
   * Porte sur la classification d'images à l'aide du jeu de données FashionMNIST. Comprend l'implémentation de réseaux de neurones convolutifs (CNN) personnalisés et l'application du transfert d'apprentissage (transfer learning) en utilisant une architecture DenseNet pré-entraînée.

3. **Prévision de Séries Temporelles - Électricité (TP3)**
   * Fichier : `Prédiction_Consommation_Électrique_improved.ipynb`
   * Couvre la modélisation prédictive de données séquentielles de consommation électrique à l'aide de modèles d'apprentissage profond récurrents.

4. **Prévision de Séries Temporelles - Carburant avec LSTMs (TP4)**
   * Fichier : `fuel_consumption_LSTM_improved.ipynb`
   * Analyse avancée de séries temporelles axée sur la prédiction de la consommation de carburant à l'aide de réseaux de neurones à mémoire court et long terme (LSTM).

## Instructions d'Exécution

Les notebooks peuvent être exécutés localement ou via des plateformes cloud telles que Google Colab.

### Exécution Locale

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/Mehdi-er01/tps_deep_learning.git
   cd tps_deep_learning
   ```
2. Assurez-vous d'avoir installé Python ainsi que la stack standard de deep learning (PyTorch, Scikit-Learn, Pandas, NumPy, Matplotlib).
3. Démarrer Jupyter Notebook ou JupyterLab :
   ```bash
   jupyter notebook
   ```
4. Naviguer vers le répertoire `tp/` et ouvrir le notebook désiré.

### Exécution via Google Colab (Recommandé pour TP2 et TP4)

Étant donné que certains modèles (comme DenseNet et LSTM) requièrent une puissance de calcul significative, leur exécution sur un GPU est fortement recommandée.

1. Ouvrir Google Colab.
2. Sélectionner l'onglet "GitHub" et entrer l'URL du dépôt : `https://github.com/Mehdi-er01/tps_deep_learning.git`
3. Ouvrir le notebook désiré depuis le répertoire `tp/`.
4. Aller dans **Exécution > Modifier le type d'exécution** et sélectionner **GPU** comme accélérateur matériel.
5. Exécuter les cellules de manière séquentielle.
