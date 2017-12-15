# MacroAttribute.Editable Property 
 

Allows specifying which occurrence of the target parameter becomes editable when the template is deployed.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms_Annotations">Vanara.Windows.Forms.Annotations</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public int Editable { get; set; }
```

**VB**<br />
``` VB
Public Property Editable As Integer
	Get
	Set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
If the target parameter is used several times in the template, only one occurrence becomes editable; other occurrences are changed synchronously. To specify the zero-based index of the editable occurrence, use values >= 0. To make the parameter non-editable when the template is expanded, use -1.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_Annotations_MacroAttribute">MacroAttribute Class</a><br /><a href="N_Vanara_Windows_Forms_Annotations">Vanara.Windows.Forms.Annotations Namespace</a><br />