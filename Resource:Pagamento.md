Ha senso fare una risorsa a parte?

Forse meglio mantenerla solo nella squadra

Attributi:

- `IdPagamento` int(11) NOT NULL,
-  `CodSquadra` int(11) NOT NULL,
-  `Importo` decimal(10,0) NOT NULL,
-  `DataPagamento` date NOT NULL,
-  `NomePagante` text NOT NULL


# Database

CREATE TABLE `pagamento` (
  `IdPagamento` int(11) NOT NULL,
  `CodSquadra` int(11) NOT NULL,
  `Importo` decimal(10,0) NOT NULL,
  `DataPagamento` date NOT NULL,
  `NomePagante` text NOT NULL
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

## Modifiche proposte 
1. L'engine andrà cambiato in INNODB che gestisce l'integrità con chiavi esterne
2. Modifica proposta: `CodSquadra` int(11) NOT NULL ==> diventa `CodSquadra` int(11) NOT NULL REFERENCES Squadra(IdSquadra) ON DELETE RESTRICT ON UPDATE CASCADE


# Web API methods

Metodi proposti, vista l'esperienza dell'anno scorso

-  `POST /squadre/{id-squadra}/pagamenti `

   Inserisce un nuovo pagamento per una certa squadra.

   Query usata: `INSERT INTO Pagamento (CodSquadra, Importo, DataPagamento, NomePagante)
			VALUES ('" . $id_squadra . "', '" . $importo . "', '" . $datapagamento. "', '" . $nomepagante . `

- `GET /squadre/{id-squadra}/pagamenti`

   Dovrebbe restituire i pagamenti, magari in forma di ricevuta PDF oppure elenco JSON di pagamenti?!?!

- Prevedere anche di generare report sui pagamenti per utente, squadra e gruppo parrocchiale

  GET /pagamenti?utente={id-utente}

  GET /pagamenti?squadra={id-squadra}

  GET /pagamenti?gruppo={id-gruppo}