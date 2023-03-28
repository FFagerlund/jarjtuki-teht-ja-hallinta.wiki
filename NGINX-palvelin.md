
Web-palveluita ja niiden kuormituksen tasausta varten järjestelmään lisättiin NGINX-palvelin. Se toimii sekä web-palvelimena että välityspalvelimena (reverse proxy) kahteen muuhun www-palvelimeen.


![](https://github.com/TiViOpetus/Jtuki/raw/main/docs/pictures/Nginx4.png)

Organisaation ulkopuolelle näkyväksi web-palvelimeksi määritellään NGINX-palvelin. Palomuurisäännöt mahdollistavat liikenteen ainoastaan www.sysmaintenance.intra-koneen http ja https portteihin. Palvelimelle voidaan sijoittaa yksinkertaisia staattisia www-sivuja. Dynaamiset, esim. tietokantaa käyttävät www-sivut, on sijoitettu kahdelle identtiselle palvelimelle (www1.sysmaintenance.intra ja www2.sysmaintenance.intra) NGINX-palvelin jakaa liikenteen tasan näiden kahden palvelimen välillä, jolloin kumpikaan dynaamisista www-palvelimista ei tukehdu internetistä tuleviin sivupyyntöihin. Suoraa liikennettä internetistä näihin kahteen palvelimeen ei sallita. Tässä ratkaisussa NGINX-palvelin toimii ns. reverse proxy -palvelimena. www.sysmaintenance.intra toimii välityspalvelimena myös Tomcat-palvelimeen (www3.sysmaintenance.intra), jossa ajetaan Geoserver-palvelua Java-servletin avulla.

## Palvelimen asetuksista

Palvelimen asetusten osalta tärkein tiedosto on nginx.conf. Se määrittelee palvelimen käyttämät hakemistot ja tiedostotyypit sekä käytössä olevat osoitteet ja porttinumerot. Tiedostossa on joukko määreitä (directive), joilla palvelimen toimintaa ohjataan. Seuraavassa taulukossa tärkeimmät määreet:

| Määre | Käyttötarkoitus  |
|--|--|
|include|kirjaston tai tiedoston lataus osaksi konfiguraatiota, esim. include mime.types lataa määrityksen erilaisista tunnistettavista tiedostotyypeistä|
|listen|kuuntelevan portin määritys, esim. ```listen 80```|
|root|hakemisto, joka toimii sivuston juurihakemistona, esim. ```root /var/sysmaintenance``` määrittelee hakemiston, jonka alle sivut on tallennettu|
|location|url-määritys, esim. ```location /services``` määrittelee, mihin hakemistoon http-kysely ohjataan. Staattisessa palvelimessa tämä yleensä yhdistetään root-hakemistoon.|
|alias|ohjaus toiseen hakemistoon location määrityksen yhteydessä|
|try_files|määritys, minkä nimisiä tiedostoja voidaan käyttää url:n lataamiseen|
|upstream|välityspalvelinlohko, jonka sisään määritellään taustapalvelimet (backend servers)|
|proxy_pass|uudelleenohjauskomento välityspalvelinlohkoon|

Seuraavassa esimerkissä on määritelty taustajärjestelmiksi kaksi palvelinta joiden geo-hakemistosta löytyvät Rasekon 3D-karttatiedot:

```
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;

events {
	worker_connections 768;
}

http {
	sendfile on;
	tcp_nopush on;
	types_hash_max_size 2048;
	include /etc/nginx/mime.types;
	default_type application/octet-stream;

	# SSL Settings
	ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
	ssl_prefer_server_ciphers on;
        
        # Log settings
	access_log /var/log/nginx/access.log;
	error_log /var/log/nginx/error.log;

	gzip on;
	include /etc/nginx/conf.d/*.conf;
	
	# Backend server definitions
	upstream backendserver {
		server 192.168.192.65:8080;
		server 192.168.192.70:8080;
	}

	# Server definitions
	server {
		listen 80;
		root /var/www/sysmaintenance;
	
		# Redirect to backend servers from /geo
		location /map {
			proxy_pass http://backendserver/geo;
		}
                
                # Redirect to Tomcat's Geoserver app
                location /geo {
                        proxy_pass http://192.168.192.75:8080/geoserver;
                }
	}
}
```
## Taustapalvelimet

Kuormituksen tasausta varten luotiin 2 kpl Apache 2 -webpalvelimia. Ensimmäisessä palvelimessa käyttöjärjestelmänä on Debian 11 ja toisessa Linux Mint 21 Vanessa. Apache 2 -palvelinten konfiguraatiotiedostojen ja www root -hakemistojen polut ilmenevät seuraavasta taulukosta: