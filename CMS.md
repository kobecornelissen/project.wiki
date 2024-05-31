# CMS
## inleiding 
### korte uitleg over welk CMS je gekozen hebt, en waarom.
Ik heb informatie opgezocht over de 3 populairste Content Management Systemen:
* Drupal
  * Flexibiliteit en Kracht: Drupal is zeer flexibel en kan complexe sites beheren.
  * Geavanceerde Gebruikersrechten: Biedt krachtige gebruikers- en toegangsbeheer.   
  * Modules: Er zijn veel modules beschikbaar om de functionaliteit uit te breiden.
> Voor Geavanceerde Gebruikers en Complexe Sites
* Wordpress
  * Gebruiksvriendelijk: WordPress is bekend om zijn gebruiksvriendelijke interface en grote gemeenschap.
  * Extensies en Thema's: Er zijn duizenden plugins en thema's beschikbaar.  
  * Documentatie en Ondersteuning: Uitgebreide documentatie en een actieve community.
> Voor Beginners en Snelle Implementatie
* Joomla
  * Gebruikersbeheer: Sterk gebruikersbeheer en toegangscontrole.
  * Extensies: Veel extensies en thema's beschikbaar.
  * Gebruiksvriendelijk: Minder complex dan Drupal, maar krachtiger dan WordPress.
> Gebalanceerde Optie: Middenweg tussen gebruiksvriendelijkheid en flexibiliteit.

Omdat ik nog niet veel ervaring heb met het opzetten van een cms heb ik gekozen voor Wordpress. Ze bieden een gebruiksvriendelijke interface, uitgebreide gemeenschapsondersteuning en aanpasbaarheid met plugins en themes.

### Belangrijkste concepten van jouw CMS, zoals editors, achterliggende programmeertaal, populaire websites die het CMS gebruiken.
## opstart-instructies
### Stapsgewijze instructies voor het opstarten van jouw gekozen CMS via Docker.
1. Maak een projectdirectory aan:
```
mkdir my-wordpress-site
cd my-wordpress-site
```
2. Maak een docker-compose.yml bestand en voeg de volgende inhoud toe:
```
version: '3.1'

services:

  wordpress:
    image: wordpress
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
    volumes:
      - wordpress:/var/www/html

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
    volumes:
      - db:/var/lib/mysql

volumes:
  wordpress:
  db:
```
3. Gebruik Docker Compose om de WordPress en MySQL containers te starten:
```
docker-compose up -d

```
4.  Ga naar [http://localhost:8080](http://localhost:8080) in je webbrowser. Kies een taal en voer de nodige gegevens in.

![taalKiezen](https://github.com/kobecornelissen/project/assets/161326380/f2f243b2-2ff3-4b09-a6ab-ea046164302e)![nodigeGegevens](https://github.com/kobecornelissen/project/assets/161326380/b6edc4b0-48bc-48dc-ba60-db8aa0e95aa9)

### Verwijzing naar bronnen waar je hulp kan vinden als ze problemen ondervinden bij het opstartproces.
#### Officiële WordPress Documentatie
* [WordPress Codex](https://codex.wordpress.org/): Dit is de officiële documentatiesite van WordPress met uitgebreide handleidingen en tutorials.
* [WordPress.org Support Forums](https://wordpress.org/support/forums/): Hier kun je vragen stellen en door eerdere threads bladeren om oplossingen voor veelvoorkomende problemen te vinden.
#### Youtube tutorials
* [WPBeginner](https://www.youtube.com/@wpbeginner)
* [WPCrafter](https://www.youtube.com/@WPCrafter)
#### Sociale media
* [Reddit](https://www.reddit.com/r/Wordpress/?rdt=51597)
* Facebook: [Advanced WordPress](https://www.facebook.com/groups/advancedwp/) en [WordPress Help and Share](https://www.facebook.com/groups/wp.help.support/)
## mijn cv pagina
### Beschrijf welke stappen je ondernomen hebt om jouw cv pagina te maken.
1. Ga naar [http://localhost:8080/wp-admin](http://localhost:8080/wp-admin) in je webbrowser en log in op het WordPress-dashboard.
2. Kies en installeer een thema:

     Ga in het menu links naar "weergave" > "thema" > "nieuw thema toevoegen".

     Ik heb een cv thema gezocht in de zoekbalk. Ik koos voor "Personal CV Resume"

![kiesThema](https://github.com/kobecornelissen/project/assets/161326380/22c9b936-5948-4ba3-a9f0-5ee9a494d747)

3. Installeer en activeer plugins:

     Ga in het menu links naar "plugins" > "nieuwe plugin toevoegen".

     Het thema dat ik koos raad mij enkele plugins te installeren: contact form 7, Elementor Page Builder en One Click Import. 

     Er komt een pop-up waarin ik de aangeraden plugins makkelijk kan installeren en activeren. Je kan er nog andere zoeken met de zoekbalk.

![plugin](https://github.com/kobecornelissen/project/assets/161326380/59ca0b84-83b2-4323-8b40-a89af53be1f4)

4. Nieuwe Pagina maken

     Ga in het menu links naar "pagina" > "nieuw pagina toevoegen".

     Geef de titel in van je pagina. Klik op bewerken met elementor om de pagina te bewerken.

     Ik heb een nieuwe pagina gemaakt met als titel Kobe Cornelissen CV.

![image](https://github.com/kobecornelissen/project/assets/161326380/61984a5d-5c5e-478b-b21c-d80d8dd863ea)

![elementor](https://github.com/kobecornelissen/project/assets/161326380/6c7dec26-e671-4db0-8c46-325a0861173b)

5. foto toevoegen

     Klik op het plusje om een nieuwe container te maken, kies een lay-out en structuur. 

     Sleep uit het menu links een afbeelding element naar de container. 

     klik op het afbeelding element op de pagina, links in het menu kan er een afbeelding gekozen en geüpload worden. 

     Ik heb een container toegevoegd, flexbox en kolomrichting gekozen en een afbeelding van mezelf gekozen en geüpload.

![afbeelding](https://github.com/kobecornelissen/project/assets/161326380/a49a96a2-c699-4826-919b-23e6d337bc2c)


6. tekst toevoegen

     Klik op het plusje om een nieuwe container te maken, kies een lay-out en structuur.

     Sleep uit het menu links een koptekst en teksteditor element naar de container.

     Klik op het koptekst of teksteditor element op de pagina, links in het menu kan de tekst aangepast worden.

     Ik heb een container toegevoegd, flexbox en kolomrichting gekozen en ik heb de koptekst "intro" genoemd en mijn intro geschreven in het teksteditor element. 

![intro](https://github.com/kobecornelissen/project/assets/161326380/518ea18d-9df3-48b4-bbe0-5918f6405e8d) ![image](https://github.com/kobecornelissen/project/assets/161326380/b0c55d13-52e6-4b60-84e8-d58acc87255e)


7. Lijst toevoegen

     Klik op het plusje om een nieuwe container te maken, kies een lay-out en structuur.

     Sleep uit het menu links een koptekst en teksteditor element naar de container.

     Klik op het koptekst of teksteditor element op de pagina, links in het menu kan de tekst aangepast worden en een lijst gemaakt worden.

     Ik heb een container toegevoegd, flexbox en kolomrichting gekozen. Ik heb de koptekst "Werkervaring" genoemd en in het teksteditor element heb ik een ongenummerde lijst gemaakt en mijn werkervaring ingevuld. 

![image](https://github.com/kobecornelissen/project/assets/161326380/f528cd86-25f5-4a1d-a2c0-3aa96775e6ad)

8. 2 lijsten naast elkaar zetten

     Klik op het plusje om een nieuwe container te maken, kies raster als lay-out en 2 kolommen als structuur.

     Sleep uit het menu links een koptekst en teksteditor element naar elke kolom van de container.

     Klik op het koptekst of teksteditor element op de pagina, links in het menu kan de tekst aangepast worden.

     Ik heb een container toegevoegd, raster met 2 kolommen en een koptekst en teksteditor element naar elke kolom gesleept.

     Ik heb in beide teksteditor elementen een ongenummerde lijst gemaakt met contact en opleidingen als koptekst.

![image](https://github.com/kobecornelissen/project/assets/161326380/2bccd520-c38b-4da0-80a4-8a3b3642f6b9)![image](https://github.com/kobecornelissen/project/assets/161326380/2e6d87d0-3d80-465d-b27b-ffecaba8bdff)

![image](https://github.com/kobecornelissen/project/assets/161326380/00098df9-0c28-4db5-84c7-17c86894846c)

9. styling

     Klik op het element dat gestyled moet worden. selecteer in het menu links "style". Hier kan het lettertype, tekstkleur, grootte, etc. aangepast worden

     Ik heb de kopteksten rood gemaakt, de gewone teksten zwart en het lettertype verandert naar "orienta".

![image](https://github.com/kobecornelissen/project/assets/161326380/826691e8-5bae-40ce-a7c1-6b17b0ed7328)
![image](https://github.com/kobecornelissen/project/assets/161326380/7ede4f52-5ca8-4b44-9d64-1c12d131c9b7)

     
### Eindresultaat

![image](https://github.com/kobecornelissen/project/assets/161326380/b1ee052d-e1cf-41ba-a60c-482beb285763)
![image](https://github.com/kobecornelissen/project/assets/161326380/8e57b541-0881-42e2-84f5-f7e6d86aaae0)
