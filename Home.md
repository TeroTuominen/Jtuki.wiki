# Järjestelmätuen palvelinympäristön dokumentaatio.

Palvelimet on toteutettu virtualisoituna **VMware**-alustalle. Sen rakenne on seuraava:
![Luokanverkko drawio](https://user-images.githubusercontent.com/113586222/212892547-5d05dcbd-b953-49cb-8525-4ba1420b2d28.png)

## JTAD1

Järjestelmän ansimmäinen hakemistopalvelin on nimeltään _jtad1.sysmaintenance.intra_ ja sillä on kiinteä ip-osoite `192.168.196.10`.

Laiteasetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
Keskusmuisti | 4 GB
Ytimet | 4
Levytila | 60 GB
Verkkokortti | Host only (VMNet 2)

Käyttöjärjestelmänä on Windows Server 2022 standard

| Asetus | Arvo
|---|---|
Device name | JTAD1
Processor | Intel(R) Core(TM) i5-9500 CPU @ 3.00GHz   3.00 GHz  (4 processors)
Installed RAM | 4,00 GB
Device ID | 218211F6-E347-4415-9230-F2810133F766
Product ID | 00454-10000-00001-AA205
System type | 64-bit operating system, x64-based processor

### Asennetut roolit

Kone on metsän ensimmäinen kontrolleri. Siinä on seuraavat roolit

1. Active Directory Domain Services
2. Domain Name Services

ADDS:n asetukset ovat seuraavat:

```powershell
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "systemmaintenance.intra" `
-DomainNetbiosName "SYSTEMMAINTENAN" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```

AD-asennus luo myös DNS-palvelimen. DNS-asetukset **forwarder**-asetukset luokan DNS-palvelimiin seuraavalla tavalla: IPAddress          : {10.66.0.2, 10.66.0.3} Get-DnsServerForwarder | Out-GridView
Forwarder-palvelimina toimivat siis Rasekon sisäiset DNS-palvelimet

AD-palautussalasana = Q2werty

DNS-vyöhykkeet ovat seuraavat:
| DNS-nimi | Ip-osoite |
|---|---|
jtad1 | 192.168.192.10
JTAD2 | 192.168.192.11
linuxtesti | 192.168.192.60
postgresql | 192.168.192.50


# PostgreSQL-tietokantapalvelin
**ADMINWS**-koneeseen on asennettu PostgreSQL 15 **EDB**-jakeluna. Palvelimeen tehtiin seuraavat asetukset:

Asennuskansio C:\Program Files\PostgreSQL\15
Tietokannat asennetaan C:\Program Files\PostgreSQL\15\data

* Pääkäyttäjätunnus | postgres
* Salasana | Q2werty
* TCP-portti | 5432

Stackbuilderista valitaan seuraavat komponentit

* EDB Language Pack v3.0-3
* Npsql v3.2.6.3
* pgAgent service tunnus | postgres
* salasana | Q2werty

* PostgreSQL Bouncer tunnus | postgres
* salasana | Q2werty
* Portti | 6432

* Ajurit JDBC, ODBC 64 b sekä .net

PostGIS (paikkatieto lisäosa)
Asennetaan Spatial Database
Database Name | postgis_33_sample

Hyväksytään PROJ_LB (projektiokirjasto maapallosta) Ympäristötieto windowsiin
Hyväksytään GDAL_DATA

pgAdmin | Q2werty

Palvelua varten DNS-palvelimelle luotiin aliastietue 
`postgresql.sysmaintenance.intra

Palvelua varten DNS-palvelimelle luotiin aliastietue ´192.168.192.0/24´ osoitteista. Windows-palomuuriin on tehty sääntö, joka sallii liikenteen TCP-porttiin 5432 kaikista IP-osoitteista.

Yhteyksien sallimiseksi ´pg_hba.conf´ tiedostoon lisättiin sääntö:

´´´
# TYPE  DATABASE        USER            ADDRESS                 METHOD
# Allow connections from local area network
host	all		all		192.168.192.0/24	scram-sha-256
´´´

Powershell
Export-Csv (comma separated values)
Export-Csv -Path C:\Users\mika.vainio.adm\Documents\forwarders.txt -Encoding Unicode

Excel -> Data -> conver from txt/csv
Import-Csv -Path C:\Users\mika.vainio.adm\Documents\NewUsers.csv -Delimiter "," -Encoding Default | Out-GridView ## ,/;