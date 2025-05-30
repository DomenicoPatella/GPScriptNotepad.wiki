We have seen that in GPScript , we have specific functions that deal with NOTE and MIDI type messages.
Actually MIDI message contains all the information , so it can also be used to read/write notes

Let us look in detail at the types of MIDI messages that can be processed  
      
PROGRAM CHANGE (PC)   
CONTROL CHANGE (CC)  
PITCHBEND         
POLYPRESSURE  (AT)  
CHANNELL PRESSURE  


# Program Change
The program change message is used in GIG and associated automatically to change the selection of Rackspaces and Songs in the SetList
PC messages are indexed with offset, this means that if we receive a PC message with value zero the first Rackspace or Song in the list is activated 

Rackspace/Songs order numbering is changed with the Option->General->Global Midi setting

![image](https://github.com/user-attachments/assets/6302c4d7-c297-488f-b836-014fa9c5cd8c)

d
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


PC 0 | Rackspace 1 | Song 1
-- | -- | --
PC 1 | Rackspace 2 | Song 2
… | … | …
PC 99 | Rackspace 100 | Song 100



</div>

<!--EndFragment-->
</body>

</html>





![image](https://github.com/user-attachments/assets/6128fc49-39f3-4385-b485-4f202d8a7673)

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


PC 0 | Rackspace 0 | Song 0
-- | -- | --
PC 1 | Rackspace 1 | Song 1
… | … | …
PC 99 | Rackspace 99 | Song 99



</div>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<!--EndFragment-->
</body>

</html>


An example of an application that includes intercepting program change messages and manipulating them   
Suppose we use a keyboard that has a program range from P001 -- P256 ( example with Numa X Piano )  
We decided to keep the programs from P001 - P099 with internal sounds and uses a range to be used with GIG ( P100-P130 )  
By default the controller will send the corresponding selected PC. We want to activate our setlist are with the programs including 101-130  




![image](https://github.com/user-attachments/assets/5d187192-fa11-40dd-8274-e0a900529917)

The purpose is to write a script that is able to:

1. Intercept PC messages coming from the controller
2. Change the PC message to high level to convert it into the range (0-30) for GiG

Let's write the code in GiG Script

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


On ProgramChangeEvent(p : ProgramChangeMessage) from touch 
	var PC : integer
	PC=GetProgramChangeNumber(p)
	Print("Channel " + GetChannel(p) + " Program Change " + PC)  	
	     
End

	

```

The `ProgramChangeEvent` callback is triggered upon receiving the PC message from the connected MIDI controller ( touch) 
The argument contains the MIDI message `ProgramChangeMessage`.

With the function `GetProgramChangeNumber` we get the number of the received program


![PC_base](https://github.com/user-attachments/assets/ec2c62a8-9cf6-492a-8384-cfb8cfd59b5a)

We can see that the songlist does not receive the event because it was “blocked” in GiG script  
In order to resend we have to use an appropiate method. In this case we have to use `InjectMidiEventViaRigManager`.
With this function the message contained in the variable `p` is sent via the device alias present in the Rig manager `touch`

<details>
  <summary><code>InjectMidiEventViaRigManager</code></summary>

```xml
<KeyWord name="InjectMidiEventViaRigManager" func="yes">
    <Overload retVal="" descr="Inject a message to a MidiInDeviceAlias using its Rig Manager name directly">
      <Param name="rmDeviceAliasName : MidiInDeviceAlias" />
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>



![PC_adv](https://github.com/user-attachments/assets/a3335136-83c9-49fc-906b-e7e823d6be2e)

<html>
<body>
<!--StartFragment-->



>💡 **Tip:** 
> It is possible to use the `InjectMidiEvent` function, which has the name of the connected physical device as a paramete 

![image](https://github.com/user-attachments/assets/240270f8-4cb8-4e77-91c1-6972ba262725)

In this case the function will be used in this way
```
InjectMidiEvent("TouchOSC Bridge", p)

```
<!--EndFragment-->
</body>
</html>
<details>
  <summary><code>InjectMidiEvent</code></summary>

```xml
<KeyWord name="InjectMidiEvent" func="yes">
    <Overload retVal="" descr="Inject a message to any Midi Input Port with the specified physical device name">
      <Param name="physicalDeviceName : String" />
      <Param name="m : midiMessage" />
    </Overload>
  </KeyWord>
```
</details>

Continuing in the example we are now going to filter the messages and change the program number according to the range received
If the program number is between 100-130 , within GIG we will send the program 0-30
With the function `WithProgramChangeNumber` we will replace the program number with the one calculated 


```
On ProgramChangeEvent(p : ProgramChangeMessage) from touch 
	var PC : integer
	const PC_MIN : integer= 100
	const PC_MAX : integer= 130
	
	PC=GetProgramChangeNumber(p)
	Print("Channel " + GetChannel(p) + " Program Change " + PC)  	
	
	If PC>=PC_MIN && PC<=PC_MAX Then
		PC=PC - PC_MIN
		Notify("PC changed" + PC) 
		p= WithProgramChangeNumber(p, PC)
		InjectMidiEventViaRigManager(touch, p)
		
	end	

	
	
End
```


> [!IMPORTANT]
> In this way all other program change values will be ignored 



![PC_adv_1](https://github.com/user-attachments/assets/fc84ab83-c1ec-453b-be6f-1451318ea976)


> [!TIP]
> From GiG we set the Program Change to MIDI Out with the same value in transmission to be synchronized with the external device
