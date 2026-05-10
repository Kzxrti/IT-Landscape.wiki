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







CV
Eindresultaat:
<img width="979" height="908" alt="image" src="https://github.com/user-attachments/assets/2f948ff6-e062-4b5a-bb2c-cb30f9ec6d6b" />
