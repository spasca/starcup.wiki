# Modello del Database


# Persona

Rappresenta l'anagrafica delle persone. 

I tipi di persone rappresentati nel database sono:
* Giocatori: definiti in RuoloInSquadra + Persona
* Allenatori: definiti in RuoloInSquadra + Persona
* Referenti: definiti in RuoloInSquadra + Persona
* Utenti: definiti in Utente + Persona
* Arbitri: definiti in Arbitro + Persona

Questa tabella contiene i dati anagrafici di tutte le persone del DB.

## Campi della tabella Persona

+ IdPersona: (integer NOT NULL AUTO_INCREMENT) chiave primaria autoincrementante
+ Nome: (varchar(45) not null) il nome della persona (anche più nomi)
+ Cognome: (varchar(45) not null) il nome della persona (anche più nomi)
+ Nome: (varchar(45) not null) il nome della persona (anche più nomi)
+ Sesso: (char(1) not null) il sesso della persona o 'm' o 'f'
+ LuogoNascita: (varchar(45)) 
+ DataNascita: (varchar(45)) 
+ Indirizzo: (varchar(45)) 
+ Email: (varchar(45)
+ Foto: (varchar(45)) è l'URL del file della foto sul FILE SERVER Starcup
+ Documento: (varchar(45)) è l'URL del file della foto del documento sul FILE SERVER Starcup
+ Telefono: (varchar(45))











