# SYSTEMTIME Structure
 

Specifies a date and time, using individual members for the month, day, year, weekday, hour, minute, second, and millisecond. The time is either in coordinated universal time (UTC) or local time, depending on the function that is being called.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public struct SYSTEMTIME : IEquatable<SYSTEMTIME>, 
	IComparable<SYSTEMTIME>
```

**VB**<br />
``` VB
Public Structure SYSTEMTIME
	Implements IEquatable(Of SYSTEMTIME), IComparable(Of SYSTEMTIME)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinBase/SYSTEMTIME.cs" title="View the source code">View Source</a><br />
The SYSTEMTIME type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME__ctor">SYSTEMTIME(DateTime, DateTimeKind)</a></td><td>
Initializes a new instance of the SYSTEMTIME struct with a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME__ctor_1">SYSTEMTIME(UInt16, UInt16, UInt16, UInt16, UInt16, UInt16, UInt16)</a></td><td>
Initializes a new instance of the SYSTEMTIME struct.</td></tr></table>&nbsp;
<a href="#systemtime-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_SYSTEMTIME_DayOfWeek">DayOfWeek</a></td><td>
Gets or sets the day of the week.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_SYSTEMTIME_Ticks">Ticks</a></td><td>
Gets the number of ticks that represent the date and time of this instance.</td></tr></table>&nbsp;
<a href="#systemtime-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_Compare">Compare</a></td><td>
Compares two instances of SYSTEMTIME and returns an integer that indicates whether the first instance is earlier than, the same as, or later than the second instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_CompareTo">CompareTo</a></td><td>
Compares the current object with another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_Equals">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, is equal to this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_Equals_1">Equals(SYSTEMTIME)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_ToDateTime">ToDateTime</a></td><td>
Converts this SYSTEMTIME instance to a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_ToString">ToString()</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_ToString_1">ToString(DateTimeKind, String, IFormatProvider)</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.</td></tr></table>&nbsp;
<a href="#systemtime-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_op_Equality">Equality</a></td><td>
Indicates if two SYSTEMTIME values are equal.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_op_GreaterThan">GreaterThan</a></td><td>
Determines whether one specified SYSTEMTIME is greater than another specified SYSTEMTIME.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Determines whether one specified SYSTEMTIME is greater than or equal to another specified SYSTEMTIME.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_op_Inequality">Inequality</a></td><td>
Indicates if two SYSTEMTIME values are not equal.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_op_LessThan">LessThan</a></td><td>
Determines whether one specified SYSTEMTIME is less than another specified SYSTEMTIME.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SYSTEMTIME_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Determines whether one specified SYSTEMTIME is less than or equal to another specified SYSTEMTIME.</td></tr></table>&nbsp;
<a href="#systemtime-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Vanara_PInvoke_SYSTEMTIME_MaxValue">MaxValue</a></td><td>
The maximum value supported by SYSTEMTIME.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Vanara_PInvoke_SYSTEMTIME_MinValue">MinValue</a></td><td>
The minimum value supported by SYSTEMTIME.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_SYSTEMTIME_wDay">wDay</a></td><td>
The day of the month. The valid values for this member are 1 through 31.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_SYSTEMTIME_wDayOfWeek">wDayOfWeek</a></td><td>
The day of the week. This member can be one of the following values.
&nbsp;<table><tr><th>Value</th><th>Meaning</th></tr><tr><td>0</td><td>Sunday</td></tr><tr><td>1</td><td>Monday</td></tr><tr><td>2</td><td>Tuesday</td></tr><tr><td>3</td><td>Wednesday</td></tr><tr><td>4</td><td>Thursday</td></tr><tr><td>5</td><td>Friday</td></tr><tr><td>6</td><td>Saturday</td></tr></table></td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_SYSTEMTIME_wHour">wHour</a></td><td>
The hour. The valid values for this member are 0 through 23.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_SYSTEMTIME_wMilliseconds">wMilliseconds</a></td><td>
The millisecond. The valid values for this member are 0 through 999.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_SYSTEMTIME_wMinute">wMinute</a></td><td>
The minute. The valid values for this member are 0 through 59.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_SYSTEMTIME_wMonth">wMonth</a></td><td>
The month. This member can be one of the following values.
&nbsp;<table><tr><th>Value</th><th>Meaning</th></tr><tr><td>1</td><td>January</td></tr><tr><td>2</td><td>February</td></tr><tr><td>3</td><td>March</td></tr><tr><td>4</td><td>April</td></tr><tr><td>5</td><td>May</td></tr><tr><td>6</td><td>June</td></tr><tr><td>7</td><td>July</td></tr><tr><td>8</td><td>August</td></tr><tr><td>9</td><td>September</td></tr><tr><td>10</td><td>October</td></tr><tr><td>11</td><td>November</td></tr><tr><td>12</td><td>December</td></tr></table></td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_SYSTEMTIME_wSecond">wSecond</a></td><td>
The second. The valid values for this member are 0 through 59.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_SYSTEMTIME_wYear">wYear</a></td><td>
The year. The valid values for this member are 1601 through 30827.</td></tr></table>&nbsp;
<a href="#systemtime-structure">Back to Top</a>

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
<a href="#systemtime-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />