Classi che si occupano di definire i metodi di accesso ai dati per tutte le risorse necessarie.
Costituiscono le fondamenta con i quali vengono poi definite le risorse REST.

Tutti queste classi definiscono TUTTI METODI STATICI e VARIABILI STATICHE per le query.


# Databean.Persona

Funzioni generiche che permettono di manipolare i dati anagrafici di tutte le persone inserite nel sistema.

* public List<Persona> getAllenatori() throws StarcupException
Restituisce tutti gli allenatori registrati nel sistema



# Databean.Allenatore

I dati degli allenatori si trovano nelle tabelle RuoloInSquadra e Persona

* public List<Allenatore> getAllenatori() throws StarcupException
Restituisce tutti gli allenatori registrati nel sistema

* public List<Allenatore> getSquadraAllenatori(int idsquadra) throws StarcupException
Restituisce tutti gli allenatori di una certa squadra

* public void deleteAllenatore(int idruoloinsquadra) throws StarcupException
Cancella un certo allenatore

* public void updateAllenatore(int idruoloinsquadra) throws StarcupException
Cancella un certo allenatore




