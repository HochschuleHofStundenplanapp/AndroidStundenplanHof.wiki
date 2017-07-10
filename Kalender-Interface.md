# Einleitung
Das Kalender Interface wird dazu genutzt die Vorlesungen und Änderungen in den Kalender des Gerätes einzutragen.
Dazu wird der CalendarInterfaceController genutzt.

# CalendarInterfaceController
Über ihn wird das CalendarInterface gesteuert.
Er bietet folgende Methoden:
* createAllEvents()
* deleteAllEvents()
* updateChanges()
* updateCalendar()
* removeCalendar()

## createAllEvents()
Erzeugt die Events für entweder die übergebende(-n) Vorlesung(-en) oder für alle wenn nichts übergeben wird mit Hilfe der createLectureEvent Methode des CalendarInterfaces.

## deleteAllEvents()
Entfernt entweder alle Events für eine Vorlesungen wenn die VorlesungsID übergeben wird oder alle Events wenn nichts übergeben wird mit Hilfe der deleteAllEvents Methode des CalendarInterfaces.

## updateChanges()
Passt die Events für die Änderungen an mit Hilfe der updateChanges Methode des CalendarInterfaces.

## removeCalendar()
Löscht den Calendar mit Hilfe der removeCalendar Methode des CalendarInterfaces

# CalendarInterface
Dies ist das Interface das direkt auf den Kalender zugreift.
Es besteht aus folgenden Methoden:


# CalendarEventIds
In dieser Klasse werden die EventIDs für die Vorlesungen und Änderungen gespeichert.
