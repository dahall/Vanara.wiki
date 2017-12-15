# StringHelper Class
 

A safe class that represents an object that is pinned in memory.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.Extensions.StringHelper<br />
**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static class StringHelper
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class StringHelper
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/StringHelper.cs" title="View the source code">View Source</a><br />
The StringHelper type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_StringHelper_AllocChars">AllocChars</a></td><td>
Allocates a block of memory allocated from the unmanaged COM task allocator sufficient to hold the number of specified characters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_StringHelper_AllocSecureString">AllocSecureString</a></td><td>
Copies the contents of a managed <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> object to a block of memory allocated from the unmanaged COM task allocator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_StringHelper_AllocString">AllocString</a></td><td>
Copies the contents of a managed String to a block of memory allocated from the unmanaged COM task allocator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_StringHelper_FreeString">FreeString</a></td><td>
Frees a block of memory allocated by the unmanaged COM task memory allocator for a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_StringHelper_GetByteCount">GetByteCount</a></td><td>
Gets the number of bytes required to store the string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_StringHelper_GetBytes">GetBytes</a></td><td>
Gets the encoded bytes for a string including an optional null terminator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_StringHelper_GetCharSize">GetCharSize</a></td><td>
Gets the size of a character defined by the supplied <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">CharSet</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_StringHelper_GetString">GetString</a></td><td>
Allocates a managed String and copies all characters up to the first null character from a string stored in unmanaged memory into it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_StringHelper_RefreshString">RefreshString</a></td><td>
Refreshes the memory block from the unmanaged COM task allocator and copies the contents of a new managed String.</td></tr></table>&nbsp;
<a href="#stringhelper-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">System.IDisposable</a><br />