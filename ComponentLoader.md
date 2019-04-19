# Beschreibung

#### Private Collection die alle registrierten Komponenten enthällt. 

<code>IDictionary<IDynamicClassSetup, IDynamicClassInfo> ComponentRegistry { get; set; }</code>

#### Die singleton Instanz der Komponente "InMemoryLoader"

<code>static ComponentLoader Instance { get; }</code>

#### Wurde die Registry initialisiert?

<code>bool InitClassRegistry()</code>

<code>object InitComponent(IDynamicClassSetup classSetup, object[] paramArgs)</code>

<code>dynamic InvokeMethod(IDynamicClassInfo classInfo, string methodName, object[] paramArgs)</code>

<code>dynamic InvokeMethod(string assemblyName, string className, string methodName, object[] paramArgs)</code>

<code>bool ClassExists(string paramClassName)</code>

<code>IDynamicClassInfo GetClassReference(string assemblyName, string className)</code>

<code>IDynamicClassInfo GetClassReference(string paramClassName)</code>