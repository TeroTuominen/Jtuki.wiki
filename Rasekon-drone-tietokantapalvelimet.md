Rasekon kiinteistönhoitajatutkinnon opiskelijat tarvitsevat ilmakuvakarttapalvelun.

Toteutukseen tarvitaan:

Palvelin jossa ilmakuvatietokannat.
Palvelin jossa karttakuvat.

Dockeriin graafinen käyttöliittymä
Windows Työasema jolla otetaan kiinni dockeriin ja ilmakuvatietokantoihin.

webodm

https://www.opendronemap.org/webodm/download/
docker image webodm


Ilmakuvakanta, johon laitetaan ilmakuvat jotka otetaan Rasekon dronella. Järjestelmä tulee kiinteistöhoitajatutkinnon opiskelijoiden käyttöön.

# Palvelimet

Windows Server
* AD-palvelut

Ubuntu 1
* Docker
* Graafinen käyttöliittymä Dockeriin
* Dockerin konttiin WebODM https://docs.webodm.org/#introduction

Ubuntu 2
* PostgreSQL
* Postgis

w10
* Qgis, pgAdmin