# Koneet

Asensin Windows Server 22:n, Ubuntun ja Windows 10:n.
Serveriin asensin Active Directory Domain Service:n. Tein uuden metsän. Domain nimeksi tuli **Kiinteisto.intra** ja tein siitä Domain controllerin.

Ubuntuun latasin Dockerin johon tuli myös portainer. Sitten latasin WebODM:n. Liitin ubuntun Domainiin

Lisäsin SQL serverin ja työaseman Domainiin.
Seuraavaksi oli SQL Server asennus mentiin perus asetuksilla lisättiin muutama käyttäjä.
slq studio management
Postgresql palomuuri
```sudo ufw allow 5432```


## IP
Server22 **192.168.231.50**

Ubuntu 1 **192.168.231.60**

Ubuntu 2 **192.168.231.70**

SQL server **192.168.231.80**

Win10 Workstation **192.168.231.90**

# Ubuntu 1
## Ubuntun Domain lisäys
Vaihda DNS serverin ip osoitteeksi

Asennetaan tarvittavat paketit:
```
apt -y install realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
```
Katsotaan löytääkö AD:n
```
realm discover SRV.WORLD
```
Tästä tiedostosta piti mennä lisäämään **rdns = false** default_realm kohdan alapuolelle 
```
nano /etc/krb5.conf
```
Liitytään AD:seen
```
realm join SRV.WORLD
```

## Docker asennus 

Päivitetään tiedot:
```
sudo apt-get update
```
Asennetaan Dockerin tarvitsemat riippuvuudet:
```
sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release
```
Lisätään Dockeriin virallinen avain:
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/dokcer-archive-keyring.gpg
```
Lisätään Dockerin apt-repositorio:
```
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
Päivitetään tiedot uudestaan:
```
sudo apt-get update
```
Asennetaan Docker-ohjelma:
```
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

## Portainer

Luodaan Docker kontti portainer sovellukselle:

```sudo docker volume create portainer_data```

```sudo docker run -d -p 9000:9000 --name portainer --restart always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce```

> Portainer on käytettävissä osoitteessa http://localhost:9000

## WebODM
 
Neljä ohjelmaa mitkä pitää ladata:

* Docker
* Git
* Python (2 or 3)
* Pip

Lataus ubuntu koneeseen

```
$ sudo apt update
$ curl -fsSL https://get.docker.com -o get-docker.sh
$ sh get-docker.sh
$ sudo apt install -y git python python-pip
```

Tarvitaan myös dockercompose skripti tarkistetaan onko se jo ladattuna

```
$ docker-compose --version
```

Pitäisi tulla tämän lainen vastaus

```
docker-compose version 1.22.0, build f46880f
```

Jos ei ole asennettu tällä komennolla saa asennettua

```
sudo pip install docker-compose
```


## Lataa ja käynnistä WebODM

```
git clone https://github.com/OpenDroneMap/WebODM
cd WebODM
./webodm.sh start --port 80
```

> avaa selain osoitteeseen: http://localhost:8000


### Hyödylliset komennot

```
# Restart WebODM (useful if things get stuck)
$ ./webodm.sh restart

# Reset the admin user's password if you forget it
$ ./webodm.sh resetadminpassword newpass

# Update everything to the latest version
$ ./webodm.sh update

# Store processing results in the specified folder instead of the default location (inside docker)
$ ./webodm.sh restart --media-dir /path/to/webodm_results

# See all options
$ ./webodm.sh --help
```
# Ubuntu 2
Postgre asennnus

```
sudo apt update

sudo apt install postgresql postgresql-contrib

sudo systemctl start postgresql.service

sudo -i -u postgres

psql

\q

exit

sudo -u postgres psql

\q

createuser --interactive

sudo -u postgres createuser --interactive

Output
Enter name of role to add: admin
Shall the new role be a superuser? (y/n) y

createdb admin

postgres createdb admin

sudo adduser admin

sudo -i -u admin

psql

sudo -u admin psql

psql -d postgres

\conninfo 
sudo apt update
sudo apt -y upgrade
sudo reboot
```
## Postgre configuration

tiedostoon muutetaan kaikki verkkokortit ja poistetaan kommenttimerkintä
```/etc/postgresql/14/main```

```
listen_addresses = '*'                  # what IP address(es) to listen on;
                                        # comma-separated list of addresses;
                                        # defaults to 'localhost'; use '*' for all
                                        # (change requires restart)
port = 5432                             # (change requires restart)
max_connections = 100                   # (change requires restart)
superuser_reserved_connections = 3      # (change requires restart)
```

```pg_hba.conf```

```
# Database administrative login by Unix domain socket
local   all             postgres                                peer

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            scram-sha-256
# IPv6 local connections:
host    all             all             ::1/128                 scram-sha-256
# Allow connections from local network (intranet VMNet 2)
host    all             all             192.168.192.0/24        scram-sha-256

# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                      
```

### Lisää PostgreSQL repositorioksi

```
sudo apt -y install gnupg2
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -


echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" |sudo tee  /etc/apt/sources.list.d/pgdg.list
```
## Asennetaan PostGIS Ubuntuun

```
sudo apt update
sudo apt install postgis postgresql-12-postgis-3

sudo -i -u postgres

-bash-4.2$ createuser postgis_test
-bash-4.2$ createdb postgis_db -O postgis_test

-bash-4.2$ psql -d postgis_db
psql (11.5 (Debian 11.5-3.pgdg100+1))
Type "help" for help.

postgis_db=# CREATE EXTENSION postgis;
CREATE EXTENSION

postgis_db=# SELECT PostGIS_version();
            postgis_version            
---------------------------------------
 3.5 USE_GEOS=1 USE_PROJ=1 USE_STATS=1
(1 row)
```

## Palomuuri asetukset
Tarkistetaan onko palomuuri päällä:
```
sudo ufw status
```

```
sudo ufw allow from 192.168.231.60 to 8000/tcp
```
```
sudo ufw allow from 192.168.231.60 to 9000/tcp
```

# SQL Porttien salliminen
Inbound rule 1433
Outbound rule 1433

 Network Protocol 

Right-click on "TCP/IP" and select "Properties."

In the "Protocol" tab, ensure that "Enabled" is set to "Yes."

In the "IP Addresses" tab, scroll down to the section for the IP address on which you want to allow connections.

In the "IPAll" section, specify the desired port number in the "TCP Port" field (e.g., 1433 for the default port).

Click "OK" to save the changes.

## ICMP

MsSQL server pingaus salliminen

ICMP-liikenteen salliminen Windowsin palomuurissa:

Avaa Windows Defenderin palomuuri.

Vasemmanpuoleisessa ruudussa valitse "Saapuvat säännöt".

Oikeanpuoleisessa ruudussa napsauta "Uusi sääntö..." luodaksesi uuden saapuvan säännön.

Uuden saapuvan säännön avustajassa valitse "Mukautettu" ja napsauta "Seuraava".

Jätä kaikki vaihtoehdot tarkistamatta "Ohjelma" -näytössä ja napsauta "Seuraava".

"Protokolla ja portit" -näytössä valitse "ICMPv4" protokollaksi. Voit valita myös "ICMPv6", jos se on sovellettavissa. Napsauta "Seuraava".

Valitse "Minkä tahansa IP-osoitteen" tai määritä IP-osoitealue, josta aiot pingata SQL-palvelinta. Napsauta "Seuraava".

"Toiminta" -näytössä valitse "Salli yhteys". Napsauta "Seuraava".

Jätä kaikki profiilit valittuna (Domain, Private, Public). Napsauta "Seuraava".

Anna säännölle nimi, esimerkiksi "Salli ICMP-ping-pyyntö". Voit lisätä myös kuvailevan tekstin halutessasi. Napsauta "Valmis".

# AD Skriptit
Csv:stä Active directoryyn 

sudo apt update
sudo apt -y upgrade
sudo reboot
```

## Lisää PostgreSQL repositorioksi


```
Import-Module ActiveDirectory
Import-Module SqlServer

$ADGroupName = "SQLGroup"
$serverInstance = "192.168.231.80"
$databaseName = "Kiinteisto"
 $roleNames = @("db_datareader", "db_datawriter", "db_executor")  
# Useampi rooli voi olla $roleNames = @("db_datareader", "db_datawriter")

$group = Get-ADGroup -Identity $ADGroupName
$groupSid = $group.SID.Value

$loginName = "KIINTEISTO\$($group.Name)"
```

AD:sta SQL:ään

```
Import-Module ActiveDirectory
Import-Module SqlServer

$ADGroupName = "SQLGroup"
$serverInstance = "192.168.231.80"
$databaseName = "Kiinteisto"
 $roleNames = @("db_datareader", "db_datawriter", "db_executor")  

$group = Get-ADGroup -Identity $ADGroupName
$groupSid = $group.SID.Value

$loginName = "KIINTEISTO\$($group.Name)"
```



