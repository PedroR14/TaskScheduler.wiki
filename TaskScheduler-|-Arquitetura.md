**Arquitetura do TaskScheduler utilizando o padrão DAO:**  

O modelo de arquitetura adotado para este projeto é o DAO (Data Access Object), o intuito é utilizar deste padrão para persistência de dados permitindo separar regras de negócio das regras de acesso a banco de dados.

**Objetivos:**

* Utilizar uma interface independente para persistir os objetos; 
* Todas as funcionalidades de acesso aos dados e trabalho em um só lugar;
* Em geral, utilizar um DAO para cada classe de objetos que será persistido na base de dados; 









