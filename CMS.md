# Inleiding tot mijn gekozen CMS:
![Wordpress](https://i0.wp.com/wordpressfoundation.org/content/uploads/2022/02/WordPress-logotype-wmark.png)<br>
Ik heb voor WordPress gekozen omdat het makkelijk te gebruiken is en er een online veel hulp te vinden is, doordat dit wereldwijd het meest gebruikte CMS is.
<br>
Het is een gebruiksvriendelijke CMS met een groot catalogus voor thema's en eveneens plugins om elementen te implementeren (_zoals een form, inlogmogelijkheid etc._).
# Opstart-instructies:
## Aanmaken docker-compose.yml bestand
1.	Maak een mapje aan waar het project in zal worden opgeslagen
2.	Maak een docker-compose.yml bestand aan
[Meer info](https://hub.docker.com/_/wordpress )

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
## Container runnen
Vanuit de rootfolder van dit project (_waar de docker-compose.yml bestand staat_), moet je in het opdrachtprompt de commando `docker-compose up -d` uitvoeren.
* `docker-compose up` zorgt er voor dat alle services in het docker-compose.yml bestand worden opgestart.
* `-d` zorgt er voor dat de commando word uitgevoert in "detached mode", wat wilt zeggen dat hij dit in de achtergrond doet.
![image](https://github.com/r0998798/IT-Landscape/assets/159929811/671ad1b5-479f-41aa-876d-3bca6e3ca1ac)


## Wordpress website openen
Om de website te openen, moet je de localhost openen via de poort die werd toegewezen in de docker-compose.yml bestand, in dit voorbeeld maken we gebruik van 8080. Dit schrijven we dan als <a href="http://localhost:8080" target="_blank">localhost:8080</a>
![image](https://github.com/r0998798/IT-Landscape/assets/159929811/fe1c563d-1855-447e-81dd-aa1a306d858c)
# Jouw cv pagina:
## Admin dashboard
Via <a href="http://localhost:8080" target="_blank">localhost:8080</a> log je in met de vooraf ingestelde inloggegevens.
![image](https://github.com/r0998798/IT-Landscape/assets/159929811/48ed42c6-1fd4-4e4a-86ed-b8c7ecff7ab4)
## Het kiezen van het thema
Via het dashboard item "Appearance" kan je het thema selecteren voor de website. Ik heb in deze instantie een nieuw thema gedownload genaam "Vadan".<br>
![image](https://github.com/r0998798/IT-Landscape/assets/159929811/0edefe90-0c72-4b36-920a-7225489aee19)
## Het aanpassen van de website:
Nu dat je bent ingelogd, kan je via <a href="http://localhost:8080" target="_blank">localhost:8080</a> de website zien. Als je links vanboven klikt op "Edit website" kan je makkelijk door het klikken en slepen heel de pagina aanpassen naar jouw wensen <br>
![Screenshot 2024-06-08 185729](https://github.com/r0998798/IT-Landscape/assets/159929811/6c4ebadb-3873-4afc-b113-f0f7c6bcb877)
## Eindresultaat:
![image](https://github.com/r0998798/IT-Landscape/assets/159929811/1349a92c-1ef6-4df6-883a-a84d3cada173)


