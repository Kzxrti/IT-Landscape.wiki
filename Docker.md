## Inleiding

***

### Wat is docker?

Docker is een platform waar je gemakkelijk applicaties kunt opstarten en draaien in zogenaamde 'containers'. Het werkt overal onafhankelijk of je nu bv. een Windows of Apple computer gebruikt.

#### Waarom wordt het gebruikt?
1. Efficiënt
1. Schaalbaar/draagbaar
1. Eenvoudige configuratie
1. Consisent en controle over resources
1. Werkt overal

###  Welke problemen lost het op?

**"Het werkt op mijn computer"**
> Programma werkt bij jou, maar niet op een andere pc of server

Oplossing: 

> Docker stopt alles wat nodig is in één pakket -> werkt overal hetzelfde

**Moeilijke installatie**
> Je moet veel dingen installeren en instellen -> verwarrend

Oplossing:

> Met Docker start je alles met één simpel commando

**Kost veel tijd om op te zetten**
> Nieuwe computer = alles opnieuw installeren

Oplossing:

>Docker stopt alles in een doos waardoor je snel kan starten

### Woordenschat
#### 1. Docker Image
* Een image is een soort sjabloon of blauwdruk.

Het bevat alles wat een programma nodig heeft om te draaien:
* code
* instellingen

#### 2. Docker Container
* Een container is wat je krijgt als je een image uitvoert.
* Het is een draaiende, actieve omgeving waarin je app werkt.

#### 3. Dockerfile
* Een dockerfile is eigenlijk een soort van stappenplan waarin allerlei instructies staan hoe de image wordt gebouwt.
* Hier komen we later op terug.


### Historische context van Docker
#### 1. Vóór Docker (jaren 2000-2012)

* Toen Docker nog niet bestond draaiden applicaties meestal direct op fysieke servers of in virtuele machines(*) zoals VirtualBox.
  * Voordeel: sterke isolatie
  * Nadeel: zwaar, traag opstarten, veel resources nodig

* Ondertussen ontstonden in Linux(**) al concepten zoals containers via LXC (Linux Containers)

  Maar deze waren lastig te gebruiken en niet gestandaardiseerd.

 (*)Een virtuele machine is software die een computer nabootst, zodat je meerdere besturingssystemen tegelijk op één fysieke computer kunt draaien.

 (**) Een minder gekende besturingssysteem

#### 2. Ontstaan van Docker (2013)

* Docker Inc. lanceerde Docker in 2013. Het maakte containers:
  * lichtgewicht
  * draagbaar
  * eenvoudig te gebruiken


#### 3. Explosieve groei (2014–2018)

* Docker werd snel populair in de Informatica-wereld:
  * Grote bedrijven adopteerden het massaal

### Huidige toepassingen
#### 1. Cloud applicaties
* Veel gebruikt met
  * AWS
  * Google Drive
  * ICloud
#### 2. Softwareontwikkeling
* Je ontwikkelomgeving lijkt op de echte omgeving
* Geen "werkt om mijn computer" problemen meer

## Installatie

***

1. Eerst surf je naar https://www.docker.com/products/docker-desktop/
2. Dan hover/klik je op de witte knop en kies je welk besturingssysteem je hebt zoals hieronder is afgebeeld.

Voor Windows is de AMD64 de meest gebruikelijke.

<img width="1917" height="1029" alt="image" src="https://github.com/user-attachments/assets/4fd28391-f91f-419a-8aea-95421089c0db" />

3. Er begint normaal gezien rechts boven iets te downloaden
<img width="1683" height="901" alt="image" src="https://github.com/user-attachments/assets/771ae2c2-80a4-4cd0-a885-354c2b3e1611" />

4. Van zodra dat klaar is klik je op die knop en klik je op de Docker Desktop Installer
5. Daarna accepteer je dat deze app wijzingen aan jouw apparaat brengt en zie je normaal volgend scherm: 
<img width="880" height="598" alt="image" src="https://github.com/user-attachments/assets/f36bb5a2-03a0-4ba4-bba1-7e4f41dcb9ae" />

