# Organizzazione della Wiki ROexamTesting

Questa Wiki è organizzata su più pagine come da seguente elenco.

- [Home](https://github.com/romeorizzi/ROexamTesting/wiki/Home)

- [Guida alle installazioni su Linux](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux)

- [Guida alle installazioni su Mac](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac)

- [Guida alle installazioni su Windows](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows)

- <strong>[Guida alle installazioni su Windows senza terminale (da tenere come seconda scelta)](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows-senza-terminale)</strong>

Sei sulla pagina `Guida alle installazioni su Windows senza terminale` della presente Wiki (che infatti appare in bold). L'[indice della presente pagina](#indice-di-questa-pagina) è in calce al documento.
___   



# Index
[Wiki Home: Indicazioni generali, Richieste di aiuto e segnalazioni, Prime indicazioni per l'installazione](https://github.com/romeorizzi/ROexamTesting/wiki/#introduzione)

[Prerequisiti](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#prerequisiti)

[Installare Anaconda](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#installare-anaconda)

[Avviare Jupyter](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#avviare-jupyter)

[Come disinstallare Anaconda](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#come-disinstallare-anaconda)
  
[Clonare la repo](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#clonare-la-repo)

[Creare un environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#creare-un-environment)

[Rimozione di un environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows/#rimozione-di-un-environment)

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
  Per clonare una qualsiasi repo come`ROexamTesting`,
  nella [sua pagina su GitHub](https://github.com/romeorizzi/ROexamTesting) 
  clicca sul bottone verde "Clone or Download" (incorniciato in rosso):

   ![image11](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/clone.png)

Scaricare lo zip della repo e decomprimerla.
Nell'esempio, la cartella del repo è stata clonata sul Desktop. (_Nota:_ Quando la repo è ottenuta scaricando lo zip da GitHub e decomprimendolo, ne andrà poi subito cambiato il nome da `ROexamTesting-master` a `ROexamTesting`.)

## Creare un environment

- Da Anaconda Navigator guardando sulla sinistra troveremo una serie di tab, tra cui ci sarà *Enviroments*
- Cliccandoci ci verranno mostrati gli ambineti che abbiamo creato; al momento si dovrebbe presentare una situazione simile a questa:

![image18](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/EnvWindows.PNG)

- Clicchiamo sul tasto *Create* e diamo il nome di ROexam.

![image18](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/CreateEnvWin.png)

- Se tutto è andato bene dovrebbe aggiungersi alla lista

![image18](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/RoexamEnv.PNG)

Se è stato aggiunto al ventaglio dei tuoi environment sei a cavallo:
ogni tua installazione e configuazione futura non potrà più creare alcun conflitto
con altre configurazioni od installazioni sulla tua macchina nè essere disturbata da queste.
L'environment `ROexam` isolerà lo spazio che ti sei predisposto per l'esame dal resto della tua macchina,
proteggendolo e proteggendo la tua macchina da esso.




## Attivare un environment

- L'enviroment è già attivo nel momento in cui viene creato
- Nel caso non lo sia, verificare che nella sezione *Enviroments* l'ambiente che abbiamo creato (ROexam) abbia il sinbolo di "play". 
- Se non lo avesse, basta cliccare sull'nome ROexam e si selezionerà l'ambiente. 


## Rimozione di un Environment

- Basta cliccare il tasto *Remove* a fianco del tasto *Create*

> :warning: **Se operi su Windows**: Purtroppo il comando `conda env remove` non è implementato correttamente su Windows e nel momento della rimozione dell'ambiente non viene cancellata la cartella legata all'env. Successivamente, ricreando l'ambiente con lo stesso nome, si andrà incontro ad antipatici malfunzionamenti. Per rimediare a questo pasticcio, se operi su Windows, ricordati di rimuovere tu a mano la cartella `C:\Users\nome_utente\anaconda3\envs\nome_environment_rimosso`. Solo dopo aver fatto questo si può ricreare l'ambiente e l'installazione procederà pulita.

> :idea: **Creazione e Distruzione (la Danza Cosmica di Shiva)**: Rimuovere un environment fa parte di un normale flusso creativo e non significa necessariamente che quell'environment non ci interessi più ma indicarne piuttosto la vitalità. Potrà infatti convenirti rimuovere e ricreare un environment
ogniqualvolta vorrai reimpostarlo da capo. E' questa la cosa più semplice da fare dopo averlo messo fuori briscola sperimentando od installando nuovi pacchetti.


## Configurazione environment

   - Per la configurazione è necessario usare brevemente il terminale.
   - Dalla tab *Enviroments* cliccare sul tasto "play" e selezionare *Open terminal*

   ![image12](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/CmdWinG.png)

   - Portati nella sottocartella `config` della cartella `ROexamTesting` che hai clonato in locale.
     Per spostarti da una cartella all'altra il comando è `cd` il cui uso per altro immediato lo puoi trovare illustrato un pò ovunque in internet,
	 ed [in particolare quì](https://www.digitalcitizen.life/command-prompt-how-use-basic-commands).
     Se invece non hai idea di dove possa essere finita la cartella `ROexamTesting`, per ritrovarla puoi utilizzare `Esplora Risorse` di `Windows`, dove puoi impostare la ricerca della cartella o del file `requirements.txt` disposto dentro la sua sottocartella `config`.
	 E' comunque probabile che il percorso della cartella sia `c:\Users\user_name\Desktop\ROexamTesting\config`, dove *user_name* è da sostituire con il vostro nome utente che trovate a sinistra del cursore del terminale:

      ![image13](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/user.png)

   - Da dentro la cartella `\ROexamTesting\config\`,
     dopo aver controllato che l'environment `ROexam`
	 sia attivo, esegui il seguente comando:
      ```bash
      pip install --ignore-installed -r requirements.txt
       ```
     Se preferisci, puoi lanciare il comando da qualsiasi luogo specificando però il percorso completo come segue:
      ```bash
      pip install --ignore-installed -r c:\Users\user_name\Desktop\ROexamTesting\config\requirements.txt
       ```
	  Di nuovo abbiamo quì assunto che la cartella `ROexamTesting` sia stata clonata sul Desktop (nel mondo Windows è probabile finisca lì) e devi adattare dove abbiamo scritto *user_name* come da caso tuo.
	  
- Una volta installati i package elencati in `requirements.txt` è necessario abilitare le estensioni tramite il comando:
   ```bash
   pip install jupyter_contrib_nbextensions && jupyter contrib nbextension install --user
   ```
- Una volta termita l'installazione chiudere il termiale.
- Andare nella tab *Home* ed installare ed avviare Jupyter.
- Se tutto è andato correttamente dovresti trovare questa tab, quindi cliccandoci si possono abilitare le estensioni:

![image15](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/nbext.png)

- Si aprirà una pagina simile a questa:
  
![image16](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/extension.PNG)

Se nel tuo caso nessuna delle estensioni in questa tabella risulta ceccata,
la causa più ovvia è che dovresti dececcare la box
"disable configuration for nbextensions without explicit compatibility (they may break your notebook environment, but can be useful to show for nbextension development)"
collocata subito sopra la tabella.
Non preoccuparti del fatto che quando cliccherai su tale box vi avviserà che delle estensioni potrebbero dare problemi,
non sarà il nostro caso con queste estensioni.

Quando invece tale Box è vuota, ossia le estensioni non sono disabilitate,
ma nella tua tabella dovessero mancare alcune delle estensioni tra quelle che vedete quì ceccate nella nostra,
la causa potrebbe essere che, al momento dell'installazione di alcuni dei pacchetti richiesti,
si è verificata mancanza di connettività nella rete da chi doveva fornirli (tali provider che forniscono pacchetti vengono, in gergo,
chiamati canali) fino a tè, oppure che i canali che rendono disponibili quei pachetti non sono presenti nella tua lista di canali tra cui conda o pip devono/possono cercare.
Una tale situazione è descritta nella [sezione "Utilizzare gli environments"](https://github.com/romeorizzi/ROexamTesting/wiki/Utilizzare-gli-environments) di questo Wiki.
Nel primo caso ti basterà riprovare più tardi, rieseguendo, sempre con l'environment attivo, il comando

```bash
pip install --ignore-installed -r c:\Users\user_name\Desktop\ROexamTesting\config\requirements.txt
```
Cosa che per altro potrà aiutarti a realizzare che non tutto è stato installato dato che ora molto meno verrà scritto a monitor.
Se così potresti individuare subito il pacchetto che ti manca, senza bisogno di fare ricerche in internet
come esemplificato nella [sezione "Utilizzare gli environments"](https://github.com/romeorizzi/ROexamTesting/wiki/Utilizzare-gli-environments). 

Individuato infine il pacchetto mancante, ed aggiunto il canale,
potrai ancora una volta rilanciare

```bash
pip install --ignore-installed -r c:\Users\user_name\Desktop\ROexamTesting\config\requirements.txt
```

per ultimare ogni installazione.


Se però incontri difficoltà e resti che non sai come fare, please, chiedici aiuto. Non rimanere bloccato per questo.

<!---
## Conclusione
- Muovendosi con il browser di Jupyter andare nella cartella *ROexamTesting/graph* in cui si trova il Notebook .ipybn.

- Alla prima apertura dovrai dire che il notebook è `trust` per consentire che il codice `javascript` che gestisce l'interattività possa girare. (Si veda ad esempio le due figure sotto che concludono il presente documento).

- Se tutto è andato a buon fine, eseguendolo si dovrebbe aprire una schermata simile a questa:

![image14](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/exe.PNG)

- Se ti trovi in difficoltà non esitare a chiedere aiuto. Non rimanere bloccato per questo.

![image15](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/trust.jpeg)

![image16](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/trust2.jpeg)
-->


___
# Indice di pagina

Sei sulla pagina `Guida alle installazioni su Windows senza il terminale` della presente Wiki. Ecco l'indice della sezioni di questa pagina:


Vai all'[elenco della pagine](#organizzazione-della-wiki-roexamtesting) posto ad inizio pagina per la navigazione oppure alla [Wiki Home](https://github.com/romeorizzi/ROexamTesting/wiki/#introduzione) con le indicazioni generali e le prime indicazioni per l'installazione.

