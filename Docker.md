# Inleiding tot docker
## Korte uitleg over docker
Docker is een open-source platform dat is ontworpen om het bouwen, delen en uitvoeren van containers te vereenvoudigen. Het laat toe om applicaties en hun dependencies te isoleren in lichtgewicht, zelfstandige omgevingen, bekend als Docker-containers. Deze containers kunnen vervolgens worden uitgevoerd op vrijwel elk systeem met Docker geïnstalleerd, ongeacht de onderliggende infrastructuur.
 
## Belangrijkste concepten
### Containers
Docker-containers zijn draagbare, uitvoerbare eenheden die zijn gebaseerd op Docker-images. Elke container is geïsoleerd van andere containers en bevat alles wat nodig is om een specifieke applicatie uit te voeren, inclusief de runtime, bestanden en systeembronnen.

![image](https://github.com/kobecornelissen/project/assets/161326380/438cbfb0-f798-4a5a-87a0-3f8c7821e30b)


### Images
Docker-images vormen de basis van Docker-containers. Een Docker-image is een read-only sjabloon waarmee een Docker-container kan worden gemaakt. Images bevatten de applicatiecode, runtime, bibliotheken, afhankelijkheden en andere configuratiebestanden die nodig zijn om een specifieke applicatie uit te voeren.

![image](https://github.com/kobecornelissen/project/assets/161326380/ff7d1d17-c5ba-4042-b380-6a9f4acdfeea)

### Dockerfile
Een Dockerfile is een tekstbestand waarin de instructies staan voor het bouwen van een Docker-image. Het bevat alle stappen die nodig zijn om de omgeving te configureren, de applicatie te bouwen en de afbeelding te maken die nodig is om de applicatie uit te voeren in een container.
### Docker Hub
Docker Hub is een centrale plaats waarin gebruikers docker images kunnen delen, opslaan, downloaden, beheren,...

![image](https://github.com/kobecornelissen/project/assets/161326380/ba09b471-8137-44e2-ae8e-0b35e64bfb53)

Het maakt samenwerking eenvoudiger, versnelt ontwikkelingscycli en ondersteunt best practices in softwareontwikkeling en deployment.
# Installatie-instructies
1. Ga naar de officiële Docker-website: https://www.docker.com/products/docker-desktop.
1. Klik op de knop "Download Docker Desktop".
1. Selecteer het gewenste besturingssysteem.
1. Open het gedownloade bestand.
1. Accepteer de licentieovereenkomst en volg de instructies op het scherm om de installatie te voltooien.
1. Als alle intructies afgerond zijn kan docker desktop uitgevoerd worden.

Als er problemen zijn bij de installatie van Docker desktop: https://docs.docker.com/engine/install/
# Basiscommando's
## docker run
Dit commando laat een Docker-container maken, configureren en starten op basis van de Docker-image.

```
   docker run -d -p 80:80 docker/getting-started
```

 "-d" run de container in detached mode (op de achtergrond).

 "-p" staat voor poort.

Gevolgd door de poort waarop de container moet runnen, gevolgd door de naam van de image.

![image](https://github.com/kobecornelissen/project/assets/161326380/b3b376be-ff5a-4f55-94c8-e5f993b69a5a)

## docker build
Dit commando laat een Docker-image maken op basis van wat er in een Dockerfile staat.

```
   docker build -t getting-started .
```

 "-t" Specificeert een naam en optioneel een tag voor de image.

Gevolgd door de image naam.

 "." geeft aan dat de dockerfile in de huidige directory staat
## docker ps
Dit commando geeft een overzicht van welke containers er momenteel actief zijn op het Docker-systeem en basisinformatie over deze container.

```
   docker ps
```

![image](https://github.com/kobecornelissen/project/assets/161326380/081b6150-e0df-48db-bb2e-b0480095c509)

## docker images
Dit commando wordt gebruikt om een overzicht te krijgen van alle beschikbare Docker-images op het Docker-systeem.

```
   docker images
```

## docker stop 
Dit commando wordt gebruikt om één of meerdere containers te laten stoppen met runnen. 

```
   docker stop
```

--> Commando gevolgd door id van de container.
## docker rm
Dit commando wordt gebruikt om één of meerdere containers te verwijderen.

```
   docker rm
```

--> Commando gevolgd door id van de container.
# Dockerfile

## Introductie
Een Dockerfile is een simpel tekstscript met instructies die gevolgd moeten worden om de container te kunnen opstarten. Zo kunnen ontwikkelaars makkelijk de configuratie van een Dockerfile definiëren. Elke regel in een Dockerfile vertegenwoordigt een instructie voor Docker om een bepaalde actie uit te voeren tijdens het bouwen van het containerimage. enkele voorbeelden zijn het kopiëren van bestanden naar de container, het installeren van softwarepakketten, het instellen van omgevingsvariabelen, het specificeren van de werkmap en de poorten definiëren.

## Voorbeeld
Als voorbeeld gebruiken we de Dockerfile van de Docker 101 tutorial.

```
   FROM node:18-alpine
   WORKDIR /app
   COPY . .
   RUN yarn install --production
   CMD ["node", "src/index.js"]`
```

"FROM" De basis image die gebruikt wordt voor de dockerimage.

"node:18-alpine" Officiële Node.js image.

"WORKDIR" De directory waar in gewerkt word. Als de directory niet bestaat, wordt deze aangemaakt.

"COPY . ." Dit kopieert alle nodige bestanden en mappen van je lokale directory naar de werkdirectory. 

"RUN" Dit voert een shell commando uit binnen de container.

"yarn install" Yarn is een pakketbeheerder voor Node.js.

"-- production" Zorgt dat alleen de afhankelijkheden voor productie worden geïnstalleerd.

"CMD" Het commando dat automatisch uitgevoerd wordt wanneer de container word gestart.

![image](https://github.com/kobecornelissen/project/assets/161326380/a0363332-d954-426b-b5a1-13d30386a0bf)


# Docker Compose

## Introductie 
Docker Copmose is een tool waarmee je eenvoudig multi-container Docker-applicaties kunt definiëren en beheren. Dit gebeurt door middel van een YAML-configuratiebestand. Met Docker Compose kun je de verschillende services, netwerkinstellingen, volumes en andere configuratie-opties van je applicatie specificeren, waardoor het gemakkelijker wordt om complexe applicatiestacks te bouwen en te implementeren. 

Docker Compose is ook sterk voor lokale ontwikkeling. het maakt het gemakkelijk om je applicatie lokaal te ontwikkelen en te testen door alle benodigde services in containers uit te voeren.

## Anatomie van Docker Compose
Dankzij Docker Compose kunnen we meerdere containers combineren tot 1 stack. Dit doen we op basis van een docker-compose configuratie. Elke container in onze stack is een service. 

### Services 
Een service in Docker Compose vertegenwoordigt een container die een specifieke taak uitvoert als onderdeel van je applicatie. Dit kan bijvoorbeeld een webserver, een database of een cache-service zijn.

### Docker Compose-bestand (docker-compose.yml)
Het Docker Compose-bestand is een YAML-configuratiebestand waarin je de services, netwerkinstellingen, volumes en andere configuratie-opties van je applicatie definieert. Dit bestand vormt de basis van je Docker Compose-project.

## Voorbeeld
![image](https://github.com/kobecornelissen/project/assets/161326380/d2c5cafe-8b00-4644-a8e5-36417f00698f)
