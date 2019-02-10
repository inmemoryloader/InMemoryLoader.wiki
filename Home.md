## Beschreibung 
Jede InMemoryLoader-Komponente ist nach einem bestimmten Pattern aufzubauen, zuerst scheint es ungewöhnlich so viel zusätzlichen Code zu schreiben um Klasse X/Y ausführen zu können. Spätestens nach InMemmoryLoaderCommon ist es jedoch klar sein wieso weshalb warum... 

# Inhalt InMemoryLoader .DLL
InMemoryLoaderBase ist die Basis einer Komponente – Daten, Funktionen, Business-Logik – mit folgenden Objekten werden die Instanzen davon verwaltet.

Die Objekte **_AbstractLoaderBase_** und **_ComponentLoader_** enthalten alle Funtionen um die initialisierten abstrakten Komponenten **_AbstractComponent_** im Programm – Console, Web, Wpf - auszuführen, die Instanzen bleiben organisiert. 