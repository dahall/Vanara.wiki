# ControlExtension.GetMessageString Method 
 

Gets a string using a message pattern that asks for the string length by sending a GetXXXLen message and then a GetXXXText message.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static string GetMessageString(
	this Control ctrl,
	uint getLenMsg,
	uint getTextMsg
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetMessageString ( 
	ctrl As Control,
	getLenMsg As UInteger,
	getTextMsg As UInteger
) As String
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/ControlExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ctrl</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/36cd312w" target="_blank">System.Windows.Forms.Control</a><br />The control.</dd><dt>getLenMsg</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The window message identifier for retrieving the string length.</dd><dt>getTextMsg</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The window message identifier for retrieving the string.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string result from the message call.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/36cd312w" target="_blank">Control</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_ControlExtension">ControlExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />