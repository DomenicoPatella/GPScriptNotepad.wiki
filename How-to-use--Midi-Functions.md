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
