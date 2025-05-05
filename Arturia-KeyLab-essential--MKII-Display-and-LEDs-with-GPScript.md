![IMG_20250425_165503](https://github.com/user-attachments/assets/dde16375-c742-43c5-988d-c10b4d9ccd48)


In this article, I introduce a GPScript extension that enables control of the LCD display and LEDs of the Arturia KeyLab MkII master keyboard.

This project is inspired by several posts shared in the community over the years, as well as a document that explains the SysEx messages used to control the display and LED feedback. These messages have been interpreted through reverse engineering to enable this functionality.

The main reference document for implementing these features is:
📄 [Arturia KeyLab MkII SysEx.pdf](https://github.com/user-attachments/files/19890958/Arturia.KeyLab.MkII.SysEx.pdf)

Here's the original thread in the Gig Performer community that started it all:
🌐 https://community.gigperformer.com/t/arturia-keylab-display-on-lcd-screen/4942

Summary of Findings
By analyzing MIDI traffic between the KeyLab and Arturia software, the following SysEx messages have been identified and decoded:

* Color LEDs
* Monochrome LEDs (white)
* LCD Display

This reverse engineering effort has opened up the possibility to send custom messages from GPScript, allowing real-time updates on the hardware display and LED indicators 
### What Are SysEx Messages?  
SysEx (System Exclusive) messages are a special type of MIDI message used to communicate device-specific data. Unlike standard MIDI messages (which are universal), SysEx messages are exclusive to a specific manufacturer or device model.

### Main Features  
Manufacturer-Specific:
Every SysEx message starts with the byte F0 and includes a unique manufacturer ID, ensuring that only the intended device will respond to it.

### Flexible Structure:
SysEx messages can include a variable amount of data and always end with the byte F7


> [!IMPORTANT]
> The tests and descriptions were made using a KeyLab Essential 61 with firmware version 1.1.0.
> They should reasonably apply to the MKII version as well, but I am not able to verify full compatibility.




# Menus and Functions

Using the central knob, you can navigate through the menu, which has the following structure:

SETLIST → RACKSPACE → SET BPM → TIME SIGNATURE NUM → TIME SIGNATURE DEN → TRANSPOSE


To enter the menu, press the knob button.
To exit, press the knob button again.

SETLIST

Rotating the knob scrolls through the setlist  

<img src="https://github.com/user-attachments/assets/ff0e5b30-3e00-4e7f-ba84-df234e9e1803" width="400" />

In this menu, you can scroll through song parts using the left/right arrow buttons <- ->.

<img src="https://github.com/user-attachments/assets/2f69ea64-ada8-4ff8-b931-39e2c009a69f" width="400" />


To change the current setlist, use the key Preset (Setlist +) and key Cat/Char (Setlist -) 




RACKSPACE
Rotating the knob scrolls through the rackspaces  
In this menu, the arrow buttons <- -> let you scroll through variations  

<img src="https://github.com/user-attachments/assets/8df7b8d3-bad7-4bb1-b561-39e6e1efa7b1" width="400" />


SET BPM
In this menu, rotating the knob allows you to change the BPM.

<img src="https://github.com/user-attachments/assets/e92ccc95-7cb7-4bfe-98f5-8eb345b4b906" width="400" />


TIME SIGNATURE NUM
In this menu, rotating the knob changes the numerator of the time signature.


<img src="https://github.com/user-attachments/assets/9a6a3892-e435-4898-bd22-ff87d15a3793" width="400" />

TIME SIGNATURE DEN
In this menu, rotating the knob changes the denominator of the time signature  


<img src="https://github.com/user-attachments/assets/6c655761-55fb-49b5-8528-0d7e18302f22" width="400" />


TRANSPOSE
In this menu, rotating the knob changes the transpose value of the notes  

<img src="https://github.com/user-attachments/assets/1ab231b7-405e-41d5-b4f1-24dc055656ef" width="400" />




# Keyboard


The master keyboard can operates with factory preset ( AnalogLab and DAW )  or User preset  
To use the controls shown in picture 5 ,  one of these modes must be used, because in User modes these controls are not available.  
For these scripts to work, **the DAW mode was used.**
 

The controls shown in points 4-5-6-7-8 are sent through the port **MIDIIN2** 
The controls shown in points 1-2-3 are sent through the port **Arturia KeyLab Essential 61**  


![image](https://github.com/user-attachments/assets/cb98e602-8229-45a7-848f-83751d878eae)


## Rig  Manager

When the keyboard is connected to the computer via USB, two MIDI ports are recognized:

* Arturia Key Lab Essential 61   
* MIDIIN2   

The master keyboard must be associated via the Rig Manager in order to use the `MidiInDevice` block within GiG Script  

![image](https://github.com/user-attachments/assets/130c64c6-7376-4121-91be-a59fb1b532d9)

In the configuration, we create two aliases:  
Arturia -> Arturia Key Lab Essential 61 ( default su CH1)  
ArturiaMidiEx-> MIDIIN2  ( default su CH10)  
 
## Autoload Script
The first script to be copied must be placed in the folder where GiG, during installation, created its directories—usually located under Documents (on Windows OS).


![image](https://github.com/user-attachments/assets/ae062802-c744-4bc4-92ff-53ba7521c00d)

The full path is similar to this:
C:\Users\name\Documents\Gig Performer\Scripts\Autoload

[Download GPSystemScript.gpscript](https://github.com/DomenicoPatella/GPScriptNotepad/blob/main/GPScript/GPSystemScript.gpscript)


>[!IMPORTANT]
>If not present, the Autolad folder must be created


## GiG/Global Script

[Download GiGScript.gpscript]https://github.com/DomenicoPatella/GPScriptNotepad/blob/main/GPScript/Gig%20Script.gpscript  

[Download Global.gpscript]https://github.com/DomenicoPatella/GPScriptNotepad/blob/main/GPScript/GLOBAL%20RACKSPACE%20Script.gpscript  



## OSC Setup
The script uses OSC to send text messages to the display and to turn the PADs on/off  
This technique also makes it possible to use Widgets directly to send messages to the keyboard  


Example in GiG using a Widget for text messages


![image](https://github.com/user-attachments/assets/eff7a602-fc07-43f6-872f-d1d02f24fa5b)


Script version for text   
```
 // Syntax code  
 SendOSCMessage   { /LCD, "## WELCOME TO ##"," #### GIG #####"  } to IP : PORT // Send the message to the specified IP address and port number
```

Example in GiG using a Widget to turn LEDs on/off 
The numeric value has the following format: [LED number][color] (LEDs 1..8) (Colors 0..8)  



![image](https://github.com/user-attachments/assets/d1152685-92ce-4dec-a791-c820dd598b3e)



Messages are sent through the computer's loopback address and the port configured in the OSC section  
Therefore, it is important to configure these parameters in Gig Performer  


![image](https://github.com/user-attachments/assets/73f2055f-bf25-42e4-93d2-82a2288d584c)



The default port used is 11000 (**Gig Performer Listening Port**)  
If you want to use a different value, you must edit the PORT variable inside the GiGScript  

```
// OSC internal 
IP              : string = "127.0.0.1"
PORT            : integer = 11000    
```
## Global Rackspace
In order to send messages, it is necessary to add two blocks  in Global Rackspace
MIDI in Device Arturia   with  Handle "Arturia"  

![image](https://github.com/user-attachments/assets/c62c428f-09a7-4709-a568-52874d6da375)


MIDIOUT2  Device Arturia Key Lab Essential 61  ( The name of the device may be different )  


![image](https://github.com/user-attachments/assets/84e42f8e-912a-4c26-8277-820156857c6a)


## Sample Project


[Download KeyLab61_Daw.gig](https://github.com/DomenicoPatella/GPScriptNotepad/blob/main/GPScript/KeyLab61_Daw.gig)


## Video


<video width="640" height="360" controls>
  <source src="https://raw.githubusercontent.com/DomenicoPatella/GPScriptNotepad/main/GPScript/KeyLabLCD.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

