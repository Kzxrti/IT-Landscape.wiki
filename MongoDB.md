## Inleiding
***
### Wat is MongoDB?

MongoDB is een NoSQL (not only SQL) databank. Specifieker is het een voorbeeld van een document databank. Een document databank is gemaakt met als doel data efficiënt op te halen, op te slaan en te beheren als documenten. Het is meestal opgeslagen in JSON formaat.

Hieronder een simpel voorbeeld van hoe zo'n JSON bestand er uit kan zien: 

<img width="515" height="299" alt="image" src="https://github.com/user-attachments/assets/073c1526-b537-4c0b-a098-d93e71285e62" />


### Voordelen NoSQL databank
1. Schaalbaarheid
   * NoSQL-databases zijn ontworpen om makkelijk te schalen over meerdere servers
1. Snellere ontwikkeling
   * Minder complexe database-ontwerpen
1. Hoge prestaties
   * Minder tabellen dus minder complexe queries
   * Sneller data lezen en schrijven
1. Flexibele datastructuur
   * Geen vast schema te definiëren zoals bij SQL
   * Data kan makkelijk veranderen

### Praktische toepassingen MongoDB
1. Webapplicaties & APIs
   * MongoDB is ideaal voor moderne webapps omdat het meestal JSON documenten gebruikt.
1. E-commerce platforms
   * Webshops hebben dynamische data
      * Winkelwagens en orders
      * Klantgegevens
1. CMS
   * Voor websites met veel content
      * Artikelen, blogs, media
      * Dynamische pagina’s

## Instructies opzetten mongoDB via Docker
***
Eerst zet je deze informatie in een bestand (kladblok) en sla je het op met als naam docker-compose.yml:

version: '3.8'

services:

  mongodb:

    image: mongo:6

    container_name: mongodb

    restart: always

    ports:

      - "27017:27017"

    environment:

      MONGO_INITDB_ROOT_USERNAME: admin

      MONGO_INITDB_ROOT_PASSWORD: secret

    volumes:

      - mongo_data:/data/db

volumes:

  mongo_data:


Daarna ga je naar de command prompt (cmd typen in zoekbalk) en navigeer je naar de map waar je dit bestand hebt opgeslagen.

Vervolgens typ je docker compose up -d en druk je op enter. Onderstaande screenshot verduidelijkt de 2 laatste stappen :

<img width="1919" height="399" alt="image" src="https://github.com/user-attachments/assets/f08f6187-5561-47f7-97c0-8825f494c28e" />

In docker zie je normaal dat de container aan het runnen is: 
<img width="1343" height="757" alt="image" src="https://github.com/user-attachments/assets/00c8764f-9cd3-4396-92a1-f968973032b3" />

Ook met het docker ps commando kan je te weten komen of de container aan het runnen is: 
<img width="1909" height="234" alt="image" src="https://github.com/user-attachments/assets/b5f305ab-d739-4c6e-a40d-0e7f7a568d36" />

Met onderstaande commando's kan je de MongoDB stoppen, starten, herstarten en verwijderen: 
<img width="742" height="292" alt="image" src="https://github.com/user-attachments/assets/4a95b3d5-d20e-475f-bae6-7144ce506ae8" />

Om het te verwijderen moet je ze eerst stoppen natuurlijk. Stoppen en verwijderen kan met één commando: docker stop mongodb && docker rm mongodb of zoals eerder uitgelegd met docker rm -f mongodb.

We gaan nu wat beheerssoftware installeren om zo onze databank te kunnen beheren.

We gaan gebruik maken van Mongo Express

Eerst overschrijf je het docker-compose.yml bestand met volgende inhoud: 

version: "3.8"

services:

  mongodb:

    image: mongo

    container_name: mongodb2

    ports:

      - "27017:27017"

  mongo-express:

    image: mongo-express

    container_name: mongo-ui2

    ports:

      - "8081:8081"

    environment:

      ME_CONFIG_MONGODB_SERVER: mongodb

      ME_CONFIG_BASICAUTH: "false"

    depends_on:

      - mongodb

Daarna keer je terug naar de command prompt en typ je weer docker-compose up -d in de map waar het bestand is opgeslagen: 
<img width="1914" height="234" alt="image" src="https://github.com/user-attachments/assets/8b1364a1-3882-4df2-af7f-dc0da8fb96cf" />

Vervolgens surf je naar http://localhost:8081

Als hij de pagina niet vindt moet je even wachten.

Om zeker te zijn dat de container draait kun je weer volgend commando invoeren:
<img width="1914" height="233" alt="image" src="https://github.com/user-attachments/assets/0d8fa604-e159-4a6b-a46f-1abe8990140c" />

Je ziet normaal volgend scherm op de website:
<img width="1919" height="912" alt="image" src="https://github.com/user-attachments/assets/a3905973-b6e6-481d-827b-cf2bed0e24ef" />





