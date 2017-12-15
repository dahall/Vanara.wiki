# CollectionAccessType Enumeration
 

\[Missing <summary> documentation for "T:Vanara.Windows.Forms.Annotations.CollectionAccessType"\]

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms_Annotations">Vanara.Windows.Forms.Annotations</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum CollectionAccessType
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration CollectionAccessType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.CollectionAccessType.None">**None**</td><td>0</td><td>Method does not use or modify content of the collection.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.CollectionAccessType.Read">**Read**</td><td>1</td><td>Method only reads content of the collection but does not modify it.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.CollectionAccessType.ModifyExistingContent">**ModifyExistingContent**</td><td>2</td><td>Method can change content of the collection but does not add new elements.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.Annotations.CollectionAccessType.UpdatedContent">**UpdatedContent**</td><td>6</td><td>Method can add new elements to the collection.</td></tr></table>

## See Also


#### Reference
<a href="N_Vanara_Windows_Forms_Annotations">Vanara.Windows.Forms.Annotations Namespace</a><br />