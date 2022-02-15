# So implementiert man das Nuki Türschloss

### Benötigt wird der Nuki-Extended-Adapter

* Manuell in iQontrol ein neues Gerät anlegen
* Als Gerätetyp "Tür mit Schloss" wählen
* Die "Gerätespezifischen Optionen", müssen wie folgt konfiguriert werden:
    ![Bild](https://forum.iobroker.net/assets/uploads/files/1644865782999-5a44d633-b9ff-4e81-b21b-caf3789794b5-image.png) 
* Als Datenpunkte konfigurierst man folgendes:
    ![Bild](https://forum.iobroker.net/assets/uploads/files/1644865666118-115ae214-3d49-4d89-b360-ba1a002e5c2c-image.png) 
* Beim Datenpunkt ``state.locked`` auf den Schraubenschlüssel klicken und folgendes konfigurieren:
    * Typ: Bool
    * Rolle: Schalter
    * Target-Value-List: 
        * true -> nuki-extended.0.smartlocks.haustür_._ACTION.UNLOCK --> true
        * false -> nuki-extended.0.smartlocks.haustür_._ACTION.LOCK --> true
    ![Bild](https://forum.iobroker.net/assets/uploads/files/1643794531169-145d806f-4e40-42ae-9119-f34cdf845fba-image.png) 

(Editiert nach Hinweisen von @buchner51)