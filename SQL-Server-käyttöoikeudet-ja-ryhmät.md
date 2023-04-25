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