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

![Alt-tekst](URL-naar-afbeelding)
![Alt-tekst](URL-naar-afbeelding)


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

     Ik heb een cv thema gezocht in de zoekbalk. Ik koos voor "Personal CV Resume"

3. Installeer en activeer plugins:

     Het thema dat ik koos raad mij enkele plugins te installeren: contact form 7, Elementor Page Builder en One Click Import. 

     Er komt een pop-up waarin ik de aangeraden plugins makkelijk kan installeren en activeren.

4. Nieuwe Pagina maken

     Ik heb een nieuwe pagina gemaakt met als titel Kobe Cornelissen CV.

5. foto toevoegen

     Ik heb een container toegevoegd, flexbox en kolomrichting gekozen en een afbeelding element naar de container gesleept. 

     Ik heb een afbeelding van mezelf gekozen en geupload.

6. tekst toevoegen

     Ik heb een container toegevoegd, flexbox en kolomrichting gekozen en een koptekst en teksteditor element naar de container gesleept.

     Ik heb de koptekst "intro" genoemd en mijn intro geschreven in het teksteditor element. 

7. Lijst toevoegen

     Ik heb een container toegevoegd, flexbox en kolomrichting gekozen en een koptekst en teksteditor element naar de container gesleept.

     Ik heb een lijst gemaakt voor mijn werkervaring. In het teksteditor element heb ik een ongenummerde lijst gemaakt en ingevuld. 

8. 2 lijsten naast elkaar zetten

     Ik heb een container toegevoegd, raster met 2 kolommen en een koptekst en teksteditor element naar elke kolom gesleept.

     Ik heb in de teksteditor elementen een lijst gemaakt met contact en opleidingen

### Voeg screenshots toe waarbij je de stappen aantoont.
### Voeg ook een screenshot toe met het eindresultaat.