# TaskDialog.TaskDialogButtonCollection(*T*)&nbsp;Explicit Conversion (TaskDialog.TaskDialogButtonCollection(*T*) to IntPtr)
 

Explicitly converts the <a href="T_Vanara_Windows_Forms_TaskDialog_TaskDialogButtonCollection_1">TaskDialog.TaskDialogButtonCollection(T)</a> to an in-memory array.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static explicit operator IntPtr (
	TaskDialog.TaskDialogButtonCollection<T> c
)
```

**VB**<br />
``` VB
Public Shared Narrowing Operator CType ( 
	c As TaskDialog.TaskDialogButtonCollection(Of T)
) As IntPtr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/TaskDialog/TaskDialog.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>c</dt><dd>Type: <a href="T_Vanara_Windows_Forms_TaskDialog_TaskDialogButtonCollection_1">Vanara.Windows.Forms.TaskDialog.TaskDialogButtonCollection</a>(<a href="T_Vanara_Windows_Forms_TaskDialog_TaskDialogButtonCollection_1">*T*</a>)<br />The <a href="T_Vanara_Windows_Forms_TaskDialog_TaskDialogButtonCollection_1">TaskDialog.TaskDialogButtonCollection(T)</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />An IntPtr pointing to a marshaled memory pointer of the array created with AllocHGlobal. This does not need to be freed as the class maintains it.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_TaskDialog_TaskDialogButtonCollection_1">TaskDialog.TaskDialogButtonCollection(T) Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />