# PrinterStatus Enumeration
 

Printer status flags

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Printers">DataTools.Interop.Printers</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum PrinterStatus
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration PrinterStatus
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.Busy">**Busy**</td><td>512</td><td>The printer is busy.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.DoorOpen">**DoorOpen**</td><td>4194304</td><td>The printer door is open.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.Error">**Error**</td><td>2</td><td>The printer is in an error state.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.Initializing">**Initializing**</td><td>32768</td><td>The printer is initializing.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.IoActive">**IoActive**</td><td>256</td><td>The printer is in an active input/output state</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.ManualFeed">**ManualFeed**</td><td>32</td><td>The printer is in a manual feed state.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.NoToner">**NoToner**</td><td>262144</td><td>The printer is out of toner.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.NotAvailable">**NotAvailable**</td><td>4096</td><td>The printer is not available for printing.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.Offline">**Offline**</td><td>128</td><td>The printer is offline.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.OutOfMemory">**OutOfMemory**</td><td>2097152</td><td>The printer has run out of memory.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.OutputBinFull">**OutputBinFull**</td><td>2048</td><td>The printer's output bin is full.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.PagePunt">**PagePunt**</td><td>524288</td><td>The printer cannot print the current page.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.PaperJam">**PaperJam**</td><td>8</td><td>Paper is jammed in the printer</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.PaperOut">**PaperOut**</td><td>16</td><td>The printer is out of paper.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.PaperProblem">**PaperProblem**</td><td>64</td><td>The printer has a paper problem.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.Paused">**Paused**</td><td>1</td><td>The printer is paused.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.PendingDeletion">**PendingDeletion**</td><td>4</td><td>The printer is being deleted.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.PowerSave">**PowerSave**</td><td>16777216</td><td>The printer is in power save mode.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.Printing">**Printing**</td><td>1024</td><td>The printer is printing.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.Processing">**Processing**</td><td>16384</td><td>The printer is processing a print job.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.ServerUnknown">**ServerUnknown**</td><td>8388608</td><td>The printer status is unknown.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.TonerLow">**TonerLow**</td><td>131072</td><td>The printer is low on toner.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.UserIntervention">**UserIntervention**</td><td>1048576</td><td>The printer has an error that requires the user to do something.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.Waiting">**Waiting**</td><td>8192</td><td>The printer is waiting.</td></tr><tr><td /><td target="F:DataTools.Interop.Printers.PrinterStatus.WarmingUp">**WarmingUp**</td><td>65536</td><td>The printer is warming up.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Printers">DataTools.Interop.Printers Namespace</a><br />