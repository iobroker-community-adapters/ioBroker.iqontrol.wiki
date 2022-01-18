Beschreibung von @dslraser aus dem [ioBroker Forum](https://forum.iobroker.net/post/739164)

# Beispiel Fensterliste

Ich verwende alias'e in einem Ordner, also bei mir sind die alias'e in einem "Channel" / Ordner.
Dieses Beispiel ist aber nur eine Möglichkeit von vielen Möglichkeiten den Selektor zu verwenden.

<img width="600" alt="68747470733a2f2f666f72756d2e696f62726f6b65722e6e65742f6173736574732f75706c6f6164732f66696c65732f313634313931353539313534332d62696c6473636869726d666f746f2d323032322d30312d31312d756d2d31362e33392e32302d726573697a65642e706e67" src="https://user-images.githubusercontent.com/32881445/149938691-a8e98644-1f5b-4cce-9bc9-0c1427a34192.png">
<img width="1327" 

Hier der RAW eines solchen alias als Beispiel

`{
  "type": "state",
  "common": {
    "name": "Bad Fenster links",
    "def": 0,
    "type": "number",
    "read": true,
    "write": false,
    "min": 0,
    "max": 2,
    "states": {
      "0": "geschlossen",
      "1": "gekippt",
      "2": "geöffnet"
    },
    "role": "window.value",
    "alias": {
      "id": "hm-rpc.0.xxx.1.STATE"
    },
    "desc": "per Script erstellt",
    "unit": ""
  },
  "native": {},
  "from": "system.adapter.javascript.0",
  "user": "system.user.admin",
  "ts": 1615639416752,
  "_id": "alias.0.Fenster.Bad_Fenster_links",
  "acl": {
    "object": 1636,
    "state": 1636,
    "owner": "system.user.admin",
    "ownerGroup": "system.group.administrator"
  }
}`

Diese alias habe ich dann einer Aufzählung zugeordnet.

<img width="1461" alt="68747470733a2f2f666f72756d2e696f62726f6b65722e6e65742f6173736574732f75706c6f6164732f66696c65732f313634313931353538333831332d62696c6473636869726d666f746f2d323032322d30312d31312d756d2d31362e33392e30302e706e67" src="https://user-images.githubusercontent.com/32881445/149938686-1a5a98a9-f625-4a78-94f0-2f440c009141.png">

Wenn es solche alias gibt, die einer Aufzählung zugeordnet sind, dann geht es im iQontrol Backend weiter.

**über das Plus (+) eine neue Liste anlegen (Beispiel Fensterliste)**

<img width="1327" alt="68747470733a2f2f666f72756d2e696f62726f6b65722e6e65742f6173736574732f75706c6f6164732f66696c65732f313634313931353638393530362d62696c6473636869726d666f746f2d323032322d30312d31312d756d2d31362e34302e34302e706e67" src="https://user-images.githubusercontent.com/32881445/149938696-8fc798a1-a7c8-47e0-9f62-eb2ee170f000.png">

**dann rechts auf den Bleistift klicken**

![](https://forum.iobroker.net/assets/uploads/files/1641915785613-bildschirmfoto-2022-01-11-um-16.42.44.png)

**3 Counter anlegen**

![](https://forum.iobroker.net/assets/uploads/files/1641915837395-bildschirmfoto-2022-01-11-um-16.43.21.png)

**jeweils rechts auf den Bleistift klicken, Beispiel gekippt**

![](https://forum.iobroker.net/assets/uploads/files/1641915923799-bildschirmfoto-2022-01-11-um-16.45.06.png)

**Beispiel geöffnet**

![](https://forum.iobroker.net/assets/uploads/files/1641915968225-bildschirmfoto-2022-01-11-um-16.45.57.png)

**Beispiel geschlossen**

![](https://forum.iobroker.net/assets/uploads/files/1641916006973-bildschirmfoto-2022-01-11-um-16.46.33.png)

**zwei Calculations anlegen**

![](https://forum.iobroker.net/assets/uploads/files/1641916065761-bildschirmfoto-2022-01-11-um-16.47.16.png)

**Fenster_sortiert auf dem Bleistift rechts anklicken.Diese Ansicht ist auch die Reihenfolge, wie die spätere sortierte Liste angezeigt wird. Also zuerst gekippt, dann geöffnet und dann geschlossen. Wer eine andere Reihenfolge will, der kann auch rechts bei den Strichen per Drag & Drop verschieben.**

![](https://forum.iobroker.net/assets/uploads/files/1641916141291-bildschirmfoto-2022-01-11-um-16.48.48-resized.png)

**Fenster_geoeffnet_oder_gekippt auf dem Bleistift rechts anklicken.**

![](https://forum.iobroker.net/assets/uploads/files/1641916225742-bildschirmfoto-2022-01-11-um-16.50.11.png)

**Es kann sein, das man an einigen Stellen zuvor zwischenspeichern muss, damit die Listen auch angelegt werden und somit vorhanden sind.**

**Jetzt folgt Teil 2 - Das Widget anlegen**

**Unter Geräte WIDGET AUTOMATISCH ERSTELLEN anklicken**

![](https://forum.iobroker.net/assets/uploads/files/1641916462767-bildschirmfoto-2022-01-11-um-16.53.18.png)

**Namen vergeben und Quelle Device-Counter auswählen** 

![](https://forum.iobroker.net/assets/uploads/files/1641916545579-bildschirmfoto-2022-01-11-um-16.55.06.png)

**Es öffnet sich**

![](https://forum.iobroker.net/assets/uploads/files/1641916634244-bildschirmfoto-2022-01-11-um-16.56.46.png)

**Unter Allgemein rechts die sortiert Liste auswählen**

![](https://forum.iobroker.net/assets/uploads/files/1641916722860-bildschirmfoto-2022-01-11-um-16.58.26.png)

**Styling und Icon-Replacement mache ich zum Schluss, wenn die Liste steht.**

**Unter Datapoint Detection für diese Art alias ändern auf name**

`name;plainText` 

damit werden die Namen der Datenpunkte angezeigt.

Widget erstellen/speichern und erstmal in der iQontrol View schauen was in der Liste steht.

**Wenn nun das Widget wieder bearbeitet werden soll, dann über den Bleistift rechts öffnen.**

![](https://forum.iobroker.net/assets/uploads/files/1641917154140-bildschirmfoto-2022-01-11-um-17.05.32-resized.png)

**Dann bei diesem Datenpunkt rechts auf den Bleistift klicken.**

![](https://forum.iobroker.net/assets/uploads/files/1641917233812-bildschirmfoto-2022-01-11-um-17.06.29.png)

**Dann ist man wieder hier**

![](https://forum.iobroker.net/assets/uploads/files/1641917287503-bildschirmfoto-2022-01-11-um-17.07.57.png)

**Beispiel Styling**

![](https://forum.iobroker.net/assets/uploads/files/1641918205340-bildschirmfoto-2022-01-11-um-17.22.47.png)

![](https://forum.iobroker.net/assets/uploads/files/1641918261971-bildschirmfoto-2022-01-11-um-17.23.40.png)

![](https://forum.iobroker.net/assets/uploads/files/1641918271268-bildschirmfoto-2022-01-11-um-17.23.52.png)

![](https://forum.iobroker.net/assets/uploads/files/1641918282872-bildschirmfoto-2022-01-11-um-17.24.01.png)

![](https://forum.iobroker.net/assets/uploads/files/1641918292673-bildschirmfoto-2022-01-11-um-17.24.11.png)

**Beispiel Icon-Replacement**

![](https://forum.iobroker.net/assets/uploads/files/1641918398270-bildschirmfoto-2022-01-11-um-17.25.52.png)

![](https://forum.iobroker.net/assets/uploads/files/1641918406846-bildschirmfoto-2022-01-11-um-17.26.03.png)

![](https://forum.iobroker.net/assets/uploads/files/1641918416230-bildschirmfoto-2022-01-11-um-17.26.14.png)

**Badge einfügen (die Anzahl der geöffneten/gekippten Fenster)**

![](https://forum.iobroker.net/assets/uploads/files/1641918540532-bildschirmfoto-2022-01-11-um-17.28.11.png)

**Rechts auf den Bleistift und den Datenpunkt mit value (Zahl) auswählen**

![](https://forum.iobroker.net/assets/uploads/files/1641918590709-bildschirmfoto-2022-01-11-um-17.28.24.png)

**Bis auf die Überschrift (erkläre ich später) sieht es dann bei mir so aus.**

![](https://forum.iobroker.net/assets/uploads/files/1641918641156-bildschirmfoto-2022-01-11-um-17.28.49.png)

# Ueberschriften dynamisch

**Wer andere Überschriften möchte**

Ich verwende kleine Blockly um die Überschriften der Listen dynamisch mit Icon und Smileys zu versehen. Diese Icon oder Smileys verändern sich je nach Zustand der Geräte in den Listen.
Diese Blockly erstellen in 0_userdata.0 jeweils zwei Datenpunkte. Einen für die HTML-Überschrift und einen um die Icon/Smileys an/aus schalten zu können.

![](https://forum.iobroker.net/assets/uploads/files/1642246168564-bildschirmfoto-2022-01-15-um-12.28.08.png)

Die Überschrift habe ich hier in den Widget Einstellungen verlinkt.

![](https://forum.iobroker.net/assets/uploads/files/1642246224906-bildschirmfoto-2022-01-15-um-12.26.15.png)

Beispiel:

`Temperaturen| {0_userdata.0.iQontrol.Listen.Temperaturen.Temperaturen_Ueberschrift}`

Für die Icon im Blockly habe ich mir jeweils welche aus iQontrol ausgesucht. Um den Link zu finden und Dein gewünschtes Icon auszuwählen kannst Du es Dir so suchen (rechte Maustaste, Bildadresse kopieren) und in das Blockly einfügen.

![](https://forum.iobroker.net/assets/uploads/files/1642246408878-bildschirmfoto-2022-01-15-um-12.24.14.png)

hier:

![](https://forum.iobroker.net/assets/uploads/files/1642246485774-bildschirmfoto-2022-01-15-um-12.34.22.png)

Die Zahlen im Blockly stehen für die Größe des Icon.

Beim ersten Start verursachen die Blockly eine Fehlermeldung, da die Datenpunkte erst angelegt werden und das Blockly schon drauf zugreifen will, aber die DP noch nicht finden kann.
Diese Blockly nach dem einrichten also starten/stoppen und wieder starten. Beim zweiten Start sollte keine Fehlermeldung mehr kommen.

Meine aktuelle Ansicht am Handy sieht so aus:

![](https://forum.iobroker.net/assets/uploads/files/1642438632054-img_0586.jpg)

Ich verwende in diesem Beispiel Kacheln im Format 3x0,5. Beim Klick auf das vergrößern Symbol, rechts oben an der Kachel, öffnet sich die Vollbildansicht mit der gesamten Liste.
Geräte wie Licht/Steckdosen usw. sind direkt in den Listen schaltbar. (klick auf das Symbol oder die Schrift bzw. den Zustand rechts in der Liste schaltet das Gerät an/aus)

Hier noch die Blocklys zum Download (entpacken, die Textdatei öffnen, den gesamten Inhalt der Textdatei in die Zwischenablage kopieren und im Javasscriptadapter in ein neues leeres Blockly importieren)

[Temperaturen_Überschrift_Blockly](https://forum.iobroker.net/assets/uploads/files/1642246911140-iqontrol_temperaturen_ueberschrift.zip)

[Luftfeuchtigkeit_Überschrift_Blockly](https://forum.iobroker.net/assets/uploads/files/1642247046141-iqontrol_luftfeuchtigkeit_ueberschrift.zip)

[Rollos_Überschrift_Blockly](https://forum.iobroker.net/assets/uploads/files/1642247160686-iqontrol_rollos_ueberschrift.zip)

[Lichter_Überschrift_Blockly](https://forum.iobroker.net/assets/uploads/files/1642247249656-iqontrol_lichter_ueberschrift.zip)

[Steckdosen_Überschrift_Blockly](https://forum.iobroker.net/assets/uploads/files/1642247326896-iqontrol_steckdosen_ueberschrift.zip)

[Bewegungsmelder_Überschrift_Blockly](https://forum.iobroker.net/assets/uploads/files/1642247402002-iqontrol_bewegungsmelder_ueberschrift.zip)

[Fenster_Überschrift_Blockly](https://forum.iobroker.net/assets/uploads/files/1642321268128-iqontrol_fenster_ueberschrift.zip)

[Türen_Überschrift_Blockly](https://forum.iobroker.net/assets/uploads/files/1642321283178-iqontrol_tueren_ueberschrift.zip)

[Batterien_LOWBAT_Überschrift_Blockly](https://forum.iobroker.net/assets/uploads/files/1642437336080-iqontrol_batterien_lowbat_ueberschrift.zip)

[Batterien_Volt_Überschrift_Blockly](https://forum.iobroker.net/assets/uploads/files/1642438538178-iqontrol_batterien_volt_ueberschrift.zip)

Hier noch die Sicherung von meinem View und von den Listen. (zum Import in iQontrol)

[View](https://forum.iobroker.net/assets/uploads/files/1642438728731-2022-01-17_iqontrol_0_selected_views.json.zip)

[Listen](https://forum.iobroker.net/assets/uploads/files/1642438742723-2022-01-17_iqontrol_0_lists.json.zip)

