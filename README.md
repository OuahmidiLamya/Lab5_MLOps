# Lab 5 : Du Notebook au Déploiement Conteneurisé d’un Modèle de Machine Learning
## Étape 1 : Vérifier l’installation de Docker.

Lors de cette étape, Docker a été vérifié avec succès sur la machine. La commande `docker --version` confirme que Docker est bien installé et opérationnel, avec une version valide affichée dans le terminal. Ensuite, la commande `docker ps` a permis de vérifier que le démon Docker fonctionne correctement, même si aucun conteneur n’est encore en cours d’exécution. Cette étape valide que l’environnement est prêt pour la suite du déploiement et de la conteneurisation du modèle de Machine Learning.

<img width="1267" height="190" alt="1" src="https://github.com/user-attachments/assets/5e7e9110-8a57-4fe2-b2dd-9cbe0ca17cc9" />


## Étape 2 : Lancer un serveur Nginx dans un conteneur

Dans cette étape, un conteneur Nginx est lancé en arrière-plan avec la commande `docker run`, en exposant le port 80 du conteneur sur le port 8080 de la machine hôte. Les logs confirment que l’image *nginx* est correctement téléchargée depuis Docker Hub, que le conteneur *demo-nginx* est en état *Up*, et que le mapping de ports `8080 → 80` est actif. L’accès à `http://localhost:8080` affiche la page par défaut *Welcome to nginx*, ce qui valide le bon fonctionnement du serveur web dans le conteneur. Enfin, les commandes `docker stop` et `docker rm` permettent d’arrêter et de supprimer proprement le conteneur, confirmant la maîtrise du cycle de vie d’un conteneur Docker.

<img width="1099" height="386" alt="2-1" src="https://github.com/user-attachments/assets/360bd234-ef7a-45ae-8eee-388107a41a58" />

<img width="1919" height="1079" alt="2-2" src="https://github.com/user-attachments/assets/4c596851-8ec8-4d02-ba52-554839abcec9" />

<img width="1919" height="1017" alt="2-3" src="https://github.com/user-attachments/assets/215a39a4-deea-4154-a9a2-a154587e807c" />

## Étape 3 : Ouvrir un shell Linux isolé dans un conteneur

Dans cette étape, un conteneur **Ubuntu interactif** est lancé afin d’explorer un environnement Linux totalement isolé du système hôte. L’accès au shell (`bash`) permet d’exécuter des commandes de base (`ls`, `pwd`, `cat /etc/os-release`) et de vérifier la version du système à l’intérieur du conteneur. L’installation du paquet `curl` via `apt-get` démontre que le conteneur dispose de son propre gestionnaire de paquets et de son propre système de fichiers. Après la sortie du shell, le conteneur apparaît comme **arrêté** (`Exited`) dans la liste Docker, puis est supprimé, ce qui confirme le **caractère éphémère et isolé** des conteneurs Docker.

<img width="1831" height="751" alt="3-1" src="https://github.com/user-attachments/assets/528410b1-42b7-4cd3-a70e-7b313fdaeb00" />

<img width="1803" height="996" alt="3-2" src="https://github.com/user-attachments/assets/784f371b-ca5a-4897-b467-3b608ff138c9" />

<img width="1899" height="944" alt="3-3" src="https://github.com/user-attachments/assets/dab900cf-efe2-4548-a7cf-f0f66c0fd1e0" />

<img width="958" height="390" alt="3-4" src="https://github.com/user-attachments/assets/340849db-1e9a-4414-9fc3-404fa546a1b5" />

## Étape 4 : Comprendre la structure d’une commande docker run

Cette étape permet de comprendre concrètement comment Docker crée et lance un conteneur à partir d’une image. La commande générale `docker run [options] image [commande]` est d’abord présentée, puis appliquée avec un exemple réel en lançant un conteneur Nginx. L’option `-d` permet d’exécuter le conteneur en arrière-plan, `--name demo-nginx` attribue un nom explicite au conteneur, et `-p 8080:80` mappe le port 8080 de la machine hôte vers le port 80 du conteneur, rendant le service accessible depuis le navigateur. Les logs et la commande `docker ps` confirment que le conteneur est bien en cours d’exécution, avant qu’il ne soit proprement arrêté puis supprimé avec `docker stop` et `docker rm`. Cette étape est essentielle pour maîtriser le lancement contrôlé des conteneurs et comprendre le rôle de chaque option utilisée avec Docker.

