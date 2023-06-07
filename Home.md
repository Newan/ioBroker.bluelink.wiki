Welcome to the ioBroker.bluelink wiki!

![grafik](https://github.com/Newan/ioBroker.bluelink/assets/6681528/45df141f-e6d7-46b4-8ec7-d6562d28d1e9)

die oberen Einstellungen sollten selbsterklärend sein ...

deruntere Teil teilt sich in 2 bereiche Anfrage pro Tag d.h. wie oft der Adapter eine abfrage startet.
rechts daneben ist die option für den Schutz der 12V Batterie am Fahrzeug.

die Aktualisierung der Daten hängt von weiteren Einstellungen unter den Objekten
in dem control Baum finden wir weitere Einstellungen
![grafik](https://github.com/Newan/ioBroker.bluelink/assets/6681528/f7b7916d-ddb9-4c69-8f33-67a88228c0d4)

diese steuern das Abfrageverhältniss

**batteryControlState12V **- hier wird das zuvor eingestellte option zur schutz der Batterie eingestellt . bei 65% Batterie Ladung wird nicht das Fahrzeug sonder die DAten vom Server geholt

**force_update **- hier wird gesteuert von wo der Adapter die Daten holt. bei true vom Fahrzeug bei false vom Server. Dieser Datenpunkt nimmt einfluss auf das zuvor eingestellte Abfrageinterwall

man kann auch manuell das Abholen der Daten triggern 
**force_refresh_from **car    - Daten werden vom Fahrzeug geholt 
**force_refresh_from_server **- Daten werden vom Server geholt





