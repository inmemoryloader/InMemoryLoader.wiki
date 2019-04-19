# Beschreibung

#### Private Collection die alle registrierten Komponenten enthällt. 

<code>IDictionary<IDynamicClassSetup, IDynamicClassInfo> ComponentRegistry { get; set; }</code>

#### Die singleton Instanz der Komponente "InMemoryLoader"

<code>static ComponentLoader Instance { get; }</code>

#### Wurde die Registry initialisiert?

<code>bool InitClassRegistry()</code>

#### Eine Komponente synchron initialisieren

<code>object InitComponent(IDynamicClassSetup classSetup, object[] paramArgs)</code>

#### Eine Methode synchron ausführen, Klassenobjekt als Argument übergeben

<code>dynamic InvokeMethod(IDynamicClassInfo classInfo, string methodName, object[] paramArgs)</code>

#### Eine Methode synchron ausführen, Assembly Pfad als Argument übergeben

<code>dynamic InvokeMethod(string assemblyName, string className, string methodName, object[] paramArgs)</code>

#### Wurde die Klasse registriert?

<code>bool ClassExists(string paramClassName)</code>

#### Gibt die Klasse als ClassInfo Objekt zurück, falls die Klasse noch nicht registriert wurde, geschieht dies hiermit automatisch

<code>IDynamicClassInfo GetClassReference(string assemblyName, string className)</code>

#### Gibt die Klasse als ClassInfo Objekt zurück, falls die Klasse noch nicht registriert wurde, geschieht dies hiermit automatisch

<code>IDynamicClassInfo GetClassReference(string paramClassName)</code>