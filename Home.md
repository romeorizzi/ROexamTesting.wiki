# Index
[Introduzione](https://github.com/romeorizzi/ROexamTesting/wiki/#introduzione)

[Prerequisiti](https://github.com/romeorizzi/ROexamTesting/wiki/#prerequisiti)

[Enviroment](https://github.com/romeorizzi/ROexamTesting/wiki/#prerequisiti)

   - [Installazione](https://github.com/romeorizzi/ROexamTesting/wiki/#prerequisiti)
     - Windows
     - Mac
     - Linux
   - [Esecuzione Jupyter](https://github.com/romeorizzi/ROexamTesting/wiki/#prerequisiti)
     - Windows
     - Mac
     - Linux
   - [Disinstallazione](https://github.com/romeorizzi/ROexamTesting/wiki/#prerequisiti)
     - Windows
     - Mac
     - Linux
  
[Configurazione dell'enviroment](https://github.com/romeorizzi/ROexamTesting/wiki/#prerequisiti)
     - Windows
     - Mac
     - Linux

[Conclusione](https://github.com/romeorizzi/ROexamTesting/wiki/#prerequisiti)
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
   Se non da risultati non è installato git.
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
      ![image]()
    - Per sistemi 32 bit cliccare:
    - Eseguire il file .exe appena scaricato e avviare la fase di installazione.
    - Nella finestra in cui viene chiesto se aggiungere il path lasciare: Foto della finestra path. 
    - Procedere premendo il tasto **install**
    - Verrà chiesto di installare opzionalemnte PyCharm, cliccare su bottone **next** per non installarlo.
    - Finire la procedura di installazione.

   ### Mac os
   - Scaricare l'eseguibile per Python 3.7 dalla pagina ufficiale di Anaconda [link](https://www.anaconda.com/products/individual): foto
   - Seguire la procedura di installazione simile a quella per sistemi Windows.

    ### Linux

   - Scaricare l'eseguibile per Python 3.7 dalla pagina ufficiale di Anaconda [link](https://www.anaconda.com/products/individual): foto 
   - Andare nella directory in cui è stato scaricato lo script ed aprire il terminale (click destro -> Apri nel terminale)
   - Eseguire lo script bash con il comando (la verisone di Anaconda potrebbe essere diversa):
      ```bash
      bash Anaconda3-2020.02-Linux-x86_64.sh
       ```
   - Avviare la procedura di installazione.
   - Quando viene chiesto:
   - foto
      premere **Enter** (al posto di *user* sarà presente il vostro nome utente)
   - Procedere con l'installazione, appena verrà chiesto:
   - foto
      scrivere **yes** e premere **Enter**
   - Aggiornare il bashrc con il comando:
      ```bash
      source ~/.bashrc
       ```