# CredentialsDialog.AuthenticationPackage Property 
 

`Windows Vista and later:` On input, the value of this parameter is used to specify the authentication package for which the credentials are serialized. 
To get the appropriate value to use for this parameter on input, call the LsaLookupAuthenticationPackage function and use the value of the AuthenticationPackage parameter of that function.

On output, this parameter specifies the authentication package for which the credentials in the ppvOutAuthBuffer buffer are serialized.


**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public uint AuthenticationPackage { get; set; }
```

**VB**<br />
``` VB
Public Property AuthenticationPackage As UInteger
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/CredentialsDialog/CredentialsDialog.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />The authentication package.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CredentialsDialog">CredentialsDialog Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />