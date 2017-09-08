Classi che si occupano di definire i metodi di accesso ai dati per tutte le risorse necessarie.
Costituiscono le fondamenta con i quali vengono poi definite le risorse REST.

Tutti queste classi definiscono TUTTI METODI STATICI e VARIABILI STATICHE per le query.

TUTTI I METODI UPDATE E DELETE DEVONORESTITUIRE TRUE O FALSE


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

* `public Persona insertPersona(Persona) throws StarcupException`
Inserisce una nuova persona , restituendo la persona con l'id creato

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

* `public Allenatore insertSquadraAllenatoreByPersona(int idpersona, int idsquadra) throws StarcupException`
Inserisce un certo allenatore (data già una persona inserita) restituendo l'allenatore con l'id creato

* `public Allenatore insertSquadraAllenatore(Allenatore nuovoAllenatore, int idsquadra) throws StarcupException`
Inserisce un certo allenatore (creando anche una nuova persona) restituendo l'allenatore con l'id creato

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

* `public Giocatore insertSquadraGiocatoreByPersona(int idpersona, int idsquadra) throws StarcupException`
Inserisce un certo giocatore (data già una persona inserita), restituendo il giocatore con l'id creato

* `public Giocatore insertSquadraGiocatore(Giocatore nuovoGiocatore, int idsquadra) throws StarcupException`
Inserisce un certo giocatore (creando anche una nuova persona) restituendo il giocatore con l'id creato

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

* `public Referente insertSquadraReferenteByPersona(int idpersona, int idsquadra) throws StarcupException`
Inserisce il referente (data già una persona inserita), restituendo il referente con l'id creato

* `public Referente insertSquadraReferente(Referente nuovoReferente, int idsquadra) throws StarcupException`
Inserisce il referente (creando anche una nuova persona) restituendo il refenrente con l'id creato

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

* `public Arbitro insertArbitroByPersona(int idpersona) throws StarcupException`
Inserisce l'arbitro (data già una persona inserita), restituendo l'arbitro con l'id creato

* `public Arbitro insertArbitro(Arbitro nuovoArbitro) throws StarcupException`
Inserisce l'arbitro (creando anche una nuova persona) restituendo l'arbitro con l'id creato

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

* `public Utente getSquadraUtente(int idsquadra) throws StarcupException`
Restituisce l'utente che ha creato la squadra

* `public void deleteUtente(int idutente) throws StarcupException`
Cancella un certo utente (non cancellando la sua entry in Persona)

* `public void updateUtente(Utente aggUtente) throws StarcupException`
Aggiorna un certo utente

* `public Utente insertUtenteByPersona(int idpersona) throws StarcupException`
Inserisce un utente (data già una persona inserita), restituendo l'utente con l'id creato

* `public Utente insertUtente(Utente nuovoUtente) throws StarcupException`
Inserisce l'utente (creando anche una nuova persona) restituendo l'utente con l'id creato

* `public void updateUtenteFototessera(int idutente) throws StarcupException`
Modifica la foto tessera dell'utente (usare il metodo di Persona)

* `public void updateUtenteDocumento(int idutente) throws StarcupException`
Modifica la foto documento dell'utente (usare il metodo di Persona)

* `public void updateUtenteAmministratore (int idutente, boolean isadmin) throws StarcupException`
Modifica il campo amministratore dell'utente (usare il metodo di Persona)

* `public void updateUtenteApprovato(int idutente, boolean isapprovato) throws StarcupException`
Modifica lo stato di approvazione dell'utente (usare il metodo di Persona)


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

* `public Pagamento insertPagamento(Pagamento nuovoPagamento) throws StarcupException`
Inserisce un pagamento restituendo il pagamento con l'id creato

* `public float getSquadraSpesaTotale(int idsquadra) throws StarcupException`
Restituisce la spesa da sostenere, in euro, per una certa squadra, calcolato secondo la formula
15€ + 10 a giocatore

* `public float getSquadraPagamentiTotale(int idsquadra) throws StarcupException`
Restituisce in euro, per una certa squadra, il totale dei pagamenti fatti finora.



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

