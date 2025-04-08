In questo esempio vedremo come impostare un trasporto premendo una nota da una tastiera esterna
Useremo alcuni widget per mostrare le note ed impostare il trasporto. Anche se non abbiamo ancora parlato delle  
funzioni relative a questi oggetti sono disponibili metodi per intercettare il cambio di valore , e modificare alcune proprietà  

Lo script verrà inserito a livello di rackspace locale 
In questo esempio usiamo una tastiera simulata con TouchOSC che invierà la nota con messaggio midi tramite  TouchOSC Bridge che 
rappresenta il nostro device collegato al  RigManager

In un pannello del workspace posizioniamo dei widget che mostreranno la nota ricevuta
Con il pulsante SET attiviamo la funzione transponse. Quando suoneremo una delle note sulla tastiera calcoleremo l'intervallo e 
applicheremo il trasporto per il rackspace corrente



![image](https://github.com/user-attachments/assets/08a44688-72cd-4b0c-ad3e-7e7534c9a8b4)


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


Widget | Handle | Description
-- | -- | --
TextLabel |   | Caption NOTE
TextLabel | wNote | Display name of the played  note
TextLabel |   | Caption VELOCITY
TextLabel | wVel | Display Velocity of the played  note
TextLabel |   | Caption RELEASE   Velocity
TextLabel | wRel | Release velocity of the played  note
TextLabel |   | Caption SET
Buitton | wbtnTrs | When the button is   ON, the first note played is used to calculate the transpose interval.       When the button is   OFF, the transpose is erased.
TextLabel |   | Caption   ACTIVE  ( Light mean the transpose is   active )
TextLabel | wLabTr | Display name of the transposed note
TextLabel | wLabTrNum | Display value of the transposed range



</div>

<!--EndFragment-->
</body>

</html>

 



 