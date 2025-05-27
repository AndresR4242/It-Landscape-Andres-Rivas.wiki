# Inleiding tot MongoDB

MongoDB is een NoSQL-database die gegevens opslaat in flexibele, JSON-achtige documenten. In tegenstelling tot traditionele relationele databases, werkt MongoDB zonder een vast schema.

Om MongoDB goed te begrijpen, is het belangrijk om eerst het verschil te kennen tussen SQL (Structured Query Language) en NoSQL (Not Only SQL).

## Verschil tussen SQL en NoSQL

* SQL-databases (zoals MySQL en PostgreSQL) gebruiken tabellen met een vaste structuur. Ze zijn geschikt voor gestructureerde gegevens en complexe relaties tussen tabellen.
* NoSQL-databases (zoals MongoDB en Redis) gebruiken flexibele structuren zoals documenten of key-value paren. Ze zijn ideaal voor dynamische gegevens en grote hoeveelheden data.

## Voorbeeld

* SQL: een tabel met klanten — elke rij bevat dezelfde kolommen, zoals naam, adres en e-mailadres.
* NoSQL: elk klantdocument kan verschillende velden hebben, zoals extra telefoonnummers of links naar sociale media.


 Daardoor zijn NoSQL-databases flexibeler en sneller in het beheren van dynamische of ongestructureerde data.

## Use cases 

Via de officiële website van MongoDB (https://www.mongodb.com/solutions/use-cases) kun je ontdekken waar MongoDB wordt toegepast. Hier bekijken we enkele bedrijven die MongoDB in de praktijk gebruiken:

* **MongoDB in e-commerce**: veel online retailers gebruiken MongoDB om productcatalogi, klantprofielen en transactiegeschiedenissen te beheren, dankzij het flexibele schema.
* **eBay**: gebruikt MongoDB om miljarden records op te slaan, waaronder productvermeldingen, gebruikersprofielen en transactiegegevens.
* **Uber**: gebruikt MongoDB voor realtime verwerking van ritgegevens, locaties en gebruikersinteracties.
* **LinkedIn**: gebruikt MongoDB voor het verwerken van enorme hoeveelheden door gebruikers gegenereerde inhoud en het onderhouden van een naadloze gebruikerservaring.

## MongoDB-project opstarten met Docker

Nu gaan we stap voor stap een MongoDB-project opzetten met behulp van Docker


### Stap 1 - We maken een nieuwe folder aan.

<img width="309" alt="Screenshot 2025-05-27 at 16 18 36" src="https://github.com/user-attachments/assets/a1570915-b8a8-47af-b725-bd6ee311f5ea" />


### Stap 2 - Aanmaken van het docker-compose.yml bestand

We openen Visual Studio Code en maken binnen onze projectfolder een nieuw bestand aan met de naam:

docker-compose.yml.

![Screenshot 2025-05-27 at 16 18 47](https://github.com/user-attachments/assets/ebb3cc49-3b87-4568-ad03-e6529ccf0106)

###  Configuratie van Docker Compose

In dit bestand gaan we de configuratie definiëren voor twee services:

* mongo-server (de MongoDB-database zelf).
* mongo-client (de beheersoftware: mongo-express).

Hieronder zie je alvast de volledige configuratie, maar we gaan deze stap voor stap uitleggen:

<img width="1213" alt="Screenshot 2025-05-27 at 22 49 12" src="https://github.com/user-attachments/assets/09f6624f-1188-458b-8479-1c212ab5a04b" />


### Uitleg van de docker-compose.yml configuratie

We gebruiken een Docker Compose-bestand om twee containers tegelijk op te starten: één voor de MongoDB-database en één voor de beheersoftware mongo-express.

### Services

**mongo-server**

<img width="594" alt="Screenshot 2025-05-27 at 22 49 36" src="https://github.com/user-attachments/assets/e7e2694d-d6db-49b5-92a3-69d1f6c511ac" />


* image: gebruikt de officiële MongoDB Docker image.
* container_name: geeft de container een herkenbare naam (mongo-server).
* restart: zorgt dat de container automatisch opnieuw opstart als hij crasht.
* ports: maakt poort 27017 van de container beschikbaar op je computer (localhost:27017).
* volumes: gebruikt een volume om data permanent op te slaan.
* networks: verbindt deze container met een virtueel netwerk zodat hij met andere containers (zoals mongo-express) kan communiceren.

**mongo-client** (de beheersoftware: mongo-express)

<img width="621" alt="Screenshot 2025-05-27 at 22 51 35" src="https://github.com/user-attachments/assets/d36ac365-227f-4fb0-a6d7-4f861033af36" />


* image: gebruikt de officiële mongo-express image.
* container_name: herkenbare naam voor deze container.
* depends_on: zorgt ervoor dat mongo-server eerst opstart.
* environment: stelt omgevingsvariabelen in om te verbinden met de MongoDB-server.
* ports: maakt de webinterface toegankelijk via localhost:8081.
* networks: zit op hetzelfde netwerk als de server, zodat verbinding mogelijk is.
