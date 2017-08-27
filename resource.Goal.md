# Web API methods

-  `GET /goal`

   Restituisce tutti i goal registrati

   Usa: Databean.Goal `public List<Goal> getGoals() throws StarcupException`

-  `GET /goal/{id-goal}`

   Restituisce un singolo goal

   Usa: Databean.Goal `public Goal getGoal(int idgoal) throws StarcupException`

-  `POST /goal`

   Aggiunge un singolo goal

   Usa: Databean.Goal `public Goal insertGoal(Goal nuovoGoal) throws StarcupException`


-  `PUT /goal/{id-goal}`

   Aggiorna un singolo goal

    Usa: Databean.Goal `public void updateGoal (Goal aggGoal) throws StarcupException`

-  `DELETE /goal/{id-goal}`

   Cancella singolo goal

    Usa: Databean.Goal `public void deleteGoal(int idgoal) throws StarcupException`
