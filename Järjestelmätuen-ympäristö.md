Palvelimet on toteutettu virtualisoituna VMWare-alustalle. Sen rakenne on seuraava:


![image](https://user-images.githubusercontent.com/111054156/214779346-fc14d2c3-46d5-4caf-9a62-496dee1ea566.png)

## JTAD1

Järjestelmän ensimmäinen hakemistopalvelin on nimeltään jtad1.sysmaintenance.intra ja sillä on kiinteä ip-osoite ```192.168.196.10.```

Asetus | Arvo
-- | --
Keskusmuisti | 4 GB
Ytimet | 4
Levytila | 60 GB
Verkkokortti | Host only (VMNet 2)

Käyttöjärjestelmänä on Windows Server 2022 standard.


Asetus | Arvo
-- | --
Device name | JTAD1
Processor | Intel(R) Core(TM) i5-9500 CPU @ 3.00GHz 3.00 GHz (4 processors)
Installed RAM | 4,00 GB
Device ID | 218211F6-E347-4415-9230-F2810133F766
Product ID | 00454-10000-00001-AA205
System type | 64-bit operating system, x64-based processor

### Asennetut roolit

Kone on metsän ensimmäinen kontrolleri. Siinä on seuraavat roolit

Active Directory Domain Services
Domain Name Services
ADDS:n asetukset ovat seuraavat:

```
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "sysmaintenance.intra" `
-DomainNetbiosName "SYSMAINTENAN" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```

AD:n palautuksen salasana: Q2werty

AD-asennus luo myös DNS-palvelimen siihen lisätään forwarder-astukset luokan DNS-palvelimiin.

Forwarder-palvelimina toimivat Rasekon sisäiset DNS-palvelimet: 10.66.0.3 ja 10.66.0.2

Manuaalisesti rekisteröidyt osoitteet:


DNS-nimi | IP-osoite
-- | --
jtad1 | 192.168.192.10
JTAD2 | 192.168.192.11
linuxtesti | 192.168.192.60
postgresql | 192.168.192.50

# PostgreSQL-tietokantapalvelin
**ADMINWS**-koneeseen on asennettu postgreSQL 15 **EDB**-jakeluna. Palvelimeen tehtiin seuraavat asetukset :
* Datahakemisto C:\Program Files\PostgreSQL\15\data
* Windows-palvelutunnus postgres
* Pääkäyttäjä postgres
* Salasana Q2werty
* TCP-portti 5432
* PGBouncher-portti 6432
* PGagentti
* PostGIS-laajennus
* Ajurit: JDBC, ODBC 64 b sekä .net

Palvelua varten DNS-palvelimelle luotiin aliastietue ```postgresql.sysmaintenance.intra.```

Palvelimeen sallitaan liikenne kaikista verkon ```192.168.192.0/24``` osoitteista. Windows-palomuuriin on tehty sääntö, joka sallii liikenteen TCP-porttiin 5432 kaikista IP-osoitteista.

Yhteyksien sallimiseksi `pg_hba.conf` tiedostoon lisättiin sääntö: 
```
# Allow connections from local area network
host	all		all		192.168.192.0/24	scram-sha-256
```

