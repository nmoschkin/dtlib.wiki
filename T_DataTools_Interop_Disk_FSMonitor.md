# FSMonitor Class
 

Class to watch the file system.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow" target="_blank">System.Windows.Forms.NativeWindow</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DataTools.Interop.Disk.FSMonitor<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public class FSMonitor : NativeWindow, IDisposable
```

**VB**<br />
``` VB
Public Class FSMonitor
	Inherits NativeWindow
	Implements IDisposable
```

The FSMonitor type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_FSMonitor__ctor">FSMonitor(String)</a></td><td>
Initialize a new instance of the FSMonitor class with the specified String object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_FSMonitor__ctor_1">FSMonitor(String, Int32)</a></td><td>
Initialize a new instance of the FSMonitor class with the specified String object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_FSMonitor__ctor_2">FSMonitor(String, IntPtr)</a></td><td>
Initialize a new instance of the FSMonitor class with the specified String object and parent window handle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_FSMonitor__ctor_3">FSMonitor(String, IntPtr, Int32)</a></td><td>
Initialize a new instance of the FSMonitor class with the specified String object and parent window handle.</td></tr></table>&nbsp;
<a href="#fsmonitor-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_FSMonitor_Disposed">Disposed</a></td><td>
Returns true if the monitor has been disposed. If it has been disposed, it may not be reused.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_FSMonitor_FileHandle">FileHandle</a></td><td>
Retrieves the open file handle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_FSMonitor_Filter">Filter</a></td><td>
Gets or sets the NotifyFilter criteria for this monitor object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow.handle#System_Windows_Forms_NativeWindow_Handle" target="_blank">Handle</a></td><td>
Gets the handle for this window.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow" target="_blank">NativeWindow</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_FSMonitor_IsWatching">IsWatching</a></td><td>
Gets a value indicating if the monitor thread is running.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_FSMonitor_Owner">Owner</a></td><td>
Returns the owner window of this monitor, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_FSMonitor_Storage">Storage</a></td><td>
Retrieves the associated String object.</td></tr></table>&nbsp;
<a href="#fsmonitor-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow.assignhandle#System_Windows_Forms_NativeWindow_AssignHandle_System_IntPtr_" target="_blank">AssignHandle</a></td><td>
Assigns a handle to this window.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow" target="_blank">NativeWindow</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow.createhandle#System_Windows_Forms_NativeWindow_CreateHandle_System_Windows_Forms_CreateParams_" target="_blank">CreateHandle</a></td><td>
Creates a window and its handle with the specified creation parameters.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow" target="_blank">NativeWindow</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.createobjref#System_MarshalByRefObject_CreateObjRef_System_Type_" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow.defwndproc#System_Windows_Forms_NativeWindow_DefWndProc_System_Windows_Forms_Message__" target="_blank">DefWndProc</a></td><td>
Invokes the default window procedure associated with this window.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow" target="_blank">NativeWindow</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow.destroyhandle#System_Windows_Forms_NativeWindow_DestroyHandle" target="_blank">DestroyHandle</a></td><td>
Destroys the window and its handle.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow" target="_blank">NativeWindow</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_FSMonitor_Dispose">Dispose()</a></td><td>
Deactivate the monitor, destroy the window handle and dispose of any managed or unmanaged resources.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Interop_Disk_FSMonitor_Dispose_1">Dispose(Boolean)</a></td><td>
Dispose of the managed and unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.getlifetimeservice#System_MarshalByRefObject_GetLifetimeService" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.initializelifetimeservice#System_MarshalByRefObject_InitializeLifetimeService" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Interop_Disk_FSMonitor_internalCloseFile">internalCloseFile</a></td><td>
Internally performs the actions necessary to close the file handle to the associated folder.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Interop_Disk_FSMonitor_internalOpenFile">internalOpenFile</a></td><td>
Internally perform the actions necessary to open the target directory.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Interop_Disk_FSMonitor_internalWatch">internalWatch</a></td><td>
Internally creates and starts the monitor thread.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.memberwiseclone#System_MarshalByRefObject_MemberwiseClone_System_Boolean_" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow.onhandlechange#System_Windows_Forms_NativeWindow_OnHandleChange" target="_blank">OnHandleChange</a></td><td>
Specifies a notification method that is called when the handle for a window is changed.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow" target="_blank">NativeWindow</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow.onthreadexception#System_Windows_Forms_NativeWindow_OnThreadException_System_Exception_" target="_blank">OnThreadException</a></td><td>
When overridden in a derived class, manages an unhandled thread exception.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow" target="_blank">NativeWindow</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow.releasehandle#System_Windows_Forms_NativeWindow_ReleaseHandle" target="_blank">ReleaseHandle</a></td><td>
Releases the handle associated with this window.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow" target="_blank">NativeWindow</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_FSMonitor_StopWatching">StopWatching</a></td><td>
Deactivate and destroy the file system monitor thread.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_FSMonitor_Watch">Watch</a></td><td>
Create and activate the file system monitor thread.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Interop_Disk_FSMonitor_WndProc">WndProc</a></td><td>
Internal message pump handler and event dispatcher.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.nativewindow.wndproc#System_Windows_Forms_NativeWindow_WndProc_System_Windows_Forms_Message__" target="_blank">NativeWindow.WndProc(Message)</a>.)</td></tr></table>&nbsp;
<a href="#fsmonitor-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_DataTools_Interop_Disk_FSMonitor_MonitorClosed">MonitorClosed</a></td><td>
The event that gets fired when the monitor is closed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_DataTools_Interop_Disk_FSMonitor_MonitorOpened">MonitorOpened</a></td><td>
The event that gets fired when the monitor is opened.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_DataTools_Interop_Disk_FSMonitor_WatchNotifyChange">WatchNotifyChange</a></td><td>
The event that get fired when a change is detected in the monitored path.</td></tr></table>&nbsp;
<a href="#fsmonitor-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk Namespace</a><br />