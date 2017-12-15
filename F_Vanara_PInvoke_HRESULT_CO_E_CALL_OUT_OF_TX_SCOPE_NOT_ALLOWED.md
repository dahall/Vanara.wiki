# HRESULT.CO_E_CALL_OUT_OF_TX_SCOPE_NOT_ALLOWED Field
 

The component attempted to make a cross-context call between invocations of EnterTransactionScope and ExitTransactionScope. This is not allowed. Cross-context calls cannot be made while inside a transaction scope.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public const uint CO_E_CALL_OUT_OF_TX_SCOPE_NOT_ALLOWED = 2147803184
```

**VB**<br />
``` VB
Public Const CO_E_CALL_OUT_OF_TX_SCOPE_NOT_ALLOWED As UInteger = 2147803184
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/HRESULT.cs" title="View the source code">View Source</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_HRESULT">HRESULT Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />