# Beschreibung

<code>IDictionary<IDynamicClassSetup, IDynamicClassInfo> ComponentRegistry { get; set; }</code>

<code>static ComponentLoader Instance { get; }</code>

<code>bool InitClassRegistry()</code>

<code>object InitComponent(IDynamicClassSetup classSetup, object[] paramArgs)</code>

<code>dynamic InvokeMethod(IDynamicClassInfo classInfo, string methodName, object[] paramArgs)</code>

<code>dynamic InvokeMethod(string assemblyName, string className, string methodName, object[] paramArgs)</code>

<code>bool ClassExists(string paramClassName)</code>

<code>IDynamicClassInfo GetClassReference(string assemblyName, string className)</code>

<code>IDynamicClassInfo GetClassReference(string paramClassName)</code>