# Index
[Wiki Home: Indicazioni generali, Richieste di aiuto e segnalazioni, Prime indicazioni per l'installazione](https://github.com/romeorizzi/ROexamTesting/wiki/#introduzione)

[Prerequisiti](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#prerequisiti)

[Installare Anaconda](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#installare-anaconda)

[Avviare Jupyter](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#avviare-jupyter)

[Come disinstallare Anaconda](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#come-disinstallare-anaconda)
  
[Clonare la repo](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#clonare-la-repo)

[Creare un environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#creare-un-environment)

[Attivare un environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#attivare-un-environment)

[Configurazione environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#configurazione-environment)

[Conclusione](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#conclusione)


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
   scarica l'eseguibile dal [link](http://gitforwindows.org/) ed eseguilo.
   Ricordati di scegliere la versione che ti offre il supporto del terminale perchè
   questo strumento ti sarà prezioso.

## Installare Anaconda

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
---
Se hai Windows, devi aggiungere i seguenti 3 percorsi alla variabile d'ambiente di sistema `Path`:
```
PERCORSO\anaconda3
PERCORSO\anaconda3\Scripts
PERCORSO\anaconda3\Library\bin
```
---

dove `PERCORSO` indica la cartella dove si trova Anaconda (solitamente è qualcosa come `C:\Users\tuousername\anaconda3`).
Per modificare `Path` fai (Sistema -> Impostazioni di sistema avanzate -> Variabili di ambiente -> Variabili di ambiente di sistema -> Selezionare Path e cliccare su Modifica).
Trovi a questi link istruzioni più dettagliate e specifiche alla tua versione di Windows:
[inglese](https://www.computerhope.com/issues/ch000549.htm), [italiano](http://new345.altervista.org/Dispense/Impostare_PATH_Win10.pdf),
[italiano altri approcci](https://turbolab.it/windows-10/guida-windows-10-come-modificare-variabile-sistema-path-aggiungere-cartella-percorso-directory-variabile-ambiente-2560).

   ### Come disinstallare Anaconda
- Anaconda richiede molto spazio ma la sua installazione è in tutto reversibile, con semplicità.
  _Anaconda si disinstalla infatti come un classico programma Windows._ 
 Tieni però presente che quando disinstallerai Anconda andrai automaticamente ad eliminare anche tutti gli environments che hai creato con `conda`. Ad ogni modo, puoi sempre scattarti un'istantanea di questi environments per poterli successivamente ripristinare così come li avevi lasciati. In questo modo, se vuoi recuperare degli spazi ma vuoi continuare a lavorare su alcuni di quei progetti, potrai installarti Conda o Miniconda invece che Anaconda, e successivamente riportarli in vita.


## Avviare Jupyter

   - Nella barra di ricerca di Windows cercare *Anaconda Navigator* ed eseguirlo.
   - Se tutto è andato bene si dovrebbe presentare una pagina simile a questa:
    ![image7](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/anaWind.PNG)


- Nella tab di Jupyter Notebook cliccare *Launch* per avviarlo

![image10](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/jupy.png)


## Clonare la repo
   - Apri un terminale e portati nella cartella dove vuoi clonare la repo
   - Digita:
      ```bash
      git clone https://github.com/romeorizzi/ROexamTesting
       ```

  Più in generale, per clonare una qualsiasi repo come`ROexamTesting`,
  nella [sua pagina su GitHub](https://github.com/romeorizzi/ROexamTesting) 
  clicca sul bottone verde "Clone or Download" (incorniciato in rosso):

   ![image11](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/clone.png)
  e copiati (basta pigiare il testo apposito) l'URL che si presenta.
  Aprire poi il terminale e nella cartella in cui vuoi clonare la repo
  digiti:
      ```bash
      git clone *link che avete appena copiato*
      ```
  dove per far apparire il *link che avete appena copiato*
  ti è bastato usare la combinazione `Ctrl-Shift-V`.

	   	   
In alternativa, se non si vuole procedere con git clone, scaricare lo zip della repo e decomprimerla.
Nell'esempio, la cartella del repo è stata clonata sul Desktop. (_Nota:_ Quando la repo è ottenuta scaricando lo zip da GitHub e decomprimendolo, ne andrà poi subito cambiato il nome da `ROexamTesting-master` a `ROexamTesting`.)

## Creare un environment

Lanciando da terminale il comando:

```
conda env list
```

scopri la lista dei tuoi environment attuali.

Per creare il tuo environment per l'esame di Ricerca Operativa:

```
conda create --name ROexam
```

Se vuoi controllare che abbia funzionato lista di nuovo i tuoi environment attuali e vedi se è stato aggiunto.

Se è stato aggiunto al ventaglio dei tuoi environment sei a cavallo:
ogni tua installazione e configuazione futura non potrà più creare alcun conflitto
con altre configurazioni od installazioni sulla tua macchina nè essere disturbata da queste.
L'environment `ROexam` isolerà lo spazio che ti sei predisposto per l'esame dal resto della tua macchina,
proteggendolo e proteggendo la tua macchina da esso.

Ricordati solo di attivarlo sempre ogni volta che ti accingi ad utilizzarlo.

## Attivare un environment

Da terminale l'attivazione si fà semplice e chiara con:

```
conda activate ROexam
```

Vedi come cambia il prompt? Serve perchè tu abbia sempre presente da che environment tu lanci i tuoi comandi ed applicazioni. Facci quindi attenzione.

L'attivazione e selezione di un particolare environment può anche essere fatta da dentro `Jupyther`, in particolare se utilizzi `JupytherLab` (interfaccia più evoluta per i Jupyther Notebooks che ti consigliamo di utilizzare non appena avrai acquisito una comprensione base di cosa siano i Jupyther Notebooks) e, in modo ancora più agevole, da dentro `Anaconda`.
Di fatto ti consigliamo di utilizzare o il terminale o `Anaconda`, da `Jupyther` le cose non sono sempre quelle che sembrano.

## Creare un environment

Apri un terminale e da esso lancia il comando:

```
conda env list
```

scopri la lista dei tuoi environment attuali.

Per creare il tuo environment per l'esame di Ricerca Operativa:

```
conda create --name ROexam
```

Se vuoi controllare che abbia funzionato lista di nuovo i tuoi environment attuali e vedi se è stato aggiunto.

Se è stato aggiunto al ventaglio dei tuoi environment sei a cavallo:
ogni tua installazione e configuazione futura non potrà più creare alcun conflitto
con altre configurazioni od installazioni sulla tua macchina nè essere disturbata da queste.
L'environment `ROexam` isolerà lo spazio che ti sei predisposto per l'esame dal resto della tua macchina,
proteggendolo e proteggendo la tua macchina da esso.

Ricordati solo di attivarlo sempre ogni volta che ti accingi ad utilizzarlo.

## Attivare un environment

Da terminale l'attivazione si fà semplice e chiara con:

```
conda activate ROexam
```

Vedi come cambia il prompt? Serve perchè tu abbia sempre presente da che environment tu lanci i tuoi comandi ed applicazioni. Facci quindi attenzione.

L'attivazione e selezione di un particolare environment può anche essere fatta da dentro `Jupyther`, in particolare se utilizzi `JupytherLab` (interfaccia più evoluta per i Jupyther Notebooks che ti consigliamo di utilizzare non appena avrai acquisito una comprensione base di cosa siano i Jupyther Notebooks) e, in modo ancora più agevole, da dentro `Anaconda`.
Di fatto ti consigliamo di utilizzare o il terminale o `Anaconda`, da `Jupyther` le cose non sono sempre quelle che sembrano.




## Configurazione environment

   - Chiudere tutte le finestre di Jupyter aperte.
   - Nella schermata principale di Anaconda cliccare su *Launch* della tab *CMD.exe Prompt*

   ![image12](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/cmd.png)
   - Attiva l'environment che vuoi configurare (`ROexam`).
   - Esegui il seguente comando:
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
