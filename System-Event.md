
GIGScript allows you to intercept global states of the application

` PlayheadStateChanged `
` GigLoaded `
` GlobalTransposeChanged `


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


Event | Type of Message | GiG | Global | Current | Scriptlet | Song
-- | -- | -- | -- | -- | -- | --
GigLoaded | SystemEvent | Y | N | N | N | Y
PlayheadStateChanged | SystemEvent | Y | Y | Y | X | Y 
GlobalTransposeChanged | SystemEvent | Y | Y | Y | X | Y



</div>

<!--EndFragment-->
</body>

</html>


>💡 **Tip:**  

>If placed in the GIG File / Global /Rackspace context, events respond in all contexts
>💡 **Song**
>In the context Scriptlet `PlayheadStateChanged`  `GlobalTransposeChanged` are allowed but do not respond to events


```
/******************************************************
//
// GIG Script /Rackspace 
// 
******************************************************/

Initialization
	// Write iN Log Window Vtrl+shift+4
	Print("GIG script ")
	Notify("I'm a message!")
	
End

// Indicates that all rackspaces and songs have been loaded
On SystemEvent matching Gigloaded
	Print (" Gig is loaded..")
	Notify("Gig is loaded..")
End


// Indicate that the playhead has been started (1.0) or stopped (0.0)
On SystemEvent(newValue : double) matching PlayheadStateChanged 
	var x: integer
	Print("Playhead value ->" + newValue)
	x= Ceiling(newValue)
	Notify("Playhead value ->" + x)
	
End


//Indicate that the global transpose changed
On SystemEvent(newValue : integer) matching GlobalTransposeChanged
	Print ("Transpose ->" + newValue) 
	Notify("Transpose value ->" + newValue)
End


```

![SystemEvent](https://github.com/user-attachments/assets/4f6bba34-8ce3-45f4-848d-5e282969ec48)

