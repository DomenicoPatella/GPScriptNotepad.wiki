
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
La master keyboard utilizza due modalitè di fabbrica AnalogLab e Daw     
Per poter utilizzare i controlli presenti nella figura 5 dobbiamo usare una di queste perchè nelle modalità User questi controlli non sono disponibili  
Per il funzionamento di questi script è stata utilizzata la modalità **DAW**

Quando la  keyboard è collegata al computer vengono riconosciute due  porte MIDI tramite il collegamento USB   
* Arturia Key Lab Essential 61   
* MIDIIN2    

I controlli raffigurati nei punti 4-5-6-7-8  vengono inviati tramite la porta **MIDIIN2**  
I controlli raffigurati nei punti 1-2-3 vengono inviati tramite la porta ** Arturia Key Lab Essential 61**  


![image](https://github.com/user-attachments/assets/cb98e602-8229-45a7-848f-83751d878eae)


## Rig  Manager
La master keyboard deve essere associato tramite il Rig Manager per poter utilizzare il blocco `MidiInDevice` all'interno di GiG Script 


![image](https://github.com/user-attachments/assets/130c64c6-7376-4121-91be-a59fb1b532d9)

Nella configurazione creiamo due Alias    
Arturia -> Arturia Key Lab Essential 61 ( default su CH1)  
ArturiaMidiEx-> MIDIIN2  ( default su CH10)  
 
## Autoload Script
Il primo script da copiare deve essere inserito nella cartella dove GiG durante l'installazione ha creato le cartelle che solitamente si trovano sotto Documents (Win OS) 

![image](https://github.com/user-attachments/assets/ae062802-c744-4bc4-92ff-53ba7521c00d)

Il percorso completo è simile a questo 
C:\Users\name\Documents\Gig Performer\Scripts\Autoload

Il file da copiare è questo  
[Download GPSystemScript.gpscript](https://github.com/DomenicoPatella/GPScriptNotepad/blob/main/GPScript/GPSystemScript.gpscript)


>[!IMPORTANT]
>Se non presente la cartella Autolad deve essere creata



## OSC Setup
Lo script utilizza OSC per inviare i messaggi di testo al Display e accendere/ spegnere i PAD   
Questa tecnica rende possibile eventualmente di utilizzare  direttamente i Widget per poter inviare i messaggi alla keyboard


Esempio in GiG tramite Widget per messaggi di testo 

![image](https://github.com/user-attachments/assets/eff7a602-fc07-43f6-872f-d1d02f24fa5b)



Script version for text   
```
 // Syntax code  
 SendOSCMessage   { /LCD, "## WELCOME TO ##"," #### GIG #####"  } to IP : PORT // Send the message to the specified IP address and port number
```

Esempio in GiG tramite Widget per accensione/spegnimento LED  
Il valore numerico ha questo formato [num led][color]  (Led 1..8 ) (Color 0..8)   



![image](https://github.com/user-attachments/assets/d1152685-92ce-4dec-a791-c820dd598b3e)


I messaggi vengono inviati tramite l'indirizzo loopback del computer e la porta configurata nella sezione OSC
Importante è quindi configurare questi parametri in GiG performer  


![image](https://github.com/user-attachments/assets/73f2055f-bf25-42e4-93d2-82a2288d584c)


La porta utilizzata e la 11000 (Gig Performer Listening Port ). Nel caso si intenda utilzzare un valore diverso bisogna andare nello script GiGScript e modificare la variabile PORT

```
// OSC internal 
IP              : string = "127.0.0.1"
PORT            : integer = 11000    
```

Configurazione in OSC setup


## Progetto di esempio
Qui potete scaricare il progetto per poter testare le funzioni 

[Download KeyLab61_Daw.gig](https://github.com/DomenicoPatella/GPScriptNotepad/blob/main/GPScript/KeyLab61_Daw.gig)


## MENU E FUNZIONI
Tramite il Knob centrale è possibile scorrere il menù che ha la seguente struttura 

SETLIST->RACKSPACE->SET BPM->TIME SIGNATURE NUM->TIME SIGNATURE DEN -> TRANSPOSE

Per poter entrare nel Menu bisogna premere il tasto Knob   
Per uscire bisogna premere nuovamente il tasto Knob  

SETLIST 
In questo menu tramite i tasti freccia <- -> è possibile scorrere le song part 
Con la rotazione si scorre attraverso la setlist
Per cambiare setlist si possono usare i tasti  Preset(Setlist + ) e Cat/Char ( Setlist -)

RACKSPACE 
In questo menu tramite i tasti freccia <- -> è possibile scorrere le variazioni
Con la rotazione si scorre il rackspace

SET BPM
In questo menu tramite lo scorrimento è possbile modificare il BPM 

TIME SIGNATURE NUM
In questo menu tramite lo scorrimento è possbile modificare il numeratore del Tempo

TIME SIGNATURE DEN
In questo menu tramite lo scorrimento è possbile modificare il denominatore del Tempo

TRANSPOSE
In questo menu tramite lo scorrimento è possbile modificare il trasporto delle note



![image](https://github.com/user-attachments/assets/2cccb754-6ef0-47c4-9264-5c82bf4cdf7a)

