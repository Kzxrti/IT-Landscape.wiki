## Inleiding

***

## Wat is docker?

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
5. Daarna accepteer je dat deze app wijzingen aan uw apparaat brengt en ziet u normaal volgend scherm: 
<img width="880" height="598" alt="image" src="https://github.com/user-attachments/assets/f36bb5a2-03a0-4ba4-bba1-7e4f41dcb9ae" />

6. Vervolgens wacht u 5 min en ziet u volgend scherm waarna u op close kan drukken. De installatie is gelukt!
<img width="881" height="605" alt="image" src="https://github.com/user-attachments/assets/fc3893fe-fbc8-4cd2-a571-6a03eb6dac7f" />

