# Index
[Torna alla pagina Wiki principale: Introduzione, Richieste di aiuto, e Segnalazioni](https://github.com/romeorizzi/ROexamTesting/wiki/#introduzione)

[Prerequisiti](https://github.com/romeorizzi/ROexamTesting/wiki/#prerequisiti)

[Installazione di Anaconda](https://github.com/romeorizzi/ROexamTesting/wiki/#installazione-anaconda)

[Esecuzione di Jupyter](https://github.com/romeorizzi/ROexamTesting/wiki/#esecuzione-jupyter)

[Disinstallazione](https://github.com/romeorizzi/ROexamTesting/wiki/#disinstallazione)
  
[Cloning del repo e configurazione dell'environment](https://github.com/romeorizzi/ROexamTesting/wiki/#cloning-e-configurazione)

[Conclusione](https://github.com/romeorizzi/ROexamTesting/wiki/#conclusione)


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
   Per installare `git`
   devi scaricare l'eseguibile dal [link](http://gitforwindows.org/) ed eseguirlo.
   Ricordati di scegliere la versione che ti offre il supporto del terminale perchè
   questo strumento si potrà rivelare prezioso.

## Installazione di Anaconda

  Anche se non strettamente necessario vi consigliamo di installare Anaconda e,
  per chi fosse impacciato col terminale, di muovervi da Anaconda Navigator.
  Per chi avesse problemi di spazio, consigliamo `conda`, la versione mignon di `anaconda`
  pensata appositamente per chi si trovasse in questa situazione.
  Già con `conda` vi verrà più naturale fare buon uso degli _environments_. Non farlo potrebbe mettervi nei guai.
  Trovi nella [sezione apposita](https://github.com/romeorizzi/ROexamTesting/wiki/Utilizzare-gli-environments) una spiegazione efficace di cosa siano gli environments e del perchè tu debba attenerti scrupolosamente al loro impiego. 
  In questa pagina preferiamo tenere un profilo più schematico per guidarvi passo passo nelle installazioni.
  Ma è davvero importante tu raccolga tutta la consapevolezza che ruota attorno al concetto di environment prima di proseguire.
  Gli environment possono essere gestiti anche attraverso `virtualenv`, oppure `venv`, oppure `python -m`,
  tuttavia in questa guida opereremo sugli environments utilizzando il comando `conda`.
  Lo avrai a disposizione e potrai crearti i tuoi primi environments non appena ti sarai installato
  `conda` oppure `anaconda`.
  Con `anaconda` avrai inoltre a disposizione centinaia di pacchetti utili nelle matematiche, nelle science, e nell'ingegneria, ma anche `anaconda-navigator` che ti consentirà una gestione efficace di tutte queste risorse e degli environments attraverso cui gestirle anche senza dover ricorrere al termninale.  

Per installare Anaconda conduci i seguenti passi:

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

    ---
    **Attenzione:**

    Se hai Windows, devi aggiungere i seguenti 3 percorsi alla variabile d'ambiente di sistema `Path`:
    ```
    PERCORSO\anaconda3
    PERCORSO\anaconda3\Scripts
    PERCORSO\anaconda3\Library\bin
    ```

    dove `PERCORSO` indica la cartella dove si trova Anaconda (solitamente è qualcosa come `C:\Users\tuousername\anaconda3`).
    Per modificare `Path` fai (Sistema -> Impostazioni di sistema avanzate -> Variabili di ambiente -> Variabili di ambiente di sistema -> Selezionare Path e cliccare su Modifica).
    Trovi a questi link istruzioni più dettagliate e specifiche alla tua versione di Windows:
    [inglese](https://www.computerhope.com/issues/ch000549.htm), [italiano](http://new345.altervista.org/Dispense/Impostare_PATH_Win10.pdf),
    [italiano altri approcci](https://turbolab.it/windows-10/guida-windows-10-come-modificare-variabile-sistema-path-aggiungere-cartella-percorso-directory-variabile-ambiente-2560).
   ---


   ### Disinstallazione di Anaconda
- Anaconda richiede molto spazio ma la sua installazione è in tutto reversibile, con semplicità.
  _Anaconda si disinstalla infatti come un classico programma Windows._ 
 Tieni però presente che quando disinstallerai Anconda andrai automaticamente ad eliminare anche tutti gli environments che hai creato con `conda`. Ad ogni modo, puoi sempre scattarti un'istantanea di questi environments per poterli successivamente ripristinare così come li avevi lasciati. In questo modo, se vuoi recuperare degli spazi ma vuoi continuare a lavorare su alcuni di quei progetti, potrai installarti Conda o Miniconda invece che Anaconda, e successivamente riportarli in vita.


## Esecuzione Jupyter

   - Nella barra di ricerca di Windows cercare *Anaconda Navigator* ed eseguirlo.
   - Se tutto è andato bene si dovrebbe presentare una pagina simile a questa:
    ![image7](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/anaWind.PNG)


- Nella tab di Jupyter Notebook cliccare *Launch* per avviarlo

![image10](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/jupy.png)


## Cloning del repo e configurazione dell'environment
- Clonare la seguente repo [link]()
   - Cliccare su:

   ![image11](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/clone.png)
   - Copiare l'url che si presenta.
   - Nella cartella in cui si vuole clonare la repo cliccare il tasto destro del mouse e aprire Git bash
   - Digitare:
      ```bash
      git clone *link che avete appena copiato*
       ```
In alternativa, se non si vuole procedere con git clone, scaricare lo zip della repo e decomprimerla.
Nell'esempio, la cartella del repo è stata clonata sul Desktop.
   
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