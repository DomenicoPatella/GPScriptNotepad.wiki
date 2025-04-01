#  MIDI blocks 
Before we start with some examples, it is necessary to understand the MIDI blocks that represent our interface with the hardware controller 

In general, all blocks (Internal Plugins) to be used within scripts must have an alias (handle).
As far as MidiDevices are concerned, the handle is associated in the Rig Manager when it is inserted in the device list. 
For all other blocks, handles are instead declared in the Rackspaces 

The types of Midi blocks are as follows. 
* **MidiInDevice**
* **MidiInBlock**
* **MidiOutBlock**


**MidiInDevice**
It is created with the alias name in the rig manager. 
In this example, “touch” represents the alias of the **TouchOSC Brige** controller.

![MidiDevice](https://github.com/user-attachments/assets/90352dee-a7ac-4df3-a4f3-ac11b5549a5e)


>💡 **Tip:**  
> Controllers can also be software interfaces, in this case TouchOSC Bride emulates a MIDI device used with TouchOSC (program)


If we insert the declaration of this variable within GIG Script
The variable name must be the same as that declared in the Rig manager
```
/******************************************************
//
// GiG Script
// 
******************************************************/

var touch : MidiInDevice // Midi device alias

Initialization
	
	Print("Gig script ")
	
End

```

` var touch `  is a reference  to the Midi device created in the Rig manager


* **MidiInBlock**
* **MidiOutBlock**

These blocks refer to the pluglins inserted during Rackspace wiring. 
They are associated with the pluglin name entered in the Handle field 


![Midi1](https://github.com/user-attachments/assets/3b248b6a-ed84-4619-acc5-b3957ae21717)


>💡 **Tip:**  
> MidiBlock OMNI receive message for each MIDI devices that are connected 
The menu shows a list of devices we can use, and we can choose a specific Midi device instead of an OMNI block.

![MidiDevice 3](https://github.com/user-attachments/assets/65dae2a3-dd16-4a48-b929-0775a4eb32a4)



These blocks can be insert in  Global Rackspace or Current Rackspace 

## Accessibility MIDI block and callback functions
Both MIDI blocks and the associated callback functions can be inserted according to the scope of the script


<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=it style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>Riepilogo Tabelle
validità<span style='mso-spacerun:yes'>  </span>blocchi MIDI</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<div style='direction:ltr'>


Type | GiG | Global | Current | Scriptlet | Song
-- | -- | -- | -- | -- | --
MidiInDevice | Y | N | N | Y | Y
MidiInBlock | N | Y | Y | N | N
MidiOutBlock | N | Y | Y | N | N



</div>

<!--EndFragment-->
</body>

</html>


Riepilogo  visibilità  funzioni callback negli Script

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=it style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>


Event | Type of Message | GiG | Global | Current | Scriptlet | Song
-- | -- | -- | -- | -- | -- | --
MidiEvent | MidiMessage | Y | Y | Y | Y | N
NoteEvent | NoteMessage | Y | Y | Y | Y | N
  |   |   |   |   |   |  
NoteOnEvent | NoteMessage | Y | Y | Y | Y | N
NoteOffEvent | NoteMessage | Y | Y | Y | Y | N
ControlChangeEvent | ControlChangeMessage | Y | Y | Y | Y | N
PitchBendEvent | PitchBendMessage | Y | Y | Y | Y | N
AfterTouchEvent | AfterTouchMessage | Y | Y | Y | Y | N
PolytouchEvent | PolyTouchMessage | Y | Y | Y | Y | N
ProgramChangeEvent | ProgramChangeMessage | Y | Y | Y | Y | N
SysexEvent | SysexMessage | Y | Y | Y | Y | N



</div>

<!--EndFragment-->
</body>

</html>

## MIDI/NOTE Callback

Gpscript prevede una funzione  generica  ` MidiEvent ` che utilizza una struttura  MidiMessage per elaborare ogni tipo di messaggio MIDI  ad esclusione delle note. Una altra funzione generica  ` NoteEvent  `  che utilizza una struttura NoteMessage risponde per ogni tipo di messaggio contenente solo  note

Se vogliamo  elaborare  un messaggio MIDI  specifico abbiamo le callback  
ControlChangeEvent
PitchBendEvent
AfterTouchEvent
PolytouchEvent
ProgramChangeEvent

Se vogliamo elaborare un messaggio MIDI che contiene le note abbiamo le callback 
NoteOnEvent
NoteOffEvent

La funzione SysexEvent risponde esclusivamente a messaggi di tipo SysexMessage

Le funzioni MidiEvent /NoteEvent vengono attivate solo se non sono presenti callback specifiche 

```
/******************************************************
//
// Gig Script
//
******************************************************/
var touch : MidiInDevice

Initialization
	
	Print("Hello")
	
End


// MIDI/NOTE/SYSESX Message


On MidiEvent(m : MidiMessage) from touch 
	Print ("GiG Script MidiEvent")	
End

On NoteEvent(m : NoteMessage) from touch
	Print ("GiG Script NoteEvent")	
End

On SysexEvent(s : SysexMessage) from touch 
	Print ("GiG Script SysexEvent")	
End
```
La clausola from è necessaria per intercettare gli eventi inviati dal quel specifico device 
Questa clausola è omessa negli scriptlet , la sorgente midi 

Questa forma non è presente negl scriptlet perché la sorgente MIDI è implicita nel collegamento al blocco MIDI in fase di wiring
In questo caso la funzione omette la clausola from

```
On NoteEvent(m : NoteMessage) 
	Print ("GiG Script NoteEvent")	
End
```




















