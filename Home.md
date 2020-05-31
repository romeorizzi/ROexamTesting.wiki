# Index
[Introduzione](https://github.com/romeorizzi/ROexamTesting/wiki/#introduzione)

[Prerequisiti](https://github.com/romeorizzi/ROexamTesting/wiki/#prerequisiti)

[Installazione di Anaconda](https://github.com/romeorizzi/ROexamTesting/wiki/#installazione-anaconda)

[Esecuzione di Jupyter](https://github.com/romeorizzi/ROexamTesting/wiki/#esecuzione-jupyter)

[Disinstallazione](https://github.com/romeorizzi/ROexamTesting/wiki/#disinstallazione)
  
[Cloning del repo e configurazione dell'environment](https://github.com/romeorizzi/ROexamTesting/wiki/#cloning-e-configurazione)

[Conclusione](https://github.com/romeorizzi/ROexamTesting/wiki/#conclusione)

## Introduzione
Questa è la pagina principale di un sistema di pagine Wiki pensate per guidarti nel configurare il tuo PC in modo che su di esso siano installati e funzionino senza conflitti e vari software che ti saranno necessari per partecipare all'esame di Ricerca Operativa 2020 e, prima ancora, alla fase di beta-testing dove potrai sperimentare come si affrontano gli esercizi fac-simile di quelli che saranno all'esame.
Ti consigliamo vivamante di procedere quanto prima a queste installazioni e cominciare a confrontarti da subito con gli esercizi fac-simile messi a disposizione.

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


- [Guida installazioni su Linux](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-installazioni-su-Linux)

- [Guida installazioni su Mac](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-installazioni-su-Mac)

- [Guida installazioni su Windows](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-installazioni-su-Windows)


## Prerequisiti
- `python3` e `pip`
    - Per verificare se `python3` è installato sulla tua macchina, da terminale esegui:
      ```bash
      python3 --version
      ``` 
    - Per verificare se `pip` è installato sulla tua macchina, esegui:
      ```bash
      pip --help
      ``` 
  Se non li avete, installando `anaconda` o `conda` come spiegato più sotto, cosa che comunque vi consigliamo di fare, verranno installati entrambi in automatico.
- `git`

   Per verificare se `git` è installato sulla tua macchina, esegui:
   ```bash
   git --version
   ```
   Se il comando non presenta risultati vuol dire che `git` non è installato.
   ### Installazione di `git`

   #### Windows
   Scaricare l'eseguibile dal [link](http://gitforwindows.org/) ed eseguirlo

   #### Mac
   Scaricare il .dmg dal [link](https://sourceforge.net/projects/git-osx-installer/files/) ed eseguirlo

   #### Linux
   ```bash
   sudo apt install git
   ```
## Installazione di Anaconda

  Anche se non strettamente necessario vi consigliamo di installare Anaconda e,
  per chi fosse impacciato col terminale, di muovervi da Anaconda Navigator.
  Per chi avesse problemi di spazio, consigliamo `conda`, la versione mignon di `anaconda`
  pensata appositamente per chi si trovasse in questa situazione.
  Già con `conda` vi verrà più naturale fare buon uso degli _environments_. Non farlo potrebbe mettervi nei guai.
  Trovi a [questo link](https://github.com/romeorizzi/ROexamTesting/tree/master/config/how_to_start.md) una spiegazione efficace di cosa siano gli environments e del perchè tu debba attenerti scrupolosamente al loro impiego. 
  In questa pagina preferiamo tenere un profilo più schematico per guidarvi passo passo nelle installazioni.
  Ma è davvero importante tu raccolga tutta la consapevolezza che ruota attorno al concetto di environment prima di proseguire.
  Gli environment possono essere gestiti anche attraverso `virtualenv`, oppure `venv`, oppure `python -m`,
  tuttavia in questa guida opereremo sugli environments utilizzando il comando `conda`.
  Lo avrai a disposizione e potrai crearti i tuoi primi environments non appena ti sarai installato
  `conda` oppure `anaconda`.
  Con `anaconda` avrai inoltre a disposizione centinaia di pacchetti utili nelle matematiche, nelle science, e nell'ingegneria, ma anche `anaconda-navigator` che ti consentirà una gestione efficace di tutte queste risorse e degli environments attraverso cui gestirle anche senza dover ricorrere al termninale.  

### Windows

- Scaricare l'eseguibile per Python 3.7 dalla pagina ufficiale di Anaconda  [link](https://www.anaconda.com/products/individual)

- Per sistemi 64 bit cliccare:

![image1](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/win64.png)

- Per sistemi 32 bit cliccare:

![image2](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/win32.PNG)

- Eseguire il file .exe appena scaricato e avviare la fase di installazione.

- Nella finestra in cui si presentano due check box in quella dove c'è scritto "Add Anaconda to my PATH environment variable" **non** spuntarla, invece l'altra va spuntata se non lo è già.

- Procedere premendo il tasto **install**

- Verrà chiesto di installare opzionalemnte PyCharm, cliccare su bottone **next** per non installarlo.

- Finire la procedura di installazione.

### Mac OS

- Scaricare l'eseguibile per Python 3.7 dalla pagina ufficiale di Anaconda [link](https://www.anaconda.com/products/individual):

![image5](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/mac.PNG)

- Seguire la procedura di installazione simile a quella per sistemi Windows.

### Linux

- Scaricare l'eseguibile per Python 3.7 dalla pagina ufficiale di Anaconda [link](https://www.anaconda.com/products/individual):

![image6](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/linux.PNG)

- Andare nella directory in cui è stato scaricato lo script ed aprire il terminale (click destro -> Apri nel terminale)

- Eseguire lo script bash con il comando (la verisone di Anaconda potrebbe essere diversa):
```bash
bash Anaconda3-2020.02-Linux-x86_64.sh
```

- Avviare la procedura di installazione.

- Quando viene chiesto:

![image3](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/linux_path.PNG)

- Premere **Enter** (al posto di *user* sarà presente il vostro nome utente)

- Procedere con l'installazione, appena verrà chiesto:

![image4](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/linux_init.PNG)

- Scrivere **yes** e premere **Enter**

- Aggiornare il bashrc con il comando:
```bash
source ~/.bashrc
```
   ### Disinstallazione di Anaconda
- Anaconda richiede molto spazio ma la sua installazione è in tutto reversibile, con semplicità. Tieni però presente che quando disinstallerai Anconda andrai automaticamente ad eliminare anche tutti gli environments che hai creato con `conda`. Ad ogni modo, puoi sempre scattarti un'istantanea di questi environments per poterli successivamente ripristinare così come li avevi lasciati. In questo modo, se vuoi recuperare degli spazi ma vuoi continuare a lavorare su alcuni di quei progetti, potrai installarti Conda o Miniconda invece che Anaconda, e successivamente riportarli in vita.

   #### Windows:
   - Disinstallazione come un classico programma Windows.

   #### Mac OS
   - Disinstallazione come una classica applicazione Mac.

   #### Linux
   - Eseguire i seguenti comandi cartella dove si trova la directory *anaconda3*:
      ```bash
      conda install anaconda-clean
      anaconda-clean
      rm -rf ~/anaconda3
       ```


## Esecuzione Jupyter
   ### Windows
   - Nella barra di ricerca di Windows cercare *Anaconda Navigator* ed eseguirlo.
   - Se tutto è andato bene si dovrebbe presentare una pagina simile a questa:
    ![image7](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/anaWind.PNG)

   ### Mac OS
   - Tra le applicazioni cercare ed eseguire *Anaconda Navigator*.
   - Se tutto è andato bene si dovrebbe presentare una pagina similie a questa:

   ![image8](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/anaLinux.PNG)

   ### Linux
   - Se hai installato Anaconda e tutto è andato bene, nella *home* dovrebbe trovarsi una cartella chiamata *anaconda3*
   - Entrare in *anaconda3/bin*
   - Eseguire il seguente comando da terminale:
      ```bash
      ./anaconda-navigator
       ```
   - Si dovrebbe aprire una finestra simile a questa:
     ![image9](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/anaLinux.PNG)
  

- Nella tab di Jupyter Notebook cliccare *Launch* per avviarlo

![image10](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/jupy.png)

  - In alternatica a tutto questo, e non serve avere Anaconda, dal terminale, già dentro nell'environment `ROexam` e meglio se dalla cartella `ROexamTesting`, puoi immettere:
      ```bash
      jupyter-notebook
       ```
    *Nota:* Quando sei sul terminale l'environment in cui ti trovi resta segnalato tra parentesi all'estrema sinistra della riga di comando, a sinistra del classico prompt.  

## Cloning del repo e configurazione dell'environment
- Clonare la seguente repo [link]()
  - Cliccare su:

   ![image11](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/clone.png)
   - Copiare l'url che si presenta.
  #### Windows
  - Nella cartella in cui si vuole clonare la repo cliccare il tasto destro del mouse e aprire Git bash
  - Digitare:
      ```bash
      git clone *link che avete appena copiato*
       ```
   #### Linux/Mac
   - Aprire il terminale e andare nella cartella in cui si vuole clonare la repo
  - Digitare:
      ```bash
      git clone *link che avete appena copiato*
       ```
- Se non si vuole procedere con git clone, scaricare lo zip della repo e decomprimerla.
- Nell'esempio è stata clonata la repo sul Desktop(Windows/Mac)/Scrivania(Linux)
   
   ### Windows
   - Chiudere tutte le finestre di Jupyter aperte.
   - Nella schermata principale di Anaconda cliccare su *Launch* della tab *CMD.exe Prompt*

   ![image12](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/cmd.png)
   - Eseguire il seguente comando:
      ```bash
      pip install -r c:\Users\user_name\Desktop\ROexamTesting-master\config\requirements.txt
       ```
      Dove *user_name* è da sostituire con il vostro nome utente che trovate a sinistra del cursore del terminale:

      ![image13](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/user.png)
      
      Il percorso considera la directory clonata sul Desktop. 
      Nel caso fosse stata clonata in un'altra cartella adattare il percorso di conseguenza.

   ### Mac OS
   - Chiudere tutte le finestre di Jupyter aperte e chiudere Anaconda Navigator.
   - Aprire il terminale
   - Eseguire i seguenti comandi per installare i package (comando eseguito dalla *home*):
      ```bash
      pip install -r Desktop/ROexamTesting-master/config/requirements.txt
      ```
   ### Linux
   - Chiudere tutte le finestre di Jupyter aperte e chiudere Anaconda Navigator.
   - Aprire il terminale
   - Eseguire i seguenti comandi per installare i package (comando eseguito dalla *home*):
      ```bash
      pip install -r Scrivania/ROexamTesting-master/config/requirements.txt
       ```

- Una volta installati i package tramite il requirements.txt, è necessario abilitare le estensioni tramite il comando:
   ```bash
   pip install jupyter_contrib_nbextensions && jupyter contrib nbextension install --user
   ```
- Una volta termita l'installazione aprire Jupyter.
- Cliccare sulla tab:

![image15](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/nbext.png)

- Si aprirà una pagina simile a questa:
  
![image16](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/extension.PNG)

## Conclusione
- Muovendosi con il browser di Jupyter andare nella cartella *ROexamTesting-master/graph* in cui si trova il Notebook .ipybn.

- Se tutto è andato a buon fine, eseguendolo si dovrebbe aprire una schermata simile a questa:

![image14](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/exe.PNG)