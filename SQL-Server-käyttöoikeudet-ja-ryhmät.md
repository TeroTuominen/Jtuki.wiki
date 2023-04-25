Käyttöoikeuksien testaaminen
Käyttöoikeuksien testaamisessa voi käyttää mahdollisuutta esiintyä toisena käyttäjänä. Sysadmin-roolin omaavat käyttäjät voivat suorittaa SQL-komentoja toisena käyttäjänä. Oikeuden voi myös myöntää mille tahansa käyttäjälle. Seuraavassa esimerkissä luodaan kaksi käyttäjätunnusta, joiden avulla testataan myöhemmin käyttöoikeuksia:

```sql
-- Luodaan tarvittavat palvelintason tilapäistunnukset Master-tietokannassa
USE master;
GO

-- Luodaan testauksessa tarvittava palvelintason käyttäjätunnukset
CREATE LOGIN pomo_login WITH PASSWORD = 'Q2werty';  
CREATE LOGIN duunari_login WITH PASSWORD = 'Q2werty';  
GO

-- Vaihdetaan HR-tietokantaan
USE HR;
GO

-- Luodaan tietokantatason käyttäjätunnukset
CREATE USER pomo_user FOR LOGIN pomo_login;  
CREATE USER duunari_user FOR LOGIN duunari_login;  
GO  
-- Annetaan IMPERSONATE-oikeus on duunari_user-käyttäjänä esiintymiseen pomo_user-käyttäjälle  .  
GRANT IMPERSONATE ON USER:: duunari_user TO pomo_user;  
GO

-- Näytetään käyttjän järjestelmätunnus ja tietokantatason käyttäjätunnus (Admin käyttäjä).  
SELECT SUSER_NAME(), USER_NAME();

-- Suoritetaan komento pomona käyttäen login-tunnusta
EXECUTE AS LOGIN = 'pomo_login'; 

-- Näytetään käyttäjätiedot  
SELECT SUSER_NAME(), USER_NAME();  

-- Suoritetaan komento duunarina
EXECUTE AS USER = 'duunari_user';

-- Näytetään käyttäjätiedot  
SELECT SUSER_NAME(), USER_NAME();

-- Palataan takaisin pomoksi
REVERT;

-- Palataan takaisin pääkäyttäjäksi
REVERT;
```

SQL Server mahdollistaa käyttöoikeuksien myöntämisen lukuisilla eri tavoilla ja niiden yhdistelmillä. Seuraavassa taulukossa on tärkeimmät termit:

| Termi | Selitys |
|---|---|
Principal | Entiteetti, jolla annetaan käyttöoikeuksia
Securable | Tietokantaobjekti jota käyttöoikeudet koskevat
Login | Tietokantapalvelintason (instance) käyttäjätunnus
User | Tietokantatason (database) käyttäjätunnus
Server role | Palvelintason (instance) käyttäjäryhmä
Database role | Tietokantatason (database) käyttäjäryhmä
Owner | Käyttäjä tai käyttäjäryhmä, jolla on täydet oikeudet entiteettiin tai objektin muokkaamiseen
Schema | Nimi-avaruus (skeema), johon tietokantaobjekteja tallennetaan

Yleisesti ottaen helpoin tapa hallita tietokannan käyttöoikeuksia on sijoittaa tietokantaobjektit (taulut, näkymät jne.) käyttöoikeustarpeiden mukaan luotuihin erillisiin nimiavaruuksiin. (skeemoihin). Sen jälkeen luodaan rooli, jolla annetaan tarvittavat oikeudet koko skeeman. Esimerkiksi luodaan skeema 'palkkahallinto' ja luodaan sinne näkymät luottamuksellista palkanlaskentatiedoista. Luodaan tietoja tarvitseville henkilöille tietokantatason rooli 'palkat' ja annetaan sille tarvittavat oikeudet. Liitetään tarvittavat hallinnon käyttäjätunnukset tähän rooliin. Yksittäisille henkilöille voidaan myöntää lisäoikeuksia, kuten tietojen poisto-oikeudet.