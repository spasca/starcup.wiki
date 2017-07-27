Entità del database, Risorsa per WEBAPi, Classe Java/PHP


# PUT /tornei
    INSERT INTO Torneo (NomeTorneo, Tipologia, Fase, Stemma, Colore) VALUES (?, ?, ?, ?, ?)
	
# DELETE /tornei/{id-torneo}
    DELETE FROM Torneo WHERE IdTorneo = " . $idtorneo

Forse non servono, basta una semplice GET di tutto!
# Accesso a singole risorse .. serve??

## GET /tornei/{id-torneo}/fase
    SELECT Fase FROM Torneo WHERE IdTorneo = $idtorneo
Era get_tournament_phase
			
## GET /tornei/{id-torneo}/stemma
    SELECT Stemma FROM Torneo WHERE IdTorneo = $idtorneo
Era get_tournament_flag
			
## GET /tornei/{id-torneo}/colore
    SELECT Colore FROM Torneo WHERE IdTorneo = $idtorneo
Era get_tournament_color

# GET /tornei/{id-torneo}/squadre ?ordina=girone|dataora|campo|...
Restituisce le squadre già assegnate a quel torneo oppure meglio metterla come:	
GET /squadre?in-tournament=1    
==> uno dei due è CANONICO e uso Content-Location o return 303 
Era teams_in_tournament

    SELECT Squadra.IdSquadra, Squadra.Tipologia, Squadra.CodiceSquadra, Squadra.NomeSquadra, Squadra.Stemma  // MANCA IN QUELE GIRONE STANNO
			FROM Squadra LEFT JOIN Posizione 
					ON 	Squadra.IdSquadra = Posizione.CodSquadra
			WHERE Posizione.CodTorneo = ' . $idtorneo . '
			ORDER BY Squadra.Tipologia, Squadra.CodiceSquadra;
			
		OPPURE NE HO TROVATA UN'ALTRA ... QUAL'E PIU EFFICIENTE??

			SELECT DISTINCT Squadra.*, Gruppo.UP, Gruppo.ZP, Gruppo.Denominazione 
			FROM Squadra, Gruppo, Posizione, Torneo
			WHERE Squadra.CodGruppo = Gruppo.IdGruppo 
			AND  Squadra.IdSquadra = Posizione.CodSquadra
			AND Posizione.CodTorneo = " . $tournament_id . "
			ORDER BY Squadra.Tipologia, Squadra.CodiceSquadra		
			
# GET /tornei/{id-torneo}/squadre-disponibili
Return an array with the teams that can be assigned to a tournament of a certain sex and aren't already in a tournament of that phase
Era available_teams_for_tournament
    SELECT Squadra.IdSquadra, Squadra.Tipologia, Squadra.CodiceSquadra, Squadra.NomeSquadra, Squadra.Stemma 
			FROM Squadra
			WHERE Squadra.Tipologia = "' . get_tournament_sex($idtorneo) . '"
			AND Squadra.IdSquadra NOT IN (
				
				SELECT Squadra.IdSquadra
				FROM Squadra, Posizione, Torneo
				WHERE Squadra.IdSquadra = Posizione.CodSquadra
				AND Posizione.CodTorneo = Torneo.IdTorneo
				AND Torneo.Fase = "' . get_tournament_phase($idtorneo) . '"
				
				)  
			ORDER BY Squadra.CodiceSquadra ASC
	
# GET /tornei/{id-torneo}/gironi/{id-girone}/squadre
Restituisce tutte le squadre inserite nel girone di quel torneo

			SELECT DISTINCT Squadra.*, Gruppo.UP, Gruppo.ZP, Gruppo.Denominazione 
				FROM Squadra, Gruppo, Posizione, Torneo
				WHERE Squadra.CodGruppo = Gruppo.IdGruppo 
				AND  Squadra.IdSquadra = Posizione.CodSquadra
				AND Posizione.CodTorneo = ' . $tournament_id . '
				AND Posizione.Girone = "' . $girone . '"
				ORDER BY Squadra.Tipologia, Squadra.CodiceSquadra
					
	
	
	
