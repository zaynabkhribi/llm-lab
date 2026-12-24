Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?
-> Le script ne télécharge rien si le modèle existe déjà dans Ollama, ce qui permet de gagner du temps et de faciliter le retour à une ancienne version sans nouveau téléchargement.

Que se passe-t-il si MODEL_SHA256 ne correspond pas au fichier téléchargé ? Le .env est-il modifié ?
->Si MODEL_SHA256 ne correspond pas au fichier téléchargé, le script détecte une erreur d'intégrité, arrête le déploiement et ne modifie pas le fichier .env.

Le modèle est créé sous le nom eps-assistant:v1, et non eps-assistant. Pourquoi est-ce utile ?
->Le nom eps-assistant:v1 permet de gérer plusieurs versions du modèle, de les distinguer et de revenir facilement à une ancienne version en cas de problème.
