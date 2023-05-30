# Koneet

Asensin Windows Server 22:n, Ubuntun ja Windows 10:n.
Serveriin asensin Active Directory Domain Service:n. Tein uuden metsän. Domain nimeksi tuli **Kiinteisto.intra** ja tein siitä Domain controllerin.

Ubuntuun latasin Dockerin johon tuli myös portainer. Sitten latasin WebODM:n. Liitin ubuntun Domainiin

Lisäsin SQL serverin ja työaseman Domainiin.
Seuraavaksi oli SQL Server asennus mentiin perus asetuksilla lisättiin muutama käyttäjä.
slq studio management
Postgresql palomuuri
```sudo ufw allow 5432```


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



