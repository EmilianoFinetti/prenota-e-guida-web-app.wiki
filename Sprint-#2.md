
* ## Goal:
    Nel corso dello sprint #2 vogliamo inserire all'interno del portale le seguenti funzionalità:
  * dare la possibilità ad un istruttore di inserire, modificare ed eliminare le proprie disponibilità, le quali rappresentano i suoi turni di lavoro, che verranno poi divisi in lezioni di guida;
  * permettere all'amministratore di inserire, modificare ed eliminare le disponibilità per conto di un determinato istruttore
  * permettere ad uno studente di prenotare la lezione di guida di un determinato istruttore

* ## Sprint planning:
  * [Sprint Backlog](https://docs.google.com/spreadsheets/d/1zo44tSnunTqMoXJYYY5y2vm7MHBN12kcAz8CoOM4PKk/edit?usp=sharing)

* ## Test cases:
  * [Testing table](https://docs.google.com/spreadsheets/d/1MKuWnpxQWpvBA5BEFZpPyTNHifYC69SqunoDwBxSN6c/edit?usp=sharing)

* ## Sprint review:
  * meeting del 31/05/2022
    |    USER STORY |                                                                                                                             DEMO                                                                                                                              |                                                                            ADJUSTMENT                                                                             |
    | ------------: | :-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------: |
    | Disponibilità | Dopo aver fatto l’accesso con le credenziali dell'istruttore, entrando nella sezione apposita dei turni di lavoro, viene mostrato il calendario in cui può aggiungere, modificare o eliminare i propri turni di lavoro, specificando la durata delle lezioni. | Per motivi implementativi per il momento non è presente nella visualizzazione un calendario, ma le varie disponibilità vengono visualizzate attraverso un elenco. |

  * meeting del 07/06/2022 
    |                            USER STORY |                                                                                                                                                                        DEMO                                                                                                                                                                         |                                                       ADJUSTMENT                                                       |
    | ------------------------------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------: |
    |                Modifica disponibilità |                                                                                L'amministratore può entrare nelle sezione dedicata alle disponibilità degli istruttori, in cui può visualizzare, modificare o eliminare i turni di lavoro inseriti dagli istruttori.                                                                                |                                        Non è stata necessaria nessuna modifica.                                        |
    | Prenotazione da parte di uno studente | Lo studente, una volta effettuato l'accesso, potrà entrare in una sezione dedicata alle prenotazioni, in cui vedrà tutte le lezioni di guida disponibili, e anche quelle da lui prenotate, attraverso la visualizzazione di un calendario. Tramite quest'ultimo potrà inoltre prenotare nuove lezioni o eliminare prenotazioni fatte in precedenza. | Purtroppo non siamo riusciti a finire questa user story e la parte mancante è quella relativa all'interfaccia grafica. |

* ## Product backlog refinement:
    | ID   |                 NOME                  |                                                                                               USER STORY                                                                                               |                                                                                                                                                                                                             HOW TO DEMO                                                                                                                                                                                                              | IMPORTANCE | ESTIMATE STORY POINTS |
    | :--- | :-----------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :--------: | --------------------: |
    | 8    |             Disponibilità             |                                                  come istruttore voglio poter gestire il calendario, gli orari e la durata delle mie lezioni di guida                                                  | Dopo aver fatto l’accesso con le credenziali dell'istruttore, entrando nella sezione apposita dei turni di lavoro, viene mostrato il calendario in cui può aggiungere, modificare o eliminare i propri turni di lavoro, specificando **data, ora d'inizio, ora di fine e durata di ogni turno. Ad ogni azione viene visualizzato un messaggio corrispondente che permette di visualizzare se l'azione è andata a buon fine o meno.** |     3      |                    20 |
    | 12   |        Modifica disponibilità         | come amministratore voglio aver la possibilità di modificare i turni di lavoro degli istruttori in modo da evitare che ci siano fasce orarie con troppi istruttori o al contrario prive di istruttori. |                                                    L'amministratore può entrare nelle sezione dedicata alle disponibilità degli istruttori, in cui può visualizzare, modificare o eliminare i turni di lavoro inseriti dagli istruttori. **Ad ogni azione viene visualizzato un messaggio corrispondente che permette di visualizzare se l'azione è andata a buon fine o meno.**                                                     |     4      |                     8 |
    | 3    | Prenotazione da parte di uno studente |                     come studente voglio poter prenotare o disdire una lezione di guida direttamente dal sito, avendo la possibilità anche di decidere con quale istruttore farla                      |                                         Lo studente, una volta effettuato l'accesso, potrà entrare in una sezione dedicata alle prenotazioni, in cui vedrà tutte le lezioni di guida disponibili, e anche quelle da lui prenotate, attraverso la visualizzazione di un calendario. Tramite quest'ultimo potrà inoltre prenotare nuove lezioni o eliminare prenotazioni fatte in precedenza.                                          |     5      |                    20 |

* ## Sprint retrospective:
  * Elementi positivi:
    * Grazie alle soluzioni proposte nello Sprint retrospective dello sprint #1, abbiamo fin da subito individuato quali fossero le API necessarie con i relativi parametri, velocizzando così lo sviluppo.
    * Siamo riusciti a gestire in modo più efficiente le tempistiche relative ai singoli sprint task, grazie anche ad una stima più accurata, derivante dall'esperienza fatta nel corso dello sprint #1.
  * Elementi negativi:
    * Lo sviluppo della UI ha tenuto occupato per più tempo del previsto un componente del team, rallentando di conseguenza la conclusione delle diverse user stories.
    * Non siamo riusciti a concludere l'ultima user story che abbiamo affrontato.

> ## Note:
> * le credenziali per accedere come amministratore sono le seguenti:
>   * nome utente: `AVirgiliana`
>   * password: `admin`
> * le credenziali per accedere come istruttore sono le seguenti:
>   * nome utente: `LucaAbbelli0`
>   * password: `vdsvd`
> * le credenziali per accedere come studente sono le seguenti:
>   * nome utente: `PierfrancescoErrera0`
>   * password: `da6rf`
