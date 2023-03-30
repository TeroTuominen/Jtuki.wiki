# Microsoft SQL Server Standard
Järjestelmään liästtiin Windows 2022-palvelin, johon asennettiiin SQL Server Standard 2019. Asennushakemistot ilmenevät seuraavasta taulukosta:

SQL Server -palveluita varten luotiin seuraavat käyttäjätunnukset

Named Pipes otettiin käyttöön.

| Hakemisto | Käyttötarkoitus|
|---|---|
C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Backup
C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Config
C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data
C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Log

SQL Server -palveluita varten luotiin seuraavat AD-käyttäjätunnukset, joiden salasana on Q2werty
* SQL Agent
* SQL Analysis Service
* SQL Integration
* SQL Reporting Service
* SQL Server Service

Named Pipes otettiin käyttöön. Koneelle määriteltiin kiinteä IP-osoite 192.168.192.85. Palvelin käyttää TCP-oletusporttia '1433' ja palomuuriin lisättiiin sääntö `SQL Server`, joka sallii liikenteen kaikista lähiverkon `192.168.192.0/24` osoitteista.

Palvelimen uudelleenasennus voidaan tehdä konfiguraatio tiedostona avulla:
[https://github.com/TeroTuominen/Jtuki/blob/main/docs/pictures/Summary_SQL-server1_20230329_233120.txt](https://github.com/TeroTuominen/Jtuki/blob/main/docs/pictures/Summary_SQL-server1_20230329_233120.txt)


