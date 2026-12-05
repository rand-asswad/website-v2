---
layout: page
ref: research
title: Recherche
nav_title: Recherche
nav_order: 3
permalink: /fr/research/
---

Mes travaux de recherche s'articulent autour de trois questions étroitement
liées : comment reconstruire l'état d'un système dynamique à partir de mesures
limitées, comment déterminer ses conditions optimales de fonctionnement et
comment concevoir des stratégies de commande en boucle fermée qui restent
efficaces en présence d'incertitudes.

## Estimation d'état

La conception d'observateurs pour les systèmes non linéaires fait partie de mes
principaux axes de recherche. Dans le cadre des consortiums microbiens,
l'estimation en ligne des différentes populations microbiennes constitue un
problème particulièrement intéressant. Si les mesures de densité optique
renseignent sur la biomasse totale, elles ne permettent pas de distinguer les
différentes espèces. Les protéines fluorescentes utilisées comme marqueurs
offrent un autre moyen de suivre individuellement les souches, mais les mesures
de fluorescence sont indirectes, bruitées et souvent échantillonnées à des
fréquences relativement faibles.

Durant ma thèse, j'ai développé des méthodes d'estimation basées sur le filtrage
de Kalman qui exploitent les propriétés structurelles des modèles de
bioréacteurs, notamment leurs relations de conservation, pour ramener des
problèmes d'estimation non linéaires à des problèmes linéaires à coefficients
dépendant du temps. Dans le cas d'une cinétique de croissance connue, j'ai
établi la convergence d'un observateur en l'absence de bruit de mesure. J'ai
également étudié l'estimation d'état dans le cas de cinétiques inconnues à
l'aide d'une méthode de régularisation bayésienne. J'ai par ailleurs étendu
l'analyse au modèle d'exclusion compétitive entre deux souches bactériennes,
dont j'ai étudié l'observabilité et auquel j'ai adapté la méthode d'estimation.

Plus récemment, au GIPSA-lab, j'ai poursuivi ces travaux en considérant des
systèmes pour lesquels la répartition des ressources cellulaires entre
croissance bactérienne et synthèse de protéines fluorescentes est inconnue et
variable dans le temps. Ces travaux portent sur l'étude de l'identifiabilité du
système, la conception d'observateurs asymptotiques et l'estimation par
intervalles en présence d'incertitudes sur les cinétiques de croissance.

J'étudie également des observateurs adaptatifs pour des modèles incertains de
consortiums microbiens.

### Publications associées

