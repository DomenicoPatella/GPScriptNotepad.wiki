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

![image](https://github.com/user-attachments/assets/127f09bb-60c7-4596-9901-0765a161c81a)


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
