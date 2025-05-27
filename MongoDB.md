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

### **mongo-server**

<img width="594" alt="Screenshot 2025-05-27 at 22 49 36" src="https://github.com/user-attachments/assets/e7e2694d-d6db-49b5-92a3-69d1f6c511ac" />


* image: gebruikt de officiële MongoDB Docker image.
* container_name: geeft de container een herkenbare naam (mongo-server).
* restart: zorgt dat de container automatisch opnieuw opstart als hij crasht.
* ports: maakt poort 27017 van de container beschikbaar op je computer (localhost:27017).
* volumes: gebruikt een volume om data permanent op te slaan.
* networks: verbindt deze container met een virtueel netwerk zodat hij met andere containers (zoals mongo-express) kan communiceren.

### **mongo-client** (de beheersoftware: mongo-express)

<img width="621" alt="Screenshot 2025-05-27 at 22 51 35" src="https://github.com/user-attachments/assets/d36ac365-227f-4fb0-a6d7-4f861033af36" />


* image: gebruikt de officiële mongo-express image.
* container_name: herkenbare naam voor deze container.
* depends_on: zorgt ervoor dat mongo-server eerst opstart.
* environment: stelt omgevingsvariabelen in om te verbinden met de MongoDB-server.
* ports: maakt de webinterface toegankelijk via localhost:8081.
* networks: zit op hetzelfde netwerk als de server, zodat verbinding mogelijk is.



### **Volumes**

<img width="622" alt="Screenshot 2025-05-27 at 22 53 03" src="https://github.com/user-attachments/assets/b4613a4d-00fc-4c2d-8e09-0e909b23b430" />

Hiermee slaan we de MongoDB-data persistent op. Zelfs als de container wordt verwijderd, blijft de data bewaard op je systeem.

### **Networks**

<img width="832" alt="Screenshot 2025-05-27 at 22 54 36" src="https://github.com/user-attachments/assets/a24b4a6f-4e1e-4263-98a9-9d3fa6a9efcb" />

We maken een apart virtueel netwerk aan waarin beide containers kunnen communiceren zonder tussenkomst van de buitenwereld.

### **De configuratie is klaar – tijd om onze database op te starten**

Nu de configuratie in het docker-compose.yml bestand volledig is ingesteld en uitgelegd, kunnen we de containers starten en onze MongoDB-database in gebruik nemen.

##  Het gebruik van de database 

We starten onze MongoDB-database met het volgende commando:

**docker compose up -d**

<img width="1199" alt="Screenshot 2025-05-27 at 23 15 16" src="https://github.com/user-attachments/assets/c161929c-f3cb-4453-ad5c-d08cdb882639" />

## Containers en images beheren

We kunnen onze Docker-images en -containers bekijken via het Docker Dashboard of via de terminal met de volgende commando’s:


 **docker images** 