- [Kalman-based approaches for online estimation of bioreactor dynamics from fluorescent reporter measurements](https://doi.org/10.23919/ECC64448.2024.10591076) — ECC 2024
- [Optimisation et contrôle des dynamiques de consortiums microbiens synthétiques en bioréacteurs](https://hal.science/tel-05894391) — Thèse de doctorat, chapitre 3
- Bioreactor state estimation from fluorescence measurements with unknown resource allocation — Prépublication, 2026

## Optimisation et commande optimale

Je m'intéresse à la caractérisation mathématique des problèmes d'optimisation et
de commande optimale de systèmes dynamiques non linéaires, aussi bien à l'état
stationnaire que sur des horizons de temps finis. J'apprécie particulièrement
d'étudier la structure de ces problèmes d'optimisation et de l'exploiter pour
caractériser leurs solutions.

Une grande partie de mes travaux de thèse a porté sur un consortium synthétique
d'algues et de bactéries, dans lequel les bactéries sont modifiées pour
synthétiser une vitamine nécessaire à la croissance des microalgues. Une
commande optogénétique permet de réguler la répartition des ressources
bactériennes entre croissance et synthèse de vitamines, tandis que le taux de
dilution du bioréacteur détermine le rythme de récolte de la biomasse.

Nous avons étudié la maximisation de la productivité des microalgues à travers
des problèmes de commande optimale statique et dynamique. Nos contributions
portent notamment sur l'analyse de la convexité du problème d'optimisation à
l'état stationnaire et la caractérisation des arcs singuliers à l'aide du
principe du maximum de Pontryagin, complétées par la résolution numérique des
problèmes par des méthodes de collocation directe. Un résultat particulièrement
intéressant est l'apparition spontanée, dans les solutions numériques,
d'oscillations couplées des variables de commande, qui peuvent conduire à une
productivité supérieure à celle obtenue avec des commandes constantes optimales.

Un autre volet de ces travaux porte sur l'optimisation multi-critères à
l'état stationnaire. Au-delà de la productivité, nous avons étudié des critères
tels que le rendement et le profit du bioprocédé, et formulé un problème
d'optimisation multiobjectif rendant compte du compromis entre production de
biomasse et consommation de substrat. Une grande partie de ce travail a été
consacrée à l'analyse des domaines admissibles et des fonctions objectif,
notamment de leurs propriétés de convexité. Pour une concentration de substrat
entrant fixée, nous avons construit un front de Pareto par pondération des
critères et établi l'optimalité globale au sens de Pareto des solutions obtenues
en exploitant des notions de convexité plus faibles, telles que la
quasi-concavité. Nous avons également étudié l'évolution de ces propriétés
lorsque cette concentration constitue une variable de décision supplémentaire.

Plus généralement, je m'intéresse particulièrement à l'analyse des problèmes
d'optimisation non convexes, à la caractérisation des solutions optimales au
sens de Pareto et à la construction de fronts de Pareto. J'explore actuellement
ces questions pour l'optimisation à l'état stationnaire de systèmes de
bioréacteurs prenant en compte des dynamiques de mutation.

### Publications associées

- [Optimization of microalgae biosynthesis via controlled algal-bacterial symbiosis](https://doi.org/10.1109/CDC56724.2024.10886300) — CDC 2024
- [Optimal Control of Vitamin-Mediated Algal-Bacterial Co-Cultures under Optogenetic Regulation](https://doi.org/10.1016/j.automatica.2026.112997) — Automatica, 2026
- [Single- and multi-objective performance optimization of an algal-bacterial synthetic process](https://doi.org/10.1109/CDC57313.2025.11312718) — CDC 2025
- [Optimisation et contrôle des dynamiques de consortiums microbiens synthétiques en bioréacteurs](https://hal.science/tel-05894391) — Thèse de doctorat, chapitre 4

## Commande en boucle fermée de systèmes incertains

Déterminer une stratégie de commande optimale à partir d'un modèle mathématique
est une chose ; la mettre en œuvre sur un système réel en est une autre. Les
incertitudes liées aux phénomènes biologiques et les contraintes expérimentales
peuvent considérablement affecter les performances des stratégies de commande en
boucle ouverte, d'où mon intérêt pour la commande en boucle fermée de systèmes
non linéaires incertains.

Durant ma thèse, j'ai développé une stratégie de commande prédictive non
linéaire adaptée aux contraintes des bioréacteurs, où les mesures et les mises à
jour de la commande sont peu fréquentes. Appliquée à un modèle de consortium
bactérien, cette stratégie s'est révélée étonnamment robuste en simulation,
malgré le bruit de mesure et les écarts paramétriques entre le modèle et le
système simulé. Ces observations ont motivé des études numériques et analytiques
que je poursuis actuellement.

J'explore actuellement des stratégies de commande en boucle fermée pour des
systèmes de bioréacteurs incertains, notamment la commande par recherche
d'extremum en présence de dynamiques de mutation. Plus généralement, je
m'intéresse aux stratégies de commande en boucle fermée qui permettent d'obtenir
des performances satisfaisantes sans disposer d'une connaissance parfaite des
dynamiques du système. Parmi les approches que j'aimerais approfondir figurent
la commande prédictive robuste adaptative, la commande prédictive stochastique,
ainsi que la commande des systèmes linéaires à paramètres variables (LPV).

### Publications associées

- [Optimisation et contrôle des dynamiques de consortiums microbiens synthétiques en bioréacteurs](https://hal.science/tel-05894391) — Thèse de doctorat, chapitre 5
