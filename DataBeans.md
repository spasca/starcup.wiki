Classi che si occupano di definire i metodi di accesso ai dati per tutte le risorse necessarie.
Costituiscono le fondamenta con i quali vengono poi definite le risorse REST.

Tutti queste classi definiscono TUTTI METODI STATICI e VARIABILI STATICHE per le query.


# Databean.Persona

Funzioni generiche che permettono di manipolare i dati anagrafici di tutte le persone inserite nel sistema.

* `public List<Persona> getPersone() throws StarcupException`
Restituisce tutte le persone inserite nel sistema

* `public List<Persona> getSquadraPersone(int idsquadra) throws StarcupException`
Restituisce tutte le persone (allenatori, referente, gicoatori, utente) legate a quella squadra

* `public Allenatore getPersona(int idpersona) throws StarcupException`
Restituisce una persona

* `public void deletePersona(int persona) throws StarcupException`
Cancella una certa persona (cancella a cascata tutte le eventuali cariche e ruoli di quella persona)

* `public void deleteSquadraAllenatori(int idsquadra) throws StarcupException`
Cancella tutti gli allenatori di una squadra (non cancellando la sua entry in Persona)

* `public void updateAllenatore(Allenatore nuovoAllenatore) throws StarcupException`
Aggiorna un certo allenatore 

* `public void insertSquadraAllenatoreByPersona(int idpersona, int idsquadra) throws StarcupException`
Inserisce un certo allenatore (data già una persona inserita)

* `public void insertSquadraAllenatore(Allenatore nuovoAllenatore, int idsquadra) throws StarcupException`
Inserisce un certo allenatore (creando anche una nuova persona)

* `public void updateAllenatoreFototessera(int idruoloinsquadra) throws StarcupException`
Modifica la foto tessera di un certo allenatore (usare il metodo di Persona)

* `public void updateAllenatoreDocumento(int idruoloinsquadra) throws StarcupException`
Modifica la foto documento di un certo allenatore (usare il metodo di Persona)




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

* `public void insertSquadraAllenatoreByPersona(int idpersona, int idsquadra) throws StarcupException`
Inserisce un certo allenatore (data già una persona inserita)

* `public void insertSquadraAllenatore(Allenatore nuovoAllenatore, int idsquadra) throws StarcupException`
Inserisce un certo allenatore (creando anche una nuova persona)

* `public void updateAllenatoreFototessera(int idruoloinsquadra) throws StarcupException`
Modifica la foto tessera di un certo allenatore (usare il metodo di Persona)

* `public void updateAllenatoreDocumento(int idruoloinsquadra) throws StarcupException`
Modifica la foto documento di un certo allenatore (usare il metodo di Persona)
