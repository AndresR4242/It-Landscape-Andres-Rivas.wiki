# Welcome to docker
Docker is een programma dat je helpt om je applicatie makkelijk uitvoerbaar te maken op elk besturingssysteem.
Als je bijvoorbeeld een applicatie maakt, moet je normaal gesproken allerlei software installeren, zoals Node.js, NoSQL-databases, enzovoort.

Met Docker wordt je hele project verpakt in een soort doosje (container), waardoor je het gemakkelijk kunt delen en overal op dezelfde manier kunt draaien.

Als je in een team werkt, is Docker een van de meest handige manieren om samen te werken.
Stel je voor: jij werkt op een Mac (die gebaseerd is op Linux) en je collega werkt op Windows.
Zonder Docker zouden jullie elke keer alle software en instellingen handmatig opnieuw moeten installeren wanneer jullie het project openen. Dat kost veel tijd en is foutgevoelig.

Met Docker hoef je alleen maar één commando uit te voeren, bijvoorbeeld:

![Screenshot 2025-05-20 at 18 14 07](https://github.com/user-attachments/assets/91b60b1a-f6cc-405c-8517-97fcdc2f9352)



En binnen enkele minuten werkt het project op elke computer hetzelfde — zonder installatieproblemen.

## Instalatie
Maar voordat we meer commando’s leren, gaan we eerst Docker Desktop installeren — zonder dat kunnen we niets doen.
De makkelijkste manier om te beginnen is door naar de officiële website van Docker te gaan:

👉 https://docs.docker.com/desktop/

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

Bij deze voorbeeld gaan we de Image van nginx van Docker Hub gebruiken. 