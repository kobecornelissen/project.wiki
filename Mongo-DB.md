# Inleiding

## wat is Mongo
Mongo db is een document databank die word gebruikt om gegevens op te slaan en te beheren. Mongo DB heeft het meeste voordelen wanneer het gebruikt bij toepassingen die veel gegevens en hoge snelheid vereisen. Het is schaalbaar dus je kan het gemakkelijk uitbreiden over meerdere servers als je meer opslagruimte of snelheid nodig hebt.

## document databank
Documentdatabanken zijn van het type NoSQL-databank. Ze zijn ontworpen om data efficiënt op te slaan, op te halen en te beheren als documenten. De data in een document databank wordt niet opgeslagen in een schema met rijen en kolommen zoals bij sql. Deze documenten zijn in de meeste gevallen opgemaakt in JSON formaat, een lichtgewicht data-uitwisselingsformaat dat gemakkelijk leesbaar is voor mensen en eenvoudig te verwerken en te genereren door machines. Hierdoor zijn de databanken zeer makkelijk en schaalbaar. Omdat er geen relatie en structuur is tussen data wordt data vaak gedupliceerd. Dit heet Denormalization. 

# Installatie
1. zorg dat Docker desktop en docker compose geïnstalleerd zijn op je pc.
2. maak een nieuwe directory voor je project:

```
mkdir mongodb-docker
cd mongodb-docker
```


3. maak een docker-compose.yml bestand
je kan best een tekst editor gebruiken, ik gebruik visual studio code: 

![image](https://github.com/kobecornelissen/project/assets/161326380/beb43b1e-e39c-43ad-a744-8adb546fd653)

zet deze code in het bestand:
```
version: '3.8'

services:
  mongodb:
    image: mongo:latest
    container_name: mongodb
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: example

volumes:
  mongo-data:
```
version: De versie van Docker Compose.

services: Definieert de diensten die Docker Compose moet beheren.

mongodb:

image: De officiële MongoDB Docker image.

container_name: De naam van de container.

ports: Verbindt poort 27017 van de container met poort 27017 van de host.

volumes: Maakt een named volume aan voor het persistent opslaan van data.

environment: Stelt omgevingsvariabelen in voor de MongoDB-container, zoals de rootgebruikersnaam en wachtwoord.


4. start de mongo DB container
```
docker-compose up -d
```
controleer eventueel of de container draait: 
```
docker ps
```

![image](https://github.com/kobecornelissen/project/assets/161326380/85960183-3582-4ec4-a18f-bba91c014718)



5. Je kan vanaf nu verbinding maken met de mongo db. Je kan gebruik maken van een Mongo DB client of vanuit een andere container werken. Als je dezelfde configuratie als mij gebruikt is het standaard adres: mongodb://root:example@localhost:27017

Ik heb de mongo db shell gebruikt met volgend commando:
```
docker exec -it mongodb mongo -u root -p example
```

docker exec: Voert een commando uit in een draaiende container.

-it: Maakt de verbinding interactief.

mongodb: De naam van de MongoDB-container (zoals gedefinieerd in docker-compose.yml).

mongo: Het commando om de mongo shell te starten.

-u root: Geeft de gebruikersnaam op.

-p example: Geeft het wachtwoord op.

[download mongo db shell](https://www.mongodb.com/try/download/shell)

![Schermafbeelding 2024-06-06 151645](https://github.com/kobecornelissen/project/assets/161326380/6a815f38-7470-4573-ac4d-d33237c8760e)



6. Stop de mongodb container


```
docker-compose down
```


# Beheer

* alle databases weergeven:

```
show dbs
```

* veranderen van database

```
use Mongodatabase
```

* Een collectie aanmaken

```
db.createCollection("MongoCollection")
```

* Collecties in een database weergeven

```
show collections
```

* Een collectie verwijderen

```
db.MongoCollection.drop()
```

* documenten in een collectie weergeven

```
db.MongoCollection.find()
```

* Een nieuw document toevoegen 

```
db.MongoCollection.insert({name: "Kobe Cornelissen", age: 26})
```

* Een document bijwerken

```
db.MongoCollection.update({name: "Kobe Cornelissen"}, {$set: {age: 27}})
```

* Een document verwijderen

```
db.MongoCollection.remove({name: "Kobe Cornelissen"})
```
