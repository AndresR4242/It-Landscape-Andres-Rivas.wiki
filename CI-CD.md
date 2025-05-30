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


### Stap 4: Configuratie aanpassen 

Nu gaan we kleine aanpassingen doen aan die configuratie. 

1.  Watchword variable toevoegen. 
2.  Trigger aanpassen.


* We voegen een wachtwoord of token toe via GitHub Secrets, zodat de workflow veilig kan inloggen op GitHub Packages. We gaan een token laten maken en daarna gaan we dat in een variable insteken : ** GHCR_PAT** .

Dit doen we in GitHub via:
Settings > Secrets and variables > Actions 

![Screenshot 2025-05-29 at 23 33 53](https://github.com/user-attachments/assets/5bef00b5-fbff-4d4a-94c0-92a6fa496d35)

### Stap 5: Personal Access Token (PAT) aanmaken

Ik heb al een token aangemaakt en we gaan die gebruiken, maar ik ga jullie eerst tonen hoe je er zelf eentje kan aanmaken en welke configuratie nodig is.

Stap 1: Ga naar Developer Settings

Ga naar je [GitHub Developer Settings](https://github.com/settings/tokens) en klik op "Generate new token (classic)".


![Screenshot 2025-05-29 at 23 47 41](https://github.com/user-attachments/assets/1c7acb2a-9dd4-4ec7-9cf2-5a65718374e6)

Stap 2: Geef de juiste machtigingen

Hier bepaal je wat jouw token mag doen. Voor onze workflow hebben we drie specifieke rechten nodig:

**1. repo**

   Als je repository privé is, moet je deze machtiging geven zodat GitHub Actions de code kan klonen en ermee kan werken.

**2. write:packages**

   Nodig om Docker-images te kunnen pushen naar GitHub Packages.
   Hiermee kan jouw workflow een Docker-image uploaden naar de container registry (ghcr.io).

**3. read:packages**

   Nodig om packages op te halen, bijvoorbeeld tijdens het testen of bij het gebruik in een andere stap of project.

![Screenshot 2025-05-29 at 23 49 18](https://github.com/user-attachments/assets/0e4c83e4-ea19-4979-ba08-05a95bfdc60b)

Daarna moet je boveraan een note toevoegen. Dit is gewoon een naam zodat je later weet waarvoor je deze token hebt aangemaakt.

Klik daarna op "Generate token".

### Opmerking

Geef je token altijd de minimaal nodige rechten. Dit is veiliger en voorkomt onbedoelde toegang tot gevoelige delen van je account of repositories.

### Stap 6: GitHub Secret Variable aanmaken

Nu we onze Personal Access Token (PAT) hebben, gaan we deze toevoegen als een geheime variabele in onze repository.

![Screenshot 2025-05-30 at 00 15 11](https://github.com/user-attachments/assets/88919f97-f101-4b23-ab60-a2ef31f499f3)

Je plakt de token daar en je maakt de variabele aan.

Op deze manier kun je een Personal Access Token (PAT) veilig aanmaken en in een GitHub secret variabele steken.

We hebben de variabele nu aangemaakt en we gaan deze gebruiken in onze configuratie van de GitHub Action.

### Stap 7 : Secret variable in de configuratie instellen. 

We gaan terug naar onze configuratie en we gaan de wachtwoord die daar is , veranderen door de variable.

![Screenshot 2025-05-30 at 00 21 29](https://github.com/user-attachments/assets/fec6d1f4-1077-4e12-8ac4-1bd8c8c2b053)

![Screenshot 2025-05-30 at 00 24 07](https://github.com/user-attachments/assets/fcac62d9-f619-40a1-bdea-59b8812f6762)

Eerst configuratie toegevoegd. 

### Stap 8 : Trigger aanpassen 

Standaard stond in de configuratie dat de workflow alleen draait wanneer er iets gepusht wordt naar de release branch:

![Screenshot 2025-05-30 at 00 24 07](https://github.com/user-attachments/assets/56583e63-f35a-4f72-8033-f4576af5f609)

Maar in ons geval willen we de workflow uitvoeren bij elke wijziging die naar de repository wordt gepusht, ongeacht naar welke branch. Daarom passen we dit aan naar:

![Screenshot 2025-05-30 at 00 42 48](https://github.com/user-attachments/assets/e4595a9c-0afe-4b27-9ced-76a31d04021b)

### Stap 9 : Commit van de Action

Na deze aanpassing kunnen we onze Action committen.

![Screenshot 2025-05-30 at 15 08 23](https://github.com/user-attachments/assets/c9a541af-a71b-48d6-8126-1d42f70ca4c5)

![Screenshot 2025-05-30 at 15 08 34](https://github.com/user-attachments/assets/df1afc88-ce64-4dc0-a50a-bbf82fcd1369)


Als we nu naar All workflows gaan, zien we dat de workflow die we net hebben gemaakt aan het uitvoeren is.
![Screenshot 2025-05-30 at 15 09 41](https://github.com/user-attachments/assets/0bf4bd88-c327-4649-bb8d-1bad2fa2ec29)


Als we daar klikken, krijgen we meer details te zien over wat er precies gebeurt.
![Screenshot 2025-05-30 at 15 10 10](https://github.com/user-attachments/assets/41093ff1-a52f-41bc-8e4b-5f77745a6e3a)

![Screenshot 2025-05-30 at 15 10 52](https://github.com/user-attachments/assets/092b5c07-07a5-40df-bce0-0a2c772f5f80)
We kunnen nu zien dat de job succesvol is uitgevoerd.


### Stap 10: Controleren of alles werkt.

Nu gaan we controleren of alles goed werkt.
We doen een commit in ons project, en controleren of er automatisch een nieuwe package/image wordt aangemaakt in GitHub Packages.

### Stap 11: Iets aanpassen in onze code.

We gaan nu een kleine wijziging maken in onze code.

![Screenshot 2025-05-30 at 15 20 24](https://github.com/user-attachments/assets/3ce40cdb-0438-44c8-85eb-bb218a65655c)

![Screenshot 2025-05-30 at 15 22 29](https://github.com/user-attachments/assets/a3756546-0b9f-4cff-91d7-79d41866cc39)

Na de wijziging pushen we dit naar de main branch.

### Stap 12: Automatisch starten van de GitHub Action.

Zodra we de push doen, start onze GitHub Action automatisch.
We zien dat beide commits succesvol gepusht zijn: één voor het toevoegen van de Action, en één voor het aanpassen van de tekst.

![Screenshot 2025-05-30 at 15 24 42](https://github.com/user-attachments/assets/a402da39-f79c-45d5-bbbe-6f5154e1fc49)

### Stap 13: Workflow in actie

GitHub Actions is nu gestart en voert automatisch de job uit:

![Screenshot 2025-05-30 at 15 25 11](https://github.com/user-attachments/assets/8f12f078-ef40-469f-a1a6-8462d9caa5d0)


De workflow is succesvol uitgevoerd: 

![Screenshot 2025-05-30 at 15 25 42](https://github.com/user-attachments/assets/1f16447e-fd45-4d40-9c01-7311b6b210b6)

### Stap 14: Nieuwe Docker image bekijken.

Als we naar onze GitHub Packages pagina gaan, zien we dat een nieuwe Docker image automatisch werd aangemaakt. Dat betekent dat ons project nu via Docker kan worden opgestart.


![Screenshot 2025-05-30 at 15 34 01](https://github.com/user-attachments/assets/5714d4c3-93d0-4949-bbcd-b9e92cd13363)

### Stap 15: Tagged versies bekijken.

We zien ook de recent getagde image-versies. Dat toont ons de laatste updates van ons project.

![Screenshot 2025-05-30 at 15 36 05](https://github.com/user-attachments/assets/195b69e1-c94f-4938-b6ca-dbbf94f7e180)

###  Einde

Onze CI/CD-pipeline werkt! Elke codewijziging zorgt automatisch voor een nieuwe image. Klaar voor verdere automatisatie of zelfs deployment! 

# Samenvatting

We hebben een GitHub Action opgezet die automatisch een Docker-image bouwt en publiceert naar GitHub Packages telkens er iets verandert in onze code. Dit is een voorbeeld van Continuous Delivery.

We hebben:

* Een workflow gemaakt met een .yml-bestand.
* Een Personal Access Token (PAT) toegevoegd als secret.
* Gezien hoe elke push automatisch een nieuwe image aanmaakt.


# Belang
Automatisch bouwen en publiceren maakt je workflow sneller, veiliger en betrouwbaarder — minder handmatig werk, meer focus op je code.

# Reflectie

Tijdens het maken van deze documentatie heb ik veel geleerd. Door alles stap voor stap te beschrijven, kon ik de werking van GitHub Actions en Docker-images beter begrijpen. Het dwong me om echt te verdiepen in wat er gebeurt bij elke stap van het proces.

Ik ben blij met deze manier van werken, omdat het mij hielp om concepten toe te passen die ik eerder onduidelijk vond. Ik voelde dat ik echt nieuwe dingen heb geleerd die ik voordien niet kende. Het geeft mij meer vertrouwen om deze tools later zelfstandig te gebruiken.