# SystemSecurity Methods
 

The <a href="T_Vanara_Security_AccessControl_SystemSecurity">SystemSecurity</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_SystemSecurity_Dispose">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_SystemSecurity_EnumerateAccountsWithRight">EnumerateAccountsWithRight(String)</a></td><td>
Enumerates the accounts with the specified privilege. Requires the <a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">LookupNames</a> and <a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">ViewLocalInformation</a> rights.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_SystemSecurity_EnumerateAccountsWithRight_1">EnumerateAccountsWithRight(SystemPrivilege)</a></td><td>
Enumerates the accounts with the specified privilege. Requires the <a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">LookupNames</a> and <a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">ViewLocalInformation</a> rights.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_SystemSecurity_GetAccountInfo_2">GetAccountInfo(String)</a></td><td>
Looks up an account name and returns information about it in a <a href="T_Vanara_Security_AccessControl_SystemSecurity_SystemAccountInfo">SystemSecurity.SystemAccountInfo</a> class. Requires the <a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">LookupNames</a> right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_SystemSecurity_GetAccountInfo_1">GetAccountInfo(Boolean, String[])</a></td><td>
Looks up a list of account names and returns information about each in a <a href="T_Vanara_Security_AccessControl_SystemSecurity_SystemAccountInfo">SystemSecurity.SystemAccountInfo</a> class. Requires the <a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">LookupNames</a> right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_SystemSecurity_GetAccountInfo">GetAccountInfo(Boolean, Boolean, SecurityIdentifier[])</a></td><td>
Looks up a list of account names and returns information about each in a <a href="T_Vanara_Security_AccessControl_SystemSecurity_SystemAccountInfo">SystemSecurity.SystemAccountInfo</a> class. Requires the <a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">LookupNames</a> right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_SystemSecurity_GetAvailableCAPIDs">GetAvailableCAPIDs</a></td><td>
Gets an enumeration of central access policies (CAPs) identifiers (CAPIDs) of all the CAPs applied on this system.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_SystemSecurity_UserLogonRights">UserLogonRights</a></td><td>
Gets the system access for the specified user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_SystemSecurity_UserPrivileges">UserPrivileges</a></td><td>
Gets the account rights for the specified user.</td></tr></table>&nbsp;
<a href="#systemsecurity-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_GetPropertyValue__1">GetPropertyValue(T)</a></td><td>
Gets a named property value from an object.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod">InvokeMethod(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod_1">InvokeMethod(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1">InvokeMethod(T)(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1_1">InvokeMethod(T)(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr></table>&nbsp;
<a href="#systemsecurity-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_SystemSecurity">SystemSecurity Class</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />