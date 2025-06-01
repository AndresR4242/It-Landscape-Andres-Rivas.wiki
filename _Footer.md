# Welcome to docker
Docker is een programma dat je helpt om je applicatie makkelijk uitvoerbaar te maken op elk besturingssysteem.
Als je bijvoorbeeld een applicatie maakt, moet je normaal gesproken allerlei software installeren, zoals Node.js, NoSQL-databases, enzovoort.

Met Docker wordt je hele project verpakt in een soort doosje (container), waardoor je het gemakkelijk kunt delen en overal op dezelfde manier kunt draaien.

Wanneer je in een team werkt, is Docker een van de meest handige tools om efficiënt samen te werken.
Stel je voor: jij werkt op een Mac (gebaseerd op Linux) en je collega op Windows.
Zonder Docker zouden jullie telkens opnieuw alle software en instellingen handmatig moeten installeren om het project te kunnen draaien. Dat kost niet alleen veel tijd, maar vergroot ook de kans op fouten.

Met Docker hoef je alleen maar één commando uit te voeren, bijvoorbeeld:

![Screenshot 2025-05-20 at 18 14 07](https://github.com/user-attachments/assets/91b60b1a-f6cc-405c-8517-97fcdc2f9352)



En binnen enkele minuten werkt het project op elke computer hetzelfde — zonder installatieproblemen.

## Instalatie
Maar voordat we meer commando’s leren, gaan we eerst Docker Desktop installeren — zonder dat kunnen we niets doen.
De makkelijkste manier om te beginnen is door naar de officiële website van Docker te gaan:

 https://docs.docker.com/desktop/

Op die pagina vind je alle informatie die je nodig hebt, en kun je de juiste versie van Docker Desktop downloaden voor jouw besturingssysteem (Windows, Mac of Linux).

![Screenshot 2025-05-20 at 23 18 00](https://github.com/user-attachments/assets/517f3f44-d211-410a-8e0c-7b43480b0b62)


Wanneer je op jouw besturingssysteem klikt, wordt Docker automatisch gedownload.
Hieronder zie je een voorbeeld met Mac:


<img width="717" alt="Screenshot 2025-05-20 at 23 30 14" src="https://github.com/user-attachments/assets/f46efb01-a5f3-41a5-83cb-b3d72f371c5a" />

Vervolgens kunt u Docker Desktop openen en het paneel met uw Containers en Images bekijken.

<img width="1160" alt="Screenshot 2025-05-20 at 23 44 46" src="https://github.com/user-attachments/assets/00d8ef54-7c0f-45ae-837e-cb5f206b7f14" />

Nu komen we aan 2 belangrijke concepten binnen Docker , die zijn Images en containers. 

## Images 

Images zijn als de recepten van je applicatie.
In een image zit alles wat je nodig hebt om je applicatie correct te laten werken.

Er bestaan al veel images die klaar zijn voor het gebruik, zoals WordPress, Ubuntu, MongoDB, etc. Uw kunt dat vinden in Docker hub. 
Docker Hub is een soort app store voor Docker. Daar kunt u alle bestaande Docker images kunt vinden en delen. Het maakt werken met Docker supersnel en makkelijk maar je kunt ook je eigen images maken, precies zoals jij het wilt.
Dat doe je met behulp van een Dockerfile — ook een belangrijk concept binnen Docker.

Laten we nu kijken naar de twee verschillende manieren.

## Voorbeeld 1: Nginx Image gebruiken van Docker Hub

### Stap 1: Download de image (pull)
We halen eerst de Nginx image van Docker Hub naar onze lokale machine met het commando:

**docker pull nginx**

![Screenshot 2025-05-21 at 00 29 47](https://github.com/user-attachments/assets/e3fcc64b-6f4a-41bb-af64-750ac32bb94f)


### Stap 2: Start de container met een poort en een naam

**docker run -d -p 8080:80 --name mijn-nginx1 nginx**

Hiermee geven we de container de naam mijn-nginx en koppelen we poort 80 van de container aan poort 8080 van onze computer.
 
![Screenshot 2025-05-21 at 00 30 38](https://github.com/user-attachments/assets/c160ca66-3848-4994-97ca-a17628611bc0)

### Stap 3: Toegang tot de webserver
Nu de container draait, kunnen we in onze browser naar http://localhost:8080/ gaan en zien we de standaard Nginx startpagina.

![Screenshot 2025-05-21 at 00 31 00](https://github.com/user-attachments/assets/f4bf75af-fe66-45c4-a8a4-9245f231dc45)

## Voorbeeld 2: Nginx Image gebruiken maar we gaan dat zelfde maken uit ons dockerfile.

### Stap 1: Maak een lege folder 

<img width="270" alt="Screenshot 2025-05-21 at 00 46 55" src="https://github.com/user-attachments/assets/f0a44fda-f264-46ff-b961-00a560254aec" />


### Stap 2: Open Visual studio code en maak een nieuwe file binnen de folder.

![Screenshot 2025-05-21 at 00 47 17](https://github.com/user-attachments/assets/b2208681-711c-4c50-8ab7-3832f2125c32)

### Stap 3: We gaan een envoudige configuratie van een nginx image doen , maar we kunnen meerdere dingen doen.

![Screenshot 2025-05-21 at 00 47 34](https://github.com/user-attachments/assets/48682649-4e4d-459c-9793-514d1321e6e8)

### Stap 4: We gaan naar de terminal van dezelfde folder en voeren we die command uit om de image te maken:

**docker build -t mijn-nginx-image . **


![Screenshot 2025-05-21 at 00 48 33](https://github.com/user-attachments/assets/e4d03496-9d7f-4941-ad8a-0db6bfeba036)

### Stap 5: Als onze nieuwe image gemaakt is , gaan we die late werken en de container opstarten met die command:

**docker run -d -p 8080:80 --name mijn-nginx-container mijn-nginx-image **

**Let op **

Als je andere conteiner aan het draaien is in dezelfde port 8080 , het gaat niet werken. je kan jouw port nummer veranderen of wel jouw andere container stoppen.

### Stap 6: Toegang tot de webserver
Nu de container draait, kunnen we in onze browser naar http://localhost:8080/ gaan en zien we de standaard Nginx startpagina.

![Screenshot 2025-05-21 at 01 00 14](https://github.com/user-attachments/assets/b8d90c1e-139e-4f83-95f4-3d64e29c393c)



# Wat is a container ? 

We hebben al gezien wat een Docker image is en hoe we een image kunnen maken via een Dockerfile. Nu gaan we kijken wat een container precies is en wat zijn functie is.

Een container is een soort actieve versie van een image.

Wanneer je een image draait, maakt Docker er een container van. De container bevat alles wat nodig is om jouw applicatie te laten werken — code, instellingen, afhankelijkheden, etc.

Je kunt het vergelijken met koken:

* De image is het recept (alle instructies).
* De container is het bord eten dat je uiteindelijk serveert: klaar om te gebruiken.

## Wat doet een container?

* Voert de instructies van de image uit.
* Zorgt dat de applicatie werkt in een afgesloten omgeving.
* Kan gestart, gestopt of verwijderd worden.

Zonder container blijft de image alleen een sjabloon. De container maakt de image “levend”. 

Kortom zijn containers dus even belangrijk als images. zonder container werkt er niets.

 ## ✔️Images.
 ## ✔️Containers.
 ## ✔️Dockerfile.


# Dockercompose 

Tot nu toe hebben we geleerd wat images, containers en de Dockerfile zijn. Maar wat als je meerdere images nodig hebt voor één project?

Dat is waar Docker Compose van pas komt.

##  Wat is Docker Compose?
Docker Compose is een tool waarmee je meerdere containers (gebaseerd op verschillende images) samen kunt opstarten en beheren via één enkel configuratiebestand: docker-compose.yml.

##  Waarom gebruiken we Docker Compose?

Sommige applicaties bestaan uit meerdere onderdelen. Denk aan:

een backend-server (bijvoorbeeld: Node.js)
een database (bijvoorbeeld: MongoDB of MySQL)
een frontend (bijvoorbeeld: React)
In plaats van al deze containers één voor één te starten met docker run, kun je met Docker Compose alles tegelijk opstarten met één simpel commando: **docker-compose up
**


##  Kort samengevat:
Docker Compose = 1 tool om meerdere containers (services) tegelijk te beheren.

## Voorbeeld van implementatie van docker compose :


## 1 Stap : Maak een folder aan 

<img width="287" alt="Screenshot 2025-05-23 at 18 41 29" src="https://github.com/user-attachments/assets/25b767a8-8a67-4a3e-805e-ef5e2cccebfd" />


## 2 Stap : Maak een docker-compose.yml file in visual studio code 

Dit bestand is waar we straks onze services (zoals WordPress en MySQL) zullen definiëren.

<img width="661" alt="Screenshot 2025-05-23 at 18 42 24" src="https://github.com/user-attachments/assets/8860ef01-10ba-4369-8043-459525088365" />

## 3 Stap : Hier gebeurt de magie.

In dit bestand gaan we onze Docker Compose configureren en de benodigde images toevoegen zodat ons project kan draaien.

### We definiëren eerst onze WordPress-service: 

<img width="481" alt="Screenshot 2025-05-23 at 18 48 06" src="https://github.com/user-attachments/assets/004927d8-ac58-4772-bbc3-9ed45ec66aaa" />

Hier gebruiken we de officiële WordPress-image van Docker Hub.
We stellen de nodige omgevingsvariabelen in zodat WordPress verbinding kan maken met de database.


Vervolgens definiëren we onze database

<img width="477" alt="Screenshot 2025-05-23 at 18 47 51" src="https://github.com/user-attachments/assets/b9c3c28b-b06f-41f0-95a1-4e1445f43280" />

We gebruiken hier de MySQL 8.0-image.
We geven het root-wachtwoord op en de naam van de database die WordPress zal gebruiken.


Klaar! Nu kunnen we ons project bekijken in de browser

Ga naar http://localhost:8080/
En je zou het installatievenster van WordPress moeten zien:

<img width="1435" alt="Screenshot 2025-05-23 at 18 50 20" src="https://github.com/user-attachments/assets/a2b0cc98-7dd0-459f-8d89-45b0a5c73bca" />

## Kortom met Docker Compose kun je meerdere images tegelijk gebruiken en eenvoudig samen laten werken binnen één project. Zonder Docker Compose zou je elke container los moeten starten en handmatig met elkaar verbinden.

## Docker Compose maakt het makkelijk, snel en overzichtelijk!
