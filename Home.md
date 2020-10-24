# Next mleeting

Lundi 20h30.

@sarah + @rob
- déterminer R et E + finaliser modèle
- documentation du modèle dans le code

Feedback:
Que donnerait le code et SURTOUT le résultat si l'on utilisait la fonction Minimise de scipy au lieu de celle de lmfit? On a remarqué que les paramètres étaient très "incertains" (voir le résultat de la fonction report_fit()).

@stefan
- choisir Euler ou ODE -> faire du code évolutif
- revoir le code de Sarah.

@Alex
- évaluer la technique de calcul de l'erreur
  - moindres carrés
  - erreur max
  - erreur standardisée (à la zscore)
  - réaliser k-fold (on oublie celui-là car k-fold c’est du ML);


# Project management notes

Welcome to the BigDataPROJ0016 wiki!

## Meeting notes

### First review (19/10/2020)

* Machine learning not needed yet
* Inutile de compter les naissances/décès naturels dans notre population de base
* Les infectés deviennent immunisés
* On teste toute la population tous les jours
* Peut-être qu'il y aura d'autres colonnes dans les prochains jours
* 

## Plan / tasks

### Review 2

* Review des différentes méthodes d’optimisation du  cours applicables à notre problème (régression linéaire, nearest nighbours ? etc.)
-> ensuite implémenter une méthode
* Implémenter un modèle capable de prédire les données avec comme paramètres : les param du modèle, les valeurs des compartiments au jour 0
* Calculer un erreur sur la prédiction 
* Évaluer la pertinence de l’utilisation d’un solver ODE.
* Rédiger les slides
* Finaliser le rapport
* Faire la bibliographie en BibTex

### Review 3

TBD


# Notes friday

Comment réduire notre paramétrisation de SIR à un problème d'optimisatio, ?

- Linear optimisation (simplex) ?  no way, les éq. ne sont pas linéraire
- https://docs.scipy.org/doc/scipy/reference/tutorial/optimize.html#least-squares-minimization-least-squares


# Some last tips

Comment on en tient compte ?

* The population of the city is 1000000. 

  **=> INITIAL_POP=1000000**
* It is reported individuals may be infected and infectious without developing symptoms. 

  **=> chaque jour : infectés := infectés * INFECTION_RATE**
* A good fraction of the individuals developing symptoms are being tested. 

  **=> symptomatic = infectés * SYMPTOMATIC_RATE**

  **=> testés par jour = TEST_COVERAGE * symptomatic**
* For now, tests are targeted at individuals with symptoms that are highly suspicious. 
* The sensitivity of the test is estimated to be 70-90%. 

  **See [See Sensitivity](https://en.wikipedia.org/wiki/Sensitivity_and_specificity) => P(test positif|malade) = 80% **

  **=> num_positive = 0.8 * testés par jour (puisque les testés sont très suspects, ils ont de grandes chances d'être malades)**
* More information will unveil as we discover more about the disease or things get organized (e.g., better estimate of sensitivity, number of tests per day,incubation time, etc)


# TODO

- évaluer l'erreur