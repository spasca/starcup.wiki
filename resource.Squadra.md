# Web API methods

-  `GET /squadre/{id-squadra}/pagamenti`

   Restituisce tutti i pagamenti per quella squadra.

   Usa: Databean.Pagamento `public List<Pagamento> getSquadraPagamenti(int idsquadra) throws StarcupException`

-  `POST /squadre/{id-squadra}/pagamenti`

   Aggiunge un pagamento per quella squadra

    Usa: Databean.Pagamento `public Pagamento insertPagamento(Pagamento nuovoPagamento) throws StarcupException`

-  `PUT /squadre/{id-squadra}/pagamenti`

   Aggiorna un pagamento per quella squadra

    Usa: Databean.Pagamento `public void updatePagamento (Pagamento aggPagamento) throws StarcupException`

-  `DELETE /squadre/{id-squadra}/pagamenti`

   Cancella un pagamento per quella squadra

    Usa: Databean.Pagamento `public void deletePagamento(int idpagamento) throws StarcupException`

-  `GET /squadre/{id-squadra}/spesa-totale`

   Calcola e restituisce la spesa totale che quella squadra dovrà sostenere

    Usa: Databean.Pagamento `public float getSquadraSpesaTotale(int idsquadra) throws StarcupException`

-  `GET /squadre/{id-squadra}/totale-pagamenti`

   Calcola e restituisce il totale dei pagamenti già effettuati da quella squadra

    Usa: Databean.Pagamento `public float getSquadraPagamentiTotale(int idsquadra) throws StarcupException`
