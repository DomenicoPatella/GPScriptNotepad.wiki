In questo articolo presentiamo un estensione con GPScript per poter gestire il display LCD e i LED della master keyboard della Arturia
Questo progetto prende spunto da vari articoli  scritti nella community anni fa , e da un documento che spiega i messaggi Sysex che sono stati interpretati per ottenere il controllo del display e dei Led

Il documento di riferimento per l'implementazione di queste funzionalià è il seguente  
[Arturia KeyLab MkII SysEx.pdf](https://github.com/user-attachments/files/19890958/Arturia.KeyLab.MkII.SysEx.pdf)

Qui 'articolo pubblicato nella community di riferimento      

https://community.gigperformer.com/t/arturia-keylab-display-on-lcd-screen/4942

In sintesi tramite un attività di reverse engineering , analizzando il traffico  MIDI  tra la tastiera e il software Arturia sono stati identificati questi messaggi   

* Colour LEDs 
* Monochrome LEDs (white)
* LCD Display

### What Are SysEx Messages?  
SysEx (System Exclusive) messages are a special type of MIDI message used to communicate device-specific data. Unlike standard MIDI messages (which are universal), SysEx messages are exclusive to a specific manufacturer or device model.

### Main Features  
Manufacturer-Specific:
Every SysEx message starts with the byte F0 and includes a unique manufacturer ID, ensuring that only the intended device will respond to it.

### Flexible Structure:
SysEx messages can include a variable amount of data and always end with the byte F7
