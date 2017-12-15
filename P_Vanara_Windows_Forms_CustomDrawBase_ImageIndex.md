# CustomDrawBase.ImageIndex Property 
 

Gets or sets the image list index value of the image displayed on the button control.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
[TypeConverterAttribute(typeof(ImageIndexConverter))]
public int ImageIndex { get; set; }
```

**VB**<br />
``` VB
<TypeConverterAttribute(GetType(ImageIndexConverter))>
Public Property ImageIndex As Integer
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/CustomDrawBase.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A zero-based index, which represents the image position in an <a href="P_Vanara_Windows_Forms_CustomDrawBase_ImageList">ImageList</a>. The default is -1.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CustomDrawBase">CustomDrawBase Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />