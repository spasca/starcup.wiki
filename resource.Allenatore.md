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
