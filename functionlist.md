<details>
  <summary>➕ <code>ACos</code></summary>

```xml
<KeyWord name="ACos" func="yes">
    <Overload retVal="double" descr="Returns the inverse cos of x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ASin</code></summary>

```xml
<KeyWord name="ASin" func="yes">
    <Overload retVal="double" descr="Returns the inverse sin of x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ATan</code></summary>

```xml
<KeyWord name="ATan" func="yes">
    <Overload retVal="double" descr="Returns the inverse tan of x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AbletonLink_Enable</code></summary>

```xml
<KeyWord name="AbletonLink_Enable" func="yes">
    <Overload retVal="" descr="Enable or disable Ableton Link">
      <Param name="enable : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AbletonLink_Enabled</code></summary>

```xml
<KeyWord name="AbletonLink_Enabled" func="yes">
    <Overload retVal="Boolean" descr="Returns whether Ableton Link is enabled" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Abs</code></summary>

```xml
<KeyWord name="Abs" func="yes">
    <Overload retVal="double" descr="Returns the absolute value of x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AddChordInterval</code></summary>

```xml
<KeyWord name="AddChordInterval" func="yes">
    <Overload retVal="" descr="Add a user defined chord interval to the chord dictionary">
      <Param name="cr : ChordRecognizer" />
      <Param name="interval : integer array" />
      <Param name="chordName : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AllNotesOff</code></summary>

```xml
<KeyWord name="AllNotesOff" func="yes">
    <Overload retVal="" descr="Send All Notes Off and reset controllers">
      <Param name="p : MidiInBlock" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AllNotesOff</code></summary>

```xml
<KeyWord name="AllNotesOff" func="yes">
    <Overload retVal="" descr="Send All Notes Off and reset controllers" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AltKeyDown</code></summary>

```xml
<KeyWord name="AltKeyDown" func="yes">
    <Overload retVal="Boolean" descr="See if alt key is down" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AppendBoolean</code></summary>

```xml
<KeyWord name="AppendBoolean" func="yes">
    <Overload retVal="" descr="Append the boolean to the end of the array if there is room otherwise fail silently">
      <Param name="a : Boolean Array" />
      <Param name="value : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AppendDouble</code></summary>

```xml
<KeyWord name="AppendDouble" func="yes">
    <Overload retVal="" descr="Append the double to the end of the array if there is room otherwise fail silently">
      <Param name="a : Double Array" />
      <Param name="value : Double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AppendInteger</code></summary>

```xml
<KeyWord name="AppendInteger" func="yes">
    <Overload retVal="" descr="Append the integer to the end of the array if there is room otherwise fail silently">
      <Param name="a : Integer Array" />
      <Param name="value : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AppendString</code></summary>

```xml
<KeyWord name="AppendString" func="yes">
    <Overload retVal="" descr="Append the string to the end of the array if there is room otherwise fail silently">
      <Param name="a : String Array" />
      <Param name="value : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AudioMixer_GetChannelStripName</code></summary>

```xml
<KeyWord name="AudioMixer_GetChannelStripName" func="yes">
    <Overload retVal="String" descr="Returns the name of the channel strip at the given number - zero indexd">
      <Param name="aBlock : AudioMixerBlock" />
      <Param name="channelStripNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AudioMixer_GetNumberOfChannelStrips</code></summary>

```xml
<KeyWord name="AudioMixer_GetNumberOfChannelStrips" func="yes">
    <Overload retVal="Integer" descr="Returns the number of channels in an audio mixer block">
      <Param name="aBlock : AudioMixerBlock" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AudioMixer_SetChannelStripName</code></summary>

```xml
<KeyWord name="AudioMixer_SetChannelStripName" func="yes">
    <Overload retVal="" descr="Set the name of the channel strip at the given number - zero indexd">
      <Param name="aBlock : AudioMixerBlock" />
      <Param name="channelStripNumber : integer" />
      <Param name="channelStripName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AudioStreamer_GetCurrentTrackNumber</code></summary>

```xml
<KeyWord name="AudioStreamer_GetCurrentTrackNumber" func="yes">
    <Overload retVal="Integer" descr="Returns the index number of the currently selected track - returns -1 if no track selected - Experimental">
      <Param name="aBlock : StreamingFilePlayerBlock" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AudioStreamer_GetMarkerCount</code></summary>

```xml
<KeyWord name="AudioStreamer_GetMarkerCount" func="yes">
    <Overload retVal="Integer" descr="Returns the number of markers for the specified track number - Experimental">
      <Param name="aBlock : StreamingFilePlayerBlock" />
      <Param name="trackNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AudioStreamer_GetMarkerName</code></summary>

```xml
<KeyWord name="AudioStreamer_GetMarkerName" func="yes">
    <Overload retVal="String" descr="Returns the name of a specific marker in the specified track number - Experimental">
      <Param name="aBlock : StreamingFilePlayerBlock" />
      <Param name="trackNumber : integer" />
      <Param name="markerNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AudioStreamer_GetTrackCount</code></summary>

```xml
<KeyWord name="AudioStreamer_GetTrackCount" func="yes">
    <Overload retVal="Integer" descr="Returns the number of tracks in the streamer - Experimental">
      <Param name="aBlock : StreamingFilePlayerBlock" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AudioStreamer_GetTrackName</code></summary>

```xml
<KeyWord name="AudioStreamer_GetTrackName" func="yes">
    <Overload retVal="String" descr="Returns the name of the track if it exists - Experimental">
      <Param name="aBlock : StreamingFilePlayerBlock" />
      <Param name="trackNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AudioStreamer_GoToMarkerNumber</code></summary>

```xml
<KeyWord name="AudioStreamer_GoToMarkerNumber" func="yes">
    <Overload retVal="bool" descr="Go to the specific marker in the current track - Experimental">
      <Param name="aBlock : StreamingFilePlayerBlock" />
      <Param name="markerNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AudioStreamer_SwitchToTrack</code></summary>

```xml
<KeyWord name="AudioStreamer_SwitchToTrack" func="yes">
    <Overload retVal="" descr="Switch to a tracknumber if it exists otherwise ignore">
      <Param name="aBlock : StreamingFilePlayerBlock" />
      <Param name="trackNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AudioStreamer_getIndexOfFirstTrackStartingWithName</code></summary>

```xml
<KeyWord name="AudioStreamer_getIndexOfFirstTrackStartingWithName" func="yes">
    <Overload retVal="Integer" descr="Returns the track index for the given name - -1 if not found">
      <Param name="aBlock : StreamingFilePlayerBlock" />
      <Param name="trackName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AutoSustainer_GetHeldNotes</code></summary>

```xml
<KeyWord name="AutoSustainer_GetHeldNotes" func="yes">
    <Overload retVal="all" descr="returns all currently held down notes as an integer array without velocities">
      <Param name="sustainer : AutoSustainer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AutoSustainer_Play</code></summary>

```xml
<KeyWord name="AutoSustainer_Play" func="yes">
    <Overload retVal="" descr="Play and sustain an incoming note message through the AutoSustainer">
      <Param name="sustainer : AutoSustainer" />
      <Param name="m : NoteMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AutoSustainer_RespectParameters</code></summary>

```xml
<KeyWord name="AutoSustainer_RespectParameters" func="yes">
    <Overload retVal="" descr="Indicate whether notes should respect MidiInBlock parameters">
      <Param name="sustainer : AutoSustainer" />
      <Param name="respect : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AutoSustainer_SetTarget</code></summary>

```xml
<KeyWord name="AutoSustainer_SetTarget" func="yes">
    <Overload retVal="" descr="Specify the MidiInBlock to use for sending out notes using this AutoSustainer object">
      <Param name="sustainer : AutoSustainer" />
      <Param name="m : MidiInBlock" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>AutoSustainer_Stop</code></summary>

```xml
<KeyWord name="AutoSustainer_Stop" func="yes">
    <Overload retVal="" descr="Stop all pending notes">
      <Param name="sustainer : AutoSustainer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>BetweenNotes</code></summary>

```xml
<KeyWord name="BetweenNotes" func="yes">
    <Overload retVal="Boolean" descr="Returns true if the MIDI Note message is between the lower and higher values exclusive">
      <Param name="lowerNote : int" />
      <Param name="note : NoteMessage" />
      <Param name="upperNote : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>BindExternalWidget</code></summary>

```xml
<KeyWord name="BindExternalWidget" func="yes">
    <Overload retVal="Boolean" descr="Access a widget in another rackspace - boolean return value indicates whether widget was found - experimental">
      <Param name="ew : ExternalWidget" />
      <Param name="widgetName : String" />
      <Param name="rackspaceName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>BindWidget</code></summary>

```xml
<KeyWord name="BindWidget" func="yes">
    <Overload retVal="Boolean" descr="Access a widget in the rackspace containing this scriptlet - boolean return value indicates whether widget was found - experimental">
      <Param name="ew : ExternalWidget" />
      <Param name="widgetName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>BoolToString</code></summary>

```xml
<KeyWord name="BoolToString" func="yes">
    <Overload retVal="String" descr="Returns a string representation of a boolean value">
      <Param name="b : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>BroadcastPluginParameters</code></summary>

```xml
<KeyWord name="BroadcastPluginParameters" func="yes">
    <Overload retVal="" descr="Send out the current value of every parameter in the scriptlet" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>CC_LoadFromFile</code></summary>

```xml
<KeyWord name="CC_LoadFromFile" func="yes">
    <Overload retVal="Boolean" descr="Load a curve that was created with a Curve Component">
      <Param name="cc : CurveComponent" />
      <Param name="filename : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>CC_SaveToFile</code></summary>

```xml
<KeyWord name="CC_SaveToFile" func="yes">
    <Overload retVal="Boolean" descr="Save a possibly changed curve to file">
      <Param name="cc : CurveComponent" />
      <Param name="filename : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>CC_Scale</code></summary>

```xml
<KeyWord name="CC_Scale" func="yes">
    <Overload retVal="Double" descr="Return the Y value for the inputted x value">
      <Param name="cc : CurveComponent" />
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Ceiling</code></summary>

```xml
<KeyWord name="Ceiling" func="yes">
    <Overload retVal="integer" descr="Rounds x upward returning the smallest integral value that is not less than x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ChangeSelectedPluginBusLayout</code></summary>

```xml
<KeyWord name="ChangeSelectedPluginBusLayout" func="yes">
    <Overload retVal="" descr="Show the bus layout of the selected plugin - if any" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ChordPro_GoToFractionOfPage</code></summary>

```xml
<KeyWord name="ChordPro_GoToFractionOfPage" func="yes">
    <Overload retVal="" descr="Set the top of the Chord Pro window to some fraction of the total page">
      <Param name="fraction : Double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ChordPro_GotoLine</code></summary>

```xml
<KeyWord name="ChordPro_GotoLine" func="yes">
    <Overload retVal="" descr="Set the top of the Chord Pro window to the given line number">
      <Param name="lineNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ChordPro_GotoMarker</code></summary>

```xml
<KeyWord name="ChordPro_GotoMarker" func="yes">
    <Overload retVal="" descr="Set the top of the Chord Pro window to the given marker name">
      <Param name="marker : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ChordPro_GotoSongPart</code></summary>

```xml
<KeyWord name="ChordPro_GotoSongPart" func="yes">
    <Overload retVal="" descr="Set the top of the Chord Pro window to the given songpart">
      <Param name="songpartName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ClearArray</code></summary>

```xml
<KeyWord name="ClearArray" func="yes">
    <Overload retVal="" descr="Resets the array size to 0">
      <Param name="a : array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ClearLogWindow</code></summary>

```xml
<KeyWord name="ClearLogWindow" func="yes">
    <Overload retVal="" descr="Clear the log window - duh!" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ClearNoteTracker</code></summary>

```xml
<KeyWord name="ClearNoteTracker" func="yes">
    <Overload retVal="" descr="Reinitializes the note tracker although it is generally not necessary">
      <Param name="nt : NoteTracker" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ClearSongPartSnapshot</code></summary>

```xml
<KeyWord name="ClearSongPartSnapshot" func="yes">
    <Overload retVal="" descr="Remove the current snapshot when in setlist mode - fails silently if not in setlist mode" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ClockTime</code></summary>

```xml
<KeyWord name="ClockTime" func="yes">
    <Overload retVal="double" descr="Gets the current time in milliseconds" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>CloseAllPluginWindows</code></summary>

```xml
<KeyWord name="CloseAllPluginWindows" func="yes">
    <Overload retVal="" descr="Close all plugins associated with this rackspace or optionally with all rackspaces - in the GigScript the allRackspaces argument MUST be true">
      <Param name="allRackspaces : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>CloseLogWindow</code></summary>

```xml
<KeyWord name="CloseLogWindow" func="yes">
    <Overload retVal="" descr="Close the log window - duh!" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ClosePlugin</code></summary>

```xml
<KeyWord name="ClosePlugin" func="yes">
    <Overload retVal="" descr="Close the plugin editor">
      <Param name="p : Block" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>CloseScriptWindow</code></summary>

```xml
<KeyWord name="CloseScriptWindow" func="yes">
    <Overload retVal="" descr="Close the script editor window - if open - for the current rackspace" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ColorToRGB</code></summary>

```xml
<KeyWord name="ColorToRGB" func="yes">
    <Overload retVal="" descr="Convert a color back to R G B A values each between 0.0 and 1.0">
      <Param name="color : Integer" />
      <Param name="RGBA : double Array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>CopySubstring</code></summary>

```xml
<KeyWord name="CopySubstring" func="yes">
    <Overload retVal="String" descr="Return the section of the source string based on the start index and desired length">
      <Param name="source : String" />
      <Param name="startIndex : Integer" />
      <Param name="length : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Cos</code></summary>

```xml
<KeyWord name="Cos" func="yes">
    <Overload retVal="double" descr="Returns the cos of x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>DecibelToLinear</code></summary>

```xml
<KeyWord name="DecibelToLinear" func="yes">
    <Overload retVal="Double" descr="Convert db value to its linear equivalent">
      <Param name="value : Double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>DisplayTemporaryMessage</code></summary>

```xml
<KeyWord name="DisplayTemporaryMessage" func="yes">
    <Overload retVal="" descr="Displays the string at the top of the main window">
      <Param name="s : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>DoubleToString</code></summary>

```xml
<KeyWord name="DoubleToString" func="yes">
    <Overload retVal="String" descr="Converts a double to a string with the specified number of places">
      <Param name="d : double" />
      <Param name="places : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>DuplicateSelectedPlugin</code></summary>

```xml
<KeyWord name="DuplicateSelectedPlugin" func="yes">
    <Overload retVal="" descr="Duplicates the selected plugin - if any" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>EA_AddArgument</code></summary>

```xml
<KeyWord name="EA_AddArgument" func="yes">
    <Overload retVal="" descr="Add an argument to an external application manager">
      <Param name="ea : ExternalApplication" />
      <Param name="arg : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>EA_ClearAllArgs</code></summary>

```xml
<KeyWord name="EA_ClearAllArgs" func="yes">
    <Overload retVal="" descr="Clear the list of arguments so you can start again">
      <Param name="ea : ExternalApplication" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>EA_SetProgramName</code></summary>

```xml
<KeyWord name="EA_SetProgramName" func="yes">
    <Overload retVal="" descr="Set the name of the program to be run">
      <Param name="ea : ExternalApplication" />
      <Param name="name : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>EA_Start</code></summary>

```xml
<KeyWord name="EA_Start" func="yes">
    <Overload retVal="" descr="Open or run the external application">
      <Param name="ea : ExternalApplication" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>EA_Stop</code></summary>

```xml
<KeyWord name="EA_Stop" func="yes">
    <Overload retVal="" descr="Close or terminate the external application - not guaranteed to work">
      <Param name="ea : ExternalApplication" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>EnableGenerator</code></summary>

```xml
<KeyWord name="EnableGenerator" func="yes">
    <Overload retVal="" descr="Enables or disables any generator (LFO, ramp, squarewave, ADSR, etc)">
      <Param name="f : Generator" />
      <Param name="enable : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>EnableMetronome</code></summary>

```xml
<KeyWord name="EnableMetronome" func="yes">
    <Overload retVal="" descr="Turn the metronome on or off">
      <Param name="enable : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>EnablePlayhead</code></summary>

```xml
<KeyWord name="EnablePlayhead" func="yes">
    <Overload retVal="" descr="Start or stop the global playhead">
      <Param name="enable : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Exp</code></summary>

```xml
<KeyWord name="Exp" func="yes">
    <Overload retVal="double" descr="Returns e to the power of x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>FileExists</code></summary>

```xml
<KeyWord name="FileExists" func="yes">
    <Overload retVal="whether" descr="Check if a file exists - experimental and unsupported - this could easily blow up Gig Performer or overwrite - returns whether saved">
      <Param name="filename : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>FindChordName</code></summary>

