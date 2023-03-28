# NGINX-palvelin
Web-palveluita ja niiden kuormituksen tasausta varten järjestelmään lisättiin NGINX-palvelin. Se toimii sekä web-palvelimena että välityspalvelimena (reverse proxy) kahteen muuhun www-palvelimeen. Fyysiset yhteydet on merkitty mustalla, loogiset yhteydet on merkkitty punaisella.

![https://github.com/TeroTuominen/Jtuki/blob/main/docs/pictures/Nginx3.png](https://github.com/TeroTuominen/Jtuki/blob/main/docs/pictures/Nginx3.png)

Organisaation ulkopuolelle näkyväksi web-palvelimeksi määritellään NGINX-palvelin. Palomuurisäännöt mahdollistavat liikenteen koneen **http** ja *https* portteihin. Palvelimelle voidaan sijoittaa yksinkertaisia staattisia www-sivuja. Dynaamiset, esim. tietokantaa käyttävät www-sivut on sijoitettu kahdelle identtiselle palvelimelle.NGINX-palvelin jakaa liikenteen tasan näiden kahden palvelimen välillä, jolloin kumpikaan dynaamisista www-palvelimista ei tukehdu internetistä tuleviin sivupyyntöihin. Suoraa liikennettä internetistä näihin kahteen palvelimeen ei sallita. Tässä ratkaisussa NGINX-palvelin toimii ns. reverse proxy -palvelimena.

Palvelimen asetuksista

Palvelimen asetusten osalta tärkein tiedosto on nginx.conf, joka löytyy polusta /etc/nginx. Se määrittelee palvelimen käyttämät hakemistot ja tiedostotyypit sekä käytössä olevat osoitteet ja porttinumerot. Tiedostossa on joukko määreitä (directive), joilla palvelimen toimintaa ohjataan. Seuraavassa taulukossa on tärkeimmät määritteet:

Määre
include kirjaston tai tiedoston lataus osaksi konfiguraatiota, esim. include mime.types lataa määrityksen erilaisista tunnistettavista tiedostotyypeistä
listen kuuntelevan portin määritys. esim listen 80
root hakemisto, joka toimii sivuston juurihakemistona, esim root /var/sysmaintenance määritteelee hakemiston jonka alle sivut on tallennettu
location url-määritys, esim location /service määrittelee mihin hakemistoon http-kysely ohjataan. Staattisessa palvelimessa tämä yleensä yhdistetään root-hakemistoon

alias ohjaus toiseen hakemistoon location määrityksen yhdeydessä
try_files määritys, minkä nimisiä tiedostoja voidaan käyttää url:n lataamiseen
upstream välityspalvelu



## Taustapalvelimet
Kuormituksen tasausta varten luotiin 2 kpl Apache 2 -webpalvelimia. Ensimmäisessä palvelimessa käyttöjärjestelmänä on Debian 11 ja toisessa Linux Mint 21 Vanessa. Apache 2 -palvelinten konfiguraatiotiedostojen ja www root -hakemistojen polut ilmenenävät seuraavasta taulukosta:

| Palvelin | Hakemisto/tiedosto | Polku |
|---|---|---|
ww1 | www root | var/www/html
ww1 | geo-hakemisto | var/www/html/geo
ww1 | apache2.conf | /etc/apache2/apache2.conf
ww1 | port.conf | /etc/apache2/port.conf
ww2 | www root | var/www/html
ww2 | geo-hakemisto | var/www/html/geo
ww2 | apache2.conf | /etc/apache2/apache2.conf
ww2 | port.conf | /etc/apache2/port.conf

Molemmat palvelimet käyttävät http-porttina 8080-porttia. Salatun liikenteen (443) portit on otettu pois käytöstä, koska taustapalvelun liikenteen salaaminen lisää latausviivettä. Tarvittaessa NGINX-palvelimella voi asentaa varmenteen ja ottaa salauksen käyttöön. Sivustojen ylläpitäjää varten koneisiin Webmin-sovellus, joka kuuntelee TCP-porttia 10000.

Linux Mint 21-versio

```
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;

events {
	worker_connections 768;
	# multi_accept on;
}

http {

	##
	# Basic Settings
	##

	sendfile on;
	tcp_nopush on;
	types_hash_max_size 2048;
	# server_tokens off;

	# server_names_hash_bucket_size 64;
	# server_name_in_redirect off;

	include /etc/nginx/mime.types;
	default_type application/octet-stream;

	##
	# SSL Settings
	##

	ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
	ssl_prefer_server_ciphers on;

	##
	# Logging Settings
	##

	access_log /var/log/nginx/access.log;
	error_log /var/log/nginx/error.log;

	##
	# Gzip Settings
	##

	gzip on;

	# gzip_vary on;
	# gzip_proxied any;
	# gzip_comp_level 6;
	# gzip_buffers 16 8k;
	# gzip_http_version 1.1;
	# gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

	##
	# Virtual Host Configs
	##

	include /etc/nginx/conf.d/*.conf;
	#include /etc/nginx/sites-enabled/*;

       # Backend server definitions

        upstream backendserver {
                server www1.sysmaintenance.intra:8080;
                server www2.sysmaintenance.intra:8080;
        }

        # Server definitions
        server {        
        listen 80;
        root /var/www/sysmaintenance;

                # Redirect to backend servers
                location /map {
                        proxy_pass http://backendserver/geo;
                }       

                location /geo {
                        proxy_pass http://192.168.192.75:8080/geoserver;
                }
                location /notes {
                        proxy_pass http://192.168.192.70:9000;
                }
        }
}
```

Sivustojen ylläpitoa varten koneisiin asennettiin Webmin-sovellus. Linux Mint 21 -versio vaatii paketin asentamisen lataamalla asennustiedoston erikseen.

Latauksen jälkeen se asennetaan komennolla sudo apt-get install ./webmin_2.013_all.deb

Debian koneeseen webmin asennetaan seuraavasti

```
apt-get install curl

curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh

sh setup-repos.sh

apt-get install webmin
```

### Tomcat
Java-pohjaisia web-sovelluksia varten järjestelmään kuuluu **Tomcat**-palvelin. Se asennetaan seuraavan ohjeen mukaisesti [https://itslinuxfoss.com/how-to-install-tomcat-nine-on-debian-eleven/](https://itslinuxfoss.com/how-to-install-tomcat-nine-on-debian-eleven/)
```
#sudo ufw allow 8080 (Jos palomuuri käytössä tehdään palomuuriin reikä Tomcatille.)
sudo apt update
sudo apt upgrade -y
sudo apt install default-jdk
sudo apt install tomcat9 -y
sudo groupadd tomcat9
sudo useradd -s /bin/false -g tomcat9 -d /etc/tomcat9 tomcat9
sudo systemctl start tomcat9
sudo systemctl status tomcat9
```
sudo nano /etc/tomcat9/tomcat-users.xml
Tomcat-pääkäyttöä varten on tehty seuraava lisäys 'tomcat.users.xml'-tiedostoon:
```

<role rolename="admin"/>
<role rolename="admin-gui"/>
<role rolename="manager"/>
<role rolename="manager-gui"/>

<user username="terot" password="Q2werty" roles="admin,admin-gui,manager,manager-gui"/>

```

sudo systemctl restart tomcat9 

sudo apt install tomcat9-admin

Tomcatin päälle asennettiin geoserver. Geoserver versio 2.21.4 ladattiin Geoserverin virallisilta sivuilta war.zip-muodossa. [https://geoserver.org/release/maintain/](https://geoserver.org/release/maintain/)

Paketti tulee purkaa oikeaan hakemistoon joka on /var/lib/tomcat9/webapps

Käytössä olevassa Debian 11 versiossa ei ole unzippiä, se haetaan komennolla:
```
sudo apt install unzip
```

```
sudo unzip geoserver-2.21.4-war.zip -d /var/lib/tomcat9/webapps
```

Tiedoston purkamisen jälkeen Tomcat-palvelu käynnistetään uudelleen: sudo systemctl restart tomcat9

Geoserver vastaa osoitteesta 192.168.192.75:8080/geoserver tai palvelimen paikallisesta osoitteesta localhost:8080/geoserver. Geoserverin pääkäyttötunnus on admin ja sen salasanaksi on muutettu Q2werty

