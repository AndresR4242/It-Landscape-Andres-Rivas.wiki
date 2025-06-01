#  Inleiding

In dit onderdeel van de documentatie leg ik uit hoe ik mijn eigen CV-pagina heb gemaakt met behulp van WordPress, waarom ik heb gekozen voor deze CMS, welke plugins ik heb gebruikt en toon ik het proces van creatie tot eindresultaat.

### Het belang van een CMS
Een CMS (Content Management System) is een systeem waarmee je op een eenvoudige manier inhoud kunt beheren op een website — zonder dat je uitgebreide kennis nodig hebt van programmeren. Het maakt het mogelijk om pagina’s aan te maken, te bewerken en uit te breiden via een gebruiksvriendelijke interface.

Een van de populairste CMS is WordPress, dat gebouwd is met de programmeertaal PHP. Dankzij deze taal is WordPress zeer flexibel en uitbreidbaar, wat het ideaal maakt voor zowel eenvoudige blogs als professionele websites.

### Waarom heb ik voor WordPress gekozen?

Ik heb gekozen voor WordPress als CMS voor de volgende redenen:

* Gebruiksvriendelijkheid: WordPress heeft een eenvoudige en intuïtieve interface, ideaal voor studenten of beginners.
* Flexibiliteit: Met gratis plugins en thema’s kan je elk soort website maken — van blogs tot professionele CV’s.

### Bekende bedrijven die gebruike maken van Wordpress:

* PlayStation Blog – Officiële blog van PlayStation gebruikt WordPress.
* Harvard Gazette – De officiële nieuwssite van Harvard University draait op WordPress.
* Usain Bolt – Zijn persoonlijke website draait ook op WordPress.


Via de link https://wordpress.org/showcase/ vind je websites die gemaakt zijn met Wordpress.

# WordPress CV-website

We hebben eerder stap voor stap de installatie van Docker behandeld, inclusief een voorbeeld waarin we Docker Compose gebruiken om een eenvoudige WordPress-omgeving op te zetten — zoals beschreven in de laatste stap van de "Welcome to Docker" documentatie.

Vanuit dat punt vertrekken we nu om onze eigen CV-website te bouwen met behulp van WordPress als CMS. Dankzij Docker Compose kunnen we snel en efficiënt een lokale ontwikkelomgeving opzetten waarin WordPress en MySQL samenwerken in aparte containers.


## Stap 1 – WordPress installatie voltooien.

Na het opstarten van onze WordPress-container via Docker Compose, openen we de site in de browser.
Daar vullen we de basisinformatie in:

Sitenaam
Gebruikersnaam en wachtwoord
E-mailadres
Daarna krijgen we direct toegang tot het WordPress-dashboard.

![Screenshot 2025-05-27 at 00 19 45](https://github.com/user-attachments/assets/124e2813-6d08-4b8c-afc4-d8a5ced93da5)


![Screenshot 2025-05-27 at 00 20 27](https://github.com/user-attachments/assets/45e35bbf-d858-4951-b40e-d3435cc5776e)

![Screenshot 2025-05-27 at 00 24 50](https://github.com/user-attachments/assets/848ac747-2024-44af-a864-20caa6fc65bd)

## Stap 2 – Eerste verkenning van de WordPress-site.

Na installatie zien we een eenvoudige standaard blog-website.
Via het dashboard kunnen we:

* De lay-out aanpassen
* Thema’s (templates) kiezen
* Pagina’s en berichten bewerken

Dit is het startpunt voor het bouwen van onze CV-website.


![Screenshot 2025-05-27 at 00 25 04](https://github.com/user-attachments/assets/788b5bd8-0a71-4a34-a200-d4f720f70ac4)


![Screenshot 2025-05-27 at 00 25 33](https://github.com/user-attachments/assets/ff8bd576-0247-47ba-b6a6-22cab041ce96)

#  Plugins gebruiken om functionaliteit toe te voegen.

Plugins zijn een essentieel onderdeel van WordPress. Ze breiden de functionaliteit van je site uit zonder dat je hoeft te coderen.

We gaan een contactformulier toevoegen met behulp van de populaire plugin **WPForms**.

## Stap 1: Ga in het WordPress-dashboard naar Plugins > Add plugin.

![Screenshot 2025-05-27 at 00 25 49](https://github.com/user-attachments/assets/69a12407-5982-4b75-b36c-5d6883470701)

![Screenshot 2025-05-27 at 00 26 01](https://github.com/user-attachments/assets/568adea9-a0b6-441b-ba5c-04c046a41fbb)

## Stap 2: Zoek naar WPForms.
![Screenshot 2025-05-27 at 00 27 23](https://github.com/user-attachments/assets/4eed6193-e866-4bc9-adff-4d5baeebf936)


## Stap 3: Klik op Installeren en daarna op Activeren.

![Screenshot 2025-05-27 at 00 27 36](https://github.com/user-attachments/assets/11ae6b3c-0598-47fe-b8d6-d7f802d2413f)



![Screenshot 2025-05-27 at 00 28 24](https://github.com/user-attachments/assets/4ad28898-16ec-4d14-9d3c-62ebba8d1730)

## Stap 4: Ga naar WPForms > Nieuw toevoegen.

![Screenshot 2025-05-27 at 00 28 35](https://github.com/user-attachments/assets/94116484-4696-49c5-a411-8913c837a558)

## Stap 5: Kies de template Simple Contact Form.

![Screenshot 2025-05-27 at 00 28 49](https://github.com/user-attachments/assets/96eeae01-fe6e-45d1-b826-12e8673eccef)

## Stap 6: Bewerk als dat nodig is en sla het op.

![Screenshot 2025-05-27 at 00 29 29](https://github.com/user-attachments/assets/96dd2898-1523-4cca-a008-c7842187c9a9)

## Stap 7: Ga naar WPForms > All forms, daar vind je je formulier.

![Screenshot 2025-05-27 at 00 30 06](https://github.com/user-attachments/assets/292b9c74-d006-4064-8f29-d12baeb78fe5)

## Stap 8: Kopieer de shortcode van het formulier.

![Screenshot 2025-05-27 at 00 30 41](https://github.com/user-attachments/assets/8e0a9aa9-51c7-454e-9764-28f03329551c)

## Stap 9: Plak deze shortcode in een tekstblok op een pagina.

![Screenshot 2025-05-27 at 00 32 03](https://github.com/user-attachments/assets/734d1534-f767-4f6e-ad35-57dbbb7a120e)

## Stap 10: Sla de pagina op en bekijk het resultaat.

![Screenshot 2025-05-27 at 00 32 49](https://github.com/user-attachments/assets/ab9ccead-b897-4d47-8d00-29f8a0906652)

## Formulier is nu zichtbaar!

![Screenshot 2025-05-27 at 00 33 23](https://github.com/user-attachments/assets/8a372860-8fd6-410f-892a-eaa80668f76e)

# Dat waren alle stappen om een pagina te bewerken en plugins toe te voegen. Nu wil ik je laten zien hoe mijn volledige CV-website eruitziet.


https://github.com/user-attachments/assets/298cc364-1f48-4576-81b4-b137e67b49a3


