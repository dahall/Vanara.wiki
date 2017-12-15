# WIN32_FIND_DATA Fields
 

The <a href="T_Vanara_PInvoke_WIN32_FIND_DATA">WIN32_FIND_DATA</a> type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_cAlternateFileName">cAlternateFileName</a></td><td>
An alternative name for the file. 
This name is in the classic 8.3 file name format.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_cFileName">cFileName</a></td><td>
The name of the file.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_dwFileAttributes">dwFileAttributes</a></td><td>
The file attributes of a file. 
For possible values and their descriptions, see <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/gg258117(v=vs.85).aspx">File Attribute Constants</a>.

The FILE_ATTRIBUTE_SPARSE_FILE attribute on the file is set if any of the streams of the file have ever been sparse.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_dwReserved0">dwReserved0</a></td><td>
If the dwFileAttributes member includes the FILE_ATTRIBUTE_REPARSE_POINT attribute, this member specifies the reparse point tag. 
Otherwise, this value is undefined and should not be used.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_dwReserved1">dwReserved1</a></td><td>
Reserved for future use.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_ftCreationTime">ftCreationTime</a></td><td>
A FILETIME structure that specifies when a file or directory was created. 
If the underlying file system does not support creation time, this member is zero.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_ftLastAccessTime">ftLastAccessTime</a></td><td>
A FILETIME structure. 
For a file, the structure specifies when the file was last read from, written to, or for executable files, run.

For a directory, the structure specifies when the directory is created. If the underlying file system does not support last access time, this member is zero.

On the FAT file system, the specified date for both files and directories is correct, but the time of day is always set to midnight.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_ftLastWriteTime">ftLastWriteTime</a></td><td>
A FILETIME structure. 
For a file, the structure specifies when the file was last written to, truncated, or overwritten, for example, when WriteFile or SetEndOfFile are used. The date and time are not updated when file attributes or security descriptors are changed.

For a directory, the structure specifies when the directory is created. If the underlying file system does not support last write time, this member is zero.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_nFileSizeHigh">nFileSizeHigh</a></td><td>
The high-order DWORD value of the file size, in bytes. 
This value is zero unless the file size is greater than MAXDWORD.

The size of the file is equal to (nFileSizeHigh * (MAXDWORD+1)) + nFileSizeLow.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_nFileSizeLow">nFileSizeLow</a></td><td>
The low-order DWORD value of the file size, in bytes.</td></tr></table>&nbsp;
<a href="#win32_find_data-fields">Back to Top</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_WIN32_FIND_DATA">WIN32_FIND_DATA Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />