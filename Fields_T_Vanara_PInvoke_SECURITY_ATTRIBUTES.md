# SECURITY_ATTRIBUTES Fields
 

The <a href="T_Vanara_PInvoke_SECURITY_ATTRIBUTES">SECURITY_ATTRIBUTES</a> type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_SECURITY_ATTRIBUTES_bInheritHandle">bInheritHandle</a></td><td>
A Boolean value that specifies whether the returned handle is inherited when a new process is created. If this member is TRUE, the new process inherits the handle.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_SECURITY_ATTRIBUTES_lpSecurityDescriptor">lpSecurityDescriptor</a></td><td>
A pointer to a SECURITY_DESCRIPTOR structure that controls access to the object. If the value of this member is NULL, the object is assigned the default security descriptor associated with the access token of the calling process. This is not the same as granting access to everyone by assigning a NULL discretionary access control list (DACL). By default, the default DACL in the access token of a process allows access only to the user represented by the access token.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_SECURITY_ATTRIBUTES_nLength">nLength</a></td><td>
The size, in bytes, of this structure. Set this value to the size of the SECURITY_ATTRIBUTES structure.</td></tr></table>&nbsp;
<a href="#security_attributes-fields">Back to Top</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_SECURITY_ATTRIBUTES">SECURITY_ATTRIBUTES Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />