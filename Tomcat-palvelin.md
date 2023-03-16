## Java-pohjaiset web-palvelut

Apache on luonut Java-sovelluksia tukevan Tomcat web-palvelimen. Sen suosio on vähentynyt viimeaikoina, kun useat organisaatiot ovat siirtyneet Docker-sovelluksiin.

## GeoServer

Paikkatietojen jakamiseen ja karttojen katseluun käytetään usein GeoServer-palvelinta. Sen voi asentaa suoraan tai lisätä sen Tomcat-sovelluksena. Seuraavassa esimerkissä on asennusohje Tomcat 9-palvelimeen.

⚠️ Ohje on Ubuntu-asennusta varten. Java:n asennukseen liittyvät ohjeet täytyy soveltaa käyttöjärjestelmäkohtaisesti.

## Java-ympäristö

GeoServer -palvelin vaatii toimiakseen JRE-version 8 tai 11. Debian 11 -versioon se on asennettava lataamalla komentokehoitteella:```sudo apt install -y openjdk-11-jre```

käytössä oleva versio 11.0.16. version tarkistus:```java -version```
Palvelimelle luodaan oma tunnus tomcat9 sudo useradd -s /bin/false -g tomcat9 -d /etc/tomcat9

## Tomcat-palvelimen asennus

Asennus ohjeet:[itslinuxfoss](https://itslinuxfoss.com/how-to-install-tomcat-nine-on-debian-eleven/)
Palvelimelle asennetaan tomcat kehoitteella:```sudo apt install tomcat9 -y```

⚠️ Tomcat:n version pitää olla 9.x, koska uudemmissa versioissa on eri Java-moottori, joka ei tue GeoServer:n war-pakettia. Muista myös tarkistaa asennushakemiston polku! Siina ei nykyisin välttämättä ole esimerkin rakennetta.

Luodaan palvelimelle ryhmä ja käyttäjä komentokehtoitteella:```sudo groupadd tomcat9```  ```sudo useradd -s /bin/false -g tomcat9 -d /etc/tomcat9```

Tarkistetaan että asennus on onnistunut ja palvelut käynnissä: ```sudo systemctl start tomcat9```  ```sudo systemctl status tomcat9```
Asennetaan tomcat palvelimen hallinta ohjelmistot:```sudo apt install tomcat9-admin``` 
tarkista että palveluun pääsee käsiksi selaimella: ```http://localhost:8080/```

## Web-pohjaisen hallinnan asetukset

Web-hallinnan käyttäjämääritykset tehdään tiedostoon /etc/tomcat9/tomcat-users.xml. ```sudo nano/etc/tomcat9/tomcat-users.xml.```

```
<role rolename="admin"/>
<role rolename="admin-gui"/>
<role rolename="manager"/>
<role rolename="manager-gui"/>

<user username="user" password="Q2werty" roles="admin,admin-gui,manager,manager-gui"/>
```

## GeoServer palvelimen asentaminen

Geoserver on helpoin asentaa WAR-tiedostona. Se ladataan linkistä [geoserver](https://geoserver.org/release/maintain/)
Navigoidaan tiedostorakenteesta oikeaan paikkaan. cd ~ cd Downloads
Zip-tiedosto puretaan ```sudo unzip geoserver-2.22.2-war.zip *.war -d /var/lib/tomcat9/webapps```
Tiedoston purkamisen jälkeen Tomcat-palvelu käynnistetään uudelleen:```sudo systemctl restart tomcat9```

Geoserver vastaa osoitteesta 192.168.192.75:8080/geoserver tai palvelimen paikallisesta osoitteesta localhost:8080/geoserver. Geoserverin pääkäyttötunnus on admin ja sen salasanksi on muutettu Q2werty