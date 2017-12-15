# BufferedPaint.PaintAction(*TState*, *TParam*) Delegate
 

\[Missing <summary> documentation for "T:Vanara.Drawing.BufferedPaint.PaintAction`2"\]

**Namespace:**&nbsp;<a href="N_Vanara_Drawing">Vanara.Drawing</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public delegate void PaintAction<in TState, in TParam>(
	Graphics graphics,
	Rectangle bounds,
	TState currentState,
	TParam data
)

```

**VB**<br />
``` VB
Public Delegate Sub PaintAction(Of In TState, In TParam) ( 
	graphics As Graphics,
	bounds As Rectangle,
	currentState As TState,
	data As TParam
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Drawing/BufferedPaint.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>graphics</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">System.Drawing.Graphics</a><br /></dd><dt>bounds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br /></dd><dt>currentState</dt><dd>Type: *TState*<br /></dd><dt>data</dt><dd>Type: *TParam*<br /></dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TState</dt><dd>\[Missing <typeparam name="TState"/> documentation for "T:Vanara.Drawing.BufferedPaint.PaintAction`2"\]</dd><dt>TParam</dt><dd>\[Missing <typeparam name="TParam"/> documentation for "T:Vanara.Drawing.BufferedPaint.PaintAction`2"\]</dd></dl>

## See Also


#### Reference
<a href="N_Vanara_Drawing">Vanara.Drawing Namespace</a><br />