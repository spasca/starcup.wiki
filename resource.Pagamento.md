# Web API methods

-  `GET /pagamenti`

   Restituisce tutti i pagamenti registrati.

   Usa: Databean.Pagamento `public List<Pagamento> getPagamenti() throws StarcupException`

-  `GET /pagamenti/{id-pagamento}`

   Restituisce i dettagli di un singolo pagamento.

   Usa: Databean.Pagamento `public List<Pagamento> getPagamenti() throws StarcupException`

-  `PUT /pagamenti/{id-pagamento} `

   Aggiorna i dati di un pagamento.	

   Usa: DataBean.Pagamento `public void updatePagamento (Pagamento aggPagamento) throws StarcupException`

-  `DELETE /pagamenti/{id-pagamento}`

   Cancella un pagamento.	

   Usa: DataBean.Pagamento `public void deletePagamento(int idpagamento) throws StarcupException`


