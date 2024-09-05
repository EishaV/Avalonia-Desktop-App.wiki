**Du benötigst:​**  
Die net8 Laufzeitumgebung von Microsoft für MacOS
Entweder für die älteren Mac mit Intel-Prozessor  
https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-8.0.401-macos-x64-installer  
Oder für die aktuellen Mac mit m-Prozessor  
https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-8.0.401-macos-arm64-installer  
 
Die aktuelle AvaApp, diese findest du auf GitHub unter
[https://github.com/EishaV/Avalonia-Desktop-App/release](https://github.com/EishaV/Avalonia-Desktop-App/releases)  
  
**So gehst du vor:​**  
1. Die für deinen Mac entsprechen net8 Version herunterladen und die pck-Datei starten und wie ein normales Programm unter MacOS installieren.  
2. Die AvaApp herunterladen und die zip-Datei entpacken und sich den Ablageort in den Zwischenspeicher kopieren oder notieren.  
In der Regel ist es /Users/DEINNUTZERNAME/Downloads/AvaDeskApp.VX.X.XX.Net8/  
(z.B. /Users/matthias/Downloads/AvaDeskApp.V1.0.19.Net8/)  
3. In den Systemeinstellungen das Menü Datenschutz & Sicherheit öffnen. Hier sind wir gleich noch mehrfach aktiv.  
Unter Datenschutz & Sicherheit findest du relativ weit unten den Reiter Entwickler-Werkszeuge. Auf das kleine + drücken, dein PW eingeben und das MacOS Dienstprogramm Terminal hinzufügen.  
![image](https://github.com/user-attachments/assets/63b97ef7-1d9c-40b1-8f65-522cf72c7c56)  
Das Programm findest du unter Programme/Dienstprogramme.  
![image](https://github.com/user-attachments/assets/4b6e1de7-8fd5-4ec2-bf4a-7b6b8d18d1e6)
  
4. Jetzt das Programm Terminal starten und folgenden Befehl eintippen:  
`dotnet /Users/<Username>/Downloads/AvaDeskApp.<Version>.Net8/AvaDeskApp.dll`  
Die Platzhalter, mit deinem Usernamen und der aktuellen Versionsnummer der AvaApp ersetzen!  
(z.B. dotnet /Users/matthias/Downloads/AvaDeskApp.V1.0.19.Net8/AvaDeskApp.dll)
und per Return (Enter) starten.  
Diese Befehlszeile für den Start der AvaApp kannst du im weiteren mit der Pfeil-Nach-Oben-Taste wieder hervorholen.  
![image](https://github.com/user-attachments/assets/6ed3f7fb-c29a-48cd-ad37-0433d9cffb0c)
  
5. Jetzt kommt die Meldung: Das Programm kann nicht gestartet werden, weil die Datei XY nicht von einem zertifizierten Entwickler stammt.  
6. Dazu jetzt wieder in die Systemeinstellungen ins Menü Datenschutz & Sicherheit wechseln und den Button Trotzdem erlauben suchen und bestätigten (ggf. mit Passwort)  
![image](https://github.com/user-attachments/assets/770df7f3-040a-460b-9492-c909aaa9c294)
  
7. Die Punkte Nr. 4-6 so lange wiederholen, bis alle AvaApp Programmbibliotheken zugelassen sind. 3-4mal, wenn ich mich recht erinnere und die AvaApp sich ohne Fehlermeldung öffnet.
8. In der AvaApp oben links auf das Männchen klicken und für einen Worx Rasenmäher die API WX auswählen, die Mailadresse unter welcher der Mäher bei Worx registriert ist und das dazugehörige Passwort eingeben und auf Anmelden klicken.  
![image](https://github.com/user-attachments/assets/7b8995d1-2202-4d41-8f19-cb5c28497854)
  
9. In der AvaApp siehst du jetzt ein Bild deines Mähers. Darüber findest du den Reiter Konfiguration, dort kannst du ganz unten u.a. das Drehmoment anpassen.  
![image](https://github.com/user-attachments/assets/a2b47b4d-0fbb-4f1c-bc24-d775eea796d9)
  
_**Ein abschließender Hinweis:**_  
Dein Mac merkt sich die von dir erteilten Sonderfreigaben. Du kannst ab dem 2. Start, die AvaApp ganz einfach über das Programm Terminal öffnen und musst im Terminal auch nur noch 1-mal deine individuelle Befehlszeile einfügen und ausführen, damit die AvaApp startet!
