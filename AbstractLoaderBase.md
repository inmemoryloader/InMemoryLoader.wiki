# Beschreibung 
[Credits to stackoverflow](https://stackoverflow.com/search?q=c%23+dynamic+load+dll) 

Diese abstrakte Klasse beinhaltet alles um einer Anwendung das Fliegen beizubringen. Sie wird als Basisklasse verwendet und kann 1:1 verwendet werden. Beispiele hierzu findet Ihr im Packet "InMemoryLoaderCommon : AbstractCommonBase".

***

#### Diesen Key nicht überschreiben - fake Key, nutzt der Initialisierung

<code>const string Key = AbstractComponent.Key</code>

#### Fake Key, nutzt der Initialisierung

<code>public string ApplicationKey => Key</code>

#### Aktueller Pfad - Achtung, Überschreiben bedeutet die .DLL liegt an einem anderen Ort

<code>public string AssemblyPath { get; set; }</code>

#### Beim init zu setzen

<code>public string ConsoleCulture { get; set; }</code>

#### Erstellt und Verwaltet die Komponenten

<code>public ComponentLoader ComponentLoader { get; set; }</code>

#### Gibt den aktuellen Pfad zurück

<code>public virtual string GetAssemblyPath()</code>

#### Alles initialisieren, eine neue Instanz vom Typ InMemoryloader erzeugen

<code>public virtual bool SetInMemoryLoader()</code>

#### Die Registry (zurück) setzen

<code>public virtual bool SetClassRegistry()</code>

#### Die Culture (neu) setzen

<code>public virtual bool SetCulture(</code>

#### Eine Methode asynchron feuern

<code>public dynamic InvokeMethodAsync(IDynamicClassInfo classInfo, string paramObject, object[] paramArgs)</code>

#### Eine Methode synchron feuern

<code>public dynamic InvokeMethod(IDynamicClassInfo classInfo, string paramObject, object[] paramArgs</code>

#### Eine Komponente asynchron initialisieren

<code>public dynamic InitComponentAsync(IDynamicClassSetup classSetup, object[] paramArgs</code>

#### Eine Komponente synchron initialisieren

<code>public dynamic InitComponent(IDynamicClassSetup classSetup, object[] paramArgs)</code>