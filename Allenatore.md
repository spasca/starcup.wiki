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

# Web API methods

Metodi proposti, vista l'esperienza dell'anno scorso

-  `GET /squadre/{id-squadra}/allenatori `

   Restituisce tutti gli allenatori di quella squadra.

   Query usata: `SELECT * FROM Allenatore WHERE CodSquadra = $id_squadra`

-  `POST /squadre/{id-squadra}/allenatori `

   Aggiunge un allenatore a quella squadra. **Non prevediamo un inserimento generico?? Magari fornendo il codice squadra??
 ma sembrerebbe fuori dallo schema...**

-  `PUT /allenatori/{id-allenatore}/foto-tessera `

   Aggiunge o aggiorna la foto tessera dell'allenatore.	

   Query usata: `UPDATE Allenatore SET Foto = "' . $nome_file . '" WHERE IdAllenatore = ..`

-  `PUT /allenatori/{id-allenatore}/foto-documento `

   Aggiunge o aggiorna la foto del documento dell'allenatore.	

   Query usata: `UPDATE Allenatore SET Documento = "' . $nome_file . '" WHERE IdAllenatore =

-  `PUT /allenatori/{id-allenatore} `

   Modifica un allenatore già esistente		

   QUery usata: `UPDATE Allenatore SET CodPatentino='" . $codpatentino . "', Nome='" . $nome . "', Cognome='" . $cognome . "', Sesso='" . $sesso . "', LuogoNascita='" . $luogonascita . "',
			  DataNascita='" . $datanascita . "', Telefono='" . $telefono . "', Email='" . $email . "'
			WHERE IdAllenatore=" . $idallenatore . "; `
	
-  `DELETE	/allenatori/{id-allenatore}`

   Cancella un allenatore esistente.

    Query usata: `DELETE FROM Allenatore WHERE IdAllenatore = " . $idallenatore`