```xml
<KeyWord name="FindChordName" func="yes">
    <Overload retVal="String" descr="Given a note tracker with pending notes - get the string name of the chord">
      <Param name="cr : ChordRecognizer" />
      <Param name="nt : NoteTracker" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Floor</code></summary>

```xml
<KeyWord name="Floor" func="yes">
    <Overload retVal="integer" descr="Rounds x downward returning the largest integral value that is not greater than x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>FormatTime</code></summary>

```xml
<KeyWord name="FormatTime" func="yes">
    <Overload retVal="String" descr="Returns a formatted timestamp from a given time in milliseconds">
      <Param name="timeInMS : double" />
      <Param name="format : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GPWindowToBack</code></summary>

```xml
<KeyWord name="GPWindowToBack" func="yes">
    <Overload retVal="" descr="Put this GP main window behind other windows" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GPWindowToFront</code></summary>

```xml
<KeyWord name="GPWindowToFront" func="yes">
    <Overload retVal="" descr="Bring this GP window to the front" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GPWindowVisible</code></summary>

```xml
<KeyWord name="GPWindowVisible" func="yes">
    <Overload retVal="" descr="Show or hide GP window">
      <Param name="visible : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetADSRAttackLevel</code></summary>

```xml
<KeyWord name="GetADSRAttackLevel" func="yes">
    <Overload retVal="double" descr="Get the maximum volume level of the attack phase of an ADSR">
      <Param name="f : ADSR" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetADSRAttackTime</code></summary>

```xml
<KeyWord name="GetADSRAttackTime" func="yes">
    <Overload retVal="int" descr="Get the time in milliseconds of the attack phase of an ADSR">
      <Param name="f : ADSR" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetADSRDecayTime</code></summary>

```xml
<KeyWord name="GetADSRDecayTime" func="yes">
    <Overload retVal="int" descr="Get the time in milliseconds of the decay phase of an ADSR">
      <Param name="f : ADSR" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetADSRReleaseTime</code></summary>

```xml
<KeyWord name="GetADSRReleaseTime" func="yes">
    <Overload retVal="int" descr="Get the time in milliseconds of the total release time of an ADSR">
      <Param name="f : ADSR" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetADSRSustainLevel</code></summary>

```xml
<KeyWord name="GetADSRSustainLevel" func="yes">
    <Overload retVal="double" descr="Get the level of the sustain phase of an ADSR">
      <Param name="f : ADSR" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetActivePreset</code></summary>

```xml
<KeyWord name="GetActivePreset" func="yes">
    <Overload retVal="Integer" descr="Get the index of the current preset in the plugin block">
      <Param name="p : Block" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetAfterTouchValue</code></summary>

```xml
<KeyWord name="GetAfterTouchValue" func="yes">
    <Overload retVal="Integer" descr="Returns the current aftertouch value of an Aftertouch MIDI message">
      <Param name="m : AfterTouchMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetBPM</code></summary>

```xml
<KeyWord name="GetBPM" func="yes">
    <Overload retVal="double" descr="Returns the current global BPM value" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetByte</code></summary>

```xml
<KeyWord name="GetByte" func="yes">
    <Overload retVal="Integer" descr="Returns one of the byte values of a MIDI message. The byteNumber must be within the range 0..2">
      <Param name="m : MidiMessage" />
      <Param name="byteNumber : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetCCNumber</code></summary>

```xml
<KeyWord name="GetCCNumber" func="yes">
    <Overload retVal="Integer" descr="Returns the Controller Number of a ControlChange MIDI message">
      <Param name="m : ControlChangeMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetCCValue</code></summary>

```xml
<KeyWord name="GetCCValue" func="yes">
    <Overload retVal="Integer" descr="Returns the Controller value of a ControlChange MIDI message">
      <Param name="m : ControlChangeMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetChannel</code></summary>

```xml
<KeyWord name="GetChannel" func="yes">
    <Overload retVal="Integer" descr="Returns the MIDI channel number (between 1 and 16) of any MIDI message">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetChordProFileName</code></summary>

```xml
<KeyWord name="GetChordProFileName" func="yes">
    <Overload retVal="String" descr="Get the name of the associated chordpro file at the given index">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetContinuousPreviousValue</code></summary>

```xml
<KeyWord name="GetContinuousPreviousValue" func="yes">
    <Overload retVal="Double" descr="Get the previous value of this parameter">
      <Param name="p : Continuous" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetCurrentProgramChangeOrBankNumber</code></summary>

```xml
<KeyWord name="GetCurrentProgramChangeOrBankNumber" func="yes">
    <Overload retVal="Integer" descr="Returns the PC MSB or LSB of the current varation or song part defined by itemNumber 0 1 2 respectively">
      <Param name="itemNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetCurrentRackspaceIndex</code></summary>

```xml
<KeyWord name="GetCurrentRackspaceIndex" func="yes">
    <Overload retVal="integer" descr="Returns the index of the current rackspace" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetCurrentSetlistIndex</code></summary>

```xml
<KeyWord name="GetCurrentSetlistIndex" func="yes">
    <Overload retVal="Integer" descr="Get the index of the currently active setlist - returns -1 if not in setlist mode" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetCurrentSetlistName</code></summary>

```xml
<KeyWord name="GetCurrentSetlistName" func="yes">
    <Overload retVal="String" descr="Get the name of the current setlist" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetCurrentSongIndex</code></summary>

```xml
<KeyWord name="GetCurrentSongIndex" func="yes">
    <Overload retVal="Integer" descr="Get the index of the current song - negative 1 if it does not exist" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetCurrentSongName</code></summary>

```xml
<KeyWord name="GetCurrentSongName" func="yes">
    <Overload retVal="String" descr="Get the name of the current song" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetCurrentSongPart</code></summary>

```xml
<KeyWord name="GetCurrentSongPart" func="yes">
    <Overload retVal="integer" descr="Get the index of the current song part" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetCurrentSongPartIndex</code></summary>

```xml
<KeyWord name="GetCurrentSongPartIndex" func="yes">
    <Overload retVal="Integer" descr="Get the index of the current song part - negative 1 if it does not exist" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetCurrentSongPartName</code></summary>

```xml
<KeyWord name="GetCurrentSongPartName" func="yes">
    <Overload retVal="String" descr="Get the name of the current song part" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetCurrentVariation</code></summary>

```xml
<KeyWord name="GetCurrentVariation" func="yes">
    <Overload retVal="integer" descr="Returns the index of the current variation" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetDiscreteParameterItem</code></summary>

```xml
<KeyWord name="GetDiscreteParameterItem" func="yes">
    <Overload retVal="String" descr="Returns the string item at the given offset for this parameter">
      <Param name="p : Discrete" />
      <Param name="offset : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetDiscreteParameterItemCount</code></summary>

```xml
<KeyWord name="GetDiscreteParameterItemCount" func="yes">
    <Overload retVal="Integer" descr="Returns the number of strings defined for this parameter">
      <Param name="p : Discrete" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetDiscretePreviousValue</code></summary>

```xml
<KeyWord name="GetDiscretePreviousValue" func="yes">
    <Overload retVal="String" descr="Get the previous value of this parameter">
      <Param name="p : Discrete" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetEnvVariable</code></summary>

```xml
<KeyWord name="GetEnvVariable" func="yes">
    <Overload retVal="String" descr="Return the value of an environment variable">
      <Param name="name : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetExternalWidgetHideState</code></summary>

```xml
<KeyWord name="GetExternalWidgetHideState" func="yes">
    <Overload retVal="Boolean" descr="Get the current hide state of an external widget">
      <Param name="ew : ExternalWidget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetExternalWidgetLabel</code></summary>

```xml
<KeyWord name="GetExternalWidgetLabel" func="yes">
    <Overload retVal="String" descr="Get the current label of an external widget">
      <Param name="ew : ExternalWidget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetExternalWidgetValue</code></summary>

```xml
<KeyWord name="GetExternalWidgetValue" func="yes">
    <Overload retVal="Double" descr="Get the current value of an external widget">
      <Param name="ew : ExternalWidget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetGPPresetList</code></summary>

```xml
<KeyWord name="GetGPPresetList" func="yes">
    <Overload retVal="String" descr="Get the Nth chunk of GP Preset names">
      <Param name="p : Block" />
      <Param name="chunkN : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetGPPresetListCount</code></summary>

```xml
<KeyWord name="GetGPPresetListCount" func="yes">
    <Overload retVal="Integer" descr="Returns the number of GP Presets for this plugin">
      <Param name="p : Block" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetGPWindowKioskMode</code></summary>

```xml
<KeyWord name="GetGPWindowKioskMode" func="yes">
    <Overload retVal="Boolean" descr="Get whether Gig Performer is in kiosk mode" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetGPWindowState</code></summary>

```xml
<KeyWord name="GetGPWindowState" func="yes">
    <Overload retVal="String" descr="Get the current state of the main window" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetGPWindowVisible</code></summary>

```xml
<KeyWord name="GetGPWindowVisible" func="yes">
    <Overload retVal="Boolean" descr="See if main window is visible" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetGeneraterAmplitude</code></summary>

```xml
<KeyWord name="GetGeneraterAmplitude" func="yes">
    <Overload retVal="double" descr="Deprecated - Get the current value of a generator">
      <Param name="f : Generator" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetGeneratorAmplitude</code></summary>

```xml
<KeyWord name="GetGeneratorAmplitude" func="yes">
    <Overload retVal="double" descr="Get the current value of a generator">
      <Param name="f : Generator" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetGlobalTranspose</code></summary>

```xml
<KeyWord name="GetGlobalTranspose" func="yes">
    <Overload retVal="integer" descr="Get the current transpose value" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetIndexOfDiscreteParameterItem</code></summary>

```xml
<KeyWord name="GetIndexOfDiscreteParameterItem" func="yes">
    <Overload retVal="Integer" descr="Find the index of a discrete item and returns -1 if the item is not found">
      <Param name="p : Discrete" />
      <Param name="itemToFind : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetIndexOfSubrangeParameterItem</code></summary>

```xml
<KeyWord name="GetIndexOfSubrangeParameterItem" func="yes">
    <Overload retVal="Integer" descr="Find the index of a subrange item and returns -1 if the item is not found">
      <Param name="p : Subrange" />
      <Param name="itemToFind : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetLabelColor</code></summary>

```xml
<KeyWord name="GetLabelColor" func="yes">
    <Overload retVal="Integer" descr="Get the color of the widget label">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetMaxNoteFromMidiInBlock</code></summary>

```xml
<KeyWord name="GetMaxNoteFromMidiInBlock" func="yes">
    <Overload retVal="Integer" descr="Gets the max note number defined for the keyboard split">
      <Param name="aBlock : MidiInBlock" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetMetronomeVolume</code></summary>

```xml
<KeyWord name="GetMetronomeVolume" func="yes">
    <Overload retVal="double" descr="Get the metronome volume" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetMidiInDeviceCount</code></summary>

```xml
<KeyWord name="GetMidiInDeviceCount" func="yes">
    <Overload retVal="integer" descr="Returns the number of available MIDI In Devices" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetMidiInDeviceFromRigManager</code></summary>

```xml
<KeyWord name="GetMidiInDeviceFromRigManager" func="yes">
    <Overload retVal="String" descr="Find the name of a physical MidiIn device given its RigManager name">
      <Param name="rmDeviceName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetMidiInDeviceName</code></summary>

```xml
<KeyWord name="GetMidiInDeviceName" func="yes">
    <Overload retVal="String" descr="Returns the name of the MIDI In Device at the specified index">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetMidiMessageSize</code></summary>

```xml
<KeyWord name="GetMidiMessageSize" func="yes">
    <Overload retVal="Integer" descr="Returns the number of bytes in any MIDI Message">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetMidiOutDeviceCount</code></summary>

```xml
<KeyWord name="GetMidiOutDeviceCount" func="yes">
    <Overload retVal="integer" descr="Returns the number of available MIDI Out Devices" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetMidiOutDeviceName</code></summary>

```xml
<KeyWord name="GetMidiOutDeviceName" func="yes">
    <Overload retVal="String" descr="Returns the name of the MIDI Out Device at the specified index">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetMinNoteFromMidiInBlock</code></summary>

```xml
<KeyWord name="GetMinNoteFromMidiInBlock" func="yes">
    <Overload retVal="Integer" descr="Gets the min note number defined for the keyboard split">
      <Param name="aBlock : MidiInBlock" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetNoteNumber</code></summary>

```xml
<KeyWord name="GetNoteNumber" func="yes">
    <Overload retVal="int" descr="Returns the note number of a NoteMessage MIDI event">
      <Param name="m : NoteMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetParameter</code></summary>

```xml
<KeyWord name="GetParameter" func="yes">
    <Overload retVal="Double" descr="Gets the current parameter value associated with a parameter index of the plugin block. The value will be between 0.0 and 1.0">
      <Param name="p : Block" />
      <Param name="index : Int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetParameterCount</code></summary>

```xml
<KeyWord name="GetParameterCount" func="yes">
    <Overload retVal="Integer" descr="Gets the number of parameters in the plugin block">
      <Param name="p : Block" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetParameterCount</code></summary>

```xml
<KeyWord name="GetParameterCount" func="yes">
    <Overload retVal="Integer" descr="Get the number of parameters" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetParameterName</code></summary>

```xml
<KeyWord name="GetParameterName" func="yes">
    <Overload retVal="String" descr="Gets the name for the parameter index of the plugin block if available.">
      <Param name="p : Block" />
      <Param name="index : Int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetParameterName</code></summary>

```xml
<KeyWord name="GetParameterName" func="yes">
    <Overload retVal="String" descr="Returns the name of the parameter - preferring the alias if defined">
      <Param name="p : Parameter" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetParameterText</code></summary>

```xml
<KeyWord name="GetParameterText" func="yes">
    <Overload retVal="String" descr="Gets the value as text of the given parameter index of the plugin block if available.">
      <Param name="p : Block" />
      <Param name="index : Int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetPitchBendValue</code></summary>

```xml
<KeyWord name="GetPitchBendValue" func="yes">
    <Overload retVal="Integer" descr="Returns the pitch bend value from a PitchBend MIDI message">
      <Param name="m : PitchBendMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetPluginCaption</code></summary>

```xml
<KeyWord name="GetPluginCaption" func="yes">
    <Overload retVal="String" descr="Gets the caption displayed in the plugin block">
      <Param name="p : Block" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetPluginInfo</code></summary>

```xml
<KeyWord name="GetPluginInfo" func="yes">
    <Overload retVal="String" descr="Get information about the actual plugin --- 0=name - 1=manufacturer">
      <Param name="p : Block" />
      <Param name="infoCode : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetPolyTouchNoteNumber</code></summary>

```xml
<KeyWord name="GetPolyTouchNoteNumber" func="yes">
    <Overload retVal="int" descr="Returns the note number of a PolyTouch MIDI event">
      <Param name="m : PolyTouchMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetPolyTouchNotePressure</code></summary>

```xml
<KeyWord name="GetPolyTouchNotePressure" func="yes">
    <Overload retVal="int" descr="Returns the poly pressure value of a PolyTouch MIDI event">
      <Param name="m : PolyTouchMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetPresetCount</code></summary>

```xml
<KeyWord name="GetPresetCount" func="yes">
    <Overload retVal="Integer" descr="Get the number of available presets in the plugin block">
      <Param name="p : Block" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetPresetName</code></summary>

```xml
<KeyWord name="GetPresetName" func="yes">
    <Overload retVal="String" descr="Get the name of the preset at the given index of the plugin block">
      <Param name="p : Block" />
      <Param name="index : Int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetProgramChangeNumber</code></summary>

```xml
<KeyWord name="GetProgramChangeNumber" func="yes">
    <Overload retVal="int" descr="Returns the program change number of a ProgramChangeMessage MIDI event">
      <Param name="m : ProgramChangeMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetRackspaceBPM</code></summary>

```xml
<KeyWord name="GetRackspaceBPM" func="yes">
    <Overload retVal="double" descr="Gets the BPM value associated with this rackspace" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetRackspaceCount</code></summary>

```xml
<KeyWord name="GetRackspaceCount" func="yes">
    <Overload retVal="integer" descr="Returns the number of rackspaces in the system" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetRackspaceIndex</code></summary>

```xml
<KeyWord name="GetRackspaceIndex" func="yes">
    <Overload retVal="Integer" descr="Returns the name of the rackspace at the given index. Returns -1 if rackspace does not exist">
      <Param name="name : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetRackspaceName</code></summary>

```xml
<KeyWord name="GetRackspaceName" func="yes">
    <Overload retVal="String" descr="Returns the name of the active rackspace" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetRackspaceNameAtIndex</code></summary>

