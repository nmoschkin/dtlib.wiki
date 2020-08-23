# JobInfo Class
 

Information about a job in the print queue


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.runtime.constrainedexecution.criticalfinalizerobject" target="_blank">System.Runtime.ConstrainedExecution.CriticalFinalizerObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">System.Runtime.InteropServices.SafeHandle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DataTools.Interop.Printers.JobInfo<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Printers">DataTools.Interop.Printers</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[StructLayoutAttribute(LayoutKind.Sequential, CharSet = CharSet.Unicode)]
public class JobInfo : SafeHandle
```

**VB**<br />
``` VB
<StructLayoutAttribute(LayoutKind.Sequential, CharSet := CharSet.Unicode)>
Public Class JobInfo
	Inherits SafeHandle
```

The JobInfo type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_Datatype">Datatype</a></td><td>
Data type</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_Document">Document</a></td><td>
The name of the document being printed</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_DriverName">DriverName</a></td><td>
Driver name</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.isclosed#System_Runtime_InteropServices_SafeHandle_IsClosed" target="_blank">IsClosed</a></td><td>
Gets a value indicating whether the handle is closed.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_JobId">JobId</a></td><td>
Job Id</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_MachineName">MachineName</a></td><td>
The name of the computer that owns this job</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_NotifyName">NotifyName</a></td><td>
Notification name</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_PagePrinted">PagePrinted</a></td><td>
Page finished printing</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_Parameters">Parameters</a></td><td>
Parameters</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_Position">Position</a></td><td>
Print queue position</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_PrinterName">PrinterName</a></td><td>
The name of the printer printing this job</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_PrintProcessor">PrintProcessor</a></td><td>
Print processor</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_Priority">Priority</a></td><td>
Print queue priority</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_Size">Size</a></td><td>
The job size</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_StartTime">StartTime</a></td><td>
Job start time</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_StatusCode">StatusCode</a></td><td>
Status code</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_StatusMessage">StatusMessage</a></td><td>
Status message</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_Submitted">Submitted</a></td><td>
The time the job was submitted</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_Time">Time</a></td><td>
Elapsed time (in seconds)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_TotalPages">TotalPages</a></td><td>
Total pages in job</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_UntilTime">UntilTime</a></td><td>
Job run unti time</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_JobInfo_UserName">UserName</a></td><td>
The username of the user printing this job</td></tr></table>&nbsp;
<a href="#jobinfo-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.close#System_Runtime_InteropServices_SafeHandle_Close" target="_blank">Close</a></td><td>
Marks the handle for releasing and freeing resources.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dangerousaddref#System_Runtime_InteropServices_SafeHandle_DangerousAddRef_System_Boolean__" target="_blank">DangerousAddRef</a></td><td>
Manually increments the reference counter on <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> instances.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dangerousgethandle#System_Runtime_InteropServices_SafeHandle_DangerousGetHandle" target="_blank">DangerousGetHandle</a></td><td>
Returns the value of the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.handle" target="_blank">handle</a> field.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dangerousrelease#System_Runtime_InteropServices_SafeHandle_DangerousRelease" target="_blank">DangerousRelease</a></td><td>
Manually decrements the reference counter on a <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dispose#System_Runtime_InteropServices_SafeHandle_Dispose" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> class.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dispose#System_Runtime_InteropServices_SafeHandle_Dispose_System_Boolean_" target="_blank">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> class specifying whether to perform a normal dispose operation.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.finalize#System_Runtime_InteropServices_SafeHandle_Finalize" target="_blank">Finalize</a></td><td>
Frees all resources associated with the handle.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.sethandle#System_Runtime_InteropServices_SafeHandle_SetHandle_System_IntPtr_" target="_blank">SetHandle</a></td><td>
Sets the handle to the specified pre-existing handle.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.sethandleasinvalid#System_Runtime_InteropServices_SafeHandle_SetHandleAsInvalid" target="_blank">SetHandleAsInvalid</a></td><td>
Marks a handle as no longer used.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#jobinfo-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.handle" target="_blank">handle</a></td><td>
Specifies the handle to be wrapped.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr></table>&nbsp;
<a href="#jobinfo-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DataTools_Interop_Printers">DataTools.Interop.Printers Namespace</a><br />