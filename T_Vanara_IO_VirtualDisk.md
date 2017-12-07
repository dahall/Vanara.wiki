# VirtualDisk Class
 

\[Missing <summary> documentation for "T:Vanara.IO.VirtualDisk"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.IO.VirtualDisk<br />
**Namespace:**&nbsp;<a href="N_Vanara_IO">Vanara.IO</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public class VirtualDisk : IDisposable
```

**VB**<br />
``` VB
Public Class VirtualDisk
	Implements IDisposable
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/VirtualDisk.cs" title="View the source code">View Source</a><br />
The VirtualDisk type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_Attached">Attached</a></td><td>
Indicates whether this virtual disk is currently attached.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_BlockSize">BlockSize</a></td><td>
Block size of the VHD, in bytes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_DiskType">DiskType</a></td><td>
The device identifier.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_Enabled">Enabled</a></td><td>
Whether RCT is turned on. TRUE if RCT is turned on; otherwise FALSE.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_FragmentationPercentage">FragmentationPercentage</a></td><td>
The fragmentation level of the virtual disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_Handle">Handle</a></td><td>
Gets the safe handle for the current virtual disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_Identifier">Identifier</a></td><td>
Unique identifier of the VHD.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_Is4kAligned">Is4kAligned</a></td><td>
Indicates whether the virtual disk is 4 KB aligned.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_IsLoaded">IsLoaded</a></td><td>
Indicates whether the virtual disk is currently mounted and in use. TRUE if the virtual disk is currently mounted and in use; otherwise FALSE.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_IsRemote">IsRemote</a></td><td>
Indicates whether the physical disk is remote.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_LogicalSectorSize">LogicalSectorSize</a></td><td>
The logical sector size of the physical disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_MostRecentId">MostRecentId</a></td><td>
The change tracking identifier for the change that identifies the state of the virtual disk that you want to use as the basis of comparison to determine whether the NewerChanges member reports new changes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_NewerChanges">NewerChanges</a></td><td>
Whether the virtual disk has changed since the change identified by the MostRecentId member occurred. TRUE if the virtual disk has changed since the change identified by the MostRecentId member occurred; otherwise FALSE.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_ParentBackingStore">ParentBackingStore</a></td><td>
The path of the parent backing store, if it can be resolved.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_ParentIdentifier">ParentIdentifier</a></td><td>
Unique identifier of the parent disk backing store.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_ParentPaths">ParentPaths</a></td><td>
The path of the parent backing store, if it can be resolved.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_ParentTimeStamp">ParentTimeStamp</a></td><td>
Internal time stamp of the parent disk backing store.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_PhysicalPath">PhysicalPath</a></td><td>
Retrieves the path to the physical device object that contains a virtual hard disk (VHD) or CD or DVD image file (ISO).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_PhysicalSectorSize">PhysicalSectorSize</a></td><td>
The physical sector size of the physical disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_PhysicalSize">PhysicalSize</a></td><td>
Physical size of the VHD on disk, in bytes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_ProviderSubtype">ProviderSubtype</a></td><td>
Provider-specific subtype.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_SectorSize">SectorSize</a></td><td>
Sector size of the VHD, in bytes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_SmallestSafeVirtualSize">SmallestSafeVirtualSize</a></td><td>
The smallest safe minimum size of the virtual disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_VendorId">VendorId</a></td><td>
Vendor-unique identifier.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_VhdPhysicalSectorSize">VhdPhysicalSectorSize</a></td><td>
The physical sector size of the virtual disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_VirtualDiskId">VirtualDiskId</a></td><td>
The identifier that is uniquely created when a user first creates the virtual disk to attempt to uniquely identify that virtual disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_IO_VirtualDisk_VirtualSize">VirtualSize</a></td><td>
Virtual size of the VHD, in bytes.</td></tr></table>&nbsp;
<a href="#virtualdisk-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_Attach_1">Attach(ATTACH_VIRTUAL_DISK_FLAG, ATTACH_VIRTUAL_DISK_PARAMETERS, IntPtr)</a></td><td>
Attaches a virtual hard disk (VHD) or CD or DVD image file (ISO) by locating an appropriate VHD provider to accomplish the attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_Attach">Attach(Boolean, Boolean, Boolean, FileSecurity)</a></td><td>
Attaches a virtual hard disk (VHD) or CD or DVD image file (ISO) by locating an appropriate VHD provider to accomplish the attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_Close">Close</a></td><td>
Closes the instance of the virtual disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_Compact">Compact()</a></td><td>
Reduces the size of a virtual hard disk (VHD) backing store file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_Compact_1">Compact(CancellationToken, IProgress(Int32))</a></td><td>
Reduces the size of a virtual hard disk (VHD) backing store file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_IO_VirtualDisk_Create">Create(String, UInt64, Boolean, FileSecurity)</a></td><td>
Creates a virtual hard disk (VHD) image file, either using default parameters or using an existing VHD or physical disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_IO_VirtualDisk_Create_2">Create(String, CREATE_VIRTUAL_DISK_PARAMETERS, CREATE_VIRTUAL_DISK_FLAG, VIRTUAL_DISK_ACCESS_MASK, IntPtr)</a></td><td>
Creates a virtual hard disk (VHD) image file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_IO_VirtualDisk_Create_1">Create(String, UInt64, Boolean, UInt32, UInt32, FileSecurity)</a></td><td>
Creates a virtual hard disk (VHD) image file, either using default parameters or using an existing VHD or physical disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_IO_VirtualDisk_CreateDifferencing">CreateDifferencing</a></td><td>
Creates a virtual hard disk (VHD) image file, either using default parameters or using an existing VHD or physical disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_IO_VirtualDisk_CreateFromSource">CreateFromSource(String, String)</a></td><td>
Creates a virtual hard disk (VHD) image file, either using default parameters or using an existing VHD or physical disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_IO_VirtualDisk_CreateFromSource_1">CreateFromSource(String, String, CancellationToken, IProgress(Int32))</a></td><td>
Creates a virtual hard disk (VHD) image file, either using default parameters or using an existing VHD or physical disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_Detach">Detach()</a></td><td>
Detaches a virtual hard disk (VHD) or CD or DVD image file (ISO) by locating an appropriate virtual disk provider to accomplish the operation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_IO_VirtualDisk_Detach_1">Detach(String)</a></td><td>
Detach a virtual disk that was previously attached with the ATTACH_VIRTUAL_DISK_FLAG_PERMANENT_LIFETIME flag or calling <a href="M_Vanara_IO_VirtualDisk_Attach">Attach(Boolean, Boolean, Boolean, FileSecurity)</a> and setting autoDetach to `false`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_Dispose">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_Expand">Expand(UInt64)</a></td><td>
Increases the size of a fixed or dynamic virtual hard disk (VHD).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_Expand_1">Expand(UInt64, CancellationToken, IProgress(Int32))</a></td><td>
Increases the size of a fixed or dynamic virtual hard disk (VHD).</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_IO_VirtualDisk_GetAllAttachedVirtualDiskPaths">GetAllAttachedVirtualDiskPaths</a></td><td>
Gets the list of all the loopback mounted virtual disks.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_Merge">Merge</a></td><td>
Merges a child virtual hard disk (VHD) in a differencing chain with parent disks in the chain.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_MergeWithParent">MergeWithParent</a></td><td>
Merges a child virtual hard disk (VHD) in a differencing chain with its immediate parent disk in the chain.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_IO_VirtualDisk_Open">Open(String, Boolean, Boolean, Boolean)</a></td><td>
Creates an instance of a Virtual Disk from a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_IO_VirtualDisk_Open_1">Open(String, OPEN_VIRTUAL_DISK_FLAG, OPEN_VIRTUAL_DISK_PARAMETERS, VIRTUAL_DISK_ACCESS_MASK)</a></td><td>
Creates an instance of a Virtual Disk from a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_Resize">Resize(UInt64)</a></td><td>
Resizes a virtual disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_Resize_1">Resize(UInt64, CancellationToken, IProgress(Int32))</a></td><td>
Resizes a virtual disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_IO_VirtualDisk_UnsafeResize">UnsafeResize</a></td><td>
Resizes a virtual disk without checking the virtual disk's partition table to ensure that this truncation is safe.
&nbsp;<table><tr><th>![Caution](media/AlertCaution.png) Caution</th></tr><tr><td>This method can cause unrecoverable data loss; use with care.</td></tr></table></td></tr></table>&nbsp;
<a href="#virtualdisk-class">Back to Top</a>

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
<a href="#virtualdisk-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_IO">Vanara.IO Namespace</a><br />