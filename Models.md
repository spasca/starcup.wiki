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

### Campi della tabella Persona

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

## Giocatore, Allenatore, Referente, Arbitro, Utente

Tutti questi nel titolo sono modelli che non rispecchiano una sola entità, ma sono VISTE, che estendono la tabella Persona con altri dati da RuoloInSquadra, Arbitro o Utente.

# Arbitro

CREATE TABLE IF NOT EXISTS `starcup2018`.`Arbitro` (
  `IdArbitro` INT NOT NULL AUTO_INCREMENT,
  `CodPersona` INT NOT NULL,
  PRIMARY KEY (`IdArbitro`),
  INDEX `CodPersona_idx` (`CodPersona` ASC),
  CONSTRAINT `CodPersona`
    FOREIGN KEY (`CodPersona`)
    REFERENCES `mydb`.`Persona` (`IdPersona`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE)
ENGINE = InnoDB;

# Campo

CREATE TABLE IF NOT EXISTS `starcup2018`.`Campo` (
  `IdCampo` INT NOT NULL AUTO_INCREMENT,
  `Denominazione` VARCHAR(45) NULL,
  `Foto` VARCHAR(45) NULL,
  `GPSLat` DECIMAL(10,0) NULL,
  `GPSLon` DECIMAL(10,0) NULL,
  PRIMARY KEY (`IdCampo`))
ENGINE = InnoDB;


# Gruppo

Definisce il gruppo parrocchiale di appartenenza di una squadra o di un utente.

Ci sarà un'istanza per ogni unità pastorale e per ogni Oratorio o realtà presente.

CREATE TABLE IF NOT EXISTS `mydb`.`Gruppo` (
  `IdGruppo` INT NOT NULL AUTO_INCREMENT,
  `Denominazione` VARCHAR(45) NULL,
  `UP` INT NULL COMMENT 'è l'unità pastorale del gruppo',
  `ZP` INT NULL COMMENT 'è la zona pastorale del gruppo',
  PRIMARY KEY (`IdGruppo`))
ENGINE = InnoDB;

# Utente

E' l'utente che fa il login al sistema, per inserire e modificare squadre.



CREATE TABLE IF NOT EXISTS `mydb`.`Utente` (
  `IdUtente` INT NOT NULL AUTO_INCREMENT,
  `CodPersona` INT NOT NULL,
  `Ruolo` VARCHAR(45) NULL,
  `NomeUtente` VARCHAR(45) NOT NULL,
  `Password` VARCHAR(45) NULL,
  `CodGruppo` INT NULL,
  `Amministratore` TINYINT NOT NULL DEFAULT 0 COMMENT 'se è vero l'utente è amministratore',
  `Approvato` TINYINT NOT NULL DEFAULT 0 COMMENT 'se è vero, l'utente è approvato e può usare il sistema',
  PRIMARY KEY (`IdUtente`),
  INDEX `CodPersona_idx` (`CodPersona` ASC),
  INDEX `CodGruppo_idx` (`CodGruppo` ASC),
  CONSTRAINT `CodPersona`
    FOREIGN KEY (`CodPersona`)
    REFERENCES `mydb`.`Persona` (`IdPersona`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE,
  CONSTRAINT `CodGruppo`
    FOREIGN KEY (`CodGruppo`)
    REFERENCES `mydb`.`Gruppo` (`IdGruppo`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE)
ENGINE = InnoDB;

# Torneo 

CREATE TABLE IF NOT EXISTS `mydb`.`Torneo` (
  `IdTorneo` INT NOT NULL AUTO_INCREMENT,
  `NomeTorneo` VARCHAR(45) NOT NULL,
  `Tipologia` CHAR(1) NULL COMMENT 'E\' il sesso: meglio \'F\' o \'M\' o \'Femminile\' , \'Maschile\'',
  `Fase` VARCHAR(45) NULL COMMENT ''Da definire bene con il tipo di torneo qua-> qualificazione o gir -> firone,
  `Stemma` VARCHAR(45) NULL COMMENT 'URL dell\'immagine',
  `ColoreRGB` VARCHAR(7) NULL COMMENT 'il codice rgb del colore del torneo'
  PRIMARY KEY (`IdTorneo`))
ENGINE = InnoDB;


# Squadra


CREATE TABLE IF NOT EXISTS `mydb`.`Squadra` (
  `IdSquadra` INT NOT NULL AUTO_INCREMENT,
  `NomeSquadra` VARCHAR(50) NOT NULL,
  `Tipologia` CHAR(1) NULL COMMENT 'Femminile o Maschile',
  `CodGruppo` INT NULL,
  `CodUtente` INT NULL,
  `Stemma` VARCHAR(50) NULL,
  `CodiceSquadra` VARCHAR(10) NULL,
  PRIMARY KEY (`IdSquadra`),
  INDEX `CodGruppo_idx` (`CodGruppo` ASC),
  INDEX `CodUtente_idx` (`CodUtente` ASC),
  CONSTRAINT `CodGruppo`
    FOREIGN KEY (`CodGruppo`)
    REFERENCES `mydb`.`Gruppo` (`IdGruppo`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE,
  CONSTRAINT `CodUtente`
    FOREIGN KEY (`CodUtente`)
    REFERENCES `mydb`.`Utente` (`IdUtente`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE)
ENGINE = InnoDB;


# Pagamento

Un singolo pagamento eseguito da un utente per una squadra, per un certo importo in una certa data.

Un pagamento può coprire anche solo parzialmente la quota richiesta.


CREATE TABLE IF NOT EXISTS `mydb`.`Pagamento` (
  `IdPagamento` INT NOT NULL AUTO_INCREMENT,
  `CodSquadra` INT NOT NULL,
  `Importo` DECIMAL(10,2) NOT NULL,
  `DataPagamento` DATE NOT NULL,
  `NomePagante` VARCHAR(60) NULL,
  PRIMARY KEY (`IdPagamento`),
  INDEX `CodSquadra_idx` (`CodSquadra` ASC),
  CONSTRAINT `CodSquadra`
    FOREIGN KEY (`CodSquadra`)
    REFERENCES `mydb`.`Squadra` (`IdSquadra`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE)
ENGINE = InnoDB;


# Partita

Contiene tutte le informazioni di una partita. Stato è lo stato della partita  cal: calendarizzata, inc: in corso, fin: finita.

CREATE TABLE IF NOT EXISTS `mydb`.`Partita` (
  `IdPartita` INT NOT NULL AUTO_INCREMENT,
  `CodCampo` INT NULL,
  `CodArbitro` INT NULL,
  `CodSquadra1` INT NULL,
  `CodSquadra2` INT NULL,
  `Stato` VARCHAR(10) NOT NULL DEFAULT 'cal',
  `Note` VARCHAR(50) NULL,
  `Commento` VARCHAR(50) NULL,
  `CodTorneo` INT NULL,
  `Posizione` CHAR(1) NULL,
  `DataPartita` DATE NULL,
  `OraPartita` TIME NULL,
  `BonusMalus1` INT NULL DEFAULT 0,
  `BonusMalus2` INT NULL DEFAULT 0,
  `Nascosta` TINYINT NULL DEFAULT 0,
  PRIMARY KEY (`IdPartita`),
  INDEX `CodCampo_idx` (`CodCampo` ASC),
  INDEX `CodArbitro_idx` (`CodArbitro` ASC),
  INDEX `CodSquadra1_idx` (`CodSquadra1` ASC),
  INDEX `CodSquadra2_idx` (`CodSquadra2` ASC),
  INDEX `CodTorneo_idx` (`CodTorneo` ASC),
  CONSTRAINT `CodCampo`
    FOREIGN KEY (`CodCampo`)
    REFERENCES `mydb`.`Campo` (`IdCampo`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE,
  CONSTRAINT `CodArbitro`
    FOREIGN KEY (`CodArbitro`)
    REFERENCES `mydb`.`Arbitro` (`IdArbitro`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE,
  CONSTRAINT `CodSquadra1`
    FOREIGN KEY (`CodSquadra1`)
    REFERENCES `mydb`.`Squadra` (`IdSquadra`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE,
  CONSTRAINT `CodSquadra2`
    FOREIGN KEY (`CodSquadra2`)
    REFERENCES `mydb`.`Squadra` (`IdSquadra`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE,
  CONSTRAINT `CodTorneo`
    FOREIGN KEY (`CodTorneo`)
    REFERENCES `mydb`.`Torneo` (`IdTorneo`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE)
ENGINE = InnoDB;

# Posizione

Rappresenta la posizione di una squadra all'interno di un torneo.
Sarà il codice del girone A,B,C,D .... per i tornei a girone e 1,2,3,4.... per le posizioni
nei tornei finali a qualificazione.

CREATE TABLE IF NOT EXISTS `mydb`.`Posizione` (
  `IdPosizione` INT NOT NULL AUTO_INCREMENT,
  `CodTorneo` INT NOT NULL,
  `CodSquadra` INT NOT NULL,
  `GironePosizione` CHAR(1) NULL,
  PRIMARY KEY (`IdPosizione`),
  INDEX `CodTorneo_idx` (`CodTorneo` ASC),
  INDEX `CodSquadra_idx` (`CodSquadra` ASC),
  CONSTRAINT `CodTorneo`
    FOREIGN KEY (`CodTorneo`)
    REFERENCES `mydb`.`Torneo` (`IdTorneo`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE,
  CONSTRAINT `CodSquadra`
    FOREIGN KEY (`CodSquadra`)
    REFERENCES `mydb`.`Squadra` (`IdSquadra`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE)
ENGINE = InnoDB;


## Modello Girone

Questo model non esiste nel db, ma serve per lo scambio dei dati

Girone:
* Torneo `torneo`: il torneo a cui fa riferimento il girone
* char `girone`: il totale del punteggio per quel girone in quel torneo


# Ruolo

I possibili ruoli di una persona: Allenatore, Giocatore, Referente

CREATE TABLE IF NOT EXISTS `mydb`.`Ruolo` (
  `IdRuolo` INT NOT NULL AUTO_INCREMENT,
  `Descrizione` VARCHAR(45) NULL,
  PRIMARY KEY (`IdRuolo`))
ENGINE = InnoDB;


# RuoloInSquadra

Le persone con i loro ruoli effettivi

CREATE TABLE IF NOT EXISTS `mydb`.`RuoloInSquadra` (
  `IdRuoloInSquadra` INT NOT NULL AUTO_INCREMENT,
  `CodPersona` INT NOT NULL,
  `CodSquadra` INT NULL,
  `CodRuolo` INT NOT NULL,
  PRIMARY KEY (`IdRuoloInSquadra`),
  INDEX `CodPersona_idx` (`CodPersona` ASC),
  INDEX `CodSquadra_idx` (`CodSquadra` ASC),
  INDEX `CodRuolo_idx` (`CodRuolo` ASC),
  CONSTRAINT `CodPersona`
    FOREIGN KEY (`CodPersona`)
    REFERENCES `mydb`.`Persona` (`IdPersona`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE,
  CONSTRAINT `CodSquadra`
    FOREIGN KEY (`CodSquadra`)
    REFERENCES `mydb`.`Squadra` (`IdSquadra`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE,
  CONSTRAINT `CodRuolo`
    FOREIGN KEY (`CodRuolo`)
    REFERENCES `mydb`.`Ruolo` (`IdRuolo`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE)
ENGINE = InnoDB;

# Goal

CREATE TABLE IF NOT EXISTS `mydb`.`Goal` (
  `IdGoal` INT NOT NULL AUTO_INCREMENT,
  `CodPartita` INT NULL,
  `CodGiocatore` INT NOT NULL,
  `Minuto` INT NULL,
  `Rigore` TINYINT NULL DEFAULT 0,
  `Autogoal` TINYINT NULL DEFAULT 0,
  `Note` VARCHAR(50) NULL,
  PRIMARY KEY (`IdGoal`),
  INDEX `CodPartita_idx` (`CodPartita` ASC),
  INDEX `CodGiocatore_idx` (`CodGiocatore` ASC),
  CONSTRAINT `CodPartita`
    FOREIGN KEY (`CodPartita`)
    REFERENCES `mydb`.`Partita` (`IdPartita`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE,
  CONSTRAINT `CodGiocatore`
    FOREIGN KEY (`CodGiocatore`)
    REFERENCES `mydb`.`RuoloInSquadra` (`IdRuoloInSquadra`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE)
ENGINE = InnoDB;


## Modello Punteggio e Classifica

Per visualizzare le classifiche e il singolo punteggio di una certa squadra in un girone del torneo,

### Modello Punteggio:
* Squadra `squadra`: la squadra a cui fa riferimento il punteggio
* int `totalePunti`: il totale del punteggio per quel girone in quel torneo
* int `partiteGiocate`: il totale delle partite giocate per quel girone in quel torneo
* int `differenzaReti`: il totale delle partite giocate per quel girone in quel torneo
* int `goalFatti`: il totale delle partite giocate per quel girone in quel torneo
* int `goalSubiti`: il totale delle partite giocate per quel girone in quel torneo

### Modello Classifica

Raccoglie la classifica di un certo girone di un certo torneo
* Torneo `torneo`: il torneo di riferimento del punteggio
* char `girone`: il girone di riferimento del punteggio
* List<Punteggio>: i punteggi di tutte le squadre nel girone (anche quelle a 0 partite fatte)








