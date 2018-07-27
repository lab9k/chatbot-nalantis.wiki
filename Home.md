# Workflow, testing and deployments

**Volg de [Lab9k git workflow](https://github.com/lab9k/Orga/blob/master/Project%20Management/Git%20branching%20stappenplan.md) en houdt u aan de ESLint regels van het project.**

Bijna alles van **de bot kan zeer makkelijk lokaal getest en debugged** worden met curl (of postman). Aan de hand van volgende stappen:
1. Je kan simpelweg alle details in json formaat van een request bekijken in Dialogflow. Voer eerst je test input in en klik dan op `DIAGNOSTIC INFO`.

![image](https://user-images.githubusercontent.com/31000331/43321029-f778cdf0-91aa-11e8-90b2-e02ac4bd3f7c.png)

2. In het pop-up scherm klik je onderaan op `COPY FULFILLMENT REQUEST AS CURL` en paste in je console.

![image](https://user-images.githubusercontent.com/31000331/43321095-1dcec0c2-91ab-11e8-9fd4-f6581383565c.png)

Platform specifieke features testen is soms lastig op deze manier daarvoor wordt de develop branch automatisch gedeployed door deze [Heroku app](https://dashboard.heroku.com/apps/citynet-bot-dev) op <https://citynet-bot-dev.herokuapp.com/>. Verander dus gewoon tijdelijk de fulfillment url in Dialogflow als je dit nodig hebt.

Als de develop volledig getest is en in master wordt gemerged wordt die automatisch gedeployed door de Azure Kubernetes service van Lab9k op <https://chatbotnalantis.lab9k.gent/>.