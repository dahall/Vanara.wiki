# VirtualDisk Methods
 

The <a href="T_Vanara_IO_VirtualDisk">VirtualDisk</a> type exposes the following members.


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
<a href="#virtualdisk-methods">Back to Top</a>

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
<a href="#virtualdisk-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Vanara_IO_VirtualDisk">VirtualDisk Class</a><br /><a href="N_Vanara_IO">Vanara.IO Namespace</a><br />