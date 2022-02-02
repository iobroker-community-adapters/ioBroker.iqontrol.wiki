# So implementiert man das Nuki Türschloss

### Benötigt wird der Nuki-Extended-Adapter

* Manuell in iQontrol ein neues Gerät anlegen
* Als Gerätetyp "Tür mit Schloss" wählen
* Die "Gerätespezifischen Optionen", müssen wie folgt konfiguriert werden:
    ![Bild](https://forum.iobroker.net/assets/uploads/files/1643794122302-aeffd9ef-34ed-46b1-ab1a-0a311b0719a9-image.png) 
* Als Datenpunkte konfigurierst man folgendes:
    ![Bild](https://forum.iobroker.net/assets/uploads/files/1643794393977-0f0e49ab-afff-48cc-8c38-568dd4839a71-image.png) 
* Beim Datenpunkt ``state.locked`` auf den Schraubenschlüssel klicken und folgendes konfigurieren:
    * Typ: Bool
    * Rolle: Schalter
    * Target-Value-List: 
        * true -> nuki-extended.0.smartlocks.haustür_._ACTION.UNLOCK --> true
        * false -> nuki-extended.0.smartlocks.haustür_._ACTION.LOCK --> true
    ![Bild](https://forum.iobroker.net/assets/uploads/files/1643794531169-145d806f-4e40-42ae-9119-f34cdf845fba-image.png) 

