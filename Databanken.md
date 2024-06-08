# Uitleg
<strong>Relationele DB</strong> = een database die is gestructureerd is door middle van tabellen en verbindingen tussen rows.<br>
<strong>NOSQL</strong> = niet opgebouwd zoals sql maar op een andere apparte manieren zoals de volgende modellen;
<ul>
<li>Key-Value DB = een database opgebouwd door middle van een key en een bijbehorende value.</li>
<li>In Memory DB = een database die wordt gehost op het ram geheugen, zodat deze sneller reageert dan op een ssd of hdd.</li>
<li>Document DB = een database opgebouwd door vertakkingen zoals bijvoorbeeld een genealogische boom.</li>
<li>Graph DB = een database opgebouwd door middle van punten te verbinden (zoals een net)</li>
</ul>

**Consistency**<br>

* <strong>Eventual </strong>= zorgt ervoor dat de gebruiker sneller een antworod terug krijgt van de server door het asyncroon op te vragen van gegevens.</li>
* <strong>Strong</strong> = zorgt er voor dat de gebruiker het meest recente terugkrijgt van de server. Dit wordt standard gebruikt bij SQL Server Management Studio.

<strong></strong>Normalisation </strong>vs **denormalization**<br>
_Normalisation is de database instellen om gebruik te maken van een gestructureerde database, terwijl denormalisation wordt ingesteld om zich te richten op de performance_
# Opzetten MongoDB databank
## Aanmaken docker-compose.yml bestand
Maak een mapje aan waar het project in zal worden opgeslagen
Maak een docker-compose.yml bestand aan [Meer info](https://www.mongodb.com/resources/products/compatibilities/docker)
```
# Use root/example as user/password credentials
version: '3.1'

services:

  mongo:
    image: mongo
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: example

  mongo-express:
    image: mongo-express
    restart: always
    ports:
      - 8081:8081
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: root
      ME_CONFIG_MONGODB_ADMINPASSWORD: example
      ME_CONFIG_MONGODB_URL: mongodb://root:example@mongo:27017/
      ME_CONFIG_BASICAUTH: false
```
## Container runnen
Vanuit de rootfolder van dit project (_waar de docker-compose.yml bestand staat_), moet je in het opdrachtprompt de commando `docker-compose up -d` uitvoeren.
* `docker-compose up` zorgt er voor dat alle services in het docker-compose.yml bestand worden opgestart.
* `-d` zorgt er voor dat de commando word uitgevoert in "detached mode", wat wilt zeggen dat hij dit in de achtergrond doet.
![image](https://github.com/r0998798/IT-Landscape/assets/159929811/5db53e3d-c8d0-4672-8e0a-17b9cc484a6a)
## Beheren van de MongoDB
![image](https://github.com/r0998798/IT-Landscape/assets/159929811/79526b03-b5a7-434b-a325-681d4ecef978)
Via de link in de "Port(s)" kolom kan je de Mongo Express pagina openen.
![image](https://github.com/r0998798/IT-Landscape/assets/159929811/851f9eff-9419-4fa1-a1cd-fe3f7e920a6a)
Hier zijn al 3 databases aanwezig. Voor een nieuwe database aan te maken drukken we hier op de blauwe knop "Create Database"