Entità che comprende:
- `IdAllenatore`: progressivo dell'allenatore
- `Nome`
- `Cognome`
- `Sesso`: ad oggi è solo testo, ma dovrebbe essere `ENUM('maschile', 'femminile')
- `LuogoNascita`: semplice testo
- `DataNascita`:
- `Email` text NOT NULL,
- `Telefono` text NOT NULL,
- `CodSquadra` int(11) NOT NULL REFERENCES squadra(IdSquadra) 
- `Foto` text,
- `Documento` text,
- `CodPatentino`: stringa alfanumerica che corrisponde al tesserino del corso Alleducatori

ATTENZIONE ![ATTENZIONE:](http://africawaterweek.com/5th/wp-content/uploads/2014/03/Signal_attention.png). 
La relazione con la tabella squadre è 1 a molti, ma sarebbe meglio molti a molti, considerando che se uno è allenatore di più squadre, allora fino ad oggi si creavano due istanze identiche con codice squadra diverso ... poco elegante!!!

Meglio definire tutte le persone in un'unica entità e fare la tabella di collegamento Allenatore che diventa assegnazione di ruoli?

# Database entity

Ad oggi è creato così:

> CREATE TABLE `allenatore` (
>   `IdAllenatore` int(11) NOT NULL,
>   `Nome` text NOT NULL,
>   `Cognome` text NOT NULL,
>   `Sesso` text NOT NULL,
>   `LuogoNascita` text NOT NULL,
>   `DataNascita` date DEFAULT NULL,
>   `Email` text NOT NULL,
>   `Telefono` text NOT NULL,
>   `CodSquadra` int(11) NOT NULL,
>   `Foto` text,
>   `Documento` text,
>   `CodPatentino` text
> ) ENGINE=MyISAM DEFAULT CHARSET=utf8;

## Modifiche proposte 
1. Sesso dovrà essere meglio di tipo ENUM('maschile', 'femminile')
2. L'engine andrà cambiato in INNODB che gestisce l'integrità con chiavi esterne
3. Modifica proposta: `CodSquadra` int(11) NOT NULL ==> diventa `CodSquadra` int(11) NOT NULL REFERENCES Squadra(IdSquadra) ON DELETE RESTRICT ON UPDATE CASCADE

