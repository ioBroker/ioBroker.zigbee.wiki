Sie können die Kommunikation mit jedem Gerät überprüfen, ohne den gesamten Adapter in den Debug-Modus zu versetzen:

Fügen Sie die IEEE-Nummer zu dem Datenpunkt zigbee.0.info.debugmessages hinzu (z. B. a4c138af98263863). Mehrere IEEE-Nummern können eingegeben werden, wenn sie durch ein `;` getrennt sind. Ab Adapter 2.0.1 kann das Debug gerätespezifisch aktiviert werden, indem Sie das Fehlersymbol auf der Gerätekachel verwenden (Symbol ganz links. Schwarz: Debug ist deaktiviert. Grün: Debug ist aktiviert, Orange: Debug ist aufgrund einer Musterübereinstimmung aktiviert). Der Adapter muss **nicht** im Debug-Modus ausgeführt oder neu gestartet werden, wenn diese Funktion aktiviert wird.

<img width="173" alt="Screenshot 2025-02-26 at 14 59 22" src="https://github.com/user-attachments/assets/61395955-2294-4c5d-8cec-d6ec0923f60e" />

Das iobroker-Protokoll enthält ELEVATED Warnmeldungen für das Gerät mit aktivem Debug. Die Meldungen fallen in 2 separate „Ketten“:

ELEVATED I00 bis I06 (möglicherweise) signalisieren Ereignisse, die generiert werden, wenn das Gerät eine Nachricht an den Adapter sendet. Sie bieten die Möglichkeit, den Fluss des Ereignisses durch die interne Struktur zu verfolgen, und zeigen eine Verbindung zwischen dem vom Zigbee-Herdsman generierten Payload und den Statusänderungen in ioBroker.

ELEVATED O00 bis O06 Diese Meldungen werden generiert, wenn der Benutzer einen Status ändert, und verfolgen den Durchgang der Änderung zum Gerät, wodurch wiederum eine Verbindung zwischen der Statusänderung und dem dadurch an den Adapter gesendeten Payload erzeugt wird.