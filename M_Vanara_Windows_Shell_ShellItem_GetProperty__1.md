# ShellItem.GetProperty(*T*) Method 
 

Gets the property specified by *key*.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public T GetProperty<T>(
	PROPERTYKEY key,
	T defValue = null
)

```

**VB**<br />
``` VB
Public Function GetProperty(Of T) ( 
	key As PROPERTYKEY,
	Optional defValue As T = Nothing
) As T
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellItem.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: PROPERTYKEY<br />The property key.</dd><dt>defValue (Optional)</dt><dd>Type: *T*<br />The default value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Property type</dd></dl>

#### Return Value
Type: *T*<br />The value of the property or *defValue* if not found.

## See Also


#### Reference
<a href="T_Vanara_Windows_Shell_ShellItem">ShellItem Class</a><br /><a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />