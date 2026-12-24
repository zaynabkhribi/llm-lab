Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?
-> Le script ne télécharge rien si le modèle existe déjà dans Ollama, ce qui permet de gagner du temps et de faciliter le retour à une ancienne version sans nouveau téléchargement.

Que se passe-t-il si MODEL_SHA256 ne correspond pas au fichier téléchargé ? Le .env est-il modifié ?
->Si MODEL_SHA256 ne correspond pas au fichier téléchargé, le script détecte une erreur d'intégrité, arrête le déploiement et ne modifie pas le fichier .env.

Le modèle est créé sous le nom eps-assistant:v1, et non eps-assistant. Pourquoi est-ce utile ?
->Le nom eps-assistant:v1 permet de gérer plusieurs versions du modèle, de les distinguer et de revenir facilement à une ancienne version en cas de problème.

Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?
->Le modèle est trop volumineux pour Git, donc il est stocké dans S3 et le dépôt contient à sa place un fichier deploy/modele.env qui indique son emplacement et son empreinte.

À quoi sert l'empreinte SHA-256 ? Que se passerait-il si quelqu'un remplaçait le fichier dans S3 sans changer deploy/modele.env ?
->Elle permet de vérifier l'intégrité du modèle et de détecter toute modification non autorisée du fichier dans S3.

Pour envoyer un modèle depuis Colab, l'étape 10 du notebook fait générer une URL d'envoi dans CloudShell, plutôt que de coller des identifiants AWS dans Colab. Pourquoi ? Si vous avez suivi la voie B, lisez cette étape dans le notebook, sans l'exécuter.
->Pour sécuriser les identifiants AWS en évitant de les exposer dans Google Colab grâce à une URL pré-signée temporaire.

Le chemin S3 contient déjà la version (v1, v2). À quoi sert alors le versionnage du bucket ?
->Il permet de conserver les anciennes versions d'un même fichier afin de pouvoir les restaurer en cas de modification ou de suppression accidentelle.

Pourquoi le retour à v1 a-t-il été si rapide ? Que faudrait-il prévoir si l'on déployait 20 versions successives ?
->Le retour à v1 était rapide car le modèle était déjà stocké dans S3 ; pour 20 versions, il faut prévoir un historique des déploiements, une gestion claire des versions et une procédure de rollback.

quel modèle était en service après ce dernier commit, et pourquoi ?
->Le modèle v2 était en service parce que le dernier commit a modifié le fichier deploy/modele.env pour pointer vers la version v2, déclenchant ainsi son déploiement.

Pourquoi préfère-t-on, en production, la bascule par commit à la bascule directe ?
->Parce que la bascule par commit laisse une trace dans Git, permet de suivre les changements, de les vérifier et de revenir facilement à une version précédente en cas de problème.
