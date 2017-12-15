# EnumExtensions.SetFlags(*T*) Method (*T*, *T*, Boolean)
 

Set or unsets flags in a referenced enumerated value.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void SetFlags<T>(
	ref T flags,
	T flag,
	bool set = true
)
where T : struct, new(), IConvertible

```

**VB**<br />
``` VB
Public Shared Sub SetFlags(Of T As {Structure, New, IConvertible}) ( 
	ByRef flags As T,
	flag As T,
	Optional set As Boolean = true
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/EnumExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>flags</dt><dd>Type: *T*<br />A reference to an enumerated value.</dd><dt>flag</dt><dd>Type: *T*<br />The flag to set or unset.</dd><dt>set (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` sets the flag; otherwise the flag is unset.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The enumerated type.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Extensions_EnumExtensions">EnumExtensions Class</a><br /><a href="Overload_Vanara_Extensions_EnumExtensions_SetFlags">SetFlags Overload</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />