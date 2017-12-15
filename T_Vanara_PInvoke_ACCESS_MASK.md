# ACCESS_MASK Enumeration
 

Access flags.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum ACCESS_MASK
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration ACCESS_MASK
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinNT/ACCESS_MASK.cs" title="View the source code">View Source</a><br />

## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.DELETE">**DELETE**</td><td>65536</td><td>The right to delete the object.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.READ_CONTROL">**READ_CONTROL**</td><td>131072</td><td>The right to read the information in the object's security descriptor, not including the information in the system access control list (SACL).</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.WRITE_DAC">**WRITE_DAC**</td><td>262144</td><td>The right to modify the discretionary access control list (DACL) in the object's security descriptor.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.WRITE_OWNER">**WRITE_OWNER**</td><td>524288</td><td>The right to change the owner in the object's security descriptor.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.SYNCHRONIZE">**SYNCHRONIZE**</td><td>1048576</td><td>The right to use the object for synchronization. This enables a thread to wait until the object is in the signaled state. Some object types do not support this access right.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.STANDARD_RIGHTS_REQUIRED">**STANDARD_RIGHTS_REQUIRED**</td><td>983040</td><td>Combines DELETE, READ_CONTROL, WRITE_DAC, and WRITE_OWNER access.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.STANDARD_RIGHTS_READ">**STANDARD_RIGHTS_READ**</td><td>131072</td><td>Currently defined to equal READ_CONTROL.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.STANDARD_RIGHTS_WRITE">**STANDARD_RIGHTS_WRITE**</td><td>131072</td><td>Currently defined to equal READ_CONTROL.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.STANDARD_RIGHTS_EXECUTE">**STANDARD_RIGHTS_EXECUTE**</td><td>131072</td><td>Currently defined to equal READ_CONTROL.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.STANDARD_RIGHTS_ALL">**STANDARD_RIGHTS_ALL**</td><td>2031616</td><td>Combines DELETE, READ_CONTROL, WRITE_DAC, WRITE_OWNER, and SYNCHRONIZE access.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.SPECIFIC_RIGHTS_ALL">**SPECIFIC_RIGHTS_ALL**</td><td>65535</td><td>The specific rights all</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.ACCESS_SYSTEM_SECURITY">**ACCESS_SYSTEM_SECURITY**</td><td>16777216</td><td>Controls the ability to get or set the SACL in an object's security descriptor. The system grants this access right only if the SE_SECURITY_NAME privilege is enabled in the access token of the requesting thread.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.MAXIMUM_ALLOWED">**MAXIMUM_ALLOWED**</td><td>33554432</td><td>Request that the object be opened with all the access rights that are valid for the caller.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.GENERIC_READ">**GENERIC_READ**</td><td>2147483648</td><td>Read access.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.GENERIC_WRITE">**GENERIC_WRITE**</td><td>1073741824</td><td>Write access.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.GENERIC_EXECUTE">**GENERIC_EXECUTE**</td><td>536870912</td><td>Execute access.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ACCESS_MASK.GENERIC_ALL">**GENERIC_ALL**</td><td>268435456</td><td>All possible access rights.</td></tr></table>

## See Also


#### Reference
<a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />