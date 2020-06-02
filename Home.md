# Index
- [Introduzione](https://github.com/romeorizzi/ROexamTesting/wiki/#introduzione)

- [Chiedere Aiuto e Segnalazione di Problemi](https://github.com/romeorizzi/ROexamTesting/wiki/#chiedere-aiuto-e-segnalazione-di-problemi)

- [Contribuire al Progetto](https://github.com/romeorizzi/ROexamTesting/wiki/#contribuire-al-progetto)

- [Primo inquadramento al Workflow ed alle fasi dell'installazione](https://github.com/romeorizzi/ROexamTesting/wiki/#primo-inquadramento-al-workflow)

- [Utilizzare gli environments (concetti e strumenti salvavita)](https://github.com/romeorizzi/ROexamTesting/wiki/Utilizzare-gli-environments)

- [Guida alle installazioni su Linux](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux)

- [Guida alle installazioni su Mac](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac)

- [Guida alle installazioni su Windows](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows)

## Introduzione

Questa è la pagina principale di un sistema di pagine Wiki pensate per guidarti nel configurare il tuo PC in modo che su di esso siano installati e funzionino senza conflitti e vari software che ti saranno necessari per partecipare all'esame di Ricerca Operativa 2020 e, prima ancora, alla fase di beta-testing dove potrai sperimentare come si affrontano gli esercizi fac-simile di quelli che saranno all'esame.
Ti consigliamo vivamente di procedere quanto prima a queste installazioni e cominciare a confrontarti da subito con gli esercizi fac-simile messi a disposizione.

## Chiedere Aiuto e Segnalazione di Problemi

Se incontri delle difficoltà nell'installazione, o rilevi un problema nell'utilizzo dei notebooks con gli esercizi,
o dei malfunzionamenti nel sistema sviluppato per l'esame,
o semplicemente ti serve aiuto,
scrivi direttamente nel gruppo Telegram dei beta-tester,
a cui puoi auto-iscriverti al link:

```
   https://t.me/joinchat/EDaVmBl39deQMumY7g8U8w
```

In alternativa, ti incoraggiamo a utilizzare anche per questo i meccanismi di GitHub per facilitare la collaborazione:
   apri una issue nel repo per richiedere le nostre correzioni od integrazioni (vedi la tag "Issues" in cima a questa pagina di GitHub).

In ogni caso, _vi ringraziamo per ogni spunto, feedback, o richiesta di aiuto_.


## Contribuire al Progetto

Chi volesse contribuire a questo progetto open source è ben venuto. C'è davvero molto da fare e tante opportunità per progetti interessanti.


## Primo inquadramento al Workflow ed alle fasi dell'installazione

1.  Ti consigliamo di installarti innanzitutto [Anaconda Individual Edition](https://jupyterlab.readthedocs.io/en/stable/), una componente non necessaria ma che ti potrà rendere le cose più facili, specie se sei inesperto nel gestire le installazioni e gli ambienti, e ti consentirà agevolmente un ventaglio di possibilità ulteriori.
    Un ambiente che ti renderà particolarmente agevole gestire gli environment e sperimentare una grande varietà di applicazioni che potrebbero esserti interessanti anche in altre occasioni è l'[Anaconda Navigator](https://docs.anaconda.com/anaconda/navigator/).
    L'uso di questo strumento potrebbe rivelarsi il compagno ideale per chi non vuole gestire le cose da terminale.

2. Il tuo esame avverrà dentro `Jupyter Notebook`.
   Buona notizia: se hai installato Anaconda hai già, e già correttamente installato,
   il software che consente di gestire i Jupyter Notebooks.
   In caso contario, ti consigliamo di tornare al punto 1 della presente lista
   anche se i Jupyter Notebook girano già correttamente sulla tua macchina.
   Oltre ad offrirti ulteriori possibilità Anaconda facilita infatti le operazioni
   che evitano possano crearsi conflitti.
   Se non vuoi installarti Anaconda perchè non hai spazio sul disco, considera la possibilità di installarti `conda`, la sua versione mignon pensata proprio per chi avesse questi problemi.

   Un fatto: come prerequisito non è sufficiente avere che i Jupyter Notebook girino correttamente sulla tua macchina, ma è anche utile che tu abbia almeno una vaga idea di cosa puoi farci (utile anche al di là di questo esame) e acquisisca una conoscenza base di come muoversi entro essi.
   Al link [Jupyter Notebook](https://jupyter.readthedocs.io/en/latest/) dato sopra non solo trovi come eseguire l'installazione ma anche dei tutorial da esplorare.
   Non esagerare, limitati alla punta dell'iceberg. Sfrutta però questi pratici materiali per ottenere in tempi rapidi un primo acclimatamento nell'ambiente e comprenderne da subito le potenzialità (per altro potrebbero servirti altrove, prima come studente e poi nella tua carriera).
   Se conosci già l'ambiente dei Jupyter Notebook (col quale comunque ti consigliamo di muovere i tuoi primi passi), appena ti senti abbastanza sicuro e spavaldo, forse potrebbe interessarti utilizzare invece  
   [JupyterLab](https://jupyterlab.readthedocs.io/en/stable/) che offre diversi vantaggi. Anche esso è incluso nella distribuzione di Anaconda.

3. I Jupyter Notebooks non girano da remoto ma in locale. Devi pertanto ricopiarti in locale il contenuto di questo repo, ossia i materiali specifici necessari all'esame (esercizi ed infrastruttura di supporto da noi sviluppata).
   Vi sono due principali alternative su come farlo.
   Esse sono spiegate in dettaglio nel file `README.md` di questo repo.

4. Attenzione: non basta scaricarsi in locale i materiali specifici necessari all'esame, devi anche installare delle librerie che la parte infrastrutturale richiama e settare un ambiente dove mandare in esecuzione il tutto.
Una buona notizia: se per testare le cose avrai effettuato l'installazione delle librerie dentro un environment, quando sarà il momento del vero esame non dovrai installare nulla. Dovrai solo scaricarti in locale i materiali specifici per l'esame che ti verranno forniti ad inizio dell'appello,
attivare l'environment, e laciare `Jupyter`.

   Come procedere su 4?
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

5. Una volta installati i package tramite il requirements.txt, avendo avuto cura di creare un environment apposito (io lo ho chiamato `ROexam`) devi, dopo averlo attivato, abilitare da dentro l'environment le estensioni tramite il comando:
```
(ROexam) romeo@romeo-HP-ProBook-450-G4:~/corsi/RO/jupyther/ROexamTesting$ conda install jupyter_contrib_nbextensions && jupyter contrib nbextension install --user
```
   Ho riportato per intero il mio prompt così vedi come, da quanto all'estrema sinistra, tu possa avere conferma di essere effettivamente dentro l'environment.

6. dalla cartella dell'esercizio, ad esempio `ROexamTesting/graph`,
   e dopo esserti assicurato che l'ambiente creato appositamente (`ROexam`)
   sia quello attivo su quel terminale,
   lancia `jupyter-notebook` ed utilizza Jupyter nel browser
   per visualizzare e testare i notebooks con gli esercizi.
   Prima di poter lavorare sull'esercizio, qualora presente,
   devi allora togliere il check alla voce "disable configuration for nbextensions without explicit compatibility (they may break your notebook environment, but can be useful to show for nbextension development)"
   che trovi nella scheda Nbextensions (si veda la pagina Wiki).
   Nota che Jupyther (come anche JupytherLab) è un' applicazione che gira nel tuo browser.
   Nonostante questo, stai operando sui file degli esercizi che ti sei scaricato in locale.
   *Attenzione:* All'esame dovrai ricordarti di cansegnare questi file col tuo elaborato
   al fine di completare la tua sottomissione.
   Non farti ingannare dal fatto di ricevere del feedback di sostegno alla tua compilazione,
   questo avviene solo localmente e noi non ne abbiamo traccia.
