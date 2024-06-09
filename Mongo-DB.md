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
# Beheer
## 
