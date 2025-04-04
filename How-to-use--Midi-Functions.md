Ci sono varie funzioni che consento di leggere informazioni MIDI  ,modificare e  creare nuovi messaggi e di inviarli all'interno del programma stesso oppure verso l'esterno.All'interno delle system functions troviamo una sezione di metodi specifice per ogni tipo di mesaggio ricevuto

Per il messaggio NoteMessage abbiamo due categorie di funzioni 

Funzioni che elaborano l'oggetto NoteMessage per leggere il contenuto

<details>
  <summary><code>GetNoteNumber</code></summary>

```xml
<KeyWord name="GetNoteNumber" func="yes">
    <Overload retVal="int" descr="Returns the note number of a NoteMessage MIDI event">
        <Param name="m : NoteMessage"/>
    </Overload>
</KeyWord>
```
</details> 

GetVelocity
GetReleaseVelocity


Funzioni che costruiscono un oggetto tipo oteMessage

Transpose   
MakeNoteMessage   
MakeNoteMessageEx   
MakeNoteOffMessage   
MakeNoteOffMessageEx   
ReinterpretAsNoteOffMessage   
ReinterpretAsNoteOnMessage  
WithNoteNumber  
WithNoteNumberAndVelocity  
WithTranspose  
WithVelocity  

Una volta costruito un oggetto NoteMessage  o MidiMessage ci sono altre funzioni che permettono l'invio sui diversi blocchi MIDI a seconda   
del contesto 

SendNow   
SendLater  
SendNowToMidiOutDevice    


In questo esempio nello script del rackspace inseriamo un codice per intercettare le  NoteMessage  ed elaborare il contenuto  con altre funzioni  
specifiche come  GetNoteNumber , GetVelocity .  
Se inseriamo gli eventi a livello di workspace , bisognerà  inserire una funzione di Send altrimenti il   messaggio verrà bloccato 

