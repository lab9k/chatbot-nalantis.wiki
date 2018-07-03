# Chatbots met Dialogflow

Zie de [Dialogflow documentatie](https://dialogflow.com/docs/getting-started).

# Natural language processing met Citynet

De [officiële website](https://www.citynet.net/#) van Citynet en de [Citynet Sandbox](https://gent.digipolis.demo.miia.technology/) voor Stad Gent.

Voorbeeld voor het uitvoeren van een query via curl:
```bash
curl --basic --user username:password \
               --header "Content-Type: application/json" \
               --header "Accept: application/json" \
               --data '{ "query":"Wat zijn de voorwaarden voor het aanvragen van subsidie voor kinderopvang?", "docType":"digipolis" }' \
               "https://gent.digipolis.demo.miia.technology/legal/services/v1/query"
```

# Dialogflow bot
Een demo van de bot is [hier](https://bot.dialogflow.com/fcdede07-ff8b-45b3-8b23-37ae0ed4fa02) te vinden.