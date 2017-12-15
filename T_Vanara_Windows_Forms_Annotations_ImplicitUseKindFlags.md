# ImplicitUseKindFlags Enumeration
 

\[Missing <summary> documentation for "T:Vanara.Windows.Forms.Annotations.ImplicitUseKindFlags"\]

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms_Annotations">Vanara.Windows.Forms.Annotations</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum ImplicitUseKindFlags
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration ImplicitUseKindFlags
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.ImplicitUseKindFlags.Default">**Default**</td><td>7</td><td /></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.ImplicitUseKindFlags.Access">**Access**</td><td>1</td><td>Only entity marked with attribute considered used.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.ImplicitUseKindFlags.Assign">**Assign**</td><td>2</td><td>Indicates implicit assignment to a member.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.ImplicitUseKindFlags.InstantiatedWithFixedConstructorSignature">**InstantiatedWithFixedConstructorSignature**</td><td>4</td><td>Indicates implicit instantiation of a type with fixed constructor signature. That means any unused constructor parameters won't be reported as such.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.ImplicitUseKindFlags.InstantiatedNoFixedConstructorSignature">**InstantiatedNoFixedConstructorSignature**</td><td>8</td><td>Indicates implicit instantiation of a type.</td></tr></table>

## See Also


#### Reference
<a href="N_Vanara_Windows_Forms_Annotations">Vanara.Windows.Forms.Annotations Namespace</a><br />