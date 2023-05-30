WebODM -> Qgis -> MSSQL


skripri AD -> SQL


## Network Protocol 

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

## Palomuuri asetukset
MsSQL
Inbound rule 1433
Outbound rule 1433
1433


# Koneet

Asensin Windows Server 22:n, Ubuntun ja Windows 10:n.
Serveriin asensin Active Directory Domain Service:n. Tein uuden metsän. Domain nimeksi tuli **Kiinteisto.intra** ja tein siitä Domain controllerin.

Ubuntuun latasin Dockerin johon tuli myös portainer. Sitten latasin WebODM:n. Liitin ubuntun Domainiin

Lisäsin SQL serverin ja työaseman Domainiin.
Seuraavaksi oli SQL Server asennus mentiin perus asetuksilla lisättiin muutama käyttäjä.
Palomuurit win10 alas
slq studio management
Postgresql palomuuri
```sudo ufw allow 5432```

## IP
Server22 **192.168.231.50**

Ubuntu **192.168.231.60**

Ubuntu 2 **192.168.231.70**

SQL server **192.168.231.80**

Win10 Workstation **192.168.231.90**


## skripti AD käyttäjien lisäämiseen 

```
$csvPath = "C:\Users\peruna\Desktop\Book1.csv"
$users = Import-Csv $csvPath

foreach ($user in $users) {
    $givenName = $user.Givenname
    $surname = $user.Surname
    $name = $user.Name
    $samAccountName = $user."SamAccount name"
    $userPrincipalName = $user."User Principal name"

    $password = "Q2werty" 

    $securePassword = ConvertTo-SecureString -String $password -AsPlainText -Force

    New-ADUser -GivenName $givenName -Surname $surname -Name $name -SamAccountName $samAccountName `
        -UserPrincipalName $userPrincipalName -AccountPassword $securePassword -Enabled $true `
        -ChangePasswordAtLogon $true -PassThru
}
```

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
Tästä tiedostosta piti mettä lisäämään **rdns = false** default_realm kohdan alapuolelle 
```
nano /etc/krb5.conf
```




Liitytään AD:seen
```
realm join SRV.WORLD
```

## Ubuntun sovellusket

Docker jossa Portainer 
WebODM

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

# AD Skriptit
Csv:stä Active directoryyn 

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



