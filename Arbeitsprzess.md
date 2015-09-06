#Der Arbeitsprozess

Im laufe des Projekts kam es zu einigen Schwierigkeiten, welche sich teilweise mithilfe der Tutoren und teilweise durch einfache Kommunikation lösen ließen. Hier werden jetzt nur diese Erwähnt, welche einen Signifikanten Zeitaufwand Inanspruchnahmen. Zudem wird hier erläutert, wie das Team an das Projekt herangegangen ist.  
   
##Kommunikation

Zu beginn der Veranstaltung gab es einige Probleme mit der Verständigung zwischen dem Team und den Tutoren.Dies fing bereits in der Aufgabenstellung an, bei der die Ziele bzw. Erwartungen nicht deutlich wurden. So wurden die Ersten Projektideen abgelehnt, ohne jedoch die Probleme der Idee genauer zu erläutern. Gegen Ende der Workshop-Phase klappte die Kommunikation dann besser, wodurch das Team sich dann auf das Projekt und dessen Ausarbeitung konzentrieren konnten.

###Kalender(Bearbeiten!)

Bei einem Verleihsystem stellt sich die Frage, wie man dem User veranschaulichen kann, wann ein Gerät(z.B eine Kamera) zur Verfügung steht und wann nicht. Dafür stellte das Team die Überlegung an einen Kalender zu erstellen, indem man farbig Markiert wann ein Gerät bereits verliehen ist.Dort stieß das Team auf das Problem, dass man in Redis nur String variablen abspeichern kann, was im Konflikt mit der Ursprungsidee stand, da dafür Integer Werte benötigt werden würden, bzw. Nach einigen Recherchen wurde dem Team bewusst das ein Kalender in den gewünschten Vorstellungen außerordentlich aufwendig und damit für den gegebenen Zeitraum zuviel wäre. Somit wurden nach einer Ausweichmöglichkeit gesucht zu zeigen, dass ein Gerät nicht Verfügbar ist. Die Lösung war einfach einen Boolean zu erstellen, der bewirkt das ein Gerät nur noch dann angezeigt wird, wenn es auf "True/False" steht.

