# ResourceFile.GetResourceData Method 
 

Get binary image of the specified resource.

**Namespace:**&nbsp;<a href="N_Vanara_Resources">Vanara.Resources</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public byte[] GetResourceData(
	SafeResourceId name,
	ResourceType resourceType
)
```

**VB**<br />
``` VB
Public Function GetResourceData ( 
	name As SafeResourceId,
	resourceType As ResourceType
) As Byte()
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Resources/ResourceFile.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="T_Vanara_PInvoke_SafeResourceId">Vanara.PInvoke.SafeResourceId</a><br />The resource name.</dd><dt>resourceType</dt><dd>Type: <a href="T_Vanara_PInvoke_ResourceType">Vanara.PInvoke.ResourceType</a><br />Type of the resource.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />Binary image of the resource.

## See Also


#### Reference
<a href="T_Vanara_Resources_ResourceFile">ResourceFile Class</a><br /><a href="N_Vanara_Resources">Vanara.Resources Namespace</a><br />