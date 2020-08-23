# Native Class
 

\[Missing <summary> documentation for "T:DataTools.Memory.Internal.Native"\]


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Memory.Internal.Native<br />
**Namespace:**&nbsp;<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public sealed class Native
```

**VB**<br />
``` VB
Public NotInheritable Class Native
```

The Native type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ByteZero">ByteZero</a></td><td>
IL Code: Scans for a null byte at the specified pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_CanCopyObject">CanCopyObject</a></td><td>
Determine whether an object is blittable and can be copied to a memory location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_CharZero">CharZero</a></td><td>
IL Code: Scans for a null character starting at the specified pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_CIntPtr">CIntPtr(Int32)</a></td><td>
Bit-wise, verbatim translation from <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">Int32</a> to <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">IntPtr</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_CIntPtr_1">CIntPtr(Int64)</a></td><td>
Bit-wise, verbatim translation from <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">Int64</a> to <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">IntPtr</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_CopyObject">CopyObject(IntPtr, Object, UInt32)</a></td><td>
Copy the contents of a blittable object into a memory location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_CopyObject_1">CopyObject(Object, IntPtr, UInt32)</a></td><td>
Copy the contents of a memory location into a blittable object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_MemSet">MemSet</a></td><td>
CIL MemSet.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_n_memcpy">n_memcpy</a></td><td>
Native Visual C Runtime memcpy.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_n_memset">n_memset</a></td><td>
Native Visual C Runtime memset.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_QuickCopyObject__1">QuickCopyObject(T)(IntPtr, T, UInt32)</a></td><td>
Copy the contents of a blittable object into a memory location. No checking is done.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_QuickCopyObject__1_1">QuickCopyObject(T)(T, IntPtr, UInt32)</a></td><td>
Copy the contents of a memory location into a blittable object. No checking is done.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes">ToBytes(Char)</a></td><td>
Grabs Bytes() from a Char.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_1">ToBytes(Char[])</a></td><td>
Grabs Bytes() from Char() array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_2">ToBytes(DateTime)</a></td><td>
Grabs Bytes() from a Date.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_3">ToBytes(DateTime[])</a></td><td>
Grabs Bytes() from Date() array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_4">ToBytes(Decimal)</a></td><td>
Grabs Bytes() from a Decimal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_5">ToBytes(Decimal[])</a></td><td>
Grabs Bytes() from Decimal() array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_6">ToBytes(Double)</a></td><td>
Grabs Bytes() from a Double.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_7">ToBytes(Double[])</a></td><td>
Grabs Bytes() from Double() array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_8">ToBytes(Guid)</a></td><td>
Grabs Bytes() from a Guid.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_9">ToBytes(Guid[])</a></td><td>
Grabs Bytes() from Guid() array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_10">ToBytes(Int16)</a></td><td>
Grabs Bytes() from a Short.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_11">ToBytes(Int16[])</a></td><td>
Grabs Bytes() from Short() array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_12">ToBytes(Int32)</a></td><td>
Grabs Bytes() from a Integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_13">ToBytes(Int32[])</a></td><td>
Grabs Bytes() from Integer() array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_14">ToBytes(Int64)</a></td><td>
Grabs Bytes() from a Long.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_15">ToBytes(Int64[])</a></td><td>
Grabs Bytes() from Long() array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_16">ToBytes(Single)</a></td><td>
Grabs Bytes() from a Single.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_17">ToBytes(Single[])</a></td><td>
Grabs Bytes() from Single() array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_18">ToBytes(UInt16)</a></td><td>
Grabs Bytes() from a UShort.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_19">ToBytes(UInt16[])</a></td><td>
Grabs Bytes() from UShort() array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_20">ToBytes(UInt32)</a></td><td>
Grabs Bytes() from a UInteger.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_21">ToBytes(UInt32[])</a></td><td>
Grabs Bytes() from UInteger() array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_22">ToBytes(UInt64)</a></td><td>
Grabs Bytes() from a ULong.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToBytes_23">ToBytes(UInt64[])</a></td><td>
Grabs Bytes() from ULong() array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToChar">ToChar</a></td><td>
Grabs a Char from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToChars">ToChars</a></td><td>
Grabs a Char() array from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToDate">ToDate</a></td><td>
Grabs a Date from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToDates">ToDates</a></td><td>
Grabs a Date() array from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToDecimal">ToDecimal</a></td><td>
Grabs a Decimal from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToDecimals">ToDecimals</a></td><td>
Grabs a Decimal() array from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToDouble">ToDouble</a></td><td>
Grabs a Double from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToDoubles">ToDoubles</a></td><td>
Grabs a Double() array from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToGuid">ToGuid</a></td><td>
Grabs a Guid from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToGuids">ToGuids</a></td><td>
Grabs a Guid() array from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToInteger">ToInteger</a></td><td>
Grabs a Integer from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToIntegers">ToIntegers</a></td><td>
Grabs a Integer() array from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToLong">ToLong</a></td><td>
Grabs a Long from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToLongs">ToLongs</a></td><td>
Grabs a Long() array from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToShort">ToShort</a></td><td>
Grabs a Short from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToShorts">ToShorts</a></td><td>
Grabs a Short() array from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToSigned">ToSigned(Byte)</a></td><td>
Bit-wise, verbatim transation from unsigned to signed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToSigned_1">ToSigned(UInt16)</a></td><td>
Bit-wise, verbatim transation from unsigned to signed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToSigned_2">ToSigned(UInt32)</a></td><td>
Bit-wise, verbatim transation from unsigned to signed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToSigned_3">ToSigned(UInt64)</a></td><td>
Bit-wise, verbatim transation from unsigned to signed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToSigned_4">ToSigned(UIntPtr)</a></td><td>
Bit-wise, verbatim translation from <a href="https://docs.microsoft.com/dotnet/api/system.uintptr" target="_blank">UIntPtr</a> to <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">IntPtr</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToSingle">ToSingle</a></td><td>
Grabs a Single from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToSingles">ToSingles</a></td><td>
Grabs a Single() array from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToUInteger">ToUInteger</a></td><td>
Grabs a UInteger from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToUIntegers">ToUIntegers</a></td><td>
Grabs a UInteger() array from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToULong">ToULong</a></td><td>
Grabs a ULong from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToULongs">ToULongs</a></td><td>
Grabs a ULong() array from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToUnsigned">ToUnsigned(Int16)</a></td><td>
Bit-wise, verbatim transation from signed to unsigned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToUnsigned_1">ToUnsigned(Int32)</a></td><td>
Bit-wise, verbatim transation from signed to unsigned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToUnsigned_2">ToUnsigned(Int64)</a></td><td>
Bit-wise, verbatim transation from signed to unsigned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToUnsigned_3">ToUnsigned(IntPtr)</a></td><td>
Bit-wise, verbatim translation from <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">IntPtr</a> to <a href="https://docs.microsoft.com/dotnet/api/system.uintptr" target="_blank">UIntPtr</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToUnsigned_4">ToUnsigned(SByte)</a></td><td>
Bit-wise, verbatim transation from signed to unsigned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToUShort">ToUShort</a></td><td>
Grabs a UShort from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_ToUShorts">ToUShorts</a></td><td>
Grabs a UShort() array from Bytes().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Internal_Native_Unsigned">Unsigned</a></td><td>
Returns true for all unsigned primitives (and enumerations) and UIntPtr. Returns false otherwise.</td></tr></table>&nbsp;
<a href="#native-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DataTools_Memory_Internal_Native_MemCpyDyn">MemCpyDyn</a></td><td>
IL Code: Copies memory from one memory pointer to another using IL cpblk.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DataTools_Memory_Internal_Native_StrZero">StrZero</a></td><td>
IL Code: Returns a null-terminated Unicode string starting at the specified pointer.</td></tr></table>&nbsp;
<a href="#native-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal Namespace</a><br />