6. Vervolgens wacht je 5 min en zie je volgend scherm waarna je op close kan drukken. De installatie is gelukt!
<img width="881" height="605" alt="image" src="https://github.com/user-attachments/assets/fc3893fe-fbc8-4cd2-a571-6a03eb6dac7f" />

## Basiscommando's
***

Om de app te openen zoek je in de zoekbalk onderaan naar Docker Desktop en zie je volgend scherm: 
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/57e0f5cb-60be-41b1-bdd3-6d45dc084399" />
Links zie je een navigatie naar allerlei aspecten zoals Images en Containers 

Download nu volgend zip bestand en pak het uit: 
[Docker.zip](https://github.com/user-attachments/files/26532956/Docker.zip)

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/e18a00f7-eaa1-4758-b52e-1f0b9db1ec68" />
Geef aan waar je het bestand wil uitpakken.

<img width="726" height="593" alt="image" src="https://github.com/user-attachments/assets/194fba63-4027-4cc8-bd74-4c1817b37b4c" />


We gaan nu een Dockerfile maken waar instaat hoe een image moet worden gebouwd. 
Open hiervoor een tekst editor zoals kladblok en kopieer er het volgende in: 

FROM node:18-alpine

WORKDIR /app

COPY . .

RUN yarn install --production

CMD ["node", "src/index.js"]

Dan druk je links boven op bestand en daarna op opslaan als. Belangrijk is dat het bestand Dockerfile heet met hoofdletter en zonder extensie zoals .txt!! Het bestand moet worden opgeslagen in de map dat je net hebt uigepakt!: 
<img width="939" height="583" alt="image" src="https://github.com/user-attachments/assets/326bb621-ee1f-4738-a639-4f57711f4603" />

Bij mij heeft hij de .txt er toch bijgezet. Ga dan naar de verkenner en navigeer naar de map waar je het bestand hebt opgeslagen. Klik op het bestand waardoor het blauw wordt en daarna nog eens, nu kan de je .txt weghalen:
 
<img width="813" height="164" alt="Schermafbeelding 2026-04-07 100816" src="https://github.com/user-attachments/assets/eb7054a1-0f51-4492-919f-add84eace957" />
<img width="1018" height="477" alt="Schermafbeelding 2026-04-07 100826" src="https://github.com/user-attachments/assets/a4b949af-98b3-4ed5-a8b7-797d319d0888" />

We gaan nu een image opstarten aan de hand van commando's in de command prompt. Hiervoor typ je in de zoekbalk 'cmd' en druk je op enter.

Dit doe je zo: 
In de verkenner klik je eerst op het pad links bovenaan waardoor je het kan kopiëren: 
<img width="1420" height="429" alt="image" src="https://github.com/user-attachments/assets/d93d31a8-0a08-40d4-9738-d9b54162ba1c" />

Daarna ga je naar de command prompt en typ je het volgende: cd en kopieer je het pad
<img width="1919" height="98" alt="image" src="https://github.com/user-attachments/assets/b6437640-592f-4f7d-81f1-9b42be5fbd27" />

Nu zit je in de juiste map en kunnen we eindelijk een image aanmaken!

Dit doe je met volgend commando: 

docker build -t image1 .

Er begint normaal vanalles te downloaden zoals hieronder afgebeeld: 
<img width="1919" height="670" alt="image" src="https://github.com/user-attachments/assets/54a0d78d-0868-4f08-8292-3a093fe484ab" />

'docker build' betekent dat je een image wil aanmaken. Met de '-t' kan je de image een naam geven, ik heb het image1 genoemd. En de '.' betekent dat je het in de huidige folder wil aanmaken dus in de C:\demo\Docker bij mij.

Ga nu naar de Docker Desktop app en ga naar de Images links van het scherm. Daar zie je normaal je eerste image!

<img width="1604" height="900" alt="image" src="https://github.com/user-attachments/assets/90cce63b-d9b3-4305-ae33-e2b0cc86a5e2" />

Om nu een container te maken van die image typ je volgend commando: 

docker run -dp 3000:3000 image1  (naam van je image)

'docker run' betekent een nieuwe container maken en opstarten, '-d' betekent detached (in de achtergrond), de 'p 3000:3000' betekent koppel poort 3000 van de host aan poort 3000 in de container

Je ziet normaal de container in de app: 

<img width="831" height="466" alt="image" src="https://github.com/user-attachments/assets/e7775f8d-c189-4879-8c15-4bb00c6dbb35" />


Om de container te stoppen typen we eerst volgend commando:

docker ps

<img width="1918" height="210" alt="image" src="https://github.com/user-attachments/assets/f47193ba-0295-43dc-9b15-894de2fd8839" />

Met dit commando zie je alle containers die momenteel draaien.

Vooral het container id is belangrijk om te weten. Hiermee kan je de container laten stoppen en eventueel ook verwijderen.

Om de container te stoppen typ je dit commando:

docker stop containerid
<img width="1919" height="307" alt="image" src="https://github.com/user-attachments/assets/1daadbbf-0200-49c6-9ce9-1d2aecbb46c3" />

Je kan de (bestaande) container gemakkelijk terug starten met volgend commando:

docker start containerid

<img width="1919" height="235" alt="image" src="https://github.com/user-attachments/assets/a0396f06-0d2b-44e1-9f3e-8ee1bb3b9081" />

We gaan de container terug stoppen en dan verwijderen met dit commando:

docker rm containerid

Je ziet dat de container effectief verwijderd is geweest:
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/b4181e7f-ee7f-4cd6-a246-df10dc6639d5" />

Als je container nog draaiende is kan je het ook verwijderen met één commando:

docker rm -f containerid

-f staat voor force

Om je image te verwijderen typ je volgend commando:

docker rmi naam of docker rmi imageid

De imageid vind je terug met het docker images commando

<img width="1910" height="446" alt="image" src="https://github.com/user-attachments/assets/e4405000-a8a6-4bb0-8eb5-05a8de99a3f6" />

<img width="1919" height="228" alt="image" src="https://github.com/user-attachments/assets/aa0447f3-8c2f-43fb-944e-0a69bd7e1b0a" />

En is je image verwijderd.


## Dockerfile
***
Een dockerfile is zoals eerder gezegd een bestand vol met instructies hoe een image moet worden gemaakt. Zonder een dockerfile kan een image niet gemaakt worden. We hebben het al eerder gebruikt om onze image te bouwen. Nu leg ik stap voor stap uit wat er allemaal in zo'n bestand staat wat het concept veel duidelijker gaat maken.

<img width="821" height="675" alt="image" src="https://github.com/user-attachments/assets/ee5d5bc0-099b-4fcf-9e69-49f58534e8eb" />

**FROM python:3.9-slim-buster**

* Start met een lichte versie van Python 3.9
* slim-buster = kleinere image, minder opslag nodig
* Alles wat volgt “bouwt bovenop” deze image

**WORKDIR /app**

* Werkmap in de container
* Alle volgende commando’s gebeuren in /app

**COPY requirements.txt .**

* Kopieer dependencies-bestand
* Alleen requirements.txt eerst

**RUN pip install --no-cache-dir -r requirements.txt**

* Installeer Python packages
* --no-cache-dir -> maakt de image kleiner

**COPY . .**

* Kopieert alle code
* Kopieert jouw Python-bestanden (app.py, templates, etc.)
* Eerst dependencies installeren, dan code kopiëren -> sneller bouwen bij codewijzigingen


**ENV FLASK_APP=app.py**

**ENV FLASK_RUN_HOST=0.0.0.0**

**ENV FLASK_RUN_PORT=5000**

* FLASK_APP -> welk bestand Flask gebruikt
* FLASK_RUN_HOST -> toegankelijk vanaf buiten container
* FLASK_RUN_PORT -> poort waarop Flask draait


**EXPOSE 5000**

* Exposeert poort 5000
* Docker weet welke poort de app gebruikt

**CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]**

* Startcommando van de container
* Gunicorn start de Flask-app op poort 5000

**LABEL maintainer="Your Name <your.email@example.com>"**

**LABEL version="1.0"**

**LABEL description="Dockerfile for a Python Flask application with gunicorn"**

* Optioneel, maar handig voor documentatie
* Wie onderhoudt deze image, versie, korte beschrijving

Moest je nu dit commando uitvoeren docker build -t pythonimage . Gebeurt er dit:

1. Docker leest elke regel van de Dockerfile
1. Maakt lagen per instructie (FROM, RUN, COPY, enz.)
1. Installeert Python packages (RUN pip install ...)
1. Kopieert je code (COPY . .)
1. Maakt uiteindelijk een image genaamd pythonimage

## Docker Compose
***
### Wat?
Docker Compose is een tool waarmee je meerdere Docker-containers tegelijk kunt definiëren en starten met één configuratiebestand. 

In plaats van telkens weer opnieuw een docker run commando uit te voeren voor elke nieuwe container kan je het vanaf nu via 1 commando doen waarmee je je hele applicatie beschrijft. Docker compose is gebaseerd op een YAML file en al die containers zitten op hetzelfde netwerk.

### Waarvoor gebruikt?
1.  Multi-container applicaties
   * Bijvoorbeeld een webapp met een 
      * backend(python, java)
      * database(SQL, Oracle)
      * frontend (javascript)