![Screenshot 2025-05-27 at 23 18 38](https://github.com/user-attachments/assets/304326dc-268d-4c0e-87c8-fc35d48be943)

**docker containers ls**

![Screenshot 2025-05-27 at 23 19 53](https://github.com/user-attachments/assets/c5a93af3-9f4b-4e28-9d7a-31428050e732)

##  Containers stoppen

Om onze omgeving netjes af te sluiten, gebruiken we:

 **docker compose down** 

<img width="1197" alt="Screenshot 2025-05-27 at 23 22 15" src="https://github.com/user-attachments/assets/0223cfe2-b50a-4dbf-bbe4-3f2f0f4fba85" />

## Project succesvol gestart

Onze databaseomgeving draait correct en we hebben enkele nuttige commando’s geleerd om containers en images te beheren.

## Nu gaan we aan de slag met de database.

In de volgende stap gaan we data toevoegen aan MongoDB. Dit kan op verschillende manieren:

* via de terminal (Mongo shell).
* via scripts.
* via de beheersinterface van mongo-express.


We beginnen met mongo-express.

## Stap 1 – Bezoek de mongo-express interface

Ga naar de browser en open de URL: http://localhost:8081/


<img width="1438" alt="Screenshot 2025-05-27 at 23 31 22" src="https://github.com/user-attachments/assets/0977e3fc-6f91-4a2e-83b9-7e86ad33aa54" />

## Stap 2 – Maak een nieuwe database aan.

Klik op “Create Database” en geef de database een naam, bijvoorbeeld:
**mongoAndresdb**.

<img width="1173" alt="Screenshot 2025-05-27 at 23 33 44" src="https://github.com/user-attachments/assets/26022491-b7fa-41bf-8af4-c68358883c4e" />

## Stap 3 – Maak een collectie aan

We maken een collectie aan met de naam: **sports**.

<img width="1196" alt="Screenshot 2025-05-27 at 23 35 17" src="https://github.com/user-attachments/assets/25816789-6ac2-459b-a770-4a2bfd2c9d82" />


<img width="1205" alt="Screenshot 2025-05-27 at 23 37 28" src="https://github.com/user-attachments/assets/45187173-ebe6-4af4-89c2-90cf0d453a6e" />

<img width="1296" alt="Screenshot 2025-05-27 at 23 38 57" src="https://github.com/user-attachments/assets/e1e1c83c-a397-420e-8265-325a699b5b77" />

## Stap 4 – Voeg een document toe in JSON-formaat.

Klik op "New Document" en voeg een JSON-object toe, zoals:

<img width="601" alt="Screenshot 2025-05-27 at 23 43 20" src="https://github.com/user-attachments/assets/d5e71e9a-2a8e-4119-b13e-06bdd3f90159" />


## Document succesvol toegevoegd.

Je ziet nu dat het document correct is opgeslagen in je database.

<img width="1237" alt="Screenshot 2025-05-27 at 23 43 58" src="https://github.com/user-attachments/assets/4b4f7b17-6252-49c5-89c9-dae5d40fa29f" />



#  Volgende stap: documenten toevoegen via de terminal.


### Stap 1 – Open de MongoDB-shell in de container.

Gebruik het volgende commando om toegang te krijgen tot de MongoDB-shell binnen de container:

**docker exec -it mongo-server mongosh**

<img width="1196" alt="Screenshot 2025-05-28 at 00 19 53" src="https://github.com/user-attachments/assets/69d769f4-3663-4e3a-a4b1-e46f49a37619" />

### Stap 2 – Show alle databases.

Als je al binnen bent, kun je met dit commando een lijst zien van alle beschikbare databases:

**Show dbs**



<img width="218" alt="Screenshot 2025-05-28 at 00 20 29" src="https://github.com/user-attachments/assets/f0225ea9-5905-49ab-9052-8f05b4839c3a" />

Hier zien we elke database die er zijn.Je ziet hier ook de database die we eerder via mongo-express hebben aangemaakt: **mongoAndresdb**.

### Stap 3 – Selecteer de juiste database.

Gebruik het volgende commando om over te schakelen naar jouw database:

**use mongoAndresdb**

Daarna kun je alle collections in deze database bekijken met: 

**show collections**

Om de inhoud van de sports collection te bekijken:

**db.sports.find()**

<img width="357" alt="Screenshot 2025-05-28 at 00 21 56" src="https://github.com/user-attachments/assets/3095cd75-a57c-4a92-90ff-83c6f266cae3" />


Hier zijn alle documents die gemaakt zijn binnen de **sports** collection. 

### Stap 4 – Voeg een nieuw document toe

**db.sports.insertOne({
  name: "Basketball",
  time: 40
})
**


<img width="376" alt="Screenshot 2025-05-28 at 00 24 33" src="https://github.com/user-attachments/assets/2f3ad027-2291-4b17-8f82-76a39845e995" />


### Stap 5 – Controleer of het document is toegevoegd.

**db.sports.find()**

<img width="363" alt="Screenshot 2025-05-28 at 00 24 44" src="https://github.com/user-attachments/assets/2a82262f-f7ef-406b-b042-7c7c341721e1" />

Zoals je ziet, is het document correct toegevoegd aan de collection

### Stap 6 – Controleer via mongo-express.

Open de webinterface van mongo-express op:

http://localhost:8081/

En bekijk de collectie sports. Je ziet dat het document ook daar is toegevoegd.

<img width="1216" alt="Screenshot 2025-05-28 at 00 25 04" src="https://github.com/user-attachments/assets/84536882-f7f3-4afd-a7d0-53c4e7060b0d" />


### Samenvatting: We hebben met succes een document toegevoegd via de terminal en bevestigd dat het ook zichtbaar is via de grafische interface van mongo-express. Zo leer je zowel de command-line als visuele manier van werken met MongoDB.



