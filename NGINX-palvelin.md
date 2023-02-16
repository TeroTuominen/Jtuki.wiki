# NGINX-palvelin
Web-palveluita ja niiden kuormituksen tasausta varten järjestelmään lisättiin NGINX-palvelin. Se toimii sekä web-palvelimena että välityspalvelimena (reverse proxy) kahteen muuhun www-palvelimeen.

![https://github.com/TeroTuominen/Jtuki/blob/main/docs/pictures/Nginx.drawio.png](https://github.com/TeroTuominen/Jtuki/blob/main/docs/pictures/Nginx.drawio.png)

Organisaation ulkopuolelle näkyväksi web-palvelimeksi määritellään NGINX-palvelin. Palomuurisäännöt mahdollistavat liikenteen koneen **http** ja *https* portteihin. Palvelimelle voidaan sijoittaa yksinkertaisia staattisia www-sivuja. Dynaamiset, esim. tietokantaa käyttävät www-sivut on sijoitettu kahdelle identtiselle palvelimelle.NGINX-palvelin jakaa liikenteen tasan näiden kahden palvelimen välillä, jolloin kumpikaan dynaamisista www-palvelimista ei tukehdu internetistä tuleviin sivupyyntöihin. Suoraa liikennettä internetistä näihin kahteen palvelimeen ei sallita.