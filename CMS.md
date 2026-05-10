# Inleiding Drupal
Ik heb de CMS Drupal gekozen om mijn CV in te maken. Hier had ik al een beetje ervaring mee opgelopen wanneer ik mijn Pokémon site had gemaakt en het is geprogrammeerd door Dries Buytaert, een Belg. 

## Belangrijkste concepten in Drupal
**Content Types**

In Drupal werk je met content types.
Dat zijn verschillende soorten inhoud zoals:

* nieuwsartikels
* evenementen
* blogposts
* vacatures


**Themes**

Het design van een Drupal-site wordt geregeld via themes en bepaalt:

* lay-out
* kleuren
* lettertypes
* responsive design

**Views**

Met Views kan je zonder veel code:

* lijsten maken
* content filteren
* zoekpagina’s bouwen
* overzichten genereren

#### Drupal is voornamelijk gebouwd met:
1. PHP -> hoofdprogrammeertaal
1. MySQL en PostgreSQL -> databanken
1. HTML/CSS/JavaScript -> frontend

#### Populaire websites die Drupal gebruiken

Veel grote organisaties gebruiken Drupal vanwege **veiligheid** en **schaalbaarheid**
1. NASA
1. UNICEF
1. University of Oxford

De website van Stad Leuven gebruikt deze CMS ook omdat het sterk is in meertaligheid en toegankelijkheid.


# Drupal opstarten via Docker
**1. Maak een nieuwe folder voor je Drupal project.**

**2. Navigeer naar die folder in je verkenner en maak er een txt bestand aan met volgende naam:**

Je verandert hier dus de extensie van .txt naar .yml. Hij geeft hiervoor een waarschuwing maar die maakt niet uit in ons geval.
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/20028ce0-f21d-4211-8d86-b5d3577d96b0" />

**3. Je opent het met VS Code of kladblok en kopieert er volgende inhoud in:**

version: '3'

services:

  drupal:

    image: drupal:10

    ports:

      - "8080:80"

    volumes:

      - drupal_data:/var/www/html

    depends_on:

      - db

  db:

    image: mysql:8

    environment:

      MYSQL_DATABASE: drupal

      MYSQL_USER: drupal

      MYSQL_PASSWORD: drupal

      MYSQL_ROOT_PASSWORD: root

    volumes:

      - db_data:/var/lib/mysql


volumes:

  drupal_data:

  db_data:

**4. Je slaat het bestand op en je opent de terminal. (cmd typen in zoekbalk)**

**5. Je navigeert naar de folder waar je het .yml bestand hebt opgeslagen en daar typ je vervolgens docker compose up -d**
<img width="962" height="83" alt="image" src="https://github.com/user-attachments/assets/ded0e4bb-f4e9-4267-873a-39fb81557ac8" />

Er begint vanalles te installeren en zodra dat klaar krijg je dit te zien:
<img width="1440" height="68" alt="image" src="https://github.com/user-attachments/assets/c89c6079-e477-4046-b2ab-127dd6d84787" />

**6. Je surft nu naar localhost:8080 en daar krijg je normaal volgend scherm te zien:**
<img width="1809" height="918" alt="image" src="https://github.com/user-attachments/assets/7635d3ac-eba5-49aa-8790-eeb6a01c33f2" />

**7. Bij stap 4 vul je volgende gegevens in en bij wachtwoord schrijf je ook drupal**
<img width="1623" height="967" alt="Schermafbeelding 2026-05-10 141856" src="https://github.com/user-attachments/assets/082aace3-cf75-46d9-b013-861614f13ce9" />

**8. Bij stap 7 vul je nog enkele gegevens in en daarna kan je beginnen met je eigen website!**
<img width="1915" height="968" alt="image" src="https://github.com/user-attachments/assets/5de687c7-942f-442b-ba29-94186e10cf0a" />



CV
Eindresultaat:
<img width="979" height="908" alt="image" src="https://github.com/user-attachments/assets/2f948ff6-e062-4b5a-bb2c-cb30f9ec6d6b" />
