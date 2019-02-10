# Beschreibung 
[Credits to stackoverflow](https://stackoverflow.com/search?q=c%23+dynamic+load+dll) 

Mit dieser abstrakten Klasse werden alle benötigten Funktionen zur Verfügung gestellt die benötigt werden das Ganze zum fliegen zu kriegen. 

<code>const string Key = AbstractComponent.Key</code>

<code>public string ApplicationKey => Key</code>

<code>public string AssemblyPath { get; set; }</code>

<code>public string ConsoleCulture { get; set; }</code>

<code>public ComponentLoader ComponentLoader { get; set; }</code>

<code>public virtual string GetAssemblyPath()</code>

<code>public virtual bool SetInMemoryLoader()</code>

<code>public virtual bool SetClassRegistry()</code>

<code>public virtual bool SetCulture(</code>

<code>public dynamic InvokeMethodAsync(IDynamicClassInfo classInfo, string paramObject, object[] paramArgs)</code>

<code>public dynamic InvokeMethod(IDynamicClassInfo classInfo, string paramObject, object[] paramArgs</code>

<code>public dynamic InitComponentAsync(IDynamicClassSetup classSetup, object[] paramArgs</code>

<code>public dynamic InitComponent(IDynamicClassSetup classSetup, object[] paramArgs)</code>