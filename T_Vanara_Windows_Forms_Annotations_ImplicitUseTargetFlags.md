# ImplicitUseTargetFlags Enumeration
 

Specify what is considered used implicitly when marked with <a href="T_Vanara_Windows_Forms_Annotations_MeansImplicitUseAttribute">MeansImplicitUseAttribute</a> or <a href="T_Vanara_Windows_Forms_Annotations_UsedImplicitlyAttribute">UsedImplicitlyAttribute</a>.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms_Annotations">Vanara.Windows.Forms.Annotations</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum ImplicitUseTargetFlags
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration ImplicitUseTargetFlags
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.ImplicitUseTargetFlags.Default">**Default**</td><td>1</td><td /></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.ImplicitUseTargetFlags.Itself">**Itself**</td><td>1</td><td /></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.ImplicitUseTargetFlags.Members">**Members**</td><td>2</td><td>Members of entity marked with attribute are considered used.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.ImplicitUseTargetFlags.WithMembers">**WithMembers**</td><td>3</td><td>Entity marked with attribute and all its members considered used.</td></tr></table>

## See Also


#### Reference
<a href="N_Vanara_Windows_Forms_Annotations">Vanara.Windows.Forms.Annotations Namespace</a><br />