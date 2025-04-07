Ci sono varie funzioni che consento di leggere informazioni MIDI ,modificare e  creare nuovi messaggi e di inviarli all'interno del programma stesso   oppure verso l'esterno.  
All'interno delle system functions troviamo una sezione di metodi specifici per ogni tipo di messaggio ricevuto  


Per il messaggio `NoteMessage` abbiamo due categorie di funzioni 

* Funzioni che elaborano l'oggetto NoteMessage per leggere il contenuto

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

<details>
  <summary><code>GetVelocity</code></summary>

```xml
<KeyWord name="GetVelocity" func="yes">
    <Overload retVal="int" descr="Returns the velocity of a NoteEvent MIDI message. The value will be between 0 and 127">
      <Param name="m : NoteMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary><code>GetReleaseVelocity</code></summary>

```xml
<KeyWord name="GetReleaseVelocity" func="yes">
    <Overload retVal="int" descr="Returns the release velocity of a NoteOffEvent MIDI message. You need to make sure that the message is in fact a NoteOff or the result will always be 0">
      <Param name="m : NoteMessage" />
    </Overload>
  </KeyWord>
```
</details>



* Funzioni che costruiscono un oggetto tipo `NoteMessage`

<details>
  <summary><code>Transpose</code></summary>

```xml
<KeyWord name="Transpose" func="yes">
    <Overload retVal="NoteMessage" descr="Returns a note that has been transposed chromatically by the number of steps">
      <Param name="m : NoteMessage" />
      <Param name="steps : int" />
    </Overload>
  </KeyWord>
```
</details>


<details>
  <summary><code>MakeNoteMessage</code></summary>

```xml
<KeyWord name="MakeNoteMessage" func="yes">
    <Overload retVal="NoteMessage" descr="Returns a Note MIDI message with the specified note number and velocity. The MIDI channel is 1">
      <Param name="number : int" />
      <Param name="velocity : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary><code>MakeNoteMessageEx</code></summary>

```xml
<KeyWord name="MakeNoteMessageEx" func="yes">
    <Overload retVal="NoteMessage" descr="Returns a Note MIDI message with the specified note number and velocity and MIDI channel">
      <Param name="number : int" />
      <Param name="velocity : int" />
      <Param name="channel : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary><code>MakeNoteOffMessage</code></summary>

```xml
<KeyWord name="MakeNoteOffMessage" func="yes">
    <Overload retVal="NoteMessage" descr="Returns a NoteOff MIDI message with the specified note number and release. The MIDI channel is 1">
      <Param name="number : int" />
      <Param name="release : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary><code>MakeNoteOffMessageEx</code></summary>

```xml
<KeyWord name="MakeNoteOffMessageEx" func="yes">
    <Overload retVal="NoteMessage" descr="Returns a NoteOff MIDI message with the specified note number and release and MIDI channel">
      <Param name="number : int" />
      <Param name="release : int" />
      <Param name="channel : int" />
    </Overload>
  </KeyWord>
```
</details>



<details>
  <summary><code>ReinterpretAsNoteOffMessage</code></summary>

```xml
<KeyWord name="ReinterpretAsNoteOffMessage" func="yes">
    <Overload retVal="NoteMessage" descr="Reinterpret an arbitrary MIDI message - you need to know what you are doing">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary><code>ReinterpretAsNoteOnMessage</code></summary>

```xml
<KeyWord name="ReinterpretAsNoteOnMessage" func="yes">
    <Overload retVal="NoteMessage" descr="Reinterpret an arbitrary MIDI message - you need to know what you are doing">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>
 
Le funzioni WithNote.. sono simili a MakeNoteMessage , la differenza è che in questo caso hanno come parametro della funzione  
un oggetto NoteMessage esistente e lo restituiscono modificato. Questo è utile nel caso stiamo elaborando all'interno in un evento    
NoteEvent dove viene passato come parametro l'oggetto NoteMessage  



<details>
  <summary><code>WithNoteNumber</code></summary>

```xml
<KeyWord name="WithNoteNumber" func="yes">
    <Overload retVal="NoteMessage" descr="Changes the note number of a NoteMessage MIDI event">
      <Param name="m : NoteMessage" />
      <Param name="number : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary><code>WithNoteNumberAndVelocity</code></summary>

```xml
<KeyWord name="WithNoteNumberAndVelocity" func="yes">
    <Overload retVal="NoteMessage" descr="Changes the note number and the velocity value of a NoteMessage MIDI event. Setting to 0 will make the message be a NoteOff">
      <Param name="m : NoteMessage" />
      <Param name="n : int" />
      <Param name="v : int" />
    </Overload>
  </KeyWord>
```
</details>
 
<details>
  <summary><code>WithTranspose</code></summary>

```xml
<KeyWord name="WithTranspose" func="yes">
    <Overload retVal="NoteMessage" descr="Returns a note that has been transposed chromatically by the number of steps">
      <Param name="m : NoteMessage" />
      <Param name="steps : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary><code>WithVelocity</code></summary>

```xml
<KeyWord name="WithVelocity" func="yes">
    <Overload retVal="NoteMessage" descr="Changes the velocity value of a NoteMessage MIDI event. Setting to 0 will make the message be a NoteOff">
      <Param name="m : NoteMessage" />
      <Param name="v : int" />
    </Overload>
  </KeyWord>
```
</details> 

Una volta costruito un oggetto NoteMessage  o MidiMessage ci sono altre funzioni che permettono l'invio sui diversi blocchi MIDI a seconda   
del contesto 

<details>
  <summary><code>SendNow</code></summary>

```xml
<KeyWord name="SendNow" func="yes">
    <Overload retVal="" descr="Send a MIDI event out immediately">
      <Param name="p : MidiInBlock" />
      <Param name="m : midiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary><code>SendNow</code></summary>

```xml
<KeyWord name="SendNow" func="yes">
    <Overload retVal="" descr="Send a MIDI event out immediately - only for use in a Scriptlet">
      <Param name="m : midiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary><code>SendNowExternal</code></summary>

```xml
<KeyWord name="SendNowExternal" func="yes">
    <Overload retVal="" descr="Send a MIDI event out immediately through a MIDI Out block">
      <Param name="p : MidiOutBlock" />
      <Param name="m : midiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary><code>SendLater</code></summary>

```xml
<KeyWord name="SendLater" func="yes">
    <Overload retVal="" descr="Schedule a MIDI event to be sent out at some specified time in the future">
      <Param name="p : MidiInBlock" />
      <Param name="m : midiMessage" />
      <Param name="delayInMS : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary><code>SendLater</code></summary>

```xml
<KeyWord name="SendLater" func="yes">
    <Overload retVal="" descr="Schedule a MIDI event to be sent out in the future - only for use in a Scriptlet">
      <Param name="m : midiMessage" />
      <Param name="delayInMS : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary><code>SendNowToMidiOutDevice</code></summary>

```xml
<KeyWord name="SendNowToMidiOutDevice" func="yes">
    <Overload retVal="" descr="Send a MIDI event out immediately through a physical MIDI Out device">
      <Param name="deviceName : String" />
      <Param name="m : midiMessage" />
    </Overload>
  </KeyWord>
```
</details>


In questo esempio nello script del rackspace inseriamo un codice per intercettare  `NoteMessage`  ed elaborare il contenuto  con altre funzioni  
specifiche come  `GetNoteNumber` , `GetVelocity`  

>💡 **Tip:**  
> Se inseriamo gli eventi a livello di workspace , bisognerà  inserire una funzione di Send altrimenti il   messaggio non verrà inviato  
> nel rackspace corrente



```
/******************************************************
//
// Rackspace Script 
// 
******************************************************/
var KeyboardIn: MidiInBlock

Initialization
	
	Print("Rackspace script ")
	
End



On NoteEvent(m : NoteMessage) from KeyboardIn 
	var 
	note : int 
	vel : int
	rel : int
	noteName: string
	
	note= GetNoteNumber(m) //return a note number 
	noteName= NoteNumberToNoteName(note) // return note name
	vel = GetVelocity(m)  //return a velocity [0..127] 
	Print ("Note Num -> "+ note + " Note Name ->" + noteName + " Vel->" + vel)
	SendNow ( KeyboardIn , m )
	
End

```


![NoteEvent](https://github.com/user-attachments/assets/3fa74bb3-7fc5-4142-89a4-a0ea33866c14)


`NoteMessage` ha due eventi specifici che vengono elaborati quando la nota viene premuta `NoteOnEvent` o rilasciata `NoteOffEvent`



```
/******************************************************
//
// Rackspace Script 
// 
******************************************************/
var KeyboardIn: MidiInBlock

Initialization
	
	Print("Rackspace script ")
	
End

On NoteOnEvent(m : NoteMessage) from KeyboardIn
	var 
	note : int 
	vel : int
	
	note= GetNoteNumber(m) //return a note number 
	vel = GetVelocity(m)  //return a velocity [0..127] 
	Print ("Note On->" + note + " Vel On->" + vel)
	
End


On NoteOffEvent(m : NoteMessage) from KeyboardIn
	var 
	note : int 
	vel : int
	rel : int
	
	note= GetNoteNumber(m) //return a note number 
	rel = GetReleaseVelocity(m)  //return the release velocity [0..127]
	Print ("Note Off->" + note + " Release Vel->" + rel)
	
End	

```
	