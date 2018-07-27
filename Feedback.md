Voorbeeld vragen die iemand kan stellen:
+ Wat is het belastingreglement op de tweede verblijven 2019?
+ Hoe wordt het burgerbudget toegekend?
+ Wat zijn de voorwaarden voor het aanvragen van subsidie voor kinderopvang?

# Feedback Citynet

[Feedback spreadsheet](https://docs.google.com/spreadsheets/d/1eH3B7dC7MSjM5RJHtsiqMeepdzvHi-di5VJLD1ZBV-s/edit#gid=967764322)

Na de redeployment geeft Citynet vergelijkbaar goede antwoorden als in bovenstaand spreadsheet (behalve blad *Q3 2018*).
Documenten in de json hebben geen link waarmee de pdf kan opgezocht worden, daarvoor hebben we dus steeds een paragraaf nodig (deze heeft een docUri veld). Dit brengt  soms ongewenste resultaten voor de chatbot teweeg.

De API lijkt betrouwbaar het juiste of meest relevante document te vinden. De hoogst scorende paragraaf die gevonden wordt, bevat echter iets minder vaak het antwoord. Er zijn 2 vaak voorkomende gevallen. In het eerste geval vindt de API een goede zin of paragraaf. Deze is soms op een raar punt afgekapt, maar meestal is dit een degelijk antwoord op de gestelde vraag. In het tweede geval wordt als paragraaf de inleiding van het document geselecteerd, deze bevat dan allerlei titels en weinig volzinnen. Zo'n antwoorden voelen dan ook zeer raar aan bij het gebruiken van de chatbot.

Algemeen kunnen we dus stellen dat een gebruiker een redelijke kans lijkt te hebben om geholpen te worden door de bot, maar daarbij zal hij/zij misschien zelf een pdf moeten doorzoeken.

# Algemeen feedback project

Er zijn enkele situaties waar de bot minder goed werkt.
1. Als de vraag langer dan 255 karakters is stuurt Dialogflow deze berichten niet door naar onze webhook. De gebruiker krijgt dus geen antwoord.
2. Soms is heeft het document met de hoogste score geen overeenkomende paragrafen (in teruggegeven json). Daarom kan er geen link naar de pdf getoond worden.
3. De [Dialogflow fulfillment library](https://github.com/dialogflow/dialogflow-fulfillment-nodejs) stuurt steeds *"Choose an item"* voor QuickReplies. Momenteel dus nog geen QuickReplies. Kan nog zonder package toegevoegd worden (specifiek voor facebook).