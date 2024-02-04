Welcome to the ioBroker.bluelink wiki!

![grafik](https://github.com/Newan/ioBroker.bluelink/assets/6681528/45df141f-e6d7-46b4-8ec7-d6562d28d1e9)

die oberen Einstellungen sollten selbsterklärend sein ...

der untere Teil teilt sich in 2 Bereiche: 
Anfrage pro Tag d.h. wie oft der Adapter eine abfrage startet
und rechts daneben ist die Option für den Schutz der 12V Batterie am Fahrzeug.

die Aktualisierung der Daten hängt von weiteren Einstellungen unter den Objekten. 
Bei aufklappen des Baumes finden wir in dem control Objkt weitere Einstellungen
![grafik](https://github.com/Newan/ioBroker.bluelink/assets/6681528/f7b7916d-ddb9-4c69-8f33-67a88228c0d4)

diese steuern das Abfrageverhältniss.

**batteryControlState12V** - hier wird das zuvor eingestellte Option zur schutz der Batterie eingestellt . unter 65% (oder das was eingestellt wurde) wird nicht das Fahrzeug abgefragt,sondern die Daten werden vom Server geholt

**force_update** - hier wird gesteuert von wo der Adapter die Daten holt. bei _true _vom Fahrzeug bei _false _vom Server. Dieser Datenpunkt nimmt einfluss auf das zuvor eingestellte Abfrageinterwall

man kann auch manuell das Abholen der Daten triggern 
**force_refresh_from_car**     - Daten werden vom Fahrzeug geholt 
**force_refresh_from_server**  - Daten werden vom Server geholt


mit **force_login** kann man den manuellen Login erzwingen, sollte der Server mal wieder nicht da sein und der Adapter sich nicht mit diesen zur Laufzeit automatisch verbinden will.

Achtung !! 
wird zu oft der force_refresh_from_car gedrückt besteht gefahr, dass die 12V Batterie tiefentladen wird





