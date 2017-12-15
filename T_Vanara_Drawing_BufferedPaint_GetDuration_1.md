# BufferedPaint.GetDuration(*TState*) Delegate
 

\[Missing <summary> documentation for "T:Vanara.Drawing.BufferedPaint.GetDuration`1"\]

**Namespace:**&nbsp;<a href="N_Vanara_Drawing">Vanara.Drawing</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public delegate int GetDuration<in TState>(
	TState oldState,
	TState newState
)

```

**VB**<br />
``` VB
Public Delegate Function GetDuration(Of In TState) ( 
	oldState As TState,
	newState As TState
) As Integer
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Drawing/BufferedPaint.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>oldState</dt><dd>Type: *TState*<br /></dd><dt>newState</dt><dd>Type: *TState*<br /></dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TState</dt><dd>\[Missing <typeparam name="TState"/> documentation for "T:Vanara.Drawing.BufferedPaint.GetDuration`1"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## See Also


#### Reference
<a href="N_Vanara_Drawing">Vanara.Drawing Namespace</a><br />