# Banquise & CO2

## Contexte et problématique

L'augmentation des émissions des gaz à effet de serre est une problématique contemporaine d'enjeu planétaire. La prise de conscience sur ce sujet est de plus en plus forte dans nos sociétés occidentales : nous sommes bombardés de chiffres mais ces derniers manquent parfois de contexte. Le storytelling nous semble être le meilleur format pour y répondre.

Plus précisément nous nous intéressons à l'impact des émissions de CO2 sur la superficie des banquises (Arctique et Antarctique). On veut répondre à la problématique suivante : Comment ont évolué la superficie des banquises et le taux d'émission de CO2 conjointement ces dernières décennies ? L’objectif est de mettre en évidence la corrélation entre l’évolution du taux d’émission de CO2 avec celle de la superficie des banquises.


## Public visé et portée

Le but de cette dataviz est de faire prendre conscience de la situation au public. Le public visé concerne donc tout citoyen.

Les différentes applications de notre dataviz sont :

* Identification des événements responsables de la hausse des émissions de CO2, s'il y a des périodes où la hausse est +/- importante (de même pour la fonte de la banquise) et identification des causes
* Représentation de plusieurs courbes sur un même graphique pour faciliter la compréhension
* Format storytelling ⇒ Sensibilisation et vulgarisation des problématiques


## Etat de l'art

Nous ne sommes évidemment pas les seuls à vouloir faire une dataviz sur cette problématique. C'est pourquoi nous avons commencé notre projet par un état de l'art de différentes réalisations sur le même sujet ou le même format.

https://www.bloomberg.com/graphics/2015-whats-warming-the-world/

Ce storytelling montre quels facteurs sont réellement responsables du réchauffement climatique, ou plutôt ceux qui ne sont pas responsables de celui-ci. A chaque “scroll”, on peut observer une non-corrélation. Par exemple en premier lieu : la courbe de l’orbite de la Terre comparée aux températures globales observées: On voit qu’il n’y a pas de corrélation. Cela est répété sous la forme d’un storytelling. Nous voulons baser notre projet sur du storytelling, c’est pourquoi nous allons nous inspirer de cette visualisation.

https://climate.nasa.gov/interactives/global-ice-viewer/#/3/7

La visualisation montre des images satellite de la banquise superposées à une série temporelle qui représente la superficie minimale de la banquise chaque année. Il y a peu d’informations, mais celles-ci vont directement à l’essentiel. L’intérêt est de choquer le public et de montrer que la superficie diminue sans en donner les causes. Le format de cette visualisation est une vidéo: Nous ne souhaitons pas choisir ce format mais celle-ci n’en est pas moins intéressante. 
 
https://www.climate.gov/maps-data#global-climate-dashboard

Visualisation de type graphe permettant une analyse temporelle des données, ainsi que la possibilité de visionner plusieurs données simultanément (jusqu’à 3). Ce choix permet à l’utilisateur de sélectionner lui-même les variables à analyser. L’avantage ici est qu’il y a énormément de choix pour l’utilisateur. Le fait d’afficher du texte explicatif à côté des graphiques est pertinent, notamment en ce qui concerne notre sujet. Inconvénients: On ne peut pas savoir ce qu’on observe d’un coup d'œil. On s’y perd rapidement.


## Sources de données

Ensuite vient la collecte des données pour alimenter la dataviz.

Les premières données que nous avons trouvées sur le sujet sont fournies par la NASA :
https://climate.nasa.gov/vital-signs/sea-level/

Les données de la NASA portent sur l’évolution des grandeurs suivantes :
 
* émissions de CO2 mesurées à l’Observatoire de Mauna Loa, Hawaii entre 2005 et aujourd’hui
* température moyenne en surface (relative à la moyenne de celles de 1951-1980) entre 1880 et aujourd’hui
* superficie de l'Arctique entre 1979 et aujourd’hui
* masse banquise pour l’Antarctique et le Groenland entre 2002 et aujourd’hui
* niveau de la mer observé depuis satellite entre 1993 et aujourd’hui

Pour compléter les données sur les émissions de CO2 nous avons récupéré les données suivantes :
https://www.esrl.noaa.gov/gmd/ccgg/trends/global.html

Elles portent sur les émissions de CO2 mesurées à la surface de la mer entre 1958 et aujourd’hui.


## Organisation

Nous avons un salon discord pour échanger et travailler en groupe sur le projet. Chaque membre a un compte GitHub, ce qui permet de travailler indépendamment sur le projet.
 
Pour structurer l'avancée du projet, les rôles ont été définis de la manière suivante :
* chef de projet : Baptiste
* responsable data : Edgar
* responsable design : Philippe 
* responsable développement : Nathan

L'idée de chaque rôle est de superviser la tâche et de s'assurer du bon déroulé de sa partie. Chaque membre sera impliqué dans l'ensemble des tâches.
Le chef de projet s'occupe du suivi global du projet tandis que les responsables techniques s'assurent de la réalisation de leur partie.

Nous avons planifié une réunion de démarrage pendant les vacances de Noël afin que chaque responsable présente clairement les différentes étapes de sa partie et intègre les autres membres dans sa réalisation. Cette réunion va permettre de définir les différents échelons de la réalisation technique. Après cette réunion nous pourrons travailler indépendamment en sous-groupe. Nous referons un point d'avancement à la rentrée en Janvier.


## Esquisses

Pour avoir une idée du rendu final, allez voir nos esquisses dans le dossier `Esquisses` [ici](https://github.com/bberthaud/Dataviz_Banquise-CO2/tree/main/Esquisses).