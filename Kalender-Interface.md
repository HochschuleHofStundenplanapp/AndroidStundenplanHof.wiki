# Einleitung
Das Kalender Interface wird dazu genutzt die Vorlesungen und Änderungen in den Kalender des Gerätes einzutragen.
Dazu wird der CalendarInterfaceController genutzt.

![CalendarInterface Diagram](https://github.com/HochschuleHofStundenplanapp/AndroidStundenplanHof/blob/beta/Dokumentationen/Diagramme/CalendarInterfaceDiagram.png)

# CalendarInterfaceController
Über ihn wird das CalendarInterface gesteuert.
Er bietet folgende Methoden:
* createAllEvents()
* deleteAllEvents()
* updateChanges()
* updateCalendar()
* removeCalendar()

## createAllEvents()
Erzeugt die Events für entweder die übergebende(-n) Vorlesung(-en) oder für alle wenn nichts übergeben wird mit Hilfe der createLectureEvent-Methode des CalendarInterfaces.

## deleteAllEvents()
Entfernt entweder alle Events für die Vorlesung der übergebenen Vorlesungs ID oder alle Events wenn nichts übergeben wird mit Hilfe der deleteAllEvents-Methode des CalendarInterfaces.

## updateChanges()
Passt die Events für die Änderungen an mit Hilfe der updateChanges-Methode des CalendarInterfaces.

## removeCalendar()
Löscht den Calendar mit Hilfe der removeCalendar-Methode des CalendarInterfaces

# CalendarInterface
Dies ist das Interface das direkt auf den Kalender zugreift.
Es besteht aus folgenden Methoden:
* createLectureEvent()
* updateChange()
* getLocation()
* deleteAllEvents()
* saveIDs()

## createLectureEvent()
Erzeugt ein Event für eine Vorlesung.

## updateChange()
Passt das Event der Vorlesung der Änderung an.

## getLocation()
Gibt den Ort der Vorlesung zurück.

## deleteAllEvents()
Löscht alle Events für die Vorlesung der übergebenen Vorlesungs ID oder alle Events aller Vorlesungen wenn nichts übergeben wird.

## saveIDs()
Speichert das Object der CalendarEventIds-Klasse, in der die EventIDs gespeichert sind, mit Hilfe des DataManager.

# CalendarEventIds
In dieser Klasse werden die EventIDs für die Vorlesungen und Änderungen gespeichert.
