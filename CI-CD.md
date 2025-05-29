# CI/CD Pipeline met GitHub Actions

### Wat is CI/CD?

CI/CD staat voor Continuous Integration en Continuous Deployment of Continuous Delivery. Het is een methode waarmee ontwikkelaars automatisch de code kunnen bouwen, testen en deployen bij elke wijziging in de repository.


### Voordelen van CI/CD:

*  Automatisch testen van code bij elke wijziging.
*  Snellere en betrouwbaardere deployments.
*  Minder manueel werk, minder kans op fouten.
*  Problemen worden vroegtijdig opgespoord.

Vandaag gaan we een voorbeeld bekijken van Continuous Delivery. We gaan een GitHub Action definiëren die een Docker-image bouwt en deze publiceert naar GitHub Packages. Elke keer dat er iets verandert in onze code, wordt dit automatisch verwerkt en wordt er een nieuwe image aangemaakt en opgeslagen.