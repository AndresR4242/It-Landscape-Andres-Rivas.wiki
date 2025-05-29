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
*  Problemen worden snel opgespoord.

Hier is een interessant artikel over CI/CD en zijn voordelen : https://www.opsera.io/blog/ci-cd-business-benefits

### Voorbeeld van een CI/CD pipeline met Git actions. 

Vandaag gaan we een voorbeeld bekijken van Continuous Delivery. We maken een GitHub Action aan die automatisch een Docker-image bouwt en publiceert naar GitHub Packages. Telkens wanneer er iets verandert in onze code (zoals een push naar de main branch), wordt deze wijziging automatisch verwerkt en wordt er een nieuwe image gebouwd en opgeslagen.

### Stap 1: Repository klaarzetten

Nadat we ons project op GitHub hebben geplaatst, moeten we weten dat er twee manieren zijn om een GitHub Action aan te maken:

1. Vanuit je project in Visual Studio Code, door het .github/workflows-bestand zelf toe te voegen.
1. Rechtstreeks op GitHub, via het tabblad Actions in je repository.

Wij kiezen voor de tweede optie: ga naar het tabblad Actions op GitHub en volg de stappen om een workflow toe te voegen.

![Screenshot 2025-05-29 at 23 01 09](https://github.com/user-attachments/assets/9dcd8a1c-6ea1-448a-a4f2-49271b0f8d62)

### Stap 2: Verschillende Github Actions ontdekken 

Op GitHub zien we dat er al meerdere templates beschikbaar zijn voor GitHub Actions. Deze zijn gemaakt door andere ontwikkelaars en kunnen direct worden hergebruikt. Vaak kun je hieruit een geschikte workflow kiezen die past bij jouw project.

Maar in dit voorbeeld gaan we zelf een workflow vanaf nul opstellen, zodat je beter begrijpt hoe alles werkt.

Klik daarom **op set up a workflow yourself** om je eigen action aan te maken.

![Screenshot 2025-05-29 at 23 07 07](https://github.com/user-attachments/assets/92598957-e39b-4db3-b3a6-dad1927bc064)

### Stap 3: Configuratie instellen

Nu gaan we de configuratie van onze GitHub Action instellen. Gelukkig biedt GitHub ons een voorbeeldconfiguratie aan die perfect past bij ons project.

We halen deze configuratie van de officiële GitHub-documentatie:
 [Publishing Docker images - GitHub Docs](https://docs.github.com/en/actions/use-cases-and-examples/publishing-packages/publishing-docker-images)

We kopiëren het voorbeeld van "Publishing images to GitHub Packages". Er zijn nog andere opties beschikbaar op de pagina, maar dit is de optie die het beste past bij wat we willen doen.

Dit script plakken we in een .yml-bestand binnen de map .github/workflows/ van onze repository.

![Screenshot 2025-05-29 at 23 21 28](https://github.com/user-attachments/assets/e9a55e2c-a7e5-4969-99a3-c6fb2f676191)

![Screenshot 2025-05-29 at 23 22 32](https://github.com/user-attachments/assets/6176b72d-e50d-42fd-b306-600abcdb0e1d)

We moeten ook een naam geven aan onze .yml bestaan : **image-publish.yml**

![Screenshot 2025-05-29 at 23 24 25](https://github.com/user-attachments/assets/13274fb7-5734-49d9-910e-7ce5a4d85d10)


### Stap 4 , Configuratie aanpassen 

Nu gaan we kleine aanpassingen doen aan die configuratie. 

1.  Watchword variable toevoegen. 
2.  Trigger aanpassen.


1. We voegen een wachtwoord of token toe via GitHub Secrets, zodat de workflow veilig kan inloggen op GitHub Packages. We gaan een token laten maken en daarna gaan we dat in een variable insteken : ** GHCR_PAT** .
