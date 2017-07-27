Entità centrale per la memorizzazione dei giocatori, sempre legati ad una squadra. 

Anche in questo caso, si può ragionare sul mettere tutte le persone in una entità persone e poi dare loro i ruoli?

## Attributi
- `IdGiocatore` int(11) NOT NULL,
-  `Nome` text NOT NULL,
-  `Cognome` text NOT NULL,
-  `Sesso` text NOT NULL,
-  `LuogoNascita` text NOT NULL,
-  `DataNascita` date NOT NULL,
-  `Indirizzo` text NOT NULL,
-  `CodSquadra` int(11) NOT NULL,
-  `Email` text NOT NULL,
-  `Foto` text NOT NULL,
-  `Documento` text NOT NULL

# Database


CREATE TABLE `giocatore` (
  `IdGiocatore` int(11) NOT NULL,
  `Nome` text NOT NULL,
  `Cognome` text NOT NULL,
  `Sesso` text NOT NULL,
  `LuogoNascita` text NOT NULL,
  `DataNascita` date NOT NULL,
  `Indirizzo` text NOT NULL,
  `CodSquadra` int(11) NOT NULL,
  `Email` text NOT NULL,
  `Foto` text NOT NULL,
  `Documento` text NOT NULL
) ENGINE=MyISAM DEFAULT CHARSET=utf8;


## Modifiche proposte 
1. Sesso dovrà essere meglio di tipo ENUM('maschile', 'femminile')
2. L'engine andrà cambiato in INNODB che gestisce l'integrità con chiavi esterne
3. Modifica proposta: `CodSquadra` int(11) NOT NULL ==> diventa `CodSquadra` int(11) NOT NULL REFERENCES Squadra(IdSquadra) ON DELETE RESTRICT ON UPDATE CASCADE