<img width="1895" height="422" alt="4" src="https://github.com/user-attachments/assets/76cc3b01-f677-4ec3-9fcf-291f6a4ffcf6" />


## Étape 5 : Conteneuriser l’API churn du projet mlops-lab-01

Dans cette étape, l’objectif est de préparer l’API *Churn* du projet **mlops-lab-01** pour sa conteneurisation. On commence par se placer dans le dossier du projet et vérifier que l’arborescence minimale est bien présente (data, logs, models, registry, src), ce qui garantit que tous les éléments nécessaires au fonctionnement de l’API sont disponibles. Avant toute conteneurisation, l’API est testée en local via Python ou Uvicorn afin de s’assurer qu’elle fonctionne correctement. L’accès à l’interface Swagger confirme que les endpoints `/health` et `/predict` sont opérationnels, ce qui valide que l’application est prête à être encapsulée dans une image Docker lors des étapes suivantes.
<img width="1919" height="837" alt="5-1" src="https://github.com/user-attachments/assets/0e711e2c-ee65-48d3-95b4-835a2460b1cd" />

<img width="1919" height="776" alt="5-2" src="https://github.com/user-attachments/assets/999317bf-d824-4fdc-8aa2-3e713b25cec7" />
<img width="946" height="699" alt="5-3" src="https://github.com/user-attachments/assets/fc119dc1-0dae-4354-8c22-70fbfe926af6" />
<img width="759" height="862" alt="5-6" src="https://github.com/user-attachments/assets/1b4ae23c-6df6-47f2-a80f-bf5dd19fbce9" />


## Étape 6 : Créer un fichier requirements.txt pour l’image Docker

Dans cette étape, le fichier `requirements.txt` est créé à la racine du projet **mlops-lab-04** afin de définir l’ensemble des dépendances Python nécessaires au fonctionnement de l’API Churn. Ce fichier inclut les bibliothèques essentielles telles que **FastAPI**, **Uvicorn**, **Pydantic**, **Scikit-learn**, **Pandas**, **NumPy** et **Joblib**, couvrant à la fois le service API et le chargement du modèle de machine learning. Ce fichier est indispensable pour la construction de l’image Docker, car il permet l’installation automatique des dépendances et garantit un environnement reproductible.
<img width="1916" height="146" alt="6-1" src="https://github.com/user-attachments/assets/f7341d53-f2c2-48a4-98ec-35952c707433" />

<img width="1919" height="447" alt="image" src="https://github.com/user-attachments/assets/b16c720a-c0f4-41f8-9351-10d85b687ec2" />



## Étape 7 : Créer un Dockerfile pour l’API churn

Cette étape consiste à définir comment l’API churn sera exécutée à l’intérieur d’un conteneur Docker. Le Dockerfile commence par une image Python légère (`python:3.10-slim`), définit un dossier de travail (`/app`), puis installe les dépendances à partir du fichier `requirements.txt`. Ensuite, l’ensemble du projet est copié dans l’image, le port 8000 est exposé pour permettre l’accès à l’API, et la commande de démarrage lance l’application FastAPI avec `uvicorn` en écoutant sur toutes les interfaces (`0.0.0.0`). Ce fichier permet de rendre l’API portable, reproductible et prête à être déployée.
<img width="1918" height="188" alt="image" src="https://github.com/user-attachments/assets/d60065b3-e0d9-4d54-bde9-dcef5ee61628" />

<img width="1910" height="740" alt="image" src="https://github.com/user-attachments/assets/9bc3b66f-a6a8-48cd-a668-57ebced64739" />


## Étape 8 :Préparer un modèle actif avant de construire l’image

Cette étape consiste à vérifier qu’un modèle de churn entraîné est bien disponible avant de construire l’image Docker. Il faut d’abord s’assurer que le dossier `models/` contient des fichiers `.joblib`, correspondant aux modèles sauvegardés. Ensuite, le fichier `registry/current_model.txt` doit contenir exactement le nom du modèle actif à utiliser par l’API. Si ce fichier est vide ou incorrect, un nouvel entraînement doit être relancé afin de générer un modèle valide et de mettre à jour ce registre. Cette vérification garantit que l’API utilisera un modèle fonctionnel dès son déploiement dans le conteneur Docker.
<img width="1919" height="570" alt="8" src="https://github.com/user-attachments/assets/e1ad4975-d5b2-414d-a47d-07727855e322" />



## Étape 9 : Construire l’image Docker du projet churn

Cette étape consiste à construire l’image Docker de l’API churn à partir du **Dockerfile**, du fichier **requirements.txt** et de l’ensemble du projet. La commande `docker build -t churn-api:latest .` est exécutée depuis le dossier du projet afin de lancer le processus de build. Docker télécharge d’abord l’image de base Python, installe les dépendances listées dans *requirements.txt*, puis copie le code source et les fichiers nécessaires (modèles, registry, etc.) dans l’image. Une fois la construction terminée sans erreur, la commande `docker images` permet de vérifier que l’image **churn-api** a bien été créée et apparaît dans la liste des images locales, confirmant que l’API est prête à être exécutée dans un conteneur.
<img width="1915" height="933" alt="9-1" src="https://github.com/user-attachments/assets/c0f3d916-5cf2-4c71-bda5-583ef6944d41" />


<img width="1919" height="258" alt="9-2" src="https://github.com/user-attachments/assets/7aebb577-8c56-4e62-a278-acda62e9cc9c" />

## Étape 10 : Lancer l’API churn dans un conteneur

À cette étape, l’image Docker construite précédemment est utilisée pour lancer un conteneur exécutant l’API churn. Le conteneur est démarré en mode détaché avec un mapping du port 8000 du conteneur vers le port 8000 de la machine hôte, ce qui permet d’exposer l’API à l’extérieur. La commande `docker ps` confirme que le conteneur est bien en cours d’exécution. L’endpoint `/health` est ensuite testé afin de vérifier que l’API fonctionne correctement et qu’un modèle actif est chargé. Enfin, une requête POST vers `/predict` est envoyée avec un JSON valide, ce qui permet de confirmer que le modèle réalise correctement des prédictions depuis l’environnement conteneurisé.
<img width="1919" height="343" alt="10-1" src="https://github.com/user-attachments/assets/211f7552-a20b-4af8-82fc-a33a81ba31ff" />

<img width="1612" height="753" alt="10-2" src="https://github.com/user-attachments/assets/c8bd781e-1bcc-4159-b1de-50752452e119" />

<img width="1615" height="947" alt="10-3" src="https://github.com/user-attachments/assets/6d0a31d9-61db-4dd0-92fa-220766772150" />

## Étape 11 : Vérifier les logs générés à l’intérieur du conteneur

Cette étape consiste à inspecter les fichiers générés par l’API à l’intérieur du conteneur Docker afin de valider le bon fonctionnement du système de journalisation. À l’aide de la commande `docker exec`, le contenu du conteneur est exploré pour vérifier la présence des répertoires clés tels que `logs`, `models` et `registry`. Le fichier `logs/predictions.log` est ensuite consulté pour afficher les premières lignes des prédictions effectuées, incluant les identifiants de requêtes, la version du modèle utilisée, les probabilités calculées et les caractéristiques d’entrée. Cette vérification confirme que les requêtes sont bien traitées et correctement tracées. Une fois les contrôles terminés, le conteneur est arrêté puis supprimé afin de libérer les ressources.

<img width="1909" height="618" alt="image" src="https://github.com/user-attachments/assets/69dc5dd2-5916-457b-a990-879342972d88" />

<img width="1919" height="236" alt="11-2" src="https://github.com/user-attachments/assets/f4761160-443f-44dd-b5f5-3a5c94a0849d" />


## Étape 12 : Orchestration locale avec Docker Compose

Cette étape consiste à utiliser **Docker Compose** pour orchestrer localement l’API churn à partir d’un fichier `docker-compose.yml`. Ce fichier permet de définir le service `churn-api`, de construire automatiquement l’image Docker, de lancer le conteneur avec un nom explicite, d’exposer le port `8000` pour accéder à l’API, de définir des variables d’environnement comme le niveau de logs, et de monter le dossier `logs` afin de conserver les fichiers de journalisation sur la machine hôte. Cette orchestration simplifie le déploiement, garantit une configuration reproductible et constitue une base solide pour des environnements plus complexes (CI/CD, multi-services).

<img width="1919" height="128" alt="12-1" src="https://github.com/user-attachments/assets/0838f350-b593-456e-8cad-e1c7f5ac4df6" />
<img width="1919" height="578" alt="12-2" src="https://github.com/user-attachments/assets/ffa49a90-034d-4a45-a63d-8307e8056e89" />


## Étape 13 : Démarrer l’API via Docker Compose

Cette étape consiste à lancer l’API churn à l’aide de Docker Compose, ce qui permet d’orchestrer automatiquement le service défini dans le fichier `docker-compose.yml`. La commande `docker compose up` déclenche, si nécessaire, la construction de l’image Docker puis démarre le conteneur `churn-api`. Une fois le service actif, l’API est accessible sur le port 8000 et peut être testée via l’endpoint `/health` pour vérifier son bon fonctionnement, puis `/predict` pour effectuer des prédictions. L’arrêt de l’ensemble des services se fait simplement avec `Ctrl + C`.
<img width="1887" height="928" alt="13-1" src="https://github.com/user-attachments/assets/ca896bc8-f2f3-41de-9487-4f4235ec4a0e" />
<img width="1919" height="441" alt="13-2" src="https://github.com/user-attachments/assets/fa082213-c19b-492a-98d6-52f33d88584c" />

<img width="903" height="907" alt="13-3" src="https://github.com/user-attachments/assets/a0a9eea8-a178-43f4-85f1-60bddd37a1cb" />


## Étape 14 : lancer les services en arrière-plan et observer les logs

À cette étape, l’API churn est lancée en arrière-plan à l’aide de Docker Compose, ce qui permet d’exécuter le service sans bloquer le terminal. L’état du conteneur est ensuite vérifié pour s’assurer qu’il fonctionne correctement, puis les logs sont consultés en temps réel afin d’observer le démarrage de l’application et les requêtes traitées. Pendant l’exécution, les endpoints `/health` et `/predict` sont testés avec succès, confirmant que l’API répond correctement. Enfin, les services sont arrêtés proprement et les ressources Docker associées sont supprimées.
<img width="1919" height="691" alt="14-1" src="https://github.com/user-attachments/assets/547059ab-bf5b-431c-aa9e-c7e37e155102" />

<img width="1919" height="927" alt="14-2" src="https://github.com/user-attachments/assets/ec72136e-07bb-4114-bd4c-91fc0a2bb386" />
<img width="1116" height="845" alt="14-3" src="https://github.com/user-attachments/assets/004d2bce-f23a-4b2a-8928-28cafd69801f" />
<img width="964" height="929" alt="14-4" src="https://github.com/user-attachments/assets/b66d104e-a74d-4eec-9ef4-2dc7962a0230" />
<img width="1916" height="311" alt="14-5" src="https://github.com/user-attachments/assets/69034d9d-1ed2-4c5f-af7f-47287dfc7345" />


## Étape 15 : lier Docker Compose au reste du cours (Git + DVC)

À cette étape, **Docker Compose est relié au reste de la chaîne MLOps du cours** en intégrant de manière cohérente **Git, DVC et Docker**. Le projet est versionné avec **Git** pour assurer le suivi du code et de la structure, tandis que **DVC** est utilisé pour le versionnement des données et des modèles volumineux. L’API de churn est **entièrement conteneurisée avec Docker** et orchestrée localement grâce à **Docker Compose**, ce qui garantit un déploiement reproductible et indépendant de l’environnement d’exécution. Les fichiers essentiels (`Dockerfile`, `docker-compose.yml`, `requirements.txt`) sont ajoutés au dépôt Git et synchronisés avec GitHub. À ce stade, le projet dispose d’un **pipeline MLOps local complet**, combinant API, déploiement reproductible, gestion du code, et préparation au suivi des données et modèles.

