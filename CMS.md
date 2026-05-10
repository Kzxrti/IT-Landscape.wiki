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

# CV maken in Drupal
Eerst heb ik de inhoud van de home pagina aangepast door bij inhoud op artikel te klikken en iets toe te voegen: 
<img width="1919" height="978" alt="Schermafbeelding 2026-05-10 143843" src="https://github.com/user-attachments/assets/13a00133-9d1b-4921-b853-0ce21200c81e" />

Daarna heb ik een tweede pagina toegevoegd voor mijn CV door op eenvoudige pagina te klikken.
Hier heb ik links bij menu-instellingen de optie aangeklikt om het bij de navigatiebalk te zetten.
<img width="1918" height="968" alt="Schermafbeelding 2026-05-10 144544" src="https://github.com/user-attachments/assets/d0373965-e899-454b-baf6-e182482cd51c" />

Dan heb ik deze pagina bewerkt en volgende inhoud ingezet
<img width="1230" height="365" alt="Schermafbeelding 2026-05-10 145834" src="https://github.com/user-attachments/assets/935f2e02-411e-47c1-9774-7109f1fdb448" />

Structuur -> inhoudstypen en heb ik opleiding toegevoegt
<img width="1912" height="848" alt="Schermafbeelding 2026-05-10 155031" src="https://github.com/user-attachments/assets/4b2b74f5-2181-439b-b23a-8e8cc766c22c" />
Dan heb ik een veld school gemaakt en heb ik de body verwijdert
<img width="1919" height="962" alt="Schermafbeelding 2026-05-10 155117" src="https://github.com/user-attachments/assets/62d00fb5-b238-405b-96fe-3df9569b7846" />

Bij inhoud heb ik dan mijn opleidingen toegevoegt.
<img width="1919" height="966" alt="Schermafbeelding 2026-05-10 155446" src="https://github.com/user-attachments/assets/0d9f3a0c-b0dd-4b89-abee-7e6dbb81182c" />

Structuur -> overzichten toevoegen
Hier heb ik een blok van inhoudstype opleiding gemaakt
<img width="1919" height="966" alt="Schermafbeelding 2026-05-10 155446" src="https://github.com/user-attachments/assets/5085aa8c-4869-451b-915a-5a2da2104ac2" />

Bij velden toevoegen heb ik school toegevoegt
<img width="1919" height="914" alt="Schermafbeelding 2026-05-10 155922" src="https://github.com/user-attachments/assets/51d88606-c05a-466d-932f-79d459d35c0a" />

Structuur -> blokindeling en daar heb ik deze blok onder inhoud toegevoegt
<img width="1102" height="501" alt="Schermafbeelding 2026-05-10 160246" src="https://github.com/user-attachments/assets/36ac5833-8cb2-42da-9ef9-0fe4805342c1" />

De blok stond nu op de CV pagina
<img width="234" height="413" alt="Schermafbeelding 2026-05-10 161859" src="https://github.com/user-attachments/assets/f8937b80-3268-47fb-86bc-261ac4a5bcd6" />

Ik heb exact hetzelfde gedaan voor eigenschappen, contact en hobby's.

Dit was het eindresultaat:
<img width="1233" height="844" alt="Schermafbeelding 2026-05-10 161621" src="https://github.com/user-attachments/assets/342727a2-87db-45bf-b506-48ddcea5bc30" />






CV
Eindresultaat:
<img width="979" height="908" alt="image" src="https://github.com/user-attachments/assets/2f948ff6-e062-4b5a-bb2c-cb30f9ec6d6b" />
