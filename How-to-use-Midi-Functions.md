Abbiamo visto che in GPScript , abbiamo delle funzioni specifiche che trattano i messaggi di tipo NOTE e MIDI
In realtà MIDI message contiene tutte le informazioni , quindi può essere utilizzato anche per leggere/scrivere note

Vediamo più in dettagli i tipi di messaggi MIDI che possono essere elaborati   
PROGRAM CHANGE (PC)   
CONTROL CHANGE (CC)  
PITCHBEND         
POLYPRESSURE  (AT)  
CHANNELL PRESSURE  


# Program Change
Il messaggio program change viene utilizzato in GIG ed associato automaticamente per cambiare la selezione dei Rackspace e delle Song nella SetList
Con impostazioni di default in messaggi PC vengono indicizzati con offset non zero, questo significa che se riceviamo un messaggio PC con valore zero si attiva il primo rackspace o Song presente nella lista 

PC 0     Rackspace 1    Song 1
PC 1     Rackspace 2    Song 2




