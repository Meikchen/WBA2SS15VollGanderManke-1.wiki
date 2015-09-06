#Mögliche Funktionen<br/>
<br/>
**Zunächst muss die Home-Seite gestartet werde, dies geschieht folgendermaßen:**<br/>
<br/>

  1. Datenhaltung in gesonderten Tab in der Konsole mit "redis-server" starten			-->Datenhaltung aktivieren
  2. Dienstgeber in gesondertem Tab in der Konsole mit "node Dienstgeber.js" starten				--> Dienstgeber aktivieren
  3. Dienstnutzer in gesondertem Tab in der Konsole mit "node Dienstnutzer.js" starten		--> Dienstnutzer aktivieren
  4.Den Browser starten und "http://localhost:3001/"   eingeben.
  5.Wenn der User angelegt und man möchte auf sein Profil zugreifen, muss man im Browser eingeben: http://localhost:3001/Userprofile_(Die zugeteilte ID). 

##User anlegen<br/>
Die Funktion "SignIn" fügt der Datenbank einen neuen User hinzu. Um diese Funktion auszulösen muss der User im Header auf die Gleichnamige Funktion klicken ". Durch das aktivieren wird er auf /Signup weitergeleitet.Dort befinden sich zentral folgende Eingabefelder:<br/>
**Username**<br/>
**Passwort**<br/>
**Passwort wiederholen**<br/>
Klickt der User auf den"SignUp"-Button, werden sowahl alles korrekt eingegeben wurde,die Daten vom Dienstnutzer ausgelesen und und übergibt Sie an den Dienstanbieter.Beim auslesen wird überprüft, ob "Passwort" und "Passwort wiederholen" übereinstimmen.Ist das nicht der Fall, erscheint eine Fehlermeldung:"Passwörter stimmen nicht überein!".Zudem wird der eingegebene Username mit der Datenbank verglichen, ob der Username bereits vorhanden ist und wirft gegebenenfalls auch dann eine Fehlermeldung. Bei Erfolg ist der User angelegt und damit in der Datenbank hinterlegt.<br/>
<br/>

##User Anmelden,Bearbeiten<br/>
Diese Funktion wird dafür genutzt, dass Profil zu bearbeiten, Equipment hinzuzufügen oder allgemein zu bearbeiten. Durch die oben beschriebene Methode gelangt der User auf ein Profil. Dort hat er die Möglichkeit dieses zu bearbeiten, indem er auf " Kommt noch" klickt. Wenn der Button aktiviert wird, gelangt er auf eine neue Seite. Dort gibt es folgende Eingabemöglichkeiten:<br/>
**Vorname**<br/>
**Nachname**<br/>
**Wohnort**<br/>
**Telefonnummer**<br/>
Werden die Daten submitted, werden auch diese wieder in der Datenbank hinterlegt und befinden sich dann im Userprofile.<br/> 
Darüberhinaus gibt es die Möglichkeit neues Equipment anzulegen bzw. dieses zu bearbeiten.
Dafür muss der User auf den Button "XY" klicken. 