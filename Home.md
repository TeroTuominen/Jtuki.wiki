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