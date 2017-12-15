# CustomDrawBase.SetField(*T*) Method 
 

Sets a field value to the new value. If the value has changed, the <a href="E_Vanara_Windows_Forms_CustomDrawBase_PropertyChanged">PropertyChanged</a> event is raised and the control will optionally be invalidated.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected virtual bool SetField<T>(
	ref T field,
	T value,
	string propertyName,
	bool invalidateOnSet = true,
	Action<T> validate = null
)
where T : struct, new()

```

**VB**<br />
``` VB
Protected Overridable Function SetField(Of T As {Structure, New}) ( 
	ByRef field As T,
	value As T,
	propertyName As String,
	Optional invalidateOnSet As Boolean = true,
	Optional validate As Action(Of T) = Nothing
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/CustomDrawBase.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>field</dt><dd>Type: *T*<br />A reference to the field.</dd><dt>value</dt><dd>Type: *T*<br />The new value.</dd><dt>propertyName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the property.</dd><dt>invalidateOnSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` the control is invalidated if this is a changed value.</dd><dt>validate (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(*T*)<br />An optional action function that is called when it is determined that this is a changed value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the field.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the value has been changed; otherwise `false`.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CustomDrawBase">CustomDrawBase Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />