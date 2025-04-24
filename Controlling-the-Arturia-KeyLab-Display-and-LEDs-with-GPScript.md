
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
> I test e le descrizioni sono stati fatti su una KeyLab Essential 61 firmware 1.1.0 
> Ragionevolmente dovrebbero essere valide anche per la versione MKII ma non sono in grado di verificare la piena compatibilità


# Keyboard
La keyboard essential 61  utilizza due porte MIDI  
Arturia        -> CH1  ( default piano keyobard / Encoders/Faders )
ArturiaMidiEx  -> CH10 ( Specific Controls for DAW/ANALOG LAB) 



![image](https://github.com/user-attachments/assets/37f8c216-7e67-4937-bebe-381c09f960dc)


![image](https://github.com/user-attachments/assets/cb98e602-8229-45a7-848f-83751d878eae)



Il "problema" di questa tastiera è che non è possibile personalizzare i controlli aggiuntivi , che sono solo attivi nelle modalità di fabbrica
Nel mio caso ho scelto di utilizzare la modalità DAW 




![image](https://github.com/user-attachments/assets/2cccb754-6ef0-47c4-9264-5c82bf4cdf7a)

