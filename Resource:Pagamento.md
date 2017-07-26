Ha senso fare una risorsa a parte?
Forse meglio mantenerla solo nella squadra

## POST /squadre/{id-squadra}/pagamenti

    INSERT INTO Pagamento (CodSquadra, Importo, DataPagamento, NomePagante)
    VALUES ('" . $id_squadra . "', '" . $importo . "', '" . $datapagamento. "', '" . $nomepagante . "')

## GET /squadre/{id-squadra}/pagamenti