* `public ??? List<Giocatore, int> ??? getClassificaMarcatori(int idTorneo) throws StarcupException`
Restituisce la classifica marcatori per un certo torneo (se idtorneo = 0, restituisce la classifica marcatori totale)

* `public List<Goal> getGiocatorePunteggio(int idruoloinsquadra) throws StarcupException`
Restituisce tutti i goal di un certo giocatore (tranne i rigori)

* `public void deleteGoal(int idgoal) throws StarcupException`
Cancella un goal 

* `public void updateGoal (Goal aggGoal) throws StarcupException`
Aggiorna un certo goal 

* `public Goal insertGoal(Goal nuovoGoal) throws StarcupException`
Inserisce un goal, restituendo il goal con l'id creato

* `public Punteggio getPunteggioSquadrainGironeTorneo(int idsquadra, int idtorneo, char girone) throws StarcupException`
Restituisce il punteggio di una certa squadra in un certo girone di un torneo

* `public Classifica getaGironeTorneoClassifica(int idtorneo, char girone) throws StarcupException`
Restituisce la classifica di un certo girone di un torneo


# Databean.Squadra

Metodi:

* `public Squadra getSquadra(int idsquadra) throws StarcupException`
Restituisce una squadra

* `public List<Squadra> getSquadre() throws StarcupException`
Restituisce tutte le squadre registrate nel sistema

* `public List<Squadra> getGruppoSquadre(int idgruppo) throws StarcupException`
Restituisce tutte le squadre di una certo gruppo

* `public List<Squadra> getSessoSquadre(boolean maschile) throws StarcupException`
Restituisce tutte le squadre di un certo sesso

* `public List<Squadre> getUtenteSquadre(int idutente) throws StarcupException`
Restituisce tutte le squadre di un certo utente

* `public List<Squadre> getTorneoSquadre(int idtorneo) throws StarcupException`
Restituisce tutte le squadre di un certo torneo

* `public List<Squadre> getTorneoAssegnabiliSquadre(int idtorneo) throws StarcupException`
Restituisce tutte le squadre ancora assegnabili ad un certo torneo (non assegnate già ad un girone o posizione di quel torneo di quella fase: cerca tra tutte le squadre di quel sesso, non già assegnate)

* `public List<Squadre> getTorneoGironeSquadre(int idtorneo, char girone) throws StarcupException`
Restituisce tutte le squadre inserite nel girone di un certo torneo

* `public void deleteSquadra(int idsquadra) throws StarcupException`
Cancella una squadra: a cascata deve cancellare i ruoli relativi assegnati (Giocatori, Referente, Allenatori) solo il ruolo

* `public void updateSquadra (Squadra aggSquadra) throws StarcupException`
Aggiorna una certa squadra 

* `public Squadra insertSquadra(Squadra nuovaSquadra) throws StarcupException`
Inserisce una squadra, restituendo la squadra con l'id creato

* `public PDFFile getModuloSquadra(int idsquadra) throws StarcupException`
Restituisce il modulo PDF per una certa squadra


# Databean.Gruppo

Metodi:

* `public Gruppo getGruppo(int idgruppo) throws StarcupException`
Restituisce un gruppo

* `public List<Gruppo> getGruppi() throws StarcupException`
Restituisce tutte i gruppi registrati nel sistema


* `public void deleteGruppo(int idgruppo) throws StarcupException`
Cancella un gruppo (a cascata dal DB verranno messi a NULL ??? --> controlla)

* `public void updateGruppo (Gruppo aggGruppo) throws StarcupException`
Aggiorna un certo gruppo 

* `public Gruppo insertGruppo(Gruppo nuovoGruppo) throws StarcupException`
Inserisce un gruppo, restituendo il gruppo con l'id creato







# Databean.Partita

Metodi:

* `public Partita getPartita (int idpartita) throws StarcupException`
Restituisce una partita

* `public List<Partita> getPartite() throws StarcupException`
Restituisce tutte le partite registrate nel sistema

