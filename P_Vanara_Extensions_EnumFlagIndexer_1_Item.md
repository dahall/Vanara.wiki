# EnumFlagIndexer(*TEnum*).Item Property 
 

Gets or sets the specified flag.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public bool this[
	TEnum flag
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	flag As TEnum
) As Boolean
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/EnumFlagIndexer.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>flag</dt><dd>Type: <a href="T_Vanara_Extensions_EnumFlagIndexer_1">*TEnum*</a><br />A value in the enumerated type to check.</dd></dl>

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />A boolean value representing the presence of the specified enumerated flag.

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the flag is set; `false` otherwise.

## See Also


#### Reference
<a href="T_Vanara_Extensions_EnumFlagIndexer_1">EnumFlagIndexer(TEnum) Structure</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />