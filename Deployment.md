Voor onze applicatie hebben wij Heroku gebruikt als Deploy omgeving. Deze is enorm gebruiksvriendelijk. Je kan namelijk je github repository koppelen aan heroku en automatisch deployen aanzetten, waardoor de site altijd online wordt geupdate.

**Heroku** heeft een standaard Node.js buildpack, maar om je applicatie optimaal te laten werken is het handig om alles in je lokale .env file, in te vullen in de reveal config vars op heroku. Als je dit geconfigureert hebt, hoef je alleen nog maar een "Procfile" aan te maken, waarin 1 command line staat: 

``` 
web: node server.js
```

Als je dit hebt gedaan ben je ready to go en kan de applicatie/site gedeployed worden!