# Index
[Introduzione](https://github.com/romeorizzi/ROexamTesting/wiki/#introduzione)

[Prerequisiti](https://github.com/romeorizzi/ROexamTesting/wiki/#prerequisiti)

[Enviroment](https://github.com/romeorizzi/ROexamTesting/wiki/#enviroment)

   - [Installazione](https://github.com/romeorizzi/ROexamTesting/wiki/#installazione)

   - [Esecuzione Jupyter](https://github.com/romeorizzi/ROexamTesting/wiki/#esecuzione-jupyter)

   - [Disinstallazione](https://github.com/romeorizzi/ROexamTesting/wiki/#disinstallazione)

  
[Configurazione dell'enviroment](https://github.com/romeorizzi/ROexamTesting/wiki/#configurazione-dell'enviroment)


[Conclusione](https://github.com/romeorizzi/ROexamTesting/wiki/#conclusione)
## Introduzione
Questa pagina ha lo scopo di illustrare come installare e configurare l'ambiente per l'esecuzione degli esercizi.

## Prerequisiti
- Python3 e Pip
- Per verificare se avete installato Python3 eseguire:
   ```bash
   python3 --version
   ``` 
   Se non li avete, installando Anaconda Navigator verranno installati in automatico
- Git

  Per verificare se lo avete installato eseguire:
   ```bash
   git --version
   ```
   Se il comando non presenta risultati vuol dire che non è installato git.
   ### Installazione Git

   #### Windows
   Scaricare l'eseguibile dal [link](http://gitforwindows.org/) ed eseguirlo

   #### Mac
   Scaricare il .dmg dal [link](https://sourceforge.net/projects/git-osx-installer/files/) ed eseguirlo

   #### Linux
   ```bash
   sudo apt install git
   ```
## Enviroment
- Jupyther notebook

   ## Installazione
    Installazione di Anaconda navigator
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

   ### Mac os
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

## Esecuzione Jupyter
   ### Windows
   - Nella barra di ricerca di Windows cercare *Anaconda Navigator* ed eseguirlo.
   - Se tutto è andato bene si dovrebbe presentare una pagina simile a questa:
    ![image7](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/anaWind.PNG)

   ### Mac 
   - Tra le applicazioni cercare ed eseguire *Anaconda Navigator*.
   - Se tutto è andato bene si dovrebbe presentare una pagina similie a questa:

   ![image8](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/anaLinux.PNG)

   ### Linux
   - Se sono tutto è andato bene nella *home* dovrebbe trovarsi una cartella chiamata *anaconda3*
   - Entrare in *anaconda3/bin*
   - Eseguire il seguente comando da terminale:
      ```bash
      ./anaconda-navigator
       ```
   - Si dovrebbe aprire una finestra similie a questa:
     ![image9](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/anaLinux.PNG)
  

- Nella tab di Jupyter Notebook cliccare *Launch* per avviarlo

![image10](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/jupy.png)

   ## Disinstallazione

   ## Windows:
   - Disinstallazione come un classico programma Windows.

   ## Mac
   - Disinstallazione come una classica applicazione Mac.

   ## Linux
   - Eseguire i seguenti comandi cartella dove si trova la directory *anaconda3*:
      ```bash
      conda install anaconda-clean
      anaconda-clean
      rm -rf ~/anaconda3
       ```
## Configurazione dell'enviroment
- Colonare la seguente repo [link]()
  - Cliccare su:

   ![image11](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/clone.png)
   - Copicare l'url che si presenta.
  #### Windows
  - Nella cartella in cui si vuole clonare la repo cliccare il tasto destro del mouse e aprire Git bash
  - Digitare:
      ```bash
      git clone *link che avete appena copiato*
       ```
   #### Linux/Mac
   - Aprire il terminale ed andare nella cartella in cui si vuole clonare la repo
  - Digitare:
      ```bash
      git clone *link che avete appena copiato*
       ```
- Se non si vuole procedere con git clone scaricare lo zip della repo e decomprimerla.
- Nell'esempio è stata cloanta la repo sul Desktop(Windows/Mac)/Scrivania(Linux)
   
   ### Windows
   - Chiudere tutte le finetre di Jupyter aperte.
   - Nella schermata principare di anaconda cliccare su *Launch* della tab *CMD.exe Prompt*

   ![image12](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/cmd.png)
   - Eseguire il seguente comando:
      ```bash
      pip install -r c:\Users\user_name\Desktop\ROexamTesting-maser\config\requirements.txt
       ```
      Dove *user_name* è da sostituire con il vostro nome utente che trovate a sinistra del cursore del terminale:

      ![image13](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/user.png)
      
      Il percorso considera la directory clonata sul Desktop.

      Nel caso fosse stata clonata in un altra cartella adattare il percorso di conseguenza.

   ### Mac
   - Chiudere tutte le finetre di Jupyter aperte e chiudere Anaconda Navigator.
   - Aprire il terminale
   - Eseguire il seguente comando per installare tutti i package necessari (comando eseguito dalla *home*):
      ```bash
      pip install -r Desktop/ROexamTesting-maser/config/requirements.txt
      ```
   ### Linux
   - Chiudere tutte le finetre di Jupyter aperte e chiudere Anaconda Navigator.
   - Aprire il terminale
   - Eseguire il seguente comando per installare tutti i package necessari (comando eseguito dalla *home*):
      ```bash
      pip install -r Scrivania/ROexamTesting-maser/config/requirements.txt
       ```

- Una volta installati i package tramite il requirements.txt è necessario abilitare le estensioni tramite il comando:
   ```bash
   pip install jupyter_contrib_nbextensions && jupyter contrib nbextension install --user
   ```
- Termita l'intallazione aprire Jupyter.
- Cliccare sulla tab:

![image15](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/nbext.png)

- Si aprirà una pagina simile a questa:
  
![image16](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/extension.PNG)

- Mettere la spunta sulle estensioni necessarie indicate nell'immagine sopra.
## Conclusione
- Muovendosi con il browser di Jupyter andare nella cartella *ROexamTesting-maser/graph* in cui si trova il Notebook .ipybn.

- Se tutto è andato a buon fine eseguendolo si dovrebbe aprire una schermata simile a questa:

![image14](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/exe.PNG)