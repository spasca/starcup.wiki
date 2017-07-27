Entità che definisce il campo di gioco Starcup.

Molto utile soprattutto per la visualizzazione delle partite divise per campo.

Attributi:
- `IdCampo` int(11) NOT NULL,
- `Denominazione` text NOT NULL,
- `Foto` text NOT NULL,
- `GPSLat` decimal(10,0) NOT NULL,
- `GPSLon` decimal(10,0) NOT NULL

Si, alcuni attributi sembrano superflui ... infatti non li ho usati!!!

I campi in realtà li abbiamo chiamati semplicemente 1, 2, ... 6. Ma avere la possibilità di dargli un nome non era male.

# Database 

CREATE TABLE `campo` (
  `IdCampo` int(11) NOT NULL,
  `Denominazione` text NOT NULL,
  `Foto` text NOT NULL,
  `GPSLat` decimal(10,0) NOT NULL,
  `GPSLon` decimal(10,0) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

# Web API methods

L'anno scorso non avevamo metodi specifici sui campi, perché erano statici dall'inizio.

Eventualmente si potrebbe prevedere:

-  `GET /campi `

   Restituisce tutti i campi di gioco.