2. Development omgeving
   * Developers gebruiken het om
      * snel een volledige omgeving op te zetten
      * zonder alles lokaal te installeren (geen database downloaden bv)

### Voorbeeld Docker Compose bestand (YAML file)
docker-compose.yml

<img width="524" height="492" alt="image" src="https://github.com/user-attachments/assets/ab0cc882-b8e4-4595-9ea1-6bed26097b5f" />

Dit bestand gebruik je met Docker Compose om 2 containers tegelijk te starten:
* database (MySQL)
* website (WordPress)

WordPress is een CMS. Hierover later meer.

Hier stap voor stap de uitleg wat deze code juist doet:

**version: '3.3'**
* Versie van Docker Compose syntax
* Bepaalt welke features beschikbaar zijn

**services:**
* Hier definieer je alle containers (services)

**db:**

  **image: mysql:5.7**
* Gebruikt een bestaande MySQL image 
* Versie 5.7

**volumes:**
  **- db_data:C:\Users\User\Desktop\dcompose**
* Zorgt dat database data bewaard blijft
* pad op je computer = opslaglocatie
* Zonder dit ben je je data kwijt als container stopt

**restart: always**
* Container start automatisch opnieuw bij crash/reboot

**environment:**

  **MYSQL_ROOT_PASSWORD: rootwordpress**

  **MYSQL_DATABASE: wordpress**

  **MYSQL_USER: wordpress**

  **MYSQL_PASSWORD: wordpress**
* Dit maakt automatisch: 
  * root wachtwoord
  * database: wordpress
  * gebruiker: wordpress

**wordpress:**

  **depends_on:**
    **- db**
* WordPress start pas nadat de database gestart is

**image: wordpress:latest**
* Gebruikt officiële WordPress image

**ports:**
  **- "8000:80"**
* Verbindt poort 8000 (jouw pc) met poort 80 (container)
* Website bereikbaar op http://localhost:8000

**restart: always**
* WordPress start automatisch opnieuw

**environment:**

  **WORDPRESS_DB_HOST: db:3306**

  **WORDPRESS_DB_USER: wordpress**

  **WORDPRESS_DB_PASSWORD: wordpress**
* db = naam van de database service
* Docker zorgt dat containers elkaar vinden via naam
* WordPress connecteert zo met MySQL

**volumes:**
  **db_data:**
* Definieert het volume dat hierboven gebruikt wordt

### Wat gebeurt er als je dit runt?
Als je dit commando uitvoert: docker compose up gebeurt er het volgende: 
1. Downloaden van  mysql:5.7 en wordpress:latest
2. Starten van database en wordpress container
3. Verbinding met elkaar via hetzelfde netwerk

### Resultaat?
* Website beschikbaar op http://localhost:8000