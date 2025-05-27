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