# GET /tornei/{id-torneo}/gironi/{id-girone}/classifica
Restistuisce un array di [team-id, team-name, team-flag, "TotalePunti" => "Pt", "Giocate" => "PG", "DifferenzaReti" => "DR", "GoalFatti" => "GF", "GoalSubiti" => "GS"]
Era starcup_get_tournament_girone_rankings
		
    SELECT SquadraClass, NomeSquadra, Stemma, TPs as TotalePunti, Gs as Giocate, (GFs - GSs) as DifferenzaReti, GFs As GoalFatti, GSs as GoalSubiti FROM ( SELECT SquadraClass, NomeSquadra, Stemma, SUM(TotalPunti) as TPs, SUM(Giocate) as Gs, SUM(GF) as GFs, SUM(GS) as GSs FROM ( SELECT Posizione.CodSquadra as SquadraClass, NomeSquadra, Stemma, SUM( CASE WHEN Goal1 > Goal2 THEN IF(Stato = "fin", (3 + BonusMalus1),0) WHEN Goal1 < Goal2 THEN IF(Stato = "fin", (0 + BonusMalus1),0) ELSE IF(Stato = "fin", (1 + BonusMalus1), 0) END) as TotalPunti, COUNT(IF(Stato = "fin", IdPartita, NULL)) as Giocate, SUM(IF(Stato = "fin", Goal1,0)) as GF, SUM(IF(Stato = "fin", Goal2,0)) as GS FROM Squadra INNER JOIN Posizione ON Squadra.IdSquadra = Posizione.CodSquadra LEFT JOIN Partita ON Partita.CodSquadra1 = Squadra.IdSquadra AND Partita.CodTorneo = ' . $idtorneo . ' AND Partita.Posizione = "' . $girone . '" WHERE Posizione.CodTorneo = ' . $idtorneo . ' AND Posizione.Girone = "' . $girone . '" AND (Partita.CodTorneo = ' . $idtorneo . ' OR Partita.CodTorneo IS NULL) AND (Partita.Posizione = "' . $girone . '" OR Partita.Posizione IS NULL) GROUP BY Posizione.CodSquadra, NomeSquadra, Stemma
    UNION ALL
    SELECT Posizione.CodSquadra as SquadraClass, NomeSquadra, Stemma, SUM( CASE WHEN Goal2 > Goal1 THEN IF(Stato = "fin", (3 + BonusMalus2),0) WHEN Goal2 < Goal1 THEN IF(Stato = "fin", (0 + BonusMalus2),0) ELSE IF(Stato = "fin", (1 + BonusMalus2),0) END) as TotalPunti, COUNT(IF(Stato = "fin", IdPartita,NULL)) as Giocate, SUM(IF(Stato = "fin", Goal2,0)) as GF, SUM(IF(Stato = "fin", Goal1,0)) as GS FROM Squadra INNER JOIN Posizione ON Squadra.IdSquadra = Posizione.CodSquadra LEFT JOIN Partita ON Partita.CodSquadra2 = Squadra.IdSquadra AND Partita.CodTorneo = ' . $idtorneo . ' AND Partita.Posizione = "' . $girone . '" WHERE Posizione.CodTorneo = ' . $idtorneo . ' AND Posizione.Girone = "' . $girone . '" AND (Partita.CodTorneo = ' . $idtorneo . ' OR Partita.CodTorneo IS NULL) AND (Partita.Posizione = "' . $girone . '" OR Partita.Posizione IS NULL) GROUP BY Posizione.CodSquadra, NomeSquadra, Stemma ) x 

    GROUP BY SquadraClass, NomeSquadra, Stemma ) y

    ORDER BY TPs DESC, DifferenzaReti DESC, GFs DESC, GSs ASC'
	
# GET /tornei/{id-torneo}/partite
	?ordina=dataora|data|campo|girone|...
	?campo=...
	?girone=...
	?dataora=...
Restituisce le partite in ordine  (ATTENZIONE ALLA RAPPRESENTAZIONE!! Uso hyperlinks per i dati delle squadre, con necessarie successive chiamate o inserisco i dati direttamente qui, forse meglio)
		SELECT IdPartita, DataPartita, OraPartita, Partita.CodCampo, Partita.CodTorneo, Partita.Posizione, CodSquadra1, Squadra.NomeSquadra NomeSquadra1, CodSquadra2, B.NomeSquadra, Partita.Goal1, Partita.Goal2, Partita.BonusMalus1, Partita.BonusMalus2, Partita.Stato
			FROM `Partita` JOIN Squadra
			  ON Partita.CodSquadra1 = Squadra.IdSquadra
			JOIN Squadra B 
			  ON Partita.CodSquadra2 = B.IdSquadra
			WHERE Partita.CodTorneo = ' . $idtorneo . '
			ORDER BY Partita.Posizione, Partita.DataPartita, Partita.OraPartita, Partita.CodCampo;
	
# GET /tornei/{id-torneo}/squadre/{id-squadra}/girone
		URI un po' contorto, ma risponde alla domanda: una certa squadra in che girone sta in quel torneo?
		Era html_functions::get_girone_from_team_tournament
			SELECT Girone
				FROM Squadra, Posizione 
				WHERE Squadra.IdSquadra = Posizione.CodSquadra
				AND Posizione.CodTorneo = ' . $id_torneo . '
				AND CodSquadra = ' . $id_squadra . ' 
				LIMIT 1
	
	
# PUT /tornei/{id-torneo}/gironi/{cod-girone}/nascondi-partite
Mette come invisibili le partite di un certo girone 
		UPDATE Partita
			SET Nascosta = 1
			WHERE CodTorneo = " . $idtorneo . "
			AND Posizione = \"" . $girone . "\";
	
# PUT /tornei/{id-torneo}/gironi/{cod-girone}/scopri-partite
Mette come visibili le partite di un certo girone 

		UPDATE Partita
			SET Nascosta = 0
			WHERE CodTorneo = " . $idtorneo . "
			AND Posizione = \"" . $girone . "\"; 
	
# PUT /tornei/{id-torneo}
		UPDATE Torneo
			SET NomeTorneo='" . $nometorneo . "', Tipologia='" . $tipologia . "', Fase='" . $fase . "', Stemma='" . $stemma . "',
			  Colore='" . $colore . "' 
			WHERE IdTorneo=" . $idtorneo . "; 
	
# GET /tornei/{id-torneo}/gironi
	
		SELECT DISTINCT Girone
			FROM Posizione
			WHERE Girone IS NOT NULL
			AND CodTorneo = ' . $idtorneo . '
			ORDER BY Girone
	
	
************************************************
*** QUI SI SPOSTA TUTTA LA GESTIONE DI PARTITE *
************************************************
	GET /tornei/{id-torneo}/partite 
	