```xml
<KeyWord name="GetRackspaceNameAtIndex" func="yes">
    <Overload retVal="String" descr="Returns the name of the rackspace at the given index">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetReleaseVelocity</code></summary>

```xml
<KeyWord name="GetReleaseVelocity" func="yes">
    <Overload retVal="int" descr="Returns the release velocity of a NoteOffEvent MIDI message. You need to make sure that the message is in fact a NoteOff or the result will always be 0">
      <Param name="m : NoteMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSetlistCount</code></summary>

```xml
<KeyWord name="GetSetlistCount" func="yes">
    <Overload retVal="integer" descr="Returns the number of setlists" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSetlistName</code></summary>

```xml
<KeyWord name="GetSetlistName" func="yes">
    <Overload retVal="String" descr="Get the name of the setlist at the given index">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongArtistName</code></summary>

```xml
<KeyWord name="GetSongArtistName" func="yes">
    <Overload retVal="String" descr="Get the artist name of the song at the given index">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongBPM</code></summary>

```xml
<KeyWord name="GetSongBPM" func="yes">
    <Overload retVal="Double" descr="Get the BPM of the song at the given index">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongCount</code></summary>

```xml
<KeyWord name="GetSongCount" func="yes">
    <Overload retVal="integer" descr="Returns the number of songs in the current setlist" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongIndex</code></summary>

```xml
<KeyWord name="GetSongIndex" func="yes">
    <Overload retVal="Integer" descr="Get the index of the song for the given name - negative 1 if it does not exist">
      <Param name="songname : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongKeySignature</code></summary>

```xml
<KeyWord name="GetSongKeySignature" func="yes">
    <Overload retVal="String" descr="Get the key signature of the song at the given index">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongName</code></summary>

```xml
<KeyWord name="GetSongName" func="yes">
    <Overload retVal="String" descr="Get the name of the song at the given index">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongPartCount</code></summary>

```xml
<KeyWord name="GetSongPartCount" func="yes">
    <Overload retVal="integer" descr="Returns the number of parts in the current song" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongPartName</code></summary>

```xml
<KeyWord name="GetSongPartName" func="yes">
    <Overload retVal="String" descr="Get the name of the song part at the given index">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongPartTimeSigDenominator</code></summary>

```xml
<KeyWord name="GetSongPartTimeSigDenominator" func="yes">
    <Overload retVal="Integer" descr="Get the denominator of the time signature of the songpart at the given indices">
      <Param name="songIndex : Integer" />
      <Param name="songPartIndex : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongPartTimeSigNumerator</code></summary>

```xml
<KeyWord name="GetSongPartTimeSigNumerator" func="yes">
    <Overload retVal="Integer" descr="Get the numerator of the time signature of the songpart at the given indices">
      <Param name="songIndex : Integer" />
      <Param name="songPartIndex : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongTimeSigDenominator</code></summary>

```xml
<KeyWord name="GetSongTimeSigDenominator" func="yes">
    <Overload retVal="Integer" descr="Get the denominator of the time signature of the song at the given index">
      <Param name="songIndex : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongTimeSigNumerator</code></summary>

```xml
<KeyWord name="GetSongTimeSigNumerator" func="yes">
    <Overload retVal="Integer" descr="Get the numerator of the time signature of the song at the given index">
      <Param name="songIndex : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSongTranspose</code></summary>

```xml
<KeyWord name="GetSongTranspose" func="yes">
    <Overload retVal="Integer" descr="Get the transpose amount of the song at the given index">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSubrangeParameterItem</code></summary>

```xml
<KeyWord name="GetSubrangeParameterItem" func="yes">
    <Overload retVal="Integer" descr="Returns the integer item at the given offset for this parameter">
      <Param name="p : Subrange" />
      <Param name="offset : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSubrangeParameterItemCount</code></summary>

```xml
<KeyWord name="GetSubrangeParameterItemCount" func="yes">
    <Overload retVal="Integer" descr="Returns the number of integer values defined for this parameter">
      <Param name="p : Subrange" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetSubrangePreviousValue</code></summary>

```xml
<KeyWord name="GetSubrangePreviousValue" func="yes">
    <Overload retVal="Integer" descr="Get the previous value of this parameter">
      <Param name="p : Subrange" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetTimeSigDenominator</code></summary>

```xml
<KeyWord name="GetTimeSigDenominator" func="yes">
    <Overload retVal="Integer" descr="Get the denominator of the global time signature" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetTimeSigNumerator</code></summary>

```xml
<KeyWord name="GetTimeSigNumerator" func="yes">
    <Overload retVal="Integer" descr="Get the numerator of the globaltime signature" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetTimersRunning</code></summary>

```xml
<KeyWord name="GetTimersRunning" func="yes">
    <Overload retVal="Boolean" descr="Indicates whether global timers are running or stopped" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetTransposeFromMidiInBlock</code></summary>

```xml
<KeyWord name="GetTransposeFromMidiInBlock" func="yes">
    <Overload retVal="Integer" descr="Gets the max note number defined for the keyboard split">
      <Param name="aBlock : MidiInBlock" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetUserVariable</code></summary>

```xml
<KeyWord name="GetUserVariable" func="yes">
    <Overload retVal="String" descr="Get the value of a user defined variable">
      <Param name="name : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetVariationCount</code></summary>

```xml
<KeyWord name="GetVariationCount" func="yes">
    <Overload retVal="integer" descr="Returns the number of variations in the current rackspace" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetVariationCountForRackspaceAtIndex</code></summary>

```xml
<KeyWord name="GetVariationCountForRackspaceAtIndex" func="yes">
    <Overload retVal="Integer" descr="Returns the number of variations in a specified rackspace">
      <Param name="rackspaceIndex : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetVariationName</code></summary>

```xml
<KeyWord name="GetVariationName" func="yes">
    <Overload retVal="String" descr="Returns the name of a variation">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetVariationNameForRackspaceAtIndex</code></summary>

```xml
<KeyWord name="GetVariationNameForRackspaceAtIndex" func="yes">
    <Overload retVal="String" descr="Returns the name of a variation in a specified rackspace">
      <Param name="rackspaceIndex : integer" />
      <Param name="variationIndex : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetVelocity</code></summary>

```xml
<KeyWord name="GetVelocity" func="yes">
    <Overload retVal="int" descr="Returns the velocity of a NoteEvent MIDI message. The value will be between 0 and 127">
      <Param name="m : NoteMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetVelocityCurveValue</code></summary>

```xml
<KeyWord name="GetVelocityCurveValue" func="yes">
    <Overload retVal="Integer" descr="Returns the velocity after applying the scale curve to it">
      <Param name="aBlock : MidiInBlock" />
      <Param name="velocity : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetBounds</code></summary>

```xml
<KeyWord name="GetWidgetBounds" func="yes">
    <Overload retVal="" descr="Fill the first four fields of the bounds array with the widget position and size on a panel">
      <Param name="w : Widget" />
      <Param name="bounds : integer array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetCurveValue</code></summary>

```xml
<KeyWord name="GetWidgetCurveValue" func="yes">
    <Overload retVal="the" descr="For some value x - returns the y value of a widget after applying the scale curve to it">
      <Param name="w : Widget" />
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetFillColor</code></summary>

```xml
<KeyWord name="GetWidgetFillColor" func="yes">
    <Overload retVal="Integer" descr="Get the fill color for widgets that support this feature">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetHideState</code></summary>

```xml
<KeyWord name="GetWidgetHideState" func="yes">
    <Overload retVal="the" descr="Possibly returns the hide state of a widget - not guaranteed to be correct!">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetLabel</code></summary>

```xml
<KeyWord name="GetWidgetLabel" func="yes">
    <Overload retVal="String" descr="Get the label of a widget">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetMappedParameterValue</code></summary>

```xml
<KeyWord name="GetWidgetMappedParameterValue" func="yes">
    <Overload retVal="String" descr="Get the current parameter text of the parameter number of plugin associated with this widget if available">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetOutlineColor</code></summary>

```xml
<KeyWord name="GetWidgetOutlineColor" func="yes">
    <Overload retVal="Integer" descr="Get the outline color for widgets that support this feature">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetOutlineRoundness</code></summary>

```xml
<KeyWord name="GetWidgetOutlineRoundness" func="yes">
    <Overload retVal="Integer" descr="Get the outline roundness for widgets that support this feature">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetOutlineThickness</code></summary>

```xml
<KeyWord name="GetWidgetOutlineThickness" func="yes">
    <Overload retVal="Integer" descr="Get the outline thickness for widgets that support this feature">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetPluginMappedParameterNumber</code></summary>

```xml
<KeyWord name="GetWidgetPluginMappedParameterNumber" func="yes">
    <Overload retVal="Integer" descr="Returns the mapped parameter number of this plugin or -99999 if unmapped">
      <Param name="w : Widget" />
      <Param name="plugin : Block" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetPreviousValue</code></summary>

```xml
<KeyWord name="GetWidgetPreviousValue" func="yes">
    <Overload retVal="Double" descr="Gets the previous value (position) of the widget. The value will be between 0.0 and 1.0">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetResetValue</code></summary>

```xml
<KeyWord name="GetWidgetResetValue" func="yes">
    <Overload retVal="Double" descr="Gets the reset value of the widget">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetScriptName</code></summary>

```xml
<KeyWord name="GetWidgetScriptName" func="yes">
    <Overload retVal="String" descr="Gets the scripting name of this widget. Useful when widget is passed as a parameter somewhere">
      <Param name="p : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GetWidgetValue</code></summary>

```xml
<KeyWord name="GetWidgetValue" func="yes">
    <Overload retVal="Double" descr="Gets the current value (position) of the widget. The value will be between 0.0 and 1.0">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GigPerformerDocumentsFolder</code></summary>

```xml
<KeyWord name="GigPerformerDocumentsFolder" func="yes">
    <Overload retVal="String" descr="Returns the root folder where GP content is stored" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GlobalRackspaceVisible</code></summary>

```xml
<KeyWord name="GlobalRackspaceVisible" func="yes">
    <Overload retVal="Boolean" descr="Indicates whether the global rackspace is visible" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GotNote</code></summary>

```xml
<KeyWord name="GotNote" func="yes">
    <Overload retVal="" descr="Track status of an incoming note">
      <Param name="nt : NoteTracker" />
      <Param name="note : NoteMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GotNoteOff</code></summary>

```xml
<KeyWord name="GotNoteOff" func="yes">
    <Overload retVal="" descr="Remember that a note was released">
      <Param name="nt : NoteTracker" />
      <Param name="noteNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>GotNoteOn</code></summary>

```xml
<KeyWord name="GotNoteOn" func="yes">
    <Overload retVal="" descr="Remember that a note was played">
      <Param name="nt : NoteTracker" />
      <Param name="noteNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>InEditMode</code></summary>

```xml
<KeyWord name="InEditMode" func="yes">
    <Overload retVal="Boolean" descr="Indicates whether we are in edit mode" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>InPanelView</code></summary>

```xml
<KeyWord name="InPanelView" func="yes">
    <Overload retVal="Boolean" descr="See if we are in panel view" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>InSetlistMode</code></summary>

```xml
<KeyWord name="InSetlistMode" func="yes">
    <Overload retVal="boolean" descr="Returns whether we are currently in setlist mode" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>InSetlistView</code></summary>

```xml
<KeyWord name="InSetlistView" func="yes">
    <Overload retVal="Boolean" descr="See if we are in the setlist view" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>InTunerView</code></summary>

```xml
<KeyWord name="InTunerView" func="yes">
    <Overload retVal="Boolean" descr="Indicates whether we are in the tuner view" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>InWiringView</code></summary>

```xml
<KeyWord name="InWiringView" func="yes">
    <Overload retVal="Boolean" descr="See if we are in the wiring view" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IndexOf</code></summary>

```xml
<KeyWord name="IndexOf" func="yes">
    <Overload retVal="integer" descr="Returns the index containing the value otherwise returns -1">
      <Param name="a : Integer array" />
      <Param name="value : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IndexOfSubstring</code></summary>

```xml
<KeyWord name="IndexOfSubstring" func="yes">
    <Overload retVal="Integer" descr="Return the zero-based index of the substring or -1 if substring not found">
      <Param name="source : String" />
      <Param name="substring : String" />
      <Param name="caseSensitive : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>InitADSR</code></summary>

```xml
<KeyWord name="InitADSR" func="yes">
    <Overload retVal="" descr="Set all parameters of an ADSR in one function call">
      <Param name="f : ADSR" />
      <Param name="attackTime : int" />
      <Param name="attackLevel : double" />
      <Param name="decayTime : int" />
      <Param name="sustainLevel : double" />
      <Param name="releaseTime : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>InjectMidiEvent</code></summary>

```xml
<KeyWord name="InjectMidiEvent" func="yes">
    <Overload retVal="" descr="Inject a message to any Midi Input Port with the specified physical device name">
      <Param name="physicalDeviceName : String" />
      <Param name="m : midiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>InjectMidiEventViaRigManager</code></summary>

```xml
<KeyWord name="InjectMidiEventViaRigManager" func="yes">
    <Overload retVal="" descr="Inject a message to a MidiInDeviceAlias using its Rig Manager name directly">
      <Param name="rmDeviceAliasName : MidiInDeviceAlias" />
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>InjectSysexEvent</code></summary>

```xml
<KeyWord name="InjectSysexEvent" func="yes">
    <Overload retVal="" descr="Inject a sysex message to any Midi Input Port with the specified physical device name">
      <Param name="physicalDeviceName : String" />
      <Param name="s : SysexMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>InjectSysexEventViaRigManager</code></summary>

```xml
<KeyWord name="InjectSysexEventViaRigManager" func="yes">
    <Overload retVal="" descr="Inject a sysex message to a MidiInDeviceAlias using its Rig Manager name directly">
      <Param name="rmDeviceAliasName : MidiInDeviceAlias" />
      <Param name="s : SysexMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>InsertFavoriteAtMousePosition</code></summary>

```xml
<KeyWord name="InsertFavoriteAtMousePosition" func="yes">
    <Overload retVal="" descr="Insert the named favorite at the current mouse position">
      <Param name="name : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IntTo7BitHexString</code></summary>

```xml
<KeyWord name="IntTo7BitHexString" func="yes">
    <Overload retVal="String" descr="Converts an integer number to at least minByteLength sequence of 7 bit hex bytes as readable strings - intended for use with sysex messages">
      <Param name="i : Integer" />
      <Param name="minByteLength : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IntToFloat</code></summary>

```xml
<KeyWord name="IntToFloat" func="yes">
    <Overload retVal="double" descr="Converts an integer to its floating point equivalent">
      <Param name="x : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IntToHex</code></summary>

```xml
<KeyWord name="IntToHex" func="yes">
    <Overload retVal="String" descr="Converts an integer number to a hex notated readable string">
      <Param name="i : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IntToHexString</code></summary>

```xml
<KeyWord name="IntToHexString" func="yes">
    <Overload retVal="String" descr="Converts an integer number to a hex notated readable string">
      <Param name="i : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IntToString</code></summary>

```xml
<KeyWord name="IntToString" func="yes">
    <Overload retVal="String" descr="Returns a string representation of an integer value">
      <Param name="i : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsAfterTouch</code></summary>

```xml
<KeyWord name="IsAfterTouch" func="yes">
    <Overload retVal="boolean" descr="See if the current message is actually an Aftertouch MIDI message">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsController</code></summary>

```xml
<KeyWord name="IsController" func="yes">
    <Overload retVal="boolean" descr="See if the current message is actually a CC MIDI message">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsGeneratorEnabled</code></summary>

```xml
<KeyWord name="IsGeneratorEnabled" func="yes">
    <Overload retVal="boolean" descr="Queries the state (start or stopped) of any generator">
      <Param name="f : Generator" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsGigLoading</code></summary>

```xml
<KeyWord name="IsGigLoading" func="yes">
    <Overload retVal="Boolean" descr="Returns whether a gig file is currently loading" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsMetronomeEnabled</code></summary>

```xml
<KeyWord name="IsMetronomeEnabled" func="yes">
    <Overload retVal="boolean" descr="See if metronome is running" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsNote</code></summary>

```xml
<KeyWord name="IsNote" func="yes">
    <Overload retVal="boolean" descr="See if the current message is a NoteOn or a NoteOff message">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsNoteOff</code></summary>

```xml
<KeyWord name="IsNoteOff" func="yes">
    <Overload retVal="boolean" descr="See if the current message is actually a noteOff message - this is not the same as a NoteOn with 0 velocity">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsNoteOn</code></summary>

```xml
<KeyWord name="IsNoteOn" func="yes">
    <Overload retVal="boolean" descr="See if the current message is actually a noteOn message">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsPitchBend</code></summary>

```xml
<KeyWord name="IsPitchBend" func="yes">
    <Overload retVal="boolean" descr="See if the current message is actually a pitchbend message">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsPlayheadEnabled</code></summary>

```xml
<KeyWord name="IsPlayheadEnabled" func="yes">
    <Overload retVal="Boolean" descr="Indicates whether the playhead is running" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsPluginBypassed</code></summary>

```xml
<KeyWord name="IsPluginBypassed" func="yes">
    <Overload retVal="Boolean" descr="Returns whether the plugin block is bypassed">
      <Param name="p : Block" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsPolyTouch</code></summary>

```xml
<KeyWord name="IsPolyTouch" func="yes">
    <Overload retVal="boolean" descr="See if the current message is actually a Polytouch MIDI message">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsProgramChange</code></summary>

```xml
<KeyWord name="IsProgramChange" func="yes">
    <Overload retVal="boolean" descr="See if the current message is actually a program change message">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>IsRecording</code></summary>

```xml
<KeyWord name="IsRecording" func="yes">
    <Overload retVal="Boolean" descr="Return whether GP is currently recording audio and/or MIDI" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>LargestDouble</code></summary>

```xml
<KeyWord name="LargestDouble" func="yes">
    <Overload retVal="Double" descr="Returns the maximum value of a double array">
      <Param name="a : Double array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>LargestInt</code></summary>

```xml
<KeyWord name="LargestInt" func="yes">
    <Overload retVal="integer" descr="Returns the maximum value in an integer array">
      <Param name="a : Integer array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Length</code></summary>

```xml
<KeyWord name="Length" func="yes">
    <Overload retVal="Int" descr="Returns the length of a string">
      <Param name="s : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>LinearToDecibel</code></summary>

```xml
<KeyWord name="LinearToDecibel" func="yes">
    <Overload retVal="Double" descr="Convert linear value to its dB equivalent. Returns -99999 if input is invalid">
      <Param name="value : Double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Ln</code></summary>

```xml
<KeyWord name="Ln" func="yes">
    <Overload retVal="double" descr="Returns the log (base e) of x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>LoadGPPreset</code></summary>

```xml
<KeyWord name="LoadGPPreset" func="yes">
    <Overload retVal="" descr="Load a GP plugin preset asychronously - seriously experimental and probably very unsafe">
      <Param name="p : Block" />
      <Param name="presetName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>LoadStringFromTextFile</code></summary>

```xml
<KeyWord name="LoadStringFromTextFile" func="yes">
    <Overload retVal="String" descr="Load the contents of a file into a string - experimental and unsupported - this could easily blow up Gig Performer">
      <Param name="filename : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Log</code></summary>

```xml
<KeyWord name="Log" func="yes">
    <Overload retVal="double" descr="Returns the log (base 10) of x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakeAfterTouchMessage</code></summary>

```xml
<KeyWord name="MakeAfterTouchMessage" func="yes">
    <Overload retVal="AfterTouchMessage" descr="Returns an Aftertouch MIDI message with the specified value. The MIDI channel is 1">
      <Param name="value : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakeAfterTouchMessageEx</code></summary>

```xml
<KeyWord name="MakeAfterTouchMessageEx" func="yes">
    <Overload retVal="AfterTouchMessage" descr="Returns an Aftertouch MIDI message with the specified value and MIDI channel">
      <Param name="value : int" />
      <Param name="channel : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakeControlChangeMessage</code></summary>

```xml
<KeyWord name="MakeControlChangeMessage" func="yes">
    <Overload retVal="ControlChangeMessage" descr="Returns a CC MIDI message with the specified CC number and value. The MIDI channel is 1">
      <Param name="number : int" />
      <Param name="value : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakeControlChangeMessageEx</code></summary>

```xml
<KeyWord name="MakeControlChangeMessageEx" func="yes">
    <Overload retVal="ControlChangeMessage" descr="Returns a CC MIDI message with the specified CC number and value and MIDI channel">
      <Param name="number : int" />
      <Param name="value : int" />
      <Param name="channel : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakeMidiMessage</code></summary>

```xml
<KeyWord name="MakeMidiMessage" func="yes">
    <Overload retVal="MidiMessage" descr="Deprecated - Create an three byte MIDI message - you are on your own so make sure you get the values correct">
      <Param name="byte0 : integer" />
      <Param name="byte1 : integer" />
      <Param name="byte2 : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakeMidiMessage1</code></summary>

```xml
<KeyWord name="MakeMidiMessage1" func="yes">
    <Overload retVal="MidiMessage" descr="Create one byte MIDI message - you are on your own so make sure you get the value correct">
      <Param name="byte0 : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakeMidiMessage2</code></summary>

```xml
<KeyWord name="MakeMidiMessage2" func="yes">
    <Overload retVal="MidiMessage" descr="Create a 2 byte MIDI message - you are on your own so make sure you get the values correct">
      <Param name="byte0 : integer" />
      <Param name="byte1 : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakeMidiMessage3</code></summary>

```xml
<KeyWord name="MakeMidiMessage3" func="yes">
    <Overload retVal="MidiMessage" descr="Create an three byte MIDI message - you are on your own so make sure you get the values correct">
      <Param name="byte0 : integer" />
      <Param name="byte1 : integer" />
      <Param name="byte2 : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakeNoteMessage</code></summary>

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
  <summary>➕ <code>MakeNoteMessageEx</code></summary>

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
  <summary>➕ <code>MakeNoteOffMessage</code></summary>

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
  <summary>➕ <code>MakeNoteOffMessageEx</code></summary>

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
  <summary>➕ <code>MakePitchBendMessage</code></summary>

```xml
<KeyWord name="MakePitchBendMessage" func="yes">
    <Overload retVal="PitchBendMessage" descr="Returns a new Pitchbend MIDI message with the specified value. The MIDI channel is 1">
      <Param name="value : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakePitchBendMessageEx</code></summary>

```xml
<KeyWord name="MakePitchBendMessageEx" func="yes">
    <Overload retVal="PitchBendMessage" descr="Returns a new Pitchbend MIDI message with the specified value and MIDI channel">
      <Param name="value : int" />
      <Param name="channel : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakePolyTouchMessage</code></summary>

```xml
<KeyWord name="MakePolyTouchMessage" func="yes">
    <Overload retVal="PolyTouchMessage" descr="Returns a Polytouch MIDI message with the specified note number and pressure amount. The MIDI channel is 1">
      <Param name="number : int" />
      <Param name="pressure : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakePolyTouchMessageEx</code></summary>

```xml
<KeyWord name="MakePolyTouchMessageEx" func="yes">
    <Overload retVal="PolyTouchMessage" descr="Returns a Polytouch - sometimes called poly pressure - MIDI message with the specified note number and pressure ammount and MIDI channel">
      <Param name="number : int" />
      <Param name="pressure : int" />
      <Param name="channel : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakeProgramChangeMessage</code></summary>

```xml
<KeyWord name="MakeProgramChangeMessage" func="yes">
    <Overload retVal="ProgramChangeMessage" descr="Returns a new ProgramChange MIDI message with the specified value ranging from 0 to 127. The MIDI channel is 1">
      <Param name="value : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MakeProgramChangeMessageEx</code></summary>

```xml
<KeyWord name="MakeProgramChangeMessageEx" func="yes">
    <Overload retVal="ProgramChangeMessage" descr="Returns a new ProgramChange MIDI message with the specified value ranging from 0 to 127 and with the specified MIDI channel">
      <Param name="value : int" />
      <Param name="channel : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MapValueToDiscreteString</code></summary>

```xml
<KeyWord name="MapValueToDiscreteString" func="yes">
    <Overload retVal="String" descr="Select a string based on the proportional fractional value between 0.0 and 1.0">
      <Param name="x : double" />
      <Param name="values : string array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MapWidgetToPlugin</code></summary>

```xml
<KeyWord name="MapWidgetToPlugin" func="yes">
    <Overload retVal="" descr="Map a widget to the specified parameter of the specified plugin">
      <Param name="w : Widget" />
      <Param name="plugin : Block" />
      <Param name="parameterNumber : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Max</code></summary>

```xml
<KeyWord name="Max" func="yes">
    <Overload retVal="double" descr="Returns the larger of the two values">
      <Param name="a : double" />
      <Param name="b : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiInDeviceExists</code></summary>

```xml
<KeyWord name="MidiInDeviceExists" func="yes">
    <Overload retVal="Boolean" descr="Returns whether the physical MIDI in device exists">
      <Param name="deviceName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiOutDeviceExists</code></summary>

```xml
<KeyWord name="MidiOutDeviceExists" func="yes">
    <Overload retVal="Boolean" descr="Returns whether the physical MIDI Out device exists">
      <Param name="deviceName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_CollectEventsNow</code></summary>

```xml
<KeyWord name="MidiSequence_CollectEventsNow" func="yes">
    <Overload retVal="" descr="Collect events at the current position">
      <Param name="sequence : MidiSequence" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_EndOfSong</code></summary>

```xml
<KeyWord name="MidiSequence_EndOfSong" func="yes">
    <Overload retVal="Boolean" descr="True if there are no more events in track">
      <Param name="sequence : MidiSequence" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_FingerTap</code></summary>

```xml
<KeyWord name="MidiSequence_FingerTap" func="yes">
    <Overload retVal="" descr="Send all the available events for each track to its associated MidiInBlock - optionally restart automatically">
      <Param name="sequence : MidiSequence" />
      <Param name="trackNumbers : integer array" />
      <Param name="targets : MidiInBlock array" />
      <Param name="resetAtEndOfSong : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_FollowGlobalTranspose</code></summary>

```xml
<KeyWord name="MidiSequence_FollowGlobalTranspose" func="yes">
    <Overload retVal="" descr="When true MIDI note events will be transposed by the global transpose amount">
      <Param name="sequence : MidiSequence" />
      <Param name="trackNumber : integer" />
      <Param name="follow : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_GetCurrentBar</code></summary>

```xml
<KeyWord name="MidiSequence_GetCurrentBar" func="yes">
    <Overload retVal="integer" descr="Returns the current bar">
      <Param name="sequence : MidiSequence" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_GetCurrentBeat</code></summary>

```xml
<KeyWord name="MidiSequence_GetCurrentBeat" func="yes">
    <Overload retVal="integer" descr="Returns the current beat of the current bar">
      <Param name="sequence : MidiSequence" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_GetCurrentEvents</code></summary>

```xml
<KeyWord name="MidiSequence_GetCurrentEvents" func="yes">
    <Overload retVal="MidiMessage" descr="Access the current events at the current grid position for the specified track">
      <Param name="sequence : MidiSequence" />
      <Param name="trackNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_GetCurrentTick</code></summary>

```xml
<KeyWord name="MidiSequence_GetCurrentTick" func="yes">
    <Overload retVal="integer" descr="Returns the current tick offset">
      <Param name="sequence : MidiSequence" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_GetResolution</code></summary>

```xml
<KeyWord name="MidiSequence_GetResolution" func="yes">
    <Overload retVal="" descr="Get the base resolution of the sequence">
      <Param name="sequence : MidiSequence" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_GetSongLength</code></summary>

```xml
<KeyWord name="MidiSequence_GetSongLength" func="yes">
    <Overload retVal="a" descr="Populates and returns a 3 item array containing the length of the song in bar:beat and absolute ticks">
      <Param name="sequence : MidiSequence" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_GetTrackCount</code></summary>

```xml
<KeyWord name="MidiSequence_GetTrackCount" func="yes">
    <Overload retVal="integer" descr="Returns the number of tracks in a loaded MIDI file">
      <Param name="sequence : MidiSequence" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_LoadMidiFile</code></summary>

```xml
<KeyWord name="MidiSequence_LoadMidiFile" func="yes">
    <Overload retVal="the" descr="Loads a midi file and returns the number of tracks">
      <Param name="sequence : MidiSequence" />
      <Param name="fromFile : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_LoadStandardMidiFile</code></summary>

```xml
<KeyWord name="MidiSequence_LoadStandardMidiFile" func="yes">
    <Overload retVal="the" descr="Loads a midi file and returns the number of tracks">
      <Param name="sequence : MidiSequence" />
      <Param name="fromFile : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_MapOutputChannel</code></summary>

```xml
<KeyWord name="MidiSequence_MapOutputChannel" func="yes">
    <Overload retVal="" descr="Map the output channel for a track to the specified number between 1-16. Set to 0 to use individual event channel">
      <Param name="sequence : MidiSequence" />
      <Param name="trackNumber : integer" />
      <Param name="channel : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_Quantize</code></summary>

```xml
<KeyWord name="MidiSequence_Quantize" func="yes">
    <Overload retVal="" descr="Grid quantize - 1 2 4 8 16">
      <Param name="sequence : MidiSequence" />
      <Param name="q : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_ResetToStart</code></summary>

```xml
<KeyWord name="MidiSequence_ResetToStart" func="yes">
    <Overload retVal="" descr="Reset to the beginning of the track">
      <Param name="sequence : MidiSequence" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiSequence_ScriptletFingerTap</code></summary>

```xml
<KeyWord name="MidiSequence_ScriptletFingerTap" func="yes">
    <Overload retVal="" descr="Send all the available events for each track out using the specified associated channel with 0 meaning unchanged - optionally restart automatically - for use in a scriptlet">
      <Param name="sequence : MidiSequence" />
      <Param name="trackNumbers : integer array" />
      <Param name="channelNumbers : integer array" />
      <Param name="resetAtEndOfSong : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiToParam</code></summary>

```xml
<KeyWord name="MidiToParam" func="yes">
    <Overload retVal="Double" descr="Maps an integer value between 0 and 127 into a floating point value between 0.0 and 1.0 and is a specialized (slightly) faster version of the generic Scale function">
      <Param name="m : Int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MidiToParamEx</code></summary>

```xml
<KeyWord name="MidiToParamEx" func="yes">
    <Overload retVal="Double" descr="Maps a value between xMin and xMax both with type integer into a value between yMin and yMax both with type double. Slightly faster than Scale if you can use the expected types so that no conversion is required">
      <Param name="x : Int" />
      <Param name="xMin : Int" />
      <Param name="xMax : Int" />
      <Param name="yMin : Double" />
      <Param name="yMax : Double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Min</code></summary>

```xml
<KeyWord name="Min" func="yes">
    <Overload retVal="double" descr="Returns the smaller of the two values">
      <Param name="a : double" />
      <Param name="b : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MinimizeOrRestoreGPWindow</code></summary>

```xml
<KeyWord name="MinimizeOrRestoreGPWindow" func="yes">
    <Overload retVal="" descr="Minimize or restore the GP main window">
      <Param name="minimize : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ModifierKeys</code></summary>

```xml
<KeyWord name="ModifierKeys" func="yes">
    <Overload retVal="integer" descr="Returns the state of the various modifier keys: 1-Shift 2-Ctrl 4-Option 8-Cmd" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MultiChannelNoteTracker_Clear</code></summary>

```xml
<KeyWord name="MultiChannelNoteTracker_Clear" func="yes">
    <Overload retVal="" descr="Reinitializes the note tracker for the specified channel">
      <Param name="mt : MultiChannelNoteTracker" />
      <Param name="channel : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MultiChannelNoteTracker_GetHeldNotes</code></summary>

```xml
<KeyWord name="MultiChannelNoteTracker_GetHeldNotes" func="yes">
    <Overload retVal="all" descr="returns all currently held down notes as an integer array without velocities">
      <Param name="mt : MultiChannelNoteTracker" />
      <Param name="channel : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MultiChannelNoteTracker_GetSpecificNoteOnCount</code></summary>

```xml
<KeyWord name="MultiChannelNoteTracker_GetSpecificNoteOnCount" func="yes">
    <Overload retVal="integer" descr="Count how many times a specific note on has been played without a corresponding note off">
      <Param name="mt : MultiChannelNoteTracker" />
      <Param name="noteNumber : integer" />
      <Param name="channel : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MultiChannelNoteTracker_GotMidiMessage</code></summary>

```xml
<KeyWord name="MultiChannelNoteTracker_GotMidiMessage" func="yes">
    <Overload retVal="" descr="Tracks notes and sustain messages automatically">
      <Param name="mt : MultiChannelNoteTracker" />
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MultiChannelNoteTracker_GotNote</code></summary>

```xml
<KeyWord name="MultiChannelNoteTracker_GotNote" func="yes">
    <Overload retVal="" descr="Track status of an incoming note">
      <Param name="mt : MultiChannelNoteTracker" />
      <Param name="note : NoteMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MultiChannelNoteTracker_GotNoteOff</code></summary>

```xml
<KeyWord name="MultiChannelNoteTracker_GotNoteOff" func="yes">
    <Overload retVal="" descr="Remember that a note was released">
      <Param name="mt : MultiChannelNoteTracker" />
      <Param name="noteNumber : integer" />
      <Param name="channel : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MultiChannelNoteTracker_GotNoteOn</code></summary>

```xml
<KeyWord name="MultiChannelNoteTracker_GotNoteOn" func="yes">
    <Overload retVal="" descr="Remember that a note was played">
      <Param name="mt : MultiChannelNoteTracker" />
      <Param name="noteNumber : integer" />
      <Param name="channel : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MultiChannelNoteTracker_IsNoteOffPending</code></summary>

```xml
<KeyWord name="MultiChannelNoteTracker_IsNoteOffPending" func="yes">
    <Overload retVal="whether" descr="returns whether a specific note is still down">
      <Param name="mt : MultiChannelNoteTracker" />
      <Param name="noteNumber : integer" />
      <Param name="channel : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MultiChannelNoteTracker_NoteOnCount</code></summary>

```xml
<KeyWord name="MultiChannelNoteTracker_NoteOnCount" func="yes">
    <Overload retVal="integer" descr="Count number of notes still being played">
      <Param name="mt : MultiChannelNoteTracker" />
      <Param name="channel : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MultiChannelNoteTracker_StopAllPendingNotes</code></summary>

```xml
<KeyWord name="MultiChannelNoteTracker_StopAllPendingNotes" func="yes">
    <Overload retVal="" descr="Send note offs for all pending notes on all channels in the tracker">
      <Param name="m : MidiInBlock" />
      <Param name="nt : NoteTracker" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>MultiChannelNoteTracker_StopAllPendingNotes</code></summary>

```xml
<KeyWord name="MultiChannelNoteTracker_StopAllPendingNotes" func="yes">
    <Overload retVal="" descr="Send note offs for all pending notes on all channels in the tracker">
      <Param name="nt : MultiChannelNoteTracker" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Next</code></summary>

```xml
<KeyWord name="Next" func="yes">
    <Overload retVal="" descr="Switch to next rackspace variation song or song part" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NextRackspace</code></summary>

```xml
<KeyWord name="NextRackspace" func="yes">
    <Overload retVal="" descr="Switch to the next rackspace" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NextSong</code></summary>

```xml
<KeyWord name="NextSong" func="yes">
    <Overload retVal="" descr="Move to the next song" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NextVariation</code></summary>

```xml
<KeyWord name="NextVariation" func="yes">
    <Overload retVal="" descr="Switch to the next variation" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteMapper_CreateScale</code></summary>

```xml
<KeyWord name="NoteMapper_CreateScale" func="yes">
    <Overload retVal="" descr="Given a root note and an array of 12 offsets - create a scale covering the entire MIDI note range">
      <Param name="nm : NoteMapper" />
      <Param name="rootNote : integer" />
      <Param name="scale : integer array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteMapper_GetMappedNotes</code></summary>

```xml
<KeyWord name="NoteMapper_GetMappedNotes" func="yes">
    <Overload retVal="Integer" descr="Returns the note or chord associated with the incoming note">
      <Param name="nm : NoteMapper" />
      <Param name="note : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteMapper_MapNote</code></summary>

```xml
<KeyWord name="NoteMapper_MapNote" func="yes">
    <Overload retVal="" descr="Define note to be returned given an incoming note">
      <Param name="nm : NoteMapper" />
      <Param name="note : integer" />
      <Param name="mapToNote : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteMapper_MapNoteToChord</code></summary>

```xml
<KeyWord name="NoteMapper_MapNoteToChord" func="yes">
    <Overload retVal="" descr="Associate a note with a chord">
      <Param name="nm : NoteMapper" />
      <Param name="note : integer" />
      <Param name="chord : integer array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteMapper_MapNotes</code></summary>

```xml
<KeyWord name="NoteMapper_MapNotes" func="yes">
    <Overload retVal="" descr="Map a list of source notes to replacement notes - both arrays must be same size">
      <Param name="nm : NoteMapper" />
      <Param name="source : integer array" />
      <Param name="dest : integer array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteMapper_Reset</code></summary>

```xml
<KeyWord name="NoteMapper_Reset" func="yes">
    <Overload retVal="" descr="Reset note mapper to defaults">
      <Param name="nm : NoteMapper" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteNameToNoteNumber</code></summary>

```xml
<KeyWord name="NoteNameToNoteNumber" func="yes">
    <Overload retVal="integer" descr="returns integer value of a note name">
      <Param name="s : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteNumberToNoteName</code></summary>

```xml
<KeyWord name="NoteNumberToNoteName" func="yes">
    <Overload retVal="String" descr="Returns a string representation of an integer note number">
      <Param name="i : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteOnCount</code></summary>

```xml
<KeyWord name="NoteOnCount" func="yes">
    <Overload retVal="integer" descr="Count number of notes still being played">
      <Param name="nt : NoteTracker" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteTracker_Clear</code></summary>

```xml
<KeyWord name="NoteTracker_Clear" func="yes">
    <Overload retVal="" descr="Reinitializes the note tracker although it is generally not necessary">
      <Param name="nt : NoteTracker" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteTracker_GetHeldNotes</code></summary>

```xml
<KeyWord name="NoteTracker_GetHeldNotes" func="yes">
    <Overload retVal="all" descr="returns all currently held down notes as an integer array without velocities">
      <Param name="nt : NoteTracker" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteTracker_GetSpecificNoteOnCount</code></summary>

```xml
<KeyWord name="NoteTracker_GetSpecificNoteOnCount" func="yes">
    <Overload retVal="integer" descr="Count how many times a specific note on has been played without a corresponding note off">
      <Param name="nt : NoteTracker" />
      <Param name="noteNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteTracker_GotNote</code></summary>

```xml
<KeyWord name="NoteTracker_GotNote" func="yes">
    <Overload retVal="" descr="Track status of an incoming note">
      <Param name="nt : NoteTracker" />
      <Param name="note : NoteMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteTracker_GotNoteOff</code></summary>

```xml
<KeyWord name="NoteTracker_GotNoteOff" func="yes">
    <Overload retVal="" descr="Remember that a note was released">
      <Param name="nt : NoteTracker" />
      <Param name="noteNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteTracker_GotNoteOn</code></summary>

```xml
<KeyWord name="NoteTracker_GotNoteOn" func="yes">
    <Overload retVal="" descr="Remember that a note was played">
      <Param name="nt : NoteTracker" />
      <Param name="noteNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteTracker_IsNoteOffPending</code></summary>

```xml
<KeyWord name="NoteTracker_IsNoteOffPending" func="yes">
    <Overload retVal="whether" descr="returns whether a specific note is still down">
      <Param name="nt : NoteTracker" />
      <Param name="noteNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteTracker_NoteOnCount</code></summary>

```xml
<KeyWord name="NoteTracker_NoteOnCount" func="yes">
    <Overload retVal="integer" descr="Count number of notes still being played">
      <Param name="nt : NoteTracker" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteTracker_StopAllPendingNotes</code></summary>

```xml
<KeyWord name="NoteTracker_StopAllPendingNotes" func="yes">
    <Overload retVal="" descr="Send note offs for all pending notes in the tracker">
      <Param name="m : MidiInBlock" />
      <Param name="nt : NoteTracker" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>NoteTracker_StopAllPendingNotes</code></summary>

```xml
<KeyWord name="NoteTracker_StopAllPendingNotes" func="yes">
    <Overload retVal="" descr="Send note offs for all pending notes in the tracker">
      <Param name="nt : NoteTracker" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Notify</code></summary>

```xml
<KeyWord name="Notify" func="yes">
    <Overload retVal="" descr="Displays a message on main window that will fade out">
      <Param name="s : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_AppendDoubleArg</code></summary>

```xml
<KeyWord name="OSC_AppendDoubleArg" func="yes">
    <Overload retVal="" descr="Append a double argument to the OSC message">
      <Param name="m : OSCMessage" />
      <Param name="value : Double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_AppendIntArg</code></summary>

```xml
<KeyWord name="OSC_AppendIntArg" func="yes">
    <Overload retVal="" descr="Append an integer argument to the OSC message">
      <Param name="m : OSCMessage" />
      <Param name="value : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_AppendStringArg</code></summary>

```xml
<KeyWord name="OSC_AppendStringArg" func="yes">
    <Overload retVal="" descr="Append a string argument to the OSC message">
      <Param name="m : OSCMessage" />
      <Param name="value : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_ArgCount</code></summary>

```xml
<KeyWord name="OSC_ArgCount" func="yes">
    <Overload retVal="int" descr="Returns the number of arguments in an OSC message">
      <Param name="m : OSCMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_ClearArgs</code></summary>

```xml
<KeyWord name="OSC_ClearArgs" func="yes">
    <Overload retVal="" descr="Clear all arguments but leave the address pattern">
      <Param name="m : OSCMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_Enabled</code></summary>

```xml
<KeyWord name="OSC_Enabled" func="yes">
    <Overload retVal="Boolean" descr="Returns whether OSC is enabled for this instance" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_GetArgAsDouble</code></summary>

```xml
<KeyWord name="OSC_GetArgAsDouble" func="yes">
    <Overload retVal="double" descr="Returns the argument at the index - 0 based - as a double">
      <Param name="m : OSCMessage" />
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_GetArgAsInteger</code></summary>

```xml
<KeyWord name="OSC_GetArgAsInteger" func="yes">
    <Overload retVal="int" descr="Returns the argument at the index - 0 based - as an integer">
      <Param name="m : OSCMessage" />
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_GetArgAsString</code></summary>

```xml
<KeyWord name="OSC_GetArgAsString" func="yes">
    <Overload retVal="String" descr="Returns the argument at the index - 0 based - as a String">
      <Param name="m : OSCMessage" />
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_GetGPListeningPort</code></summary>

```xml
<KeyWord name="OSC_GetGPListeningPort" func="yes">
    <Overload retVal="Integer" descr="Return the port on which GP listens for incoming OSC messages" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_GetIPAddressFromTargetName</code></summary>

```xml
<KeyWord name="OSC_GetIPAddressFromTargetName" func="yes">
    <Overload retVal="String" descr="Returns the IP address or empty string if target does not exist">
      <Param name="targetName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_GetPortNumberFromTargetName</code></summary>

```xml
<KeyWord name="OSC_GetPortNumberFromTargetName" func="yes">
    <Overload retVal="Integer" descr="Returns the port number or -1 if target does not exist">
      <Param name="targetName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_GetTargetNames</code></summary>

```xml
<KeyWord name="OSC_GetTargetNames" func="yes">
    <Overload retVal="String" descr="Returns the list of available target names" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_Send</code></summary>

```xml
<KeyWord name="OSC_Send" func="yes">
    <Overload retVal="" descr="Send out the message to the default IP address and port">
      <Param name="m : OSCMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_SendCommand</code></summary>

```xml
<KeyWord name="OSC_SendCommand" func="yes">
    <Overload retVal="" descr="Send an OSC message with no valueo the default ip address and port">
      <Param name="address : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_SendCommandSpecific</code></summary>

```xml
<KeyWord name="OSC_SendCommandSpecific" func="yes">
    <Overload retVal="" descr="Send an OSC message with no arguments to the specified ip address and port">
      <Param name="oscAddress : String" />
      <Param name="ipAddress : String" />
      <Param name="port : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_SendDouble</code></summary>

```xml
<KeyWord name="OSC_SendDouble" func="yes">
    <Overload retVal="" descr="Send an OSC message with a value of type double to the default ip address and port">
      <Param name="address : String" />
      <Param name="value : Double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_SendDoubleSpecific</code></summary>

```xml
<KeyWord name="OSC_SendDoubleSpecific" func="yes">
    <Overload retVal="" descr="Send an OSC message with a value of type double to the specified ip address and port">
      <Param name="address : String" />
      <Param name="value : Double" />
      <Param name="ipAddress : String" />
      <Param name="port : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_SendInteger</code></summary>

```xml
<KeyWord name="OSC_SendInteger" func="yes">
    <Overload retVal="" descr="Send an OSC message with a value of type integer to the default ip address and port">
      <Param name="address : String" />
      <Param name="value : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_SendIntegerSpecific</code></summary>

```xml
<KeyWord name="OSC_SendIntegerSpecific" func="yes">
    <Overload retVal="" descr="Send an OSC message with a value of type integer to the specified ip address and port">
      <Param name="address : String" />
      <Param name="value : Integer" />
      <Param name="ipAddress : String" />
      <Param name="port : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_SendSpecific</code></summary>

```xml
<KeyWord name="OSC_SendSpecific" func="yes">
    <Overload retVal="" descr="Send out the message to the specified IP address and port">
      <Param name="m : OSCMessage" />
      <Param name="ipAddress : String" />
      <Param name="port : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_SendString</code></summary>

```xml
<KeyWord name="OSC_SendString" func="yes">
    <Overload retVal="" descr="Send an OSC message with a value of type String to the default ip address and port">
      <Param name="address : String" />
      <Param name="value : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_SendStringSpecific</code></summary>

```xml
<KeyWord name="OSC_SendStringSpecific" func="yes">
    <Overload retVal="" descr="Send an OSC message with a value of type String to the specified ip address and port">
      <Param name="address : String" />
      <Param name="value : String" />
      <Param name="ipAddress : String" />
      <Param name="port : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_SetAddress</code></summary>

```xml
<KeyWord name="OSC_SetAddress" func="yes">
    <Overload retVal="" descr="Set the address of an OSC message">
      <Param name="m : OSCMessage" />
      <Param name="address : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OSC_TargetNameExists</code></summary>

```xml
<KeyWord name="OSC_TargetNameExists" func="yes">
    <Overload retVal="Boolean" descr="Returns whether a target name has been defined">
      <Param name="targetName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OpenLogWindow</code></summary>

```xml
<KeyWord name="OpenLogWindow" func="yes">
    <Overload retVal="" descr="Open the log window - duh!" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OpenPlugin</code></summary>

```xml
<KeyWord name="OpenPlugin" func="yes">
    <Overload retVal="" descr="Open the plugin editor">
      <Param name="p : Block" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OpenScriptWindow</code></summary>

```xml
<KeyWord name="OpenScriptWindow" func="yes">
    <Overload retVal="" descr="Open the script editor window for the current rackspace" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>OverrideParameterText</code></summary>

```xml
<KeyWord name="OverrideParameterText" func="yes">
    <Overload retVal="" descr="Override the default parameter string of the parameter displayed by a widget">
      <Param name="p : parameter" />
      <Param name="value : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Panic</code></summary>

```xml
<KeyWord name="Panic" func="yes">
    <Overload retVal="" descr="Stop all notes in the current rackspace" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ParamToMidi</code></summary>

```xml
<KeyWord name="ParamToMidi" func="yes">
    <Overload retVal="Int" descr="Maps an double value between 0.0 and 1.0 into an integer value between 0 and 127 and is a specialized (slightly) faster version of the generic Scale function">
      <Param name="m : Double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ParamToMidiEx</code></summary>

```xml
<KeyWord name="ParamToMidiEx" func="yes">
    <Overload retVal="Int" descr="Maps a double value between xMin and xMax - both between 0.0 and 1.0 - into a value between yMinMIDI and yMaxMIDI both with type integer and whose values will be constrained between 0 and 127. Slightly faster than Scale if you can use the expected types so that no conversion is required">
      <Param name="x : Double" />
      <Param name="xMin : Double" />
      <Param name="xMax : Double" />
      <Param name="yMinMIDI : Int" />
      <Param name="yMaxMIDI : Int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ParseCSVString</code></summary>

```xml
<KeyWord name="ParseCSVString" func="yes">
    <Overload retVal="String" descr="Breaksup a single line of a CSV into its parts">
      <Param name="line : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>PlayNote</code></summary>

```xml
<KeyWord name="PlayNote" func="yes">
    <Overload retVal="" descr="Send a noteOn event at startTimeMS and a noteOff event at durationMS later. If duration is less than 1 then we make it 1">
      <Param name="p : MidiInBlock" />
      <Param name="noteNumber : integer" />
      <Param name="velocity : integer" />
      <Param name="channel : integer" />
      <Param name="startTimeMS : integer" />
      <Param name="duration : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>PlayNote</code></summary>

```xml
<KeyWord name="PlayNote" func="yes">
    <Overload retVal="" descr="Send a noteOn event at startTimeMS and a noteOff event at durationMS later. If duration is less than 1 then we make it 1">
      <Param name="noteNumber : integer" />
      <Param name="velocity : integer" />
      <Param name="channel : integer" />
      <Param name="startTimeMS : integer" />
      <Param name="duration : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>PlayNotes</code></summary>

```xml
<KeyWord name="PlayNotes" func="yes">
    <Overload retVal="" descr="Play a collection of note at startTimeMS and stop them durationMS later. If duration is less than 1 then we make it 1">
      <Param name="p : MidiInBlock" />
      <Param name="noteNumbers : integer array" />
      <Param name="velocity : integer" />
      <Param name="channel : integer" />
      <Param name="startTimeMS : integer" />
      <Param name="duration : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>PlayNotes</code></summary>

```xml
<KeyWord name="PlayNotes" func="yes">
    <Overload retVal="" descr="Play a collection of note at startTimeMS and stop them durationMS later. If duration is less than 1 then we make it 1">
      <Param name="noteNumbers : integer array" />
      <Param name="velocity : integer" />
      <Param name="channel : integer" />
      <Param name="startTimeMS : integer" />
      <Param name="duration : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Power</code></summary>

```xml
<KeyWord name="Power" func="yes">
    <Overload retVal="double" descr="Returns base raised to the power of exponent">
      <Param name="base : double" />
      <Param name="exponent : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>PrevSong</code></summary>

```xml
<KeyWord name="PrevSong" func="yes">
    <Overload retVal="" descr="Move to the previous song" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Previous</code></summary>

```xml
<KeyWord name="Previous" func="yes">
    <Overload retVal="" descr="Switch to previous rackspace variation song or song part" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>PreviousRackspace</code></summary>

```xml
<KeyWord name="PreviousRackspace" func="yes">
    <Overload retVal="" descr="Switch to the previous rackspace" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>PreviousVariation</code></summary>

```xml
<KeyWord name="PreviousVariation" func="yes">
    <Overload retVal="" descr="Switch to the previous variation" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Print</code></summary>

```xml
<KeyWord name="Print" func="yes">
    <Overload retVal="" descr="Displays the string in the log window">
      <Param name="s : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>PromptToLoadGPUserPreset</code></summary>

```xml
<KeyWord name="PromptToLoadGPUserPreset" func="yes">
    <Overload retVal="" descr="Prompt to load a GP User Preset for the given plugin">
      <Param name="p : Block" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>PromptToSaveGPUserPreset</code></summary>

```xml
<KeyWord name="PromptToSaveGPUserPreset" func="yes">
    <Overload retVal="" descr="Prompt to save a GP User Preset for the given plugin">
      <Param name="p : Block" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>PushSnapshotToVariation</code></summary>

```xml
<KeyWord name="PushSnapshotToVariation" func="yes">
    <Overload retVal="" descr="Update the underlying rackspace variation with the current song part overrides - fails silently if not in setlist mode" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>QuickInsertPlugin</code></summary>

```xml
<KeyWord name="QuickInsertPlugin" func="yes">
    <Overload retVal="" descr="Uses the Quick Select Dialog to insert a new plugin" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>QuickReplaceSelectedPlugin</code></summary>

```xml
<KeyWord name="QuickReplaceSelectedPlugin" func="yes">
    <Overload retVal="" descr="Use dialog to replace the plugin - if any - under the mouse" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>RGBToColor</code></summary>

```xml
<KeyWord name="RGBToColor" func="yes">
    <Overload retVal="Integer" descr="Convert R G B A values between 0.0 and 1.0 into a color">
      <Param name="red : double" />
      <Param name="green : double" />
      <Param name="blue : double" />
      <Param name="alpha : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Random</code></summary>

```xml
<KeyWord name="Random" func="yes">
    <Overload retVal="double" descr="Returns a random value between 0.0 and 1.0" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>RandomRange</code></summary>

```xml
<KeyWord name="RandomRange" func="yes">
    <Overload retVal="integer" descr="Returns a random integer value between min and max">
      <Param name="min : integer" />
      <Param name="max : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>RecordInputs</code></summary>

```xml
<KeyWord name="RecordInputs" func="yes">
    <Overload retVal="" descr="Start or stop recording audio and/or MIDI">
      <Param name="enable : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>RedrawWidgetCurve</code></summary>

```xml
<KeyWord name="RedrawWidgetCurve" func="yes">
    <Overload retVal="" descr="Redraw the curve after making changes to it">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>RefreshWidgetsMappedToPlugin</code></summary>

```xml
<KeyWord name="RefreshWidgetsMappedToPlugin" func="yes">
    <Overload retVal="" descr="Update widget values to match their mapped parameters - useful when change to plugin preset does not notify the host">
      <Param name="p : Block" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ReinterpretAsAfterTouch</code></summary>

```xml
<KeyWord name="ReinterpretAsAfterTouch" func="yes">
    <Overload retVal="AftertouchMessage" descr="Reinterpret an arbitrary MIDI message - you need to know what you are doing">
      <Param name="m : MidiMessage" />
      <Param name="UseThirdByte : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ReinterpretAsControllerMessage</code></summary>

```xml
<KeyWord name="ReinterpretAsControllerMessage" func="yes">
    <Overload retVal="ControlChangeMessage" descr="Reinterpret an arbitrary MIDI message - you need to know what you are doing">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ReinterpretAsNoteOffMessage</code></summary>

```xml
<KeyWord name="ReinterpretAsNoteOffMessage" func="yes">
    <Overload retVal="NoteMessage" descr="Reinterpret an arbitrary MIDI message - you need to know what you are doing">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ReinterpretAsNoteOnMessage</code></summary>

```xml
<KeyWord name="ReinterpretAsNoteOnMessage" func="yes">
    <Overload retVal="NoteMessage" descr="Reinterpret an arbitrary MIDI message - you need to know what you are doing">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ReinterpretAsPitchBend</code></summary>

```xml
<KeyWord name="ReinterpretAsPitchBend" func="yes">
    <Overload retVal="PitchbendMessage" descr="Reinterpret an arbitrary MIDI message - you need to know what you are doing">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ReinterpretAsPolyTouchMessage</code></summary>

```xml
<KeyWord name="ReinterpretAsPolyTouchMessage" func="yes">
    <Overload retVal="PolyTouchMessage" descr="Reinterpret an arbitrary MIDI message - you need to know what you are doing">
      <Param name="m : MidiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ReinterpretAsProgramChange</code></summary>

```xml
<KeyWord name="ReinterpretAsProgramChange" func="yes">
    <Overload retVal="ProgramChangeMessage" descr="Reinterpret an arbitrary MIDI message - you need to know what you are doing">
      <Param name="m : MidiMessage" />
      <Param name="UseThirdByte : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>RemoveChordInterval</code></summary>

```xml
<KeyWord name="RemoveChordInterval" func="yes">
    <Overload retVal="" descr="Remove a chord interval from the chord dictionary">
      <Param name="cr : ChordRecognizer" />
      <Param name="interval : integer array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>RemoveLast</code></summary>

```xml
<KeyWord name="RemoveLast" func="yes">
    <Overload retVal="" descr="Remove the last item in the array and so reducing the array size by 1">
      <Param name="a : array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>RemoveSelectedPlugin</code></summary>

```xml
<KeyWord name="RemoveSelectedPlugin" func="yes">
    <Overload retVal="" descr="Removes the selected plugin - if any" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>RenameSelectedPlugin</code></summary>

```xml
<KeyWord name="RenameSelectedPlugin" func="yes">
    <Overload retVal="" descr="Opens the dialog to rename the selected plugin - if any" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ReplacePlugin</code></summary>

```xml
<KeyWord name="ReplacePlugin" func="yes">
    <Overload retVal="" descr="Replace the plugin in the specified block - optionally load a preset if not blank value - experimental">
      <Param name="p : Block" />
      <Param name="fullPathToFilename : String" />
      <Param name="presetToLoad : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ReplaceString</code></summary>

```xml
<KeyWord name="ReplaceString" func="yes">
    <Overload retVal="String" descr="Replace a substring with another string">
      <Param name="source : String" />
      <Param name="replaceThis : String" />
      <Param name="withThat : String" />
      <Param name="caseSensitive : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ReplaceStringSection</code></summary>

```xml
<KeyWord name="ReplaceStringSection" func="yes">
    <Overload retVal="String" descr="Extract a substring defined by startIndex and length and insert a new substring into that position">
      <Param name="source : String" />
      <Param name="startIndex : integer" />
      <Param name="length : integer" />
      <Param name="newSubstring : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ResetWidgetValue</code></summary>

```xml
<KeyWord name="ResetWidgetValue" func="yes">
    <Overload retVal="" descr="Reset the widget to its default value - same as double clicking on the widget">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ResyncWidget</code></summary>

```xml
<KeyWord name="ResyncWidget" func="yes">
    <Overload retVal="" descr="Resend the message to sync an external associated physical control with the widget">
      <Param name="p : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Reverse</code></summary>

```xml
<KeyWord name="Reverse" func="yes">
    <Overload retVal="" descr="Reverse the list of items in the array">
      <Param name="a : array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Round</code></summary>

```xml
<KeyWord name="Round" func="yes">
    <Overload retVal="Int" descr="Rounds a floating point number to the nearest integer">
      <Param name="x : Double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SM_ChangeValue</code></summary>

```xml
<KeyWord name="SM_ChangeValue" func="yes">
    <Overload retVal="" descr="Change a byte of a sysex message at some index starting at 0. Note that the F0 and F7 bytes cannot themselves be changed">
      <Param name="sm : SysexMessage" />
      <Param name="index : integer" />
      <Param name="newValue : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SM_CreateSysex</code></summary>

```xml
<KeyWord name="SM_CreateSysex" func="yes">
    <Overload retVal="" descr="Store a sysex message efficiently for manipulation and sending">
      <Param name="sm : SysexManager" />
      <Param name="m : SysexMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SM_CreateSysexFromString</code></summary>

```xml
<KeyWord name="SM_CreateSysexFromString" func="yes">
    <Overload retVal="" descr="Interpret a string as a sysex and store it for manipulation and sending">
      <Param name="sm : SysexManager" />
      <Param name="s : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SM_GetByte</code></summary>

```xml
<KeyWord name="SM_GetByte" func="yes">
    <Overload retVal="integer" descr="Gets the byte at the specified index">
      <Param name="sm : SysexMessage" />
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SM_GetValue</code></summary>

```xml
<KeyWord name="SM_GetValue" func="yes">
    <Overload retVal="integer" descr="Gets the byte at the specified index">
      <Param name="sm : SysexMessage" />
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SM_GetValues</code></summary>

```xml
<KeyWord name="SM_GetValues" func="yes">
    <Overload retVal="integer" descr="Gets the combined bytes starting at the specified index">
      <Param name="sm : SysexMessage" />
      <Param name="first : integer" />
      <Param name="second : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SM_Length</code></summary>

```xml
<KeyWord name="SM_Length" func="yes">
    <Overload retVal="integer" descr="Returns the length of a system message">
      <Param name="sm : SysexMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SM_Pretty</code></summary>

```xml
<KeyWord name="SM_Pretty" func="yes">
    <Overload retVal="String" descr="Returns a nicely formatted sysex message - possibly breaking it up into small blocks between 1 and 8 - blocksize of 0 will display indexing">
      <Param name="m : SysexMessage" />
      <Param name="blockSize : integer" />
      <Param name="uppercase : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SM_SendMidiIn</code></summary>

```xml
<KeyWord name="SM_SendMidiIn" func="yes">
    <Overload retVal="" descr="Send a stored sysex message from a MidiIn block">
      <Param name="sm : SysexMessage" />
      <Param name="midiIn : MidiInBlock" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SM_SendMidiOut</code></summary>

```xml
<KeyWord name="SM_SendMidiOut" func="yes">
    <Overload retVal="" descr="Send a stored sysex message from a MidiOut block to an external MIDI device">
      <Param name="sm : SysexMessage" />
      <Param name="midiOut : MidiOutBlock" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SM_SendMidiOutNow</code></summary>

```xml
<KeyWord name="SM_SendMidiOutNow" func="yes">
    <Overload retVal="" descr="Send a sysex message through a MidiOut block to an external MIDI device">
      <Param name="midiOut : MidiOutBlock" />
      <Param name="sm : SysexMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SaveGPPreset</code></summary>

```xml
<KeyWord name="SaveGPPreset" func="yes">
    <Overload retVal="" descr="Saves a GP plugin preset in the background - seriously experimental and probably very unsafe - no way to tell programatically if it was successful">
      <Param name="p : Block" />
      <Param name="presetName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SaveGigfile</code></summary>

```xml
<KeyWord name="SaveGigfile" func="yes">
    <Overload retVal="" descr="Tries to save the gigfile - displays message in main window indicating success or failure" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SaveStringToTextFile</code></summary>

```xml
<KeyWord name="SaveStringToTextFile" func="yes">
    <Overload retVal="whether" descr="Save a string to a file - experimental and unsupported - this could easily blow up Gig Performer or overwrite - returns whether saved">
      <Param name="filename : String" />
      <Param name="text : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Scale</code></summary>

```xml
<KeyWord name="Scale" func="yes">
    <Overload retVal="Double" descr="Maps a value between xMin and xMax into a value between yMin and yMax. Integers will be converted to doubles. See MidiToParam and ParamToMidi for slightly faster implementations">
      <Param name="x : Double" />
      <Param name="xMin : Double" />
      <Param name="xMax : Double" />
      <Param name="yMin : Double" />
      <Param name="yMax : Double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ScaleInt</code></summary>

```xml
<KeyWord name="ScaleInt" func="yes">
    <Overload retVal="Integer" descr="Maps a value between xMin and xMax into a value between yMin and yMax. Doubles will be truncated to integers. See MidiToParam and ParamToMidi for slightly faster implementations">
      <Param name="x : Integer" />
      <Param name="xMin : Integer" />
      <Param name="xMax : Integer" />
      <Param name="yMin : Integer" />
      <Param name="yMax : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ScaleRange</code></summary>

```xml
<KeyWord name="ScaleRange" func="yes">
    <Overload retVal="Integer" descr="Maps a double value between 0.0 and 1.0 into a rounded integer value between yMin and yMax">
      <Param name="x : Double" />
      <Param name="yMin : Integer" />
      <Param name="yMax : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ScaleRangeEx</code></summary>

```xml
<KeyWord name="ScaleRangeEx" func="yes">
    <Overload retVal="Integer" descr="Maps a double value between xMin and xMax into a rounded integer value between yMin and yMax">
      <Param name="x : Double" />
      <Param name="xMin : Double" />
      <Param name="xMax : Double" />
      <Param name="yMin : Integer" />
      <Param name="yMax : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ScheduleMidiEvent</code></summary>

```xml
<KeyWord name="ScheduleMidiEvent" func="yes">
    <Overload retVal="" descr="Schedule a MIDI event to be reprocessed at some specified time in the future">
      <Param name="p : MidiInBlock" />
      <Param name="m : midiMessage" />
      <Param name="delayInMS : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ScrollFrontPanel</code></summary>

```xml
<KeyWord name="ScrollFrontPanel" func="yes">
    <Overload retVal="" descr="Scroll the main panel to the given position as a fraction of the total height">
      <Param name="toPostion : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ScrollRackspaces</code></summary>

```xml
<KeyWord name="ScrollRackspaces" func="yes">
    <Overload retVal="" descr="Scroll the rackspace view to the given position as a fraction of the total height">
      <Param name="toPostion : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ScrollSetlist</code></summary>

```xml
<KeyWord name="ScrollSetlist" func="yes">
    <Overload retVal="" descr="Scroll the setlist view to the given position as a fraction of the total height">
      <Param name="toPostion : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SelectPreset</code></summary>

```xml
<KeyWord name="SelectPreset" func="yes">
    <Overload retVal="" descr="Change the preset of the block - experimental">
      <Param name="p : Block" />
      <Param name="index : Int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendLater</code></summary>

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
  <summary>➕ <code>SendLater</code></summary>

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
  <summary>➕ <code>SendNoteMessageWithTranspositionsLater</code></summary>

```xml
<KeyWord name="SendNoteMessageWithTranspositionsLater" func="yes">
    <Overload retVal="" descr="Send multiple MIDI noteon or noteoff events out some milliseconds later using note number added to each offset in the array">
      <Param name="p : MidiInBlock" />
      <Param name="m : NoteMessage" />
      <Param name="transpositions : integer array" />
      <Param name="delayInMS : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendNoteMessageWithTranspositionsNow</code></summary>

```xml
<KeyWord name="SendNoteMessageWithTranspositionsNow" func="yes">
    <Overload retVal="" descr="Send multiple note on or note off events out immediately using note number added to each offset in the array">
      <Param name="p : MidiInBlock" />
      <Param name="m : NoteMessage" />
      <Param name="transpositions : integer array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendNoteMessagesLater</code></summary>

```xml
<KeyWord name="SendNoteMessagesLater" func="yes">
    <Overload retVal="" descr="Create a chord of note on or off events using the array of note numbers and send it out some milliseconds later">
      <Param name="p : MidiInBlock" />
      <Param name="noteNumbers : integer array" />
      <Param name="velocity : integer" />
      <Param name="channel : integer" />
      <Param name="delayInMS : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendNoteMessagesNow</code></summary>

```xml
<KeyWord name="SendNoteMessagesNow" func="yes">
    <Overload retVal="" descr="Create a chord of note on or off events using the array of note numbers and send it out immediately">
      <Param name="p : MidiInBlock" />
      <Param name="noteNumbers : integer array" />
      <Param name="velocity : integer" />
      <Param name="channel : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendNotesNow</code></summary>

```xml
<KeyWord name="SendNotesNow" func="yes">
    <Overload retVal="" descr="Play a collection of notes now">
      <Param name="noteNumbers : integer array" />
      <Param name="velocity : integer" />
      <Param name="channel : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendNow</code></summary>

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
  <summary>➕ <code>SendNow</code></summary>

```xml
<KeyWord name="SendNow" func="yes">
    <Overload retVal="" descr="Send a MIDI event out immediately - only for use in a Scriptlet">
      <Param name="m : midiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendNowExternal</code></summary>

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
  <summary>➕ <code>SendNowRespectingParameters</code></summary>

```xml
<KeyWord name="SendNowRespectingParameters" func="yes">
    <Overload retVal="" descr="Send a MIDI event out after applying MidiInBlock parameters">
      <Param name="p : MidiInBlock" />
      <Param name="m : midiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendNowToMidiOutDevice</code></summary>

```xml
<KeyWord name="SendNowToMidiOutDevice" func="yes">
    <Overload retVal="" descr="Send a MIDI event out immediately through a physical MIDI Out device">
      <Param name="deviceName : String" />
      <Param name="m : midiMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendSysexExternal</code></summary>

```xml
<KeyWord name="SendSysexExternal" func="yes">
    <Overload retVal="" descr="Send a MIDI sysex message out immediately through a MIDI Out block">
      <Param name="p : MidiOutBlock" />
      <Param name="m : SysexMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendSysexInternal</code></summary>

```xml
<KeyWord name="SendSysexInternal" func="yes">
    <Overload retVal="" descr="Send a MIDI sysex message out immediately from a MIDI In block">
      <Param name="p : MidiInBlock" />
      <Param name="m : SysexMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendSysexInternalLater</code></summary>

```xml
<KeyWord name="SendSysexInternalLater" func="yes">
    <Overload retVal="" descr="Send a MIDI sysex message out at some specified time in the future from a MIDI In block">
      <Param name="p : MidiInBlock" />
      <Param name="m : SysexMessage" />
      <Param name="delayInMS : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendSysexInternalNow</code></summary>

```xml
<KeyWord name="SendSysexInternalNow" func="yes">
    <Overload retVal="" descr="Send a MIDI sysex message out immediately from a MIDI In block">
      <Param name="p : MidiInBlock" />
      <Param name="m : SysexMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendSysexNow</code></summary>

```xml
<KeyWord name="SendSysexNow" func="yes">
    <Overload retVal="" descr="Send a MIDI sysex message out immediately">
      <Param name="m : SysexMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendSysexNowToMidiOutDevice</code></summary>

```xml
<KeyWord name="SendSysexNowToMidiOutDevice" func="yes">
    <Overload retVal="" descr="Send a MIDI sysex message out immediately through a MIDI output device">
      <Param name="deviceName : String" />
      <Param name="m : SysexMessage" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendWidgetToBack</code></summary>

```xml
<KeyWord name="SendWidgetToBack" func="yes">
    <Overload retVal="" descr="Put this widget behind other widgets">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SendWidgetToFront</code></summary>

```xml
<KeyWord name="SendWidgetToFront" func="yes">
    <Overload retVal="" descr="Put this widget in front of other widgets">
      <Param name="w : Widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetADSRAttackLevel</code></summary>

```xml
<KeyWord name="SetADSRAttackLevel" func="yes">
    <Overload retVal="" descr="Set the maximum volume level of the attack phase of an ADSR">
      <Param name="f : ADSR" />
      <Param name="level : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetADSRAttackTime</code></summary>

```xml
<KeyWord name="SetADSRAttackTime" func="yes">
    <Overload retVal="" descr="Set the time in milliseconds of the attack phase of an ADSR">
      <Param name="f : ADSR" />
      <Param name="milliseconds : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetADSRDecayTime</code></summary>

```xml
<KeyWord name="SetADSRDecayTime" func="yes">
    <Overload retVal="" descr="Set the time in milliseconds of the decay phase of an ADSR">
      <Param name="f : ADSR" />
      <Param name="milliseconds : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetADSRReleaseTime</code></summary>

```xml
<KeyWord name="SetADSRReleaseTime" func="yes">
    <Overload retVal="" descr="Set the time in milliseconds of the total release time of an ADSR">
      <Param name="f : ADSR" />
      <Param name="milliseconds : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetADSRSustainLevel</code></summary>

```xml
<KeyWord name="SetADSRSustainLevel" func="yes">
    <Overload retVal="" descr="Set the level of the sustain phase of an ADSR">
      <Param name="f : ADSR" />
      <Param name="level : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetArtistName</code></summary>

```xml
<KeyWord name="SetArtistName" func="yes">
    <Overload retVal="" descr="Change the name of artist for the song at the specified index">
      <Param name="songIndex : integer" />
      <Param name="newName : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetBPM</code></summary>

```xml
<KeyWord name="SetBPM" func="yes">
    <Overload retVal="" descr="Set the global BPM value">
      <Param name="bpm : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetDisplayMessage</code></summary>

```xml
<KeyWord name="SetDisplayMessage" func="yes">
    <Overload retVal="" descr="Displays a message at the bottom of a Scriptlet editor window">
      <Param name="value : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetEnvVariable</code></summary>

```xml
<KeyWord name="SetEnvVariable" func="yes">
    <Overload retVal="" descr="Set an environment variable - be careful - may not be persistent">
      <Param name="name : String" />
      <Param name="value : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetExternalWidgetHideOnPresentation</code></summary>

```xml
<KeyWord name="SetExternalWidgetHideOnPresentation" func="yes">
    <Overload retVal="" descr="Set the current hide state of an external widget">
      <Param name="ew : ExternalWidget" />
      <Param name="hide : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetExternalWidgetLabel</code></summary>

```xml
<KeyWord name="SetExternalWidgetLabel" func="yes">
    <Overload retVal="" descr="Set the current label of an external widget">
      <Param name="ew : ExternalWidget" />
      <Param name="newValue : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetExternalWidgetValue</code></summary>

```xml
<KeyWord name="SetExternalWidgetValue" func="yes">
    <Overload retVal="" descr="Set the current value of an external widget">
      <Param name="ew : ExternalWidget" />
      <Param name="newValue : Double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetExternalWidgetValueEx</code></summary>

```xml
<KeyWord name="SetExternalWidgetValueEx" func="yes">
    <Overload retVal="" descr="Set the current value of an external widget - uses modulo arithmetic">
      <Param name="ew : ExternalWidget" />
      <Param name="newValue : Double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetGPWindowFullScreen</code></summary>

```xml
<KeyWord name="SetGPWindowFullScreen" func="yes">
    <Overload retVal="" descr="Make the GP window be full screen or not fullscreen">
      <Param name="fullScreen : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetGPWindowKioskMode</code></summary>

```xml
<KeyWord name="SetGPWindowKioskMode" func="yes">
    <Overload retVal="" descr="Make the GP window be kiosk or not kiosk">
      <Param name="kiosk : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetGPWindowState</code></summary>

```xml
<KeyWord name="SetGPWindowState" func="yes">
    <Overload retVal="" descr="Set the state of the main window">
      <Param name="state : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetGeneratorCoarseness</code></summary>

```xml
<KeyWord name="SetGeneratorCoarseness" func="yes">
    <Overload retVal="" descr="Controls the jitter time of a callback (trading off accuracy against CPU cycles)">
      <Param name="f : Generator" />
      <Param name="milliseconds : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetGeneratorFrequency</code></summary>

```xml
<KeyWord name="SetGeneratorFrequency" func="yes">
    <Overload retVal="" descr="Set the frequency in cycles/second of any Generator">
      <Param name="f : Generator" />
      <Param name="hertz : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetGeneratorLength</code></summary>

```xml
<KeyWord name="SetGeneratorLength" func="yes">
    <Overload retVal="" descr="Set the length of a generator cycle">
      <Param name="f : Generator" />
      <Param name="milliseconds : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetGeneratorOneShot</code></summary>

```xml
<KeyWord name="SetGeneratorOneShot" func="yes">
    <Overload retVal="" descr="Controls whether a Generator repeats indefinitely or only runs once when triggered">
      <Param name="f : Generator" />
      <Param name="oneshot : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetGlobalTranspose</code></summary>

```xml
<KeyWord name="SetGlobalTranspose" func="yes">
    <Overload retVal="" descr="Transpose all incoming MIDI messages by semitones amount">
      <Param name="semitones : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetInfoMessage</code></summary>

```xml
<KeyWord name="SetInfoMessage" func="yes">
    <Overload retVal="" descr="Defines an info message to be displayed when user clicks on I button">
      <Param name="value : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetLabelColor</code></summary>

```xml
<KeyWord name="SetLabelColor" func="yes">
    <Overload retVal="" descr="Set the label color of a widgets">
      <Param name="w : Widget" />
      <Param name="color : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetMetronomeVolume</code></summary>

```xml
<KeyWord name="SetMetronomeVolume" func="yes">
    <Overload retVal="" descr="Set the metronome volume">
      <Param name="volume : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetParameter</code></summary>

```xml
<KeyWord name="SetParameter" func="yes">
    <Overload retVal="" descr="Send a parameter value to the plugin block">
      <Param name="p : Block" />
      <Param name="index : Int" />
      <Param name="value : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetPluginBypassed</code></summary>

```xml
<KeyWord name="SetPluginBypassed" func="yes">
    <Overload retVal="" descr="Bypass or unbypass the plugin block">
      <Param name="p : Block" />
      <Param name="bypass : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetPluginCaption</code></summary>

```xml
<KeyWord name="SetPluginCaption" func="yes">
    <Overload retVal="" descr="Sets the caption displayed in the plugin block">
      <Param name="p : Block" />
      <Param name="newCaption : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetPluginEditorXYPosition</code></summary>

```xml
<KeyWord name="SetPluginEditorXYPosition" func="yes">
    <Overload retVal="" descr="Open a plugin editor and set its position on screen">
      <Param name="p : Block" />
      <Param name="x : integer" />
      <Param name="y : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetSongInformation</code></summary>

```xml
<KeyWord name="SetSongInformation" func="yes">
    <Overload retVal="" descr="Change multiple attributes of a song at the specified index - invalid parameters will be ignored">
      <Param name="songIndex : integer" />
      <Param name="songName : string" />
      <Param name="artistName : string" />
      <Param name="BPM : double" />
      <Param name="key : Integer" />
      <Param name="scale : String" />
      <Param name="sigNumerator : integer" />
      <Param name="sigDenominator : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetSongName</code></summary>

```xml
<KeyWord name="SetSongName" func="yes">
    <Overload retVal="" descr="Change the name of a song at the specified index">
      <Param name="songIndex : integer" />
      <Param name="newName : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetSongPart</code></summary>

```xml
<KeyWord name="SetSongPart" func="yes">
    <Overload retVal="" descr="Switch to another part in the current song">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetSongPartName</code></summary>

```xml
<KeyWord name="SetSongPartName" func="yes">
    <Overload retVal="" descr="Change the name of the song part at songpart index in a song at the specified song index">
      <Param name="songIndex : Integer" />
      <Param name="songPartIndex : integer" />
      <Param name="newName : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetTimeSignatureDenominator</code></summary>

```xml
<KeyWord name="SetTimeSignatureDenominator" func="yes">
    <Overload retVal="" descr="Set the denominator of global time signature">
      <Param name="denominator : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetTimeSignatureNumerator</code></summary>

```xml
<KeyWord name="SetTimeSignatureNumerator" func="yes">
    <Overload retVal="" descr="Set the numerator of the global time signature">
      <Param name="numerator : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetTimersRunning</code></summary>

```xml
<KeyWord name="SetTimersRunning" func="yes">
    <Overload retVal="" descr="Start or stop the global timers">
      <Param name="run : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetVariation</code></summary>

```xml
<KeyWord name="SetVariation" func="yes">
    <Overload retVal="" descr="Switch to another variation in the active rackspace using zero based offsets">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetVariationByName</code></summary>

```xml
<KeyWord name="SetVariationByName" func="yes">
    <Overload retVal="" descr="Switch to another variation in the active rackspace using the variation name">
      <Param name="name : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWidgetBounds</code></summary>

```xml
<KeyWord name="SetWidgetBounds" func="yes">
    <Overload retVal="" descr="Set a widget x y width height on a panel from the first four fields of the bound array">
      <Param name="w : Widget" />
      <Param name="bounds : integer array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWidgetBoundsFromOtherWidget</code></summary>

```xml
<KeyWord name="SetWidgetBoundsFromOtherWidget" func="yes">
    <Overload retVal="" descr="Make the target widget have the same position and size as the source">
      <Param name="target : Widget" />
      <Param name="source : widget" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWidgetCurveValue</code></summary>

```xml
<KeyWord name="SetWidgetCurveValue" func="yes">
    <Overload retVal="" descr="Returns the value of a widget after applying the scale curve to it">
      <Param name="w : Widget" />
      <Param name="x : double" />
      <Param name="y : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWidgetFillColor</code></summary>

```xml
<KeyWord name="SetWidgetFillColor" func="yes">
    <Overload retVal="" descr="Set the fill color for widgets that support this feature">
      <Param name="w : Widget" />
      <Param name="color : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWidgetHideOnPresentation</code></summary>

```xml
<KeyWord name="SetWidgetHideOnPresentation" func="yes">
    <Overload retVal="" descr="Set widget to be hidden when not in edit mode">
      <Param name="w : Widget" />
      <Param name="hide : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWidgetLabel</code></summary>

```xml
<KeyWord name="SetWidgetLabel" func="yes">
    <Overload retVal="" descr="Set the label of a widget">
      <Param name="w : Widget" />
      <Param name="text : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWidgetOutlineColor</code></summary>

```xml
<KeyWord name="SetWidgetOutlineColor" func="yes">
    <Overload retVal="" descr="Set the outline color for widgets that support this feature">
      <Param name="w : Widget" />
      <Param name="color : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWidgetOutlineRoundness</code></summary>

```xml
<KeyWord name="SetWidgetOutlineRoundness" func="yes">
    <Overload retVal="" descr="Set the outline roundness for widgets that support this feature">
      <Param name="w : Widget" />
      <Param name="roundness : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWidgetOutlineThickness</code></summary>

```xml
<KeyWord name="SetWidgetOutlineThickness" func="yes">
    <Overload retVal="" descr="Set the outline thickness for widgets that support this feature">
      <Param name="w : Widget" />
      <Param name="thickness : Integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWidgetResetValue</code></summary>

```xml
<KeyWord name="SetWidgetResetValue" func="yes">
    <Overload retVal="" descr="Set the reset value of any widget">
      <Param name="w : Widget" />
      <Param name="value : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWidgetValue</code></summary>

```xml
<KeyWord name="SetWidgetValue" func="yes">
    <Overload retVal="" descr="Set the current value of any widget">
      <Param name="p : Widget" />
      <Param name="value : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWidgetValueEx</code></summary>

```xml
<KeyWord name="SetWidgetValueEx" func="yes">
    <Overload retVal="" descr="Set the current value of any widget - uses modulo arithmetic">
      <Param name="p : Widget" />
      <Param name="value : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SetWindowTitle</code></summary>

```xml
<KeyWord name="SetWindowTitle" func="yes">
    <Overload retVal="" descr="Changes the default rackspace title to the title">
      <Param name="title : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Shell</code></summary>

```xml
<KeyWord name="Shell" func="yes">
    <Overload retVal="integer" descr="Run an OS Shell command synchronously returning an implementation defined integer indicating success or failure">
      <Param name="command : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ShellEx</code></summary>

```xml
<KeyWord name="ShellEx" func="yes">
    <Overload retVal="the" descr="Run an OS Shell command (Mac only) that returns the output of the command">
      <Param name="command : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ShiftKeyDown</code></summary>

```xml
<KeyWord name="ShiftKeyDown" func="yes">
    <Overload retVal="Boolean" descr="See if shift key is down" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ShowChordProWindow</code></summary>

```xml
<KeyWord name="ShowChordProWindow" func="yes">
    <Overload retVal="" descr="Show or hide the ChordPro Window">
      <Param name="show : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ShowEditorForSelectedPlugin</code></summary>

```xml
<KeyWord name="ShowEditorForSelectedPlugin" func="yes">
    <Overload retVal="" descr="Open the editor for the selected plugin - if any" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ShowGlobalRackspace</code></summary>

```xml
<KeyWord name="ShowGlobalRackspace" func="yes">
    <Overload retVal="" descr="Show or hide the global rackspace front panel">
      <Param name="show : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ShowRigManager</code></summary>

```xml
<KeyWord name="ShowRigManager" func="yes">
    <Overload retVal="" descr="Open or close the Rig Manager window">
      <Param name="show : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Sign</code></summary>

```xml
<KeyWord name="Sign" func="yes">
    <Overload retVal="integer" descr="Returns 1 if x &gt; 0 -1 if x &lt; 0 0 if x = 0">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Sin</code></summary>

```xml
<KeyWord name="Sin" func="yes">
    <Overload retVal="double" descr="Returns the sin of x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Size</code></summary>

```xml
<KeyWord name="Size" func="yes">
    <Overload retVal="integer" descr="Returns the size of an array">
      <Param name="a : array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Sleep</code></summary>

```xml
<KeyWord name="Sleep" func="yes">
    <Overload retVal="" descr="Delay a script for specified milliseconds - experimental - maybe even dangerous">
      <Param name="milliseconds : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SmallestDouble</code></summary>

```xml
<KeyWord name="SmallestDouble" func="yes">
    <Overload retVal="Double" descr="Returns the minimum value in a double array">
      <Param name="a : Double array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SmallestInt</code></summary>

```xml
<KeyWord name="SmallestInt" func="yes">
    <Overload retVal="integer" descr="Returns the minimum value in an integer array">
      <Param name="a : Integer array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SongMoveDown</code></summary>

```xml
<KeyWord name="SongMoveDown" func="yes">
    <Overload retVal="" descr="Move to the next part or next song if allowed" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SongMoveUp</code></summary>

```xml
<KeyWord name="SongMoveUp" func="yes">
    <Overload retVal="" descr="Move to the previous part or previous song if allowed" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SongNextPart</code></summary>

```xml
<KeyWord name="SongNextPart" func="yes">
    <Overload retVal="" descr="Move to the next song part of the current song" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SongPrevPart</code></summary>

```xml
<KeyWord name="SongPrevPart" func="yes">
    <Overload retVal="" descr="Move to the previous song part of the current song" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Sort</code></summary>

```xml
<KeyWord name="Sort" func="yes">
    <Overload retVal="" descr="Sorts an array in ascending order">
      <Param name="a : array" />
      <Param name="ascending : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Sqrt</code></summary>

```xml
<KeyWord name="Sqrt" func="yes">
    <Overload retVal="double" descr="Returns the square root of x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StartAttackPhase</code></summary>

```xml
<KeyWord name="StartAttackPhase" func="yes">
    <Overload retVal="" descr="Trigger the ADS phase of an ADSR">
      <Param name="f : ADSR" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StartRecording</code></summary>

```xml
<KeyWord name="StartRecording" func="yes">
    <Overload retVal="" descr="Start recording now" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StartReleasePhase</code></summary>

```xml
<KeyWord name="StartReleasePhase" func="yes">
    <Overload retVal="" descr="Trigger the release phase of the ADSR">
      <Param name="f : ADSR" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StopAllPendingNotes</code></summary>

```xml
<KeyWord name="StopAllPendingNotes" func="yes">
    <Overload retVal="" descr="Send note offs for all pending notes in the tracker">
      <Param name="m : MidiInBlock" />
      <Param name="nt : NoteTracker" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StopAllPendingNotes</code></summary>

```xml
<KeyWord name="StopAllPendingNotes" func="yes">
    <Overload retVal="" descr="Send note offs for all pending notes in the tracker">
      <Param name="nt : NoteTracker" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StopOneShotRamp</code></summary>

```xml
<KeyWord name="StopOneShotRamp" func="yes">
    <Overload retVal="" descr="Stop a one shot ramp generator before it normally finishes - - experimental">
      <Param name="r : Ramp" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StopRecording</code></summary>

```xml
<KeyWord name="StopRecording" func="yes">
    <Overload retVal="" descr="Stop recording now" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringAfterFirstOccurence</code></summary>

```xml
<KeyWord name="StringAfterFirstOccurence" func="yes">
    <Overload retVal="String" descr="Deprecated - Return the section of the source string after the first occurrence of substringToStartFrom - optionally including the substring">
      <Param name="source : String" />
      <Param name="substringToStartFrom : String" />
      <Param name="includeSubstring : Boolean" />
      <Param name="ignoreCase : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringAfterFirstOccurrence</code></summary>

```xml
<KeyWord name="StringAfterFirstOccurrence" func="yes">
    <Overload retVal="String" descr="Return the section of the source string after the first occurrence of substringToStartFrom - optionally including the substring">
      <Param name="source : String" />
      <Param name="substringToStartFrom : String" />
      <Param name="includeSubstring : Boolean" />
      <Param name="ignoreCase : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringAfterLastOccurence</code></summary>

```xml
<KeyWord name="StringAfterLastOccurence" func="yes">
    <Overload retVal="String" descr="Deprecated - Return the section of the source string after the last occurrence of substringToFind - optionally including the substring">
      <Param name="source : String" />
      <Param name="substringToFind : String" />
      <Param name="includeSubstring : Boolean" />
      <Param name="ignoreCase : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringAfterLastOccurrence</code></summary>

```xml
<KeyWord name="StringAfterLastOccurrence" func="yes">
    <Overload retVal="String" descr="Return the section of the source string after the last occurrence of substringToFind - optionally including the substring">
      <Param name="source : String" />
      <Param name="substringToFind : String" />
      <Param name="includeSubstring : Boolean" />
      <Param name="ignoreCase : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringToBool</code></summary>

```xml
<KeyWord name="StringToBool" func="yes">
    <Overload retVal="true" descr="returns true if string = &quot;true&quot; otherwise false">
      <Param name="s : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringToDouble</code></summary>

```xml
<KeyWord name="StringToDouble" func="yes">
    <Overload retVal="double" descr="returns double value of string">
      <Param name="s : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringToHex</code></summary>

```xml
<KeyWord name="StringToHex" func="yes">
    <Overload retVal="String" descr="Converts text characters to their hex equivalent values - intended for use with sysex messages">
      <Param name="s : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringToHexString</code></summary>

```xml
<KeyWord name="StringToHexString" func="yes">
    <Overload retVal="String" descr="Converts text characters to their hex equivalent values - intended for use with sysex messages">
      <Param name="s : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringToInt</code></summary>

```xml
<KeyWord name="StringToInt" func="yes">
    <Overload retVal="integer" descr="returns integer value of string">
      <Param name="s : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringUpToFirstOccurence</code></summary>

```xml
<KeyWord name="StringUpToFirstOccurence" func="yes">
    <Overload retVal="String" descr="Deprecated - Return the section of the source string up to the first occurrence of substringToEndWith - optionally including the substring">
      <Param name="source : String" />
      <Param name="substringToEndWith : String" />
      <Param name="includeSubstring : Boolean" />
      <Param name="ignoreCase : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringUpToFirstOccurrence</code></summary>

```xml
<KeyWord name="StringUpToFirstOccurrence" func="yes">
    <Overload retVal="String" descr="Return the section of the source string up to the first occurrence of substringToEndWith - optionally including the substring">
      <Param name="source : String" />
      <Param name="substringToEndWith : String" />
      <Param name="includeSubstring : Boolean" />
      <Param name="ignoreCase : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringUpToLastOccurence</code></summary>

```xml
<KeyWord name="StringUpToLastOccurence" func="yes">
    <Overload retVal="String" descr="Deprecated - Return the section of the source string up to the last occurrence of substringToFind - optionally including the substring">
      <Param name="source : String" />
      <Param name="substringToFind : String" />
      <Param name="includeSubstring : Boolean" />
      <Param name="ignoreCase : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>StringUpToLastOccurrence</code></summary>

```xml
<KeyWord name="StringUpToLastOccurrence" func="yes">
    <Overload retVal="String" descr="Return the section of the source string up to the last occurrence of substringToFind - optionally including the substring">
      <Param name="source : String" />
      <Param name="substringToFind : String" />
      <Param name="includeSubstring : Boolean" />
      <Param name="ignoreCase : Boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToNextRack</code></summary>

```xml
<KeyWord name="SwitchToNextRack" func="yes">
    <Overload retVal="" descr="Switch to the next rackspace" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToNextVariation</code></summary>

```xml
<KeyWord name="SwitchToNextVariation" func="yes">
    <Overload retVal="" descr="Switch to the next variation" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToPanelView</code></summary>

```xml
<KeyWord name="SwitchToPanelView" func="yes">
    <Overload retVal="" descr="Show the rackspace panel view" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToPreset</code></summary>

```xml
<KeyWord name="SwitchToPreset" func="yes">
    <Overload retVal="" descr="Switch to another preset in the rackspace">
      <Param name="newPreset : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToPrevRack</code></summary>

```xml
<KeyWord name="SwitchToPrevRack" func="yes">
    <Overload retVal="" descr="Switch to the previous rackspace" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToPrevVariation</code></summary>

```xml
<KeyWord name="SwitchToPrevVariation" func="yes">
    <Overload retVal="" descr="Switch to the previous variation" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToProgramNumber</code></summary>

```xml
<KeyWord name="SwitchToProgramNumber" func="yes">
    <Overload retVal="" descr="Switch to zero-based program number and bank Number if latter is greater than -1">
      <Param name="programNumber : integer" />
      <Param name="bankNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToProgramNumberEx</code></summary>

```xml
<KeyWord name="SwitchToProgramNumberEx" func="yes">
    <Overload retVal="" descr="Switch to zero-based program number and optionally use MSB and LSB values if they are greater than -1">
      <Param name="programNumber : integer" />
      <Param name="MSB : integer" />
      <Param name="LSB : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToRack</code></summary>

```xml
<KeyWord name="SwitchToRack" func="yes">
    <Overload retVal="" descr="Switch to another rackspace by number and potentially to a specific newPreset in that rackspace">
      <Param name="newRackspaceNumber : integer" />
      <Param name="newPreset : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToRackspace</code></summary>

```xml
<KeyWord name="SwitchToRackspace" func="yes">
    <Overload retVal="" descr="Switch to another rackspace by number and potentially to a specific variation in that rackspace">
      <Param name="newRackspaceNumber : integer" />
      <Param name="newVariationNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToRackspaceAndVariationByNames</code></summary>

```xml
<KeyWord name="SwitchToRackspaceAndVariationByNames" func="yes">
    <Overload retVal="" descr="Switch to another rackspace by name and potentially to a specific variation by name in that rackspace">
      <Param name="rackspaceName : String" />
      <Param name="variationName : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToRackspaceByName</code></summary>

```xml
<KeyWord name="SwitchToRackspaceByName" func="yes">
    <Overload retVal="" descr="Switch to another rackspace by name and potentially to a specific variation in that rackspace">
      <Param name="rackspaceName : String" />
      <Param name="newVariationNumber : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToSetlistByIndex</code></summary>

```xml
<KeyWord name="SwitchToSetlistByIndex" func="yes">
    <Overload retVal="" descr="Switch to the setlist associated with this index">
      <Param name="index : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToSetlistByName</code></summary>

```xml
<KeyWord name="SwitchToSetlistByName" func="yes">
    <Overload retVal="" descr="Switch to the named setlist">
      <Param name="name : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToSetlistView</code></summary>

```xml
<KeyWord name="SwitchToSetlistView" func="yes">
    <Overload retVal="" descr="Show the song view" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToSongByIndex</code></summary>

```xml
<KeyWord name="SwitchToSongByIndex" func="yes">
    <Overload retVal="Boolean" descr="Switch to the specified song and part">
      <Param name="songIndex : integer" />
      <Param name="partIndex : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>SwitchToWiringView</code></summary>

```xml
<KeyWord name="SwitchToWiringView" func="yes">
    <Overload retVal="" descr="Switch to the plugin block wiring view" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>TakeSongPartSnapshot</code></summary>

```xml
<KeyWord name="TakeSongPartSnapshot" func="yes">
    <Overload retVal="" descr="Take a snapshot when in setlist mode - fails silently if not in setlist mode" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Tan</code></summary>

```xml
<KeyWord name="Tan" func="yes">
    <Overload retVal="double" descr="Returns the tan of x">
      <Param name="x : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Tap</code></summary>

```xml
<KeyWord name="Tap" func="yes">
    <Overload retVal="" descr="Simulates tap tempo command" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>TestSomething</code></summary>

```xml
<KeyWord name="TestSomething" func="yes">
    <Overload retVal="String" descr="Internal use only">
      <Param name="i : integer" />
      <Param name="d : double" />
      <Param name="s : string" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ThresholdDetector_Detect</code></summary>

```xml
<KeyWord name="ThresholdDetector_Detect" func="yes">
    <Overload retVal="Boolean" descr="Return true if we crossed over">
      <Param name="td : ThresholdDetector" />
      <Param name="newValue : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ThresholdDetector_Setup</code></summary>

```xml
<KeyWord name="ThresholdDetector_Setup" func="yes">
    <Overload retVal="" descr="Define the conditions to detect an edge">
      <Param name="td : ThresholdDetector" />
      <Param name="crossOver : double" />
      <Param name="initialValue : double" />
      <Param name="upDirection : boolean" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>TimeNow</code></summary>

```xml
<KeyWord name="TimeNow" func="yes">
    <Overload retVal="integer" descr="Gets the current time in milliseconds - deprecated" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>TimeSinceStartup</code></summary>

```xml
<KeyWord name="TimeSinceStartup" func="yes">
    <Overload retVal="double" descr="Gets the time since computer was started in milliseconds" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>TimeStringToDouble</code></summary>

```xml
<KeyWord name="TimeStringToDouble" func="yes">
    <Overload retVal="Double" descr="Converts a PROPERLY formatted time string hh:mm::ss::ms to seconds.milliseconds - bogus input will produce bogus output">
      <Param name="timeString : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ToLowercase</code></summary>

```xml
<KeyWord name="ToLowercase" func="yes">
    <Overload retVal="double" descr="returns double value of string">
      <Param name="s : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ToUppercase</code></summary>

```xml
<KeyWord name="ToUppercase" func="yes">
    <Overload retVal="double" descr="returns double value of string">
      <Param name="s : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>ToggleTunerVisible</code></summary>

```xml
<KeyWord name="ToggleTunerVisible" func="yes">
    <Overload retVal="" descr="Switch in or out of tuner view" />
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>Transpose</code></summary>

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
  <summary>➕ <code>TriggerOneShotRamp</code></summary>

```xml
<KeyWord name="TriggerOneShotRamp" func="yes">
    <Overload retVal="" descr="Trigger a one shot ramp generator - experimental">
      <Param name="r : Ramp" />
      <Param name="lengthInMilliseconds : integer" />
      <Param name="coarseness : integer" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>TrimString</code></summary>

```xml
<KeyWord name="TrimString" func="yes">
    <Overload retVal="String" descr="Remove leading and trailing spaces from a string">
      <Param name="source : String" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>UpdateRackspaceBPM</code></summary>

```xml
<KeyWord name="UpdateRackspaceBPM" func="yes">
    <Overload retVal="" descr="Update the rackspace with this BPM value - does not mark gigfile dirty">
      <Param name="bpm : double" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>WithCCNumber</code></summary>

```xml
<KeyWord name="WithCCNumber" func="yes">
    <Overload retVal="ControlChangeMessage" descr="Changes the CC number of a ControlChangeMessage MIDI event">
      <Param name="m : ControlChangeMessage" />
      <Param name="number : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>WithCCValue</code></summary>

```xml
<KeyWord name="WithCCValue" func="yes">
    <Overload retVal="ControlChangeMessage" descr="Changes the value of a CCMessage MIDI event">
      <Param name="m : ControlChangeMessage" />
      <Param name="v : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>WithChannel</code></summary>

```xml
<KeyWord name="WithChannel" func="yes">
    <Overload retVal="MidiMessage" descr="Changes the channel number of any MIDI event.">
      <Param name="m : MidiMessage" />
      <Param name="channel : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>WithNoteNumber</code></summary>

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
  <summary>➕ <code>WithNoteNumberAndVelocity</code></summary>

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
  <summary>➕ <code>WithProgramChangeNumber</code></summary>

```xml
<KeyWord name="WithProgramChangeNumber" func="yes">
    <Overload retVal="ProgramChangeMessage" descr="Changes the program change value of a program change MIDI message.">
      <Param name="m : ProgramChangeMessage" />
      <Param name="newNumber : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>WithTranspose</code></summary>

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
  <summary>➕ <code>WithVelocity</code></summary>

```xml
<KeyWord name="WithVelocity" func="yes">
    <Overload retVal="NoteMessage" descr="Changes the velocity value of a NoteMessage MIDI event. Setting to 0 will make the message be a NoteOff">
      <Param name="m : NoteMessage" />
      <Param name="v : int" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>iMax</code></summary>

```xml
<KeyWord name="iMax" func="yes">
    <Overload retVal="integer" descr="Returns the index of the largest value of an array">
      <Param name="a : array" />
    </Overload>
  </KeyWord>
```
</details>

<details>
  <summary>➕ <code>iMin</code></summary>

```xml
<KeyWord name="iMin" func="yes">
    <Overload retVal="integer" descr="Returns the index of the smallest value of an array">
      <Param name="a : array" />
    </Overload>
  </KeyWord>
```
</details>

