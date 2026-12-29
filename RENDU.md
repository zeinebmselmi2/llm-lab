# Évaluation 1 — Registre de modèles et déploiement

## Partie 4 — Compréhension du script

**1. Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?**

Le script vérifie si le modèle existe déjà dans Ollama. S'il est présent, il évite de le télécharger à nouveau. Cela permet de gagner du temps et facilite le retour à une version précédente déjà installée.

**2. Que se passe-t-il si MODEL_SHA256 ne correspond pas au fichier téléchargé ? Le .env est-il modifié ?**

Le script détecte l'erreur grâce à la vérification SHA-256, supprime le fichier téléchargé et annule le déploiement. Le fichier .env n'est pas modifié.

**3. Le modèle est créé sous le nom eps-assistant:v1, et non eps-assistant. Pourquoi est-ce utile ?**

Cela permet de distinguer les différentes versions du modèle, de conserver plusieurs versions dans Ollama et de faciliter les retours en arrière.
