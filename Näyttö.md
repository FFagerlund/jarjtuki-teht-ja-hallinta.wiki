# Koneet

Asensin Windows Server 22:n, Ubuntun ja Windows 10:n.
Serveriin asensin Active Directory Domain Service:n. Tein uuden metsän. Domain nimeksi tuli **Kiinteisto.intra** ja tein siitä Domain controllerin.

Ubuntuun latasin Dockerin johon tuli myös portainer. Sitten latasin WebODM:n. Liitin ubuntun Domainiin

Lisäsin SQL serverin ja työaseman Domainiin.
Seuraavaksi oli SQL Server asennus mentiin perus asetuksilla lisättiin muutama käyttäjä.
slq studio management
Postgresql palomuuri
```sudo ufw allow 5432```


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



