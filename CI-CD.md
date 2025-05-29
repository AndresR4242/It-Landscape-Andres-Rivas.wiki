# CI/CD Pipeline met GitHub Actions

### Wat is CI/CD?

CI/CD staat voor Continuous Integration en Continuous Deployment of Continuous Delivery. Het is een methode waarmee ontwikkelaars automatisch de code kunnen bouwen, testen en deployen bij elke wijziging in de repository.

We moeten ook het verschil tussen Continuous Delivery en Continuous Deployment begrijpen. Om het verschil makkelijk te zien:

Continuous Delivery betekent dat je code automatisch klaarstaat om te gebruiken, maar jij bepaalt zelf wanneer je het echt naar productie brengt.
Continuous Deployment betekent dat je code na elke verandering automatisch direct naar productie gaat, zonder dat je er iets voor hoeft te doen.


### Voordelen van CI/CD:

*  Automatisch testen van code bij elke wijziging.
*  Snellere en betrouwbaardere deployments.
*  Minder manueel werk, minder kans op fouten.
*  Problemen worden vroegtijdig opgespoord.

Hier is een interessant artikel over CI/CD en zijn voordelen : https://www.opsera.io/blog/ci-cd-business-benefits

Vandaag gaan we een voorbeeld bekijken van Continuous Delivery. We gaan een GitHub Action definiëren die een Docker-image bouwt en deze publiceert naar GitHub Packages. Elke keer dat er iets verandert in onze code, wordt dit automatisch verwerkt en wordt er een nieuwe image aangemaakt en opgeslagen.