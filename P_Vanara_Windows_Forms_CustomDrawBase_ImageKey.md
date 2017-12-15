# CustomDrawBase.ImageKey Property 
 

Gets or sets the key accessor for the image in the <a href="P_Vanara_Windows_Forms_CustomDrawBase_ImageList">ImageList</a>.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
[TypeConverterAttribute(typeof(ImageKeyConverter))]
public string ImageKey { get; set; }
```

**VB**<br />
``` VB
<TypeConverterAttribute(GetType(ImageKeyConverter))>
Public Property ImageKey As String
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/CustomDrawBase.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string representing the key of the image.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CustomDrawBase">CustomDrawBase Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />