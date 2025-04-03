# Initialitation
Creiamo il primo script nel file GiG Script Ctrl+Shift+3
La funzione di sistema initialitaion  viene richiamata in fase di creazione dello script, può essere presente ma non è obbligatoria
All'interno di questa funzione possono essere svolte le operazioni che riteniamo debbano essere eseguite prima di elaborare il resto del programma 


>💡 **Tip:**  
> GPScript non prevede un ambiente di debug ma è possibile utilizzare  il terminale per poter eventualmente tenere traccia dell'elaborazione del programma 



```
/******************************************************
//
// GIG Script
// 
******************************************************/

Initialization
	// Write in Log Window Ctrl+shift+4
	Print("GIG script ")
	
End
```


![FirstScript](https://github.com/user-attachments/assets/ffee590e-8ca5-4e3d-a18b-0fad63120d48)


Un'altra funzione di sistema permette di potere scrivere un messaggio nel banner di GIG dove viene scritto il nome del Rackspace

```
/******************************************************
//
// GIG Script
// 
******************************************************/

Initialization
	// Write iN Log Window Vtrl+shift+4
	Print("GIG script ")
	Notify("I'm a message!")
	
End
```

![FirstScript2](https://github.com/user-attachments/assets/56e97f8a-f440-40e0-bd51-dc77ad5ad4c7)

Il messaggio inserito in notify non ha priorità , viene inserito in un buffer e scodato dopo un certo tempo. Da usare per messaggi non continui 