# Index
- [Introduzione](https://github.com/romeorizzi/ROexamTesting/wiki/#introduzione)

- [Chiedere Aiuto e Segnalazione di Problemi](https://github.com/romeorizzi/ROexamTesting/wiki/#chiedere-aiuto-e-segnalazione-di-problemi)

- [Contribuire al Progetto](https://github.com/romeorizzi/ROexamTesting/wiki/#contribuire-al-progetto)

- [Primo inquadramento al Workflow ed alle fasi dell'installazione](https://github.com/romeorizzi/ROexamTesting/wiki/#primo-inquadramento-al-workflow)

- [Utilizzare gli environments (concetti e strumenti salvavita)](https://github.com/romeorizzi/ROexamTesting/wiki/Utilizzare-gli-environments)

- [Guida alle installazioni su Linux](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux)

- [Guida alle installazioni su Mac](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac)

- [Guida alle installazioni su Windows](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows)

- [Guida alle installazioni su Windows evitando il terminale (tienila come seconda scelta)](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows-evitando-il-terminale)

## Introduzione

Questa è la pagina principale di un sistema di pagine Wiki pensate per guidarti nel configurare il tuo PC in modo che su di esso siano installati e funzionino senza conflitti i vari software che ti saranno necessari per partecipare all'esame di Ricerca Operativa 2020 e, prima ancora, alla fase di beta-testing dove potrai sperimentare come si affrontano gli esercizi fac-simile di quanto ti troverai davanti all'esame.
Ti consigliamo vivamente di: 

1. procedere quanto prima a queste installazioni, un processo che a seconda di dove parti potrebbe risultarti anche lungo (ma vorrà dire allora che imparerai un sacco di cose comunque utili e verrai a conoscere degli applicativi di primo ordine);

2. verificare il corretto fuzionamento dei nostri `Jupyter Notebooks` dentro l'environment che avrai predisposto per l'esame dentro la tua macchina;

3. confrontarti da subito con gli esercizi fac-simile messi a disposizione
   da questa repo.
   Vogliamo essere chiari:
   l'[archivio dei temi cartacei delle edizioni precedenti, con correzzioni annesse](http://profs.sci.univr.it/~rrizzi/classes/RO/info_esami/)
resta, per estensione oltre che per stabilità,
   il riferimento più valido per farsi un'idea dell'ampio spettro delle domande
che potremmo fare all'esame e delle competenze che potrebbero trovare valorizzazione in punti-voto.
   Tuttavia, in telematico,
   cambiano le modalità di interazione sull'esercizio. 
   Noi speriamo che le commesse possano ora diventare più esplicite,
   ed è chiaro che questo attiva un processo di evoluzione delle stesse anche ove solo nella forma,
   quindi è opportuno tu tenga l'occhio a quanto proponiamo in questi esercizi
   per non trovarti spaesato all'esame.
   Questa repo andrà arricchendosi via via di esercizi fac-simile per quello che sarà il tuo tema d'esame.
   Cercheremo inoltre di migliorare mano a mano la qualità delle interazioni possibili. Idealmente, dato che sosterrai l'esame da PC, vorremo giungere a darti a supporto ogni feedback che non risulti spoilerativo del problema, e darti contenimento ogni dove possibile su quale sia la forma opportuna per rispondere alle domande (dai miei maghi Merlino voglio i certificati).
   
   
4. Verifica che le caratteristiche da noi introdotte, da quelle base a quelle interattive (ove presenti) fonzionino correttamente sulla tua installazione.
   In caso contrario segnala ogni malfunzionamento e/o chiedi aiuto.
   Ti ringraziamo per la tua collaborazione.
   
   
## Chiedere Aiuto e Segnalazione di Problemi

Se incontri delle difficoltà nell'installazione, o rilevi un problema nell'utilizzo dei notebooks con gli esercizi,
o dei malfunzionamenti nel sistema sviluppato per l'esame,
o semplicemente ti serve aiuto,
scrivi direttamente nel gruppo Telegram dei beta-tester,
a cui puoi auto-iscriverti al link:

```
   https://t.me/joinchat/EDaVmBl39deQMumY7g8U8w
```

Il canale Telegram è perfetto specie per le richieste di aiuto,
dove potremo essere più pronti a rispondere ed avremo anche un contatto diretto e, se del caso, l'aiuto potrà divenire subito individuale.
Per domande che riguardino il come si affronta un esercizio al di là di quanto concerne questa sperimentazione (ad esempio su esercizi in temi prima del 2020)
sarà preferibile utilizzare il canale Telegram del corso.

In alternativa, sei incoraggiato ad utilizzare i meccanismi predisposti da GitHub per facilitare la collaborazione:
   apri una issue nel repo per richiedere le nostre correzioni od integrazioni (vedi la tag "Issues" in cima a questa pagina di GitHub) o,
   ancora meglio, fai un fork dove proponi le tue correzioni, migliorie, od aggiunte, ed inserisci una pull request per il deployment del tuo contributo.
   Attraverso queste modalità potrai anche contribuire a configurare quello che potrà essere l'ambiente entro il quale sarai chiamato ad operare all'esame.
   Ad ogni modo, prenderemo in considerazione anche semplici idee e spunti che dovessero venirvi in mente nella fatica del lavoro dalla vostra parte del muro (ma se le realizzi tu sarai allora sicuro che riusciremo a farti avere quanto ti piacerebbe). Ovviamente stiamo sempre parlando di supporti non spoileranti dell'esercizio.

In ogni caso, _vi ringraziamo per ogni spunto, feedback, o richiesta di aiuto_.


## Contribuire al Progetto

Chi volesse contribuire a questo progetto open source è ben venuto. C'è davvero molto da fare e tante opportunità per progetti interessanti.
Ovviamente chi decide di aiutarci e contribuire al progetto,
come esame è già passato dall'altra parte del muro
([brake-on-through-to-the-other-side, yeah](https://www.youtube.com/watch?v=-r679Hhs9Zs)).

## Primo inquadramento al Workflow ed alle fasi dell'installazione

1.  Il primo consiglio è di installarti git. Sappiamo che è potente da paura,
    ma appunto può aiutarti un sacco anche per fare piccole cose (tipo per andare a fare la spesa),
	dove allora è anche facile da usare come un paio di pantofole, dandoti però accesso alle soluzioni più semplici e dirette.
	
	[Istruzioni per installare `git` sulla tua macchina](https://www.html.it/pag/53180/installazione-di-git/)

    Se git ti fa paura per via che viene spesso associato all'uso del terminale e tutto questo ti sà di fetish e di retrò (quanto ti sbagli),
	non ci sentiamo il cuore di nasconderti che esistono ragionevoli interfacce grafiche che consentono l'uso di git senza passare per il terminale, come ad esempio `gitcraken`.
	Noi comunque non sottaciamo i vantaggi che vengono con l'uso del terminale anche in questo contesto. Inoltre, **se ti installi `git` su Windows nessuno mette in dubbio ti convenga scegliere l'installazione che ti offre di avere anche un terminale nello stesso bundle**. Anzi, faresti probabimente bene
	ad installarti git anche senza volerlo usare, solo per avere a disposizione un'applicazione di terminale decente sotto Windows che potresti sfruttare
	anche solo per realizzare in modo semplice le installazioni e configurazioni delle altre componenti come da istruzioni che seguiranno (assai astuto) e per la gestione dei tuoi environments (bingo!).

2.  Consigliamo di installarti quindi [Anaconda Individual Edition](https://jupyterlab.readthedocs.io/en/stable/), una componente non necessaria ma che ti potrà rendere le cose più facili, specie se sei inesperto nel gestire le installazioni e gli ambienti, e ti consentirà agevolmente un ventaglio di possibilità ulteriori.
    Un ambiente che ti renderà particolarmente agevole gestire gli environment e sperimentare una grande varietà di applicazioni che potrebbero esserti interessanti anche in altre occasioni ed ambiti è l'[Anaconda Navigator](https://docs.anaconda.com/anaconda/navigator/).
    L'uso di questo strumento potrebbe rivelarsi il compagno ideale per chi non vuole gestire le cose da terminale.

3. Il tuo esame avverrà dentro `Jupyter Notebook`.
   Buona notizia: se hai installato Anaconda hai già, e già correttamente installato,
   il software che consente di gestire i Jupyter Notebooks.
   In caso contario, ti consigliamo di tornare al punto 2 della presente lista
   anche se i Jupyter Notebook girano già correttamente sulla tua macchina.
   Oltre ad offrirti ulteriori possibilità Anaconda facilita infatti le operazioni
   che evitano possano crearsi conflitti.
   Se non vuoi installarti Anaconda perchè non hai spazio sul disco, considera la possibilità di installarti `conda`, la sua versione mignon pensata proprio per chi avesse questi problemi.

4. Un fatto: come prerequisito non è sufficiente avere che i Jupyter Notebook girino correttamente sulla tua macchina, ma è anche utile che tu abbia almeno una vaga idea di cosa puoi farci (utile anche al di là di questo esame) e acquisisca una conoscenza base di come muoversi entro essi.
   Al link [Jupyter Notebook](https://jupyter.readthedocs.io/en/latest/) dato sopra non solo trovi come eseguire l'installazione ma anche dei tutorial da esplorare.
   Non esagerare, limitati alla punta dell'iceberg ed a quel poco che reputi ti possa servire (come con `git` i buoni amici hanno pazienza, li potrai venire a conoscere un pò alla volta e saranno lì nel momento del bisogno). Sfrutta però questi pratici materiali per ottenere in tempi rapidi un primo acclimatamento nell'ambiente e comprenderne da subito le potenzialità (per altro i Jupyter Notebooks potrebbero facilmente farti ottimo servizio anche altrove, prima come studente, e poi nella tua carriera od in altre gestioni tue).
   Se conosci già l'ambiente dei Jupyter Notebook (col quale comunque ti consigliamo di muovere i tuoi primi passi), appena ti senti abbastanza sicuro e spavaldo, forse potrebbe interessarti utilizzare invece
   [JupyterLab](https://jupyterlab.readthedocs.io/en/stable/),
   la loro evoluzione ufficiale che offre in effetti diversi vantaggi (ma ha probabilmente una learning curve un pò più steep, meglio aver visto prima la versione classica per comprendere prima i fondamenti ed il senso delle cose senza troppi fronzoli). Anche `JupyterLab` è incluso nella distribuzione di Anaconda e quindi potrai buttarci l'occhio non appena sarai curioso, e farci sapere se tutto regge anche lì e come (un warning: da Jupyter a JupyterLab cambiano le estensioni).

5. I Jupyter Notebooks non girano da remoto ma in locale. Devi pertanto ricopiarti in locale il contenuto di questo repo, ossia i materiali specifici necessari all'esame (esercizi ed infrastruttura di supporto da noi sviluppata).
   Vi sono due principali alternative su come farlo.
   Esse sono spiegate in dettaglio nel file [`README.md di questa repo](https://github.com/romeorizzi/ROexamTesting/#come-ricopiare-questa-repo).

6. Attenzione: non basta scaricarsi in locale i materiali specifici necessari all'esame, devi anche installare delle librerie che la parte infrastrutturale richiama e settare un ambiente dove mandare in esecuzione il tutto.
Una buona notizia: se per testare le cose avrai effettuato l'installazione delle librerie dentro un environment, quando sarà il momento del vero esame non dovrai installare nulla. Dovrai solo scaricarti in locale i materiali specifici per l'esame che ti verranno forniti ad inizio dell'appello,
attivare l'environment, e laciare `Jupyter`.

   Come procedere in questo passo 6?
   Come prima cosa ti consigliamo fortemente di
   assicurarti di avere bene soppesato quanto spiegato nella sezione
   [Utilizzare gli environments (concetti e strumenti salvavita)](https://github.com/romeorizzi/ROexamTesting/wiki/Utilizzare-gli-environments)
   di questo Wiki.
   Dopo aver fatto questo potrai procedere ad interpretare le istruzioni di dettaglio
   fornite nella sezione specifica al tuo sistema operativo.
   La buona notizia:

    * compresi i semplici concetti di base (che potranno servirti anche altrove) serve poi solo un pizzico di auto-disciplina a metterli in pratica per evitare ogni possibile difficoltà nelle installazioni;

   Resta però importante tu comprenda cosa siano gli _environment_ e te ne crei uno specifico per l'esame di Ricerca Operativa. In realtà ti converrà avvalerti di questo stesso strumento anche in altri contesti per evitare conflitti tra le librerie che installi sulla tua macchina.
   Assimilati questi concetti base, potrai seguire le istruzioni passo passo nella pagina Wiki di questo repo senza correre il rischio di fare le cose alla leggera.

7. Una volta installati i package tramite il requirements.txt, avendo avuto cura di creare un environment apposito (io lo ho chiamato `ROexam`) devi, dopo averlo attivato, abilitare da dentro l'environment le estensioni tramite il comando:
```
(ROexam) romeo@romeo-HP-ProBook-450-G4:~/corsi/RO/jupyther/ROexamTesting$ conda install jupyter_contrib_nbextensions && jupyter contrib nbextension install --user
```
   Ho riportato per intero il mio prompt così vedi come, da quanto all'estrema sinistra, tu possa avere conferma di essere effettivamente dentro l'environment.

8. Dalla cartella dell'esercizio, ad esempio `ROexamTesting/test_notebook`,
   e dopo esserti assicurato che l'ambiente creato appositamente (`ROexam`)
   sia quello attivo su quel terminale,
   lancia `jupyter-notebook` ed utilizza Jupyter nel browser
   per visualizzare e testare i notebooks con gli esercizi.
   Prima di poter lavorare sull'esercizio, qualora presente,
   devi allora togliere il check alla voce "disable configuration for nbextensions without explicit compatibility (they may break your notebook environment, but can be useful to show for nbextension development)"
   che trovi nella scheda Nbextensions (si veda la pagina Wiki).
   Nota che Jupyter (come anche JupyterLab) è un' applicazione che gira nel tuo browser.
   Nonostante questo, stai operando sui file degli esercizi che ti sei scaricato in locale.
   *Attenzione:* All'esame dovrai ricordarti di cansegnare questi file col tuo elaborato
   al fine di completare la tua sottomissione.
   Non farti ingannare dal fatto di ricevere del feedback di sostegno alla tua compilazione,
   questo avviene solo localmente e noi non ne abbiamo traccia.
