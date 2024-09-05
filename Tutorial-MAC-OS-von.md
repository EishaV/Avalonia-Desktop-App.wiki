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
3.1 Unter Datenschutz & Sicherheit findest du relativ weit unten den Reiter Entwickler-Werkszeuge. Auf das kleine + drücken, dein PW eingeben und das MacOS Dienstprogramm Terminal hinzufügen.
![image](https://github.com/user-attachments/assets/63b97ef7-1d9c-40b1-8f65-522cf72c7c56)
    
Das Programm findest du unter Programme/Dienstprogramme.
![image](https://github.com/user-attachments/assets/4b6e1de7-8fd5-4ec2-bf4a-7b6b8d18d1e6)
    
4. Jetzt das Programm Terminal starten und folgenden Befehl eintippen:  
`dotnet /Users/DEINNUTZERNAME/Downloads/AvaDeskApp.VX.X.XX.Net8/AvaDeskApp.dll`  
– Die Platzhalter, mit deinem Usernamen und der aktuellen Versionsnummer der Ava App ersetzen!  
(z.B. dotnet /Users/matthias/Downloads/AvaDeskApp.V1.0.19.Net8/AvaDeskApp.dll) –
und per Return (Enter) starten. Bei der Wiederholung des Schritts kannst du die Befehlszeile mit der Tastenkombination Apfel+v aus dem Zwischenspeicher einfügen.
![image](https://github.com/user-attachments/assets/6ed3f7fb-c29a-48cd-ad37-0433d9cffb0c)
  
4.1 Beim ersten Mal am Besten deine individuelle Befehlszeile in Zwischenspeicher kopieren, dazu mit der Maus die Zeile im Terminal markieren und mit der Tastenkombination Apfel+c kopieren  
5. Jetzt kommt die Meldung: Das Programm kann nicht gestartet werden, weil die Datei XY nicht von einem zertifizierten Entwickler stammt.  
6. Dazu jetzt wieder in die Systemeinstellungen ins Menü Datenschutz & Sicherheit wechseln und den Button Trotzdem erlauben suchen und bestätigten (ggf. mit Passwort)  
