# OverlappedAsync Class
 

Helper methods to work with asynchronous methods using <a href="http://msdn2.microsoft.com/en-us/library/7hyt05sc" target="_blank">NativeOverlapped</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.PInvoke.OverlappedAsync<br />
**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static class OverlappedAsync
```

**VB**<br />
``` VB
Public NotInheritable Class OverlappedAsync
```

The OverlappedAsync type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_OverlappedAsync_EndOverlappedFunction">EndOverlappedFunction</a></td><td>
Cleans up at the end of the <a href="http://msdn2.microsoft.com/en-us/library/a059s071" target="_blank">Pack(IOCompletionCallback, Object)</a> callback method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_OverlappedAsync_EvaluateOverlappedFunction">EvaluateOverlappedFunction</a></td><td>
Cleans up and handles end of 'Begin' method and handles immediate return values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_OverlappedAsync_SetupOverlappedFunction">SetupOverlappedFunction</a></td><td>
Setups the class that holds the overlapped call details. Use at the start of the 'Begin' method.</td></tr></table>&nbsp;
<a href="#overlappedasync-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />