Ce cahier d'avancement a pour but de présenter le déroulé de la réalisation du projet : les différentes idées envisagées, la progression et les limites rencontrées.



## Graphiques de base

La première étape est de tracer les évolutions temporelles des émissions de CO2 et du niveau de la mer.

Il existe déjà des pages web qui présentent ces graphiques. Cependant soit ces pages ne possèdent pas de graphiques dynamiques interactifs qui rendent leur présentation attractive soit il manque de contextualisation pour sensibiliser l’internaute. C’est pourquoi nous avons intégré ces 2 aspects dans notre visualisation sous la forme de storytelling.

Une fois ces graphiques tracées de manière dynamique il faut les intégrer dans un storytelling. Le scrollytelling est une storytelling qui rend la narration immersive et engageante. C'est pourquoi nous sommes partis sur cette approche.


## Scrollytelling

Le scrollytelling consiste à utiliser un scroller qui fait apparaitre les graphiques au fil du scroll de l'utilisateur. Nous nous sommes appuyés sur le scroller de [Jim Vallandingham](https://vallandingham.me/scroller.html).

Cependant la compréhension de ce scroller et son adaptation requiert des compétences techniques poussées dans le domaine que nous avons pas eu le temps d'apprendre. Nous avons abandonné cette idée de scrollytelling pour nous recentrer sur une réalisation à notre niveau. 

Voici néanmoins le début du scroller que nous aurions aimé développer : [scroller](https://n3gun.csb.app/).


## Storytelling

Nous nous sommes recentrés sur un storytelling plus classique. L'idée est qu'au lieu de scroller, l'utilisateur va simplement cliquer sur des boutons pour passer à une autre visualisation.


### Structure

Nous avons repensé les esquisses : [esquisses](https://github.com/bberthaud/Dataviz_Banquise-CO2/tree/main/Esquisses_v3).

La page web est organisée en onglets accessibles par une barre de menu horizontale.

Les différents onglets sont : 
* Accueil 
* Émissions de CO2
* Superficie de la banquise
* Niveau de la mer
* Fin
* Références


### Choix de développement

Pour aider le spectateur à se représenter les variables étudiées, nous avons mis un dégradé avec une couleur cohérente avec la variable : gris pour la pollution, bleu pour la mer/océan.

Chaque graphique est également accompagné d'un texte pour aider la compréhension des différentes visualisations grâce à des éléments factuels. Les textes ont aussi pour but d'apporter une narration lorsque l'on passe d'une viz à une autre.


### Prévisions

Pour rendre les résultats des graphiques exploitables dans le temps, nous avons réalisé des prévisions ce qui permet ainsi d'alerter sur le risque à venir. Les prévisions on été faites sur R à l'aide d'un modèle ARIMA.
Les prévisions sont directement intégrées dans les différents graphiques.