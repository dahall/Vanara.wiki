# SECURITY_INFORMATION Enumeration
 

The SECURITY_INFORMATION data type identifies the object-related security information being set or queried. This security information includes:
&nbsp;<ul><li><strong>The owner of an object</strong> -</li><li><strong>The primary group of an object</strong> -</li><li><strong>The discretionary access control list (DACL) of an object</strong> -</li><li><strong>The system access control list (SACL) of an object</strong> -</li></ul>&nbsp;
**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum SECURITY_INFORMATION
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration SECURITY_INFORMATION
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinNT/SECURITY_INFORMATION.cs" title="View the source code">View Source</a><br />

## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.OWNER_SECURITY_INFORMATION">**OWNER_SECURITY_INFORMATION**</td><td>1</td><td>The owner identifier of the object is being referenced.</td></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.GROUP_SECURITY_INFORMATION">**GROUP_SECURITY_INFORMATION**</td><td>2</td><td>The primary group identifier of the object is being referenced.</td></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.DACL_SECURITY_INFORMATION">**DACL_SECURITY_INFORMATION**</td><td>4</td><td>The DACL of the object is being referenced.</td></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.SACL_SECURITY_INFORMATION">**SACL_SECURITY_INFORMATION**</td><td>8</td><td>The SACL of the object is being referenced.</td></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.LABEL_SECURITY_INFORMATION">**LABEL_SECURITY_INFORMATION**</td><td>16</td><td>The mandatory integrity label is being referenced. The mandatory integrity label is an ACE in the SACL of the object.</td></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.ATTRIBUTE_SECURITY_INFORMATION">**ATTRIBUTE_SECURITY_INFORMATION**</td><td>32</td><td>The resource properties of the object being referenced. The resource properties are stored in SYSTEM_RESOURCE_ATTRIBUTE_ACE types in the SACL of the security descriptor.</td></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.SCOPE_SECURITY_INFORMATION">**SCOPE_SECURITY_INFORMATION**</td><td>64</td><td>The Central Access Policy (CAP) identifier applicable on the object that is being referenced. Each CAP identifier is stored in a SYSTEM_SCOPED_POLICY_ID_ACE type in the SACL of the SD.</td></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.PROCESS_TRUST_LABEL_SECURITY_INFORMATION">**PROCESS_TRUST_LABEL_SECURITY_INFORMATION**</td><td>128</td><td>Reserved.</td></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.BACKUP_SECURITY_INFORMATION">**BACKUP_SECURITY_INFORMATION**</td><td>65536</td><td>All parts of the security descriptor. This is useful for backup and restore software that needs to preserve the entire security descriptor.</td></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.PROTECTED_DACL_SECURITY_INFORMATION">**PROTECTED_DACL_SECURITY_INFORMATION**</td><td>2147483648</td><td>The DACL cannot inherit access control entries (ACEs).</td></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.PROTECTED_SACL_SECURITY_INFORMATION">**PROTECTED_SACL_SECURITY_INFORMATION**</td><td>1073741824</td><td>The SACL cannot inherit ACEs.</td></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.UNPROTECTED_DACL_SECURITY_INFORMATION">**UNPROTECTED_DACL_SECURITY_INFORMATION**</td><td>536870912</td><td>The DACL inherits ACEs from the parent object.</td></tr><tr><td /><td target="F:Vanara.PInvoke.SECURITY_INFORMATION.UNPROTECTED_SACL_SECURITY_INFORMATION">**UNPROTECTED_SACL_SECURITY_INFORMATION**</td><td>268435456</td><td>The SACL inherits ACEs from the parent object.</td></tr></table>

## See Also


#### Reference
<a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />