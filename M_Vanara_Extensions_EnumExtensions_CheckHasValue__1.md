# EnumExtensions.CheckHasValue(*T*) Method 
 

Throws an exception if a flag value does not exist in a specified enumeration.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static void CheckHasValue<T>(
	T value,
	string argName = null
)

```

**VB**<br />
``` VB
Public Shared Sub CheckHasValue(Of T) ( 
	value As T,
	Optional argName As String = Nothing
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/EnumExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />The value to check.</dd><dt>argName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument to display in the exception. "value" is used if no value or `null` is supplied.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The enumerated type.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/eeh58hzz" target="_blank">InvalidEnumArgumentException</a></td><td /></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Extensions_EnumExtensions">EnumExtensions Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />