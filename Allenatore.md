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

DATABASE:

`    CREATE TABLE `allenatore` (`
   ``IdAllenatore` int(11) NOT NULL,`
   ``Nome` text NOT NULL,`
   ``Cognome` text NOT NULL,`
   ``Sesso` text NOT NULL,     ==>  dovrebbe essere `ENUM('maschile', 'femminile')`
   ``LuogoNascita` text NOT NULL,`
   ``DataNascita` date DEFAULT NULL,`
   ``Email` text NOT NULL,`
   ``Telefono` text NOT NULL,`
   ``CodSquadra` int(11) NOT NULL REFERENCES squadra(IdSquadra) `
   ``Foto` text,`
   ``Documento` text,`
   ``CodPatentino` text`
    `) ENGINE=INNODB DEFAULT CHARSET=utf8;`

==> va modificato a INNODB che gestisce le chiavi esterne