* `public List<Partita> getSquadraPartite(int idsquadra) throws StarcupException`
Restituisce tutte le partite di una certa squadra

* `public List<Partita> getCriteriaPartite(int idcampo, int idarbitro, int idsquadraA, int idsquadraB, int stato, int idtorneo, char girone, Date dataA, Date dataB, Time oraA, Time oraB, Boolean nascosta) throws StarcupException`
Restituisce tutte le partite che seguono un certo criterio (se il criterio è 0 o NULL non è selezionato):
    * `idcampo`: se diverso da 0, seleziona le partite su un certo campo
    * `idarbitro`: se diverso da 0, seleziona le partite arbitrate da lui
    * `idsquadraA`: se diverso da 0, seleziona le partite di una certa squadra (sia sq1 che sq2)
    * `idsquadraB`: se diverso da 0, seleziona le partite tra squadraA e squadraB (non importa l'ordine)
    * `stato`: se diverso da 0, seleziona le partite in un certo stato
    * `idtorneo`: se diverso da 0, seleziona le partite di un certo torneo
    * `girone`: se diverso da 0 e idtorneo è diverso da 0, seleziona le partite di un certo girone/posizione nel torneo
    * `dateA`: se diverso da NULL, seleziona le partite da una certa data
    * `dateB`: se diverso da NULL, seleziona le partite entro un certa data (per selezionare la partita in una sola data mettere la stessa in A e B
    * `timeA`: se diverso da NULL, seleziona le partite da una certa ora (del giorno corrente se dateA e dateB sono NULL)
    * `timeA`: se diverso da NULL, seleziona le partite entro una certa ora (del giorno corrente se dateA e dateB sono NULL)
    * `nascosta`: se diverso da NULL, seleziona le partite in quello stato

* `public void swapSquadrePartita(int idpartita) throws StarcupException`
Scambia l'ordine delle due squadra di una partita 

* `public void deletePartita(int idpartita) throws StarcupException`
Cancella una partita: a cascata deve cancellare i goal relativi assegnati 

* `public void updatePartita (Partita aggPartita) throws StarcupException`
Aggiorna una certa partita

* `public Partita insertPartita(Partita nuovaPartita) throws StarcupException`
Inserisce una partita, restituendo la partita con l'id creato

* `public void hideTorneoGironePartite(int idtorneo, char girone) throws StarcupException`
Mette come nascoste le partite di un certo girone in un certo torneo

* `public void showTorneoGironePartite(int idtorneo, char girone) throws StarcupException`
Mette come visualizzate le partite di un certo girone in un certo torneo



# Databean.Posizione

Metodi:

* `public Posizione getPosizione (int idposizione) throws StarcupException`
Restituisce una posizione

* `public List<Posizione> getPosizioni() throws StarcupException`
Restituisce tutte le posizioni registrati nel sistema

* `public void deletePosizione(int idposizione) throws StarcupException`
Cancella una posizione

* `public void updatePosizione (Posizione aggPosizione) throws StarcupException`
Aggiorna una certa posizione 

* `public Posizione insertPosizione(Posizione nuovaPosizione) throws StarcupException`
Inserisce una posizione, restituendo la posizione con l'id creato





# Databean.Torneo

Metodi:

* `public Torneo getTorneo (int idtorneo) throws StarcupException`
Restituisce un torneo

* `public List<Torneo> getTornei() throws StarcupException`
Restituisce tutti i tornei registrati nel sistema

* `public void deleteTorneo(int idtorneo) throws StarcupException`
Cancella un torneo

* `public void updateTorneo (Torneo aggTorneo) throws StarcupException`
Aggiorna un certo torneo 

* `public Torneo insertTorneo(Torneo nuovoTorneo) throws StarcupException`
Inserisce un torneo, restituendo il torneo con l'id creato

* `public List<Girone> getTorneoGironi(int idtorneo) throws StarcupException`
Restituisce tutti i gironi di un certo torneo registrati nel sistema (i gironi sono registrati quando esiste una posizione per quel torneo con una certa lettera)


