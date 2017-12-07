# UAC Methods
 

The <a href="T_Vanara_Security_UAC">UAC</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Security_UAC_CanElevate">CanElevate</a></td><td>
Determines whether the provided process can be elevated. Effectively, this checks that UAC is available and that the process is running under an account that belongs to the Administrators group.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Security_UAC_IsElevated">IsElevated</a></td><td>
Determines whether the specified process is elevated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Security_UAC_IsEnabled">IsEnabled</a></td><td>
Determines whether UAC is enabled on this system.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Security_UAC_IsRunningAsAdmin">IsRunningAsAdmin</a></td><td>
The function checks whether the primary access token of the process belongs to user account that is a member of the local Administrators group, even if it currently is not elevated.</td></tr></table>&nbsp;
<a href="#uac-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Vanara_Security_UAC">UAC Class</a><br /><a href="N_Vanara_Security">Vanara.Security Namespace</a><br />