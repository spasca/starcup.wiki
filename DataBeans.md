Classi che si occupano di definire i metodi di accesso ai dati per tutte le risorse necessarie.
Costituiscono le fondamenta con i quali vengono poi definite le risorse REST.

Tutti queste classi definiscono TUTTI METODI STATICI e VARIABILI STATICHE per le query.


# Databean.Persona

Funzioni generiche che permettono di manipolare i dati anagrafici di tutte le persone inserite nel sistema.

* `public List<Persona> getPersone() throws StarcupException`
Restituisce tutte le persone inserite nel sistema

* `public List<Persona> getSquadraPersone(int idsquadra) throws StarcupException`
Restituisce tutte le persone (allenatori, referente, gicoatori, utente) legate a quella squadra

* `public Persona getPersona(int idpersona) throws StarcupException`
Restituisce una persona

* `public void deletePersona(int persona) throws StarcupException`
Cancella una certa persona (cancella a cascata tutte le eventuali cariche e ruoli di quella persona)

* `public void deleteSquadraPersone(int idsquadra) throws StarcupException`
Cancella tutte le persone (allenatori, referente, giocatori, MA NON L'utente) legate a quella squadra

* `public void updatePersona(Persona pers) throws StarcupException`
Aggiorna una certa persona 

* `public int insertPersona(Persona) throws StarcupException`
Inserisce una nuova persona , restituendone il codice

* `public void updatePersonaFototessera(int idpersona) throws StarcupException`
Modifica la foto tessera di una persona

* `public void updatePersonaDocumento(int idpersona) throws StarcupException`
Modifica la foto documento di una persona




# Databean.Allenatore

I dati degli allenatori si trovano nelle tabelle RuoloInSquadra e Persona

* `public Allenatore getAllenatore(int idruoloinsquadra) throws StarcupException`
Restituisce un allenatore

* `public List<Allenatore> getAllenatori() throws StarcupException`
Restituisce tutti gli allenatori registrati nel sistema

* `public List<Allenatore> getSquadraAllenatori(int idsquadra) throws StarcupException`
Restituisce tutti gli allenatori di una certa squadra

* `public void deleteAllenatore(int idruoloinsquadra) throws StarcupException`
Cancella un certo allenatore (non cancellando la sua entry in Persona)

* `public void deleteSquadraAllenatori(int idsquadra) throws StarcupException`
Cancella tutti gli allenatori di una squadra (non cancellando la sua entry in Persona)

* `public void updateAllenatore(Allenatore nuovoAllenatore) throws StarcupException`
Aggiorna un certo allenatore 

* `public int insertSquadraAllenatoreByPersona(int idpersona, int idsquadra) throws StarcupException`
Inserisce un certo allenatore (data già una persona inserita) restituendone il codice

* `public int insertSquadraAllenatore(Allenatore nuovoAllenatore, int idsquadra) throws StarcupException`
Inserisce un certo allenatore (creando anche una nuova persona) restituendone il codice

* `public void updateAllenatoreFototessera(int idruoloinsquadra) throws StarcupException`
Modifica la foto tessera di un certo allenatore (usare il metodo di Persona)

* `public void updateAllenatoreDocumento(int idruoloinsquadra) throws StarcupException`
Modifica la foto documento di un certo allenatore (usare il metodo di Persona)


# Databean.Giocatore

I dati dei giocatori si trovano nelle tabelle RuoloInSquadra e Persona

* `public Giocatore getGiocatore(int idruoloinsquadra) throws StarcupException`
Restituisce un giocatore

* `public List<Giocatori> getGiocatori() throws StarcupException`
Restituisce tutti i giocatori registrati nel sistema

* `public List<Giocatori> getSquadraGiocatori(int idsquadra) throws StarcupException`
Restituisce tutti i giocatori di una certa squadra

* `public void deleteGiocatore(int idruoloinsquadra) throws StarcupException`
Cancella un certo giocatore (non cancellando la sua entry in Persona)

* `public void deleteSquadraGiocatori(int idsquadra) throws StarcupException`
Cancella tutti i giocatori di una squadra (non cancellando le loro entry in Persona)

* `public void updateGiocatore(Giocatore aggGiocatore) throws StarcupException`
Aggiorna un certo giocatore

* `public int insertSquadraGiocatoreByPersona(int idpersona, int idsquadra) throws StarcupException`
Inserisce un certo giocatore (data già una persona inserita), restituendone l'id

* `public int insertSquadraGiocatore(Giocatore nuovoGiocatore, int idsquadra) throws StarcupException`
Inserisce un certo giocatore (creando anche una nuova persona) restituisce l'id creato

* `public void updateGiocatoreFototessera(int idruoloinsquadra) throws StarcupException`
Modifica la foto tessera di un certo giocatore (usare il metodo di Persona)

* `public void updateGiocatoreDocumento(int idruoloinsquadra) throws StarcupException`
Modifica la foto documento di un certo giocatore (usare il metodo di Persona)



# Databean.Referente 

I dati dei referenti si trovano nelle tabelle RuoloInSquadra e Persona

* `public Referente getReferente(int idruoloinsquadra) throws StarcupException`
Restituisce un referente 

* `public List<Referente> getReferenti() throws StarcupException`
Restituisce tutti i referenti registrati nel sistema

* `public Referente getSquadraReferente(int idsquadra) throws StarcupException`
Restituisce il referente di una certa squadra

* `public void deleteReferente(int idruoloinsquadra) throws StarcupException`
Cancella un certo referente (non cancellando la sua entry in Persona)

* `public void deleteSquadraReferente(int idsquadra) throws StarcupException`
Cancella il referente data la squadra (non cancellando la sua entry in Persona)

* `public void updateReferente(Referente aggReferente) throws StarcupException`
Aggiorna un certo referente

* `public int insertSquadraReferenteByPersona(int idpersona, int idsquadra) throws StarcupException`
Inserisce il referente (data già una persona inserita), restituendone l'id

* `public int insertSquadraReferente(Referente nuovoReferente, int idsquadra) throws StarcupException`
Inserisce il referente (creando anche una nuova persona) restituisce l'id creato

* `public void updateReferenteFototessera(int idruoloinsquadra) throws StarcupException`
Modifica la foto tessera del referente (usare il metodo di Persona)

* `public void updateGiocatoreDocumento(int idruoloinsquadra) throws StarcupException`
Modifica la foto documento del referente (usare il metodo di Persona)



# Databean.Arbitro

I dati degli arbitri si trovano nelle tabelle Arbitro e Persona

* `public Arbitro getArbitro(int idarbitro) throws StarcupException`
Restituisce un arbitro

* `public List<Arbitro> getArbitri() throws StarcupException`
Restituisce tutti gli arbitri registrati nel sistema

* `public void deleteArbitro(int idarbitro) throws StarcupException`
Cancella un certo arbitro (non cancellando la sua entry in Persona)

* `public void updateArbitro(Arbitro aggArbitro) throws StarcupException`
Aggiorna un certo arbitro

* `public int insertArbitroByPersona(int idpersona) throws StarcupException`
Inserisce l'arbitro (data già una persona inserita), restituendone l'id

* `public int insertArbitro(Arbitro nuovoArbitro) throws StarcupException`
Inserisce l'arbitro (creando anche una nuova persona) restituisce l'id creato

* `public void updateArbitroFototessera(int idarbitro) throws StarcupException`
Modifica la foto tessera dell'arbitro (usare il metodo di Persona)

* `public void updateArbitroDocumento(int idarbitro) throws StarcupException`
Modifica la foto documento dell'arbitro (usare il metodo di Persona)


# Databean.Utente

I dati degli utenti si trovano nelle tabelle Utente e Persona

* `public Utente getUtente(int idutente) throws StarcupException`
Restituisce un utente

* `public List<Utente> getUtenti() throws StarcupException`
Restituisce tutti gli utenti registrati nel sistema

* `public void deleteUtente(int idutente) throws StarcupException`
Cancella un certo utente (non cancellando la sua entry in Persona)

* `public void updateUtente(Utente aggUtente) throws StarcupException`
Aggiorna un certo utente

* `public int insertUtenteByPersona(int idpersona) throws StarcupException`
Inserisce un utente (data già una persona inserita), restituendone l'id

* `public int insertUtente(Utente nuovoUtente) throws StarcupException`
Inserisce l'utente (creando anche una nuova persona) restituisce l'id creato

* `public void updateUtenteFototessera(int idutente) throws StarcupException`
Modifica la foto tessera dell'utente (usare il metodo di Persona)

* `public void updateUtenteDocumento(int idutente) throws StarcupException`
Modifica la foto documento dell'utente (usare il metodo di Persona)

* `public void updateUtenteAmministratore (int idutente, boolean isadmin) throws StarcupException`
Modifica il campo amministratore dell'utente (usare il metodo di Persona)

* `public void updateUtenteDocumento(int idutente) throws StarcupException`
Modifica la foto documento dell'utente (usare il metodo di Persona)


# Databean.Pagamento

Metodi:

* `public Pagamento getPagamento(int idpagamento) throws StarcupException`
Restituisce un pagamento

* `public List<Pagamento> getPagamenti() throws StarcupException`
Restituisce tutti i pagamenti registrati nel sistema

* `public List<Pagamento> getSquadraPagamenti(int idsquadra) throws StarcupException`
Restituisce i pagamenti di una certa squadra

* `public void deletePagamento(int idpagamento) throws StarcupException`
Cancella un pagamento 

* `public void updatePagamento (Pagamento aggPagamento) throws StarcupException`
Aggiorna un certo pagamento

* `public int insertPagamento(Pagamento nuovoPagamento) throws StarcupException`
Inserisce un pagamento restituisce l'id creato


# Databean.Goal

Metodi:

* `public Goal getGoal(int idgoal) throws StarcupException`
Restituisce un goal

* `public List<Goal> getGoals() throws StarcupException`
Restituisce tutti i goal registrati nel sistema

* `public List<Goal> getSquadraGoal(int idsquadra) throws StarcupException`
Restituisce tutti i goal di una certa squadra

* `public List<Goal> getGiocatoreGoal(int idruoloinsquadra) throws StarcupException`
Restituisce tutti i goal di un certo giocatore (anche i rigori)

* `public List<Goal> getGiocatorePunteggio(int idruoloinsquadra) throws StarcupException`
Restituisce tutti i goal di un certo giocatore (tranne i rigori)

* `public void deleteGoal(int idgoal) throws StarcupException`
Cancella un goal 

* `public void updateGoal (Goal aggGoal) throws StarcupException`
Aggiorna un certo goal 

* `public int insertGoal(Goal nuovoGoal) throws StarcupException`
Inserisce un goal, restituisce l'id creato

