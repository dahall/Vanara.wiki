# BufferedPaint.PaintAnimation(*TState*) Method (Graphics, IWin32Window, Rectangle, BufferedPaint.PaintAction(*TState*, Int32), *TState*, *TState*, BufferedPaint.GetDuration(*TState*))
 

\[Missing <summary> documentation for "M:Vanara.Drawing.BufferedPaint.PaintAnimation``1(System.Drawing.Graphics,System.Windows.Forms.IWin32Window,System.Drawing.Rectangle,Vanara.Drawing.BufferedPaint.PaintAction{``0,System.Int32},``0,``0,Vanara.Drawing.BufferedPaint.GetDuration{``0})"\]

**Namespace:**&nbsp;<a href="N_Vanara_Drawing">Vanara.Drawing</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void PaintAnimation<TState>(
	Graphics graphics,
	IWin32Window ctrl,
	Rectangle bounds,
	BufferedPaint.PaintAction<TState, int> paintAction,
	TState currentState,
	TState newState,
	BufferedPaint.GetDuration<TState> getDuration
)

```

**VB**<br />
``` VB
Public Shared Sub PaintAnimation(Of TState) ( 
	graphics As Graphics,
	ctrl As IWin32Window,
	bounds As Rectangle,
	paintAction As BufferedPaint.PaintAction(Of TState, Integer),
	currentState As TState,
	newState As TState,
	getDuration As BufferedPaint.GetDuration(Of TState)
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Drawing/BufferedPaint.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>graphics</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">System.Drawing.Graphics</a><br />\[Missing <param name="graphics"/> documentation for "M:Vanara.Drawing.BufferedPaint.PaintAnimation``1(System.Drawing.Graphics,System.Windows.Forms.IWin32Window,System.Drawing.Rectangle,Vanara.Drawing.BufferedPaint.PaintAction{``0,System.Int32},``0,``0,Vanara.Drawing.BufferedPaint.GetDuration{``0})"\]</dd><dt>ctrl</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/215475ec" target="_blank">System.Windows.Forms.IWin32Window</a><br />\[Missing <param name="ctrl"/> documentation for "M:Vanara.Drawing.BufferedPaint.PaintAnimation``1(System.Drawing.Graphics,System.Windows.Forms.IWin32Window,System.Drawing.Rectangle,Vanara.Drawing.BufferedPaint.PaintAction{``0,System.Int32},``0,``0,Vanara.Drawing.BufferedPaint.GetDuration{``0})"\]</dd><dt>bounds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />\[Missing <param name="bounds"/> documentation for "M:Vanara.Drawing.BufferedPaint.PaintAnimation``1(System.Drawing.Graphics,System.Windows.Forms.IWin32Window,System.Drawing.Rectangle,Vanara.Drawing.BufferedPaint.PaintAction{``0,System.Int32},``0,``0,Vanara.Drawing.BufferedPaint.GetDuration{``0})"\]</dd><dt>paintAction</dt><dd>Type: <a href="T_Vanara_Drawing_BufferedPaint_PaintAction_2">Vanara.Drawing.BufferedPaint.PaintAction</a>(*TState*, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />\[Missing <param name="paintAction"/> documentation for "M:Vanara.Drawing.BufferedPaint.PaintAnimation``1(System.Drawing.Graphics,System.Windows.Forms.IWin32Window,System.Drawing.Rectangle,Vanara.Drawing.BufferedPaint.PaintAction{``0,System.Int32},``0,``0,Vanara.Drawing.BufferedPaint.GetDuration{``0})"\]</dd><dt>currentState</dt><dd>Type: *TState*<br />\[Missing <param name="currentState"/> documentation for "M:Vanara.Drawing.BufferedPaint.PaintAnimation``1(System.Drawing.Graphics,System.Windows.Forms.IWin32Window,System.Drawing.Rectangle,Vanara.Drawing.BufferedPaint.PaintAction{``0,System.Int32},``0,``0,Vanara.Drawing.BufferedPaint.GetDuration{``0})"\]</dd><dt>newState</dt><dd>Type: *TState*<br />\[Missing <param name="newState"/> documentation for "M:Vanara.Drawing.BufferedPaint.PaintAnimation``1(System.Drawing.Graphics,System.Windows.Forms.IWin32Window,System.Drawing.Rectangle,Vanara.Drawing.BufferedPaint.PaintAction{``0,System.Int32},``0,``0,Vanara.Drawing.BufferedPaint.GetDuration{``0})"\]</dd><dt>getDuration</dt><dd>Type: <a href="T_Vanara_Drawing_BufferedPaint_GetDuration_1">Vanara.Drawing.BufferedPaint.GetDuration</a>(*TState*)<br />\[Missing <param name="getDuration"/> documentation for "M:Vanara.Drawing.BufferedPaint.PaintAnimation``1(System.Drawing.Graphics,System.Windows.Forms.IWin32Window,System.Drawing.Rectangle,Vanara.Drawing.BufferedPaint.PaintAction{``0,System.Int32},``0,``0,Vanara.Drawing.BufferedPaint.GetDuration{``0})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TState</dt><dd>\[Missing <typeparam name="TState"/> documentation for "M:Vanara.Drawing.BufferedPaint.PaintAnimation``1(System.Drawing.Graphics,System.Windows.Forms.IWin32Window,System.Drawing.Rectangle,Vanara.Drawing.BufferedPaint.PaintAction{``0,System.Int32},``0,``0,Vanara.Drawing.BufferedPaint.GetDuration{``0})"\]</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Drawing_BufferedPaint">BufferedPaint Class</a><br /><a href="Overload_Vanara_Drawing_BufferedPaint_PaintAnimation">PaintAnimation Overload</a><br /><a href="N_Vanara_Drawing">Vanara.Drawing Namespace</a><br />