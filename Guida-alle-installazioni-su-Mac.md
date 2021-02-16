# Organizzazione della Wiki ROexamTesting

Questa Wiki è organizzata su più pagine come da seguente elenco.

- [Home](https://github.com/romeorizzi/ROexamTesting/wiki/Home)

- [Guida alle installazioni su Linux](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux)

- <strong>[Guida alle installazioni su Mac](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac)</strong>

- [Guida alle installazioni su Windows](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows)

- [Guida alle installazioni su Windows senza terminale (da tenere come seconda scelta)](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows-senza-terminale)

Sei sulla pagina `Guida alle installazioni su Mac` della presente Wiki (che infatti appare in bold). L'[indice della presente pagina](#indice-di-questa-pagina) è in calce al documento.
___   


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
   Per installarlo scarica il .dmg dal [link](https://sourceforge.net/projects/git-osx-installer/files/) ed eseguilo.

## Installare Anaconda

  Anche se non strettamente necessario vi consigliamo di installare Anaconda e, per chi fosse impacciato col terminale, di muovervi da Anaconda Navigator. Per chi avesse problemi di spazio, consigliamo `conda`, la versione mignon di `anaconda` pensata appositamente per chi si trovasse in questa situazione.
Già con `conda` vi verrà più naturale fare buon uso degli _environments_ (non farlo potrebbe mettervi nei guai).
Trovi nella [sezione apposita](https://github.com/romeorizzi/ROexamTesting/wiki/Utilizzare-gli-environments) una spiegazione efficace di cosa siano gli environments e del perchè tu debba attenerti scrupolosamente al loro impiego. 
In questa pagina preferiamo tenere un profilo più schematico per guidarvi passo passo nelle installazioni.
Ma è davvero importante tu raccolga tutta la consapevolezza che ruota attorno al concetto di environment prima di proseguire.

Gli environment possono essere gestiti anche attraverso `virtualenv`, oppure `venv`, oppure `python -m`, tuttavia in questa guida opereremo sugli environments utilizzando il comando `conda`. Lo avrai a disposizione e potrai crearti i tuoi primi environments non appena ti sarai installato `conda` oppure `anaconda`.
Con `anaconda` avrai inoltre a disposizione centinaia di pacchetti utili nelle matematiche, nelle science, e nell'ingegneria, ma anche `anaconda-navigator` che ti consentirà una gestione efficace di tutte queste risorse e degli environments attraverso cui gestirle anche senza dover ricorrere al termninale.  

### Mac OS

- Scaricare l'eseguibile per Python 3.7 dalla pagina ufficiale di Anaconda [link](https://www.anaconda.com/products/individual):

![image5](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/mac.PNG)

- Seguire la procedura di installazione simile a quella per sistemi Windows.

   ### Come disinstallare Anaconda
- Anaconda richiede molto spazio ma la sua installazione è in tutto reversibile, con semplicità.
_Anaconda si disinstalla come una classica applicazione Mac._ Tieni però presente che quando disinstallerai Anconda andrai automaticamente ad eliminare anche tutti gli environments che hai creato con `conda`. Ad ogni modo, puoi sempre scattarti un'istantanea di questi environments per poterli successivamente ripristinare così come li avevi lasciati. In questo modo, se vuoi recuperare degli spazi ma vuoi continuare a lavorare su alcuni di quei progetti, potrai installarti Conda o Miniconda invece che Anaconda, e successivamente riportarli in vita.


## Avviare Jupyter
   - Tra le applicazioni cercare ed eseguire *Anaconda Navigator*.
   - Se tutto è andato bene si dovrebbe presentare una pagina similie a questa:

   ![image8](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/anaLinux.PNG)


- Nella tab di Jupyter Notebook cliccare *Launch* per avviarlo

![image10](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/jupy.png)

  - In alternativa a tutto questo, e non serve avere Anaconda, dal terminale, già dentro nell'environment `ROexam` e meglio se dalla cartella `ROexamTesting`, puoi immettere:
      ```bash
      jupyter-notebook
       ```
    *Nota:* Quando sei sul terminale l'environment in cui ti trovi resta segnalato tra parentesi all'estrema sinistra della riga di comando, a sinistra del classico prompt.

## Clonare la repo
   - Apri un terminale e portati nella cartella dove vuoi clonare la repo
   - Digita:
      ```bash
      git clone https://github.com/romeorizzi/ROexamTesting
       ```

  Più in generale, per clonare una qualsiasi repo come`ROexamTesting`, nella [sua pagina su GitHub](https://github.com/romeorizzi/ROexamTesting) clicca sul bottone verde "Clone or Download" (incorniciato in rosso):

   ![image11](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/clone.png)
  e copiati (basta pigiare il testo apposito) l'URL che si presenta. Aprire poi il terminale e nella cartella in cui vuoi clonare la repo
  digiti:
      ```bash
      git clone *link che avete appena copiato*
      ```
  dove per far apparire il *link che avete appena copiato*  ti è bastato usare la combinazione `Ctrl-Shift-V`.
	   
	   
In alternativa, se non vuoi procedere con `git clone`, scarica lo zip della repo e decomprimilo. Nell'esempio la cartella del repo è stata clonata sul Desktop. (_Nota:_ Quando la repo è ottenuta scaricando lo zip da GitHub e decomprimendolo, ne andrà poi subito cambiato il nome da `ROexamTesting-master` a `ROexamTesting`.)

## Creare un environment

Apri una finestra di terminale e lancia il comando:

```
conda env list
```

per scoprire la lista dei tuoi environment attuali.

Per creare il tuo environment per l'esame di Ricerca Operativa, esegui il seguente comando:

```
conda create --name ROexam python=3.7
```

Se vuoi controllare che abbia funzionato, elenca di nuovo i tuoi environment attuali e controlla se sia stato aggiunto.

Se è stato aggiunto al ventaglio dei tuoi environment sei a cavallo: ogni tua installazione e configurazione futura non potrà più creare alcun conflitto con altre configurazioni o installazioni sulla tua macchina né essere disturbata da queste. L'environment `ROexam` infatti isolerà lo spazio che ti sei predisposto per l'esame dal resto della tua macchina, proteggendolo e a sua volta proteggendo la tua macchina da esso.
Ricordati solo di attivarlo sempre ogni volta che ti accingi a utilizzarlo.

## Attivare un environment

Da terminale l'attivazione si fa semplice e chiara con:

```
conda activate ROexam
```

Vedi come cambia il prompt? Serve perchè tu abbia sempre presente da quale environment tu lanci i tuoi comandi ed applicazioni. Facci quindi attenzione.

L'attivazione e selezione di un particolare environment può anche essere fatta da dentro `Jupyter`, in particolare se utilizzi `JupyterLab` (interfaccia più evoluta per i Jupyter Notebooks che ti consigliamo di utilizzare non appena avrai acquisito una comprensione base di cosa siano i Jupyter Notebooks) e, in modo ancora più agevole, da dentro `Anaconda`. Di fatto ti consigliamo di utilizzare o il terminale o `Anaconda`, poiché nel gestire gli environment da `Jupyter` le cose non sono sempre quelle che sembrano.


## Rimozione di un Environment

A esame superato, da terminale potrai fare:

```
conda env remove -n ENV_NAME
```

con `ENV_NAME` pari a `ROexam`.

E tuttavia l'utilità di rimuovere un environment va ben oltre quella bella soddisfazione che ti potrai prendere.

Potrà infatti convenirti rimuovere e ricreare un environment ogniqualvolta vorrai reimpostarlo da capo. E' questa la cosa più semplice da fare dopo averlo messo fuori briscola sperimentando o installando nuovi pacchetti.

Nota: affinché il comando `conda env remove` vada in porto, l'environment in questione non deve essere quello attivo in quel momento.


## Configurazione environment

   - Chiudere tutte le finestre di Jupyter aperte e chiudere Anaconda Navigator.
   - Aprire il terminale
      - Portati nella sottocartella `config` della cartella `ROexamTesting` che hai clonato in locale.
     Per spostarti da una cartella all'altra, il comando è `cd` il cui uso per altro immediato lo puoi trovare illustrato un po' ovunque in internet,
	 ed [in particolare quì](https://www.macworld.com/article/2042378/master-the-command-line-navigating-files-and-folders.html).
     Se invece non hai idea di dove possa essere finita la cartella `ROexamTesting`, per ritrovarla puoi utilizzare [`Spotlight di MacOSFinder`](https://www.macitynet.it/spotlight-scorciatoie-tastiera-per-trovare-file-cartelle-mac/#:~:text=Spotlight%3A%20due%20scorciatoie%20per%20trovare%20file%20e,su%20Mac%20in%20tempo%20zero&text=Spotlight%20%C3%A8%20una%20benedizione%20di,cartella%20conservata%20sul%20disco%20fisso.), dove puoi impostare la ricerca della cartella o del file `requirements.txt` disposto dentro la sua sottocartella `config`.
	 È comunque probabile che il percorso della cartella sia `Desktop/ROexamTesting/config` oppure `Downloads/ROexamTesting/config`.
	 
   - Da dentro la cartella `\ROexamTesting\config\`, esegui il seguente comando:
      ```bash
      pip install --ignore-installed -r requirements.txt
       ```
     Se preferisci, puoi lanciare il comando semplicemente dalla tua *home* specificando però il percorso relativo a dove sei (la *home*) come segue:
      ```bash
      pip install --ignore-installed -r Desktop/ROexamTesting/config/requirements.txt
       ```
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
  
![image](./figs/photo_2021-02-12_10-55-45.jpg)

Se nel tuo caso nessuna delle estensioni in questa tabella risulta abilitata, la causa più ovvia è che dovresti disabilitare la box
"disable configuration for nbextensions without explicit compatibility (they may break your notebook environment, but can be useful to show for nbextension development)" collocata subito sopra la tabella.
Non preoccuparti del fatto che quando cliccherai su tale box ti avviserà che delle estensioni potrebbero dare problemi: non sarà il nostro caso con le estensioni che ci servono.

Quando invece tale box è vuota, ossia le estensioni non sono disabilitate, ma nella tua tabella dovessero mancare alcune delle estensioni tra quelle che vedi qui selezionate, la causa potrebbe essere che al momento dell'installazione di alcuni dei pacchetti richiesti si è verificata mancanza di connettività nella rete da chi doveva fornirli (tali provider che forniscono pacchetti vengono, in gergo,
chiamati canali) fino a te, oppure che i canali che rendono disponibili quei pacchetti non sono presenti nella tua lista di canali tra cui conda o pip devono/possono cercare. Una tale situazione è descritta nella [sezione "Utilizzare gli environments"](https://github.com/romeorizzi/ROexamTesting/wiki/Utilizzare-gli-environments) di questo Wiki.
Nel primo caso ti basterà riprovare più tardi, rieseguendo, dalla *home* e con l'environment attivo, il comando

```bash
pip install --ignore-installed -r Desktop/ROexamTesting/config/requirements.txt
```

Cosa che per altro potrà aiutarti a realizzare che non tutto è stato installato dato che ora molto meno verrà scritto a monitor.

Se così potresti individuare subito il pacchetto che ti manca, senza bisogno di fare ricerche in internet
come esemplificato nella [sezione "Utilizzare gli environments"](https://github.com/romeorizzi/ROexamTesting/wiki/Utilizzare-gli-environments). 

Individuato infine il pacchetto mancante, e aggiunto il canale,
potrai ancora una volta rilanciare

```bash
pip install --ignore-installed -r Desktop/ROexamTesting/config/requirements.txt
```

per ultimare ogni installazione.


Se però incontri difficoltà e non sai come fare, chiedici aiuto: non devi rimanere bloccato per questo.

<!---
## Conclusione
- Muovendoti con il browser di Jupyter, vai nella cartella *ROexamTesting/test_notebook/* in cui si trovano alcuni fogli Jupyter da testare con estensione .ipybne prova ad aprirne uno.

- Alla prima apertura dovrai dire che il notebook è `trust` per consentire che il codice `javascript` che gestisce l'interattività possa girare. (Si veda ad esempio le due figure sotto che concludono il presente documento).

- Se tutto è andato a buon fine, eseguendolo dovrebbe aprirsi una schermata simile a questa:

![image14](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/exe.PNG)

![image15](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/trust.jpeg)

![image16](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/trust2.jpeg)
-->


___
# Indice di pagina

Sei sulla pagina `Guida alle installazioni su Mac` della presente Wiki. Ecco l'indice della sezioni di questa pagina:

# Index
[Wiki Home: Indicazioni generali, Richieste di aiuto e segnalazioni, Prime indicazioni per l'installazione](https://github.com/romeorizzi/ROexamTesting/wiki/#introduzione)

[Prerequisiti](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac/#prerequisiti)

[Installare Anaconda](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac/#installare-anaconda)

[Avviare Jupyter](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac/#avviare-jupyter)

[Come disinstallare Anaconda](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac/#come-disinstallare-anaconda)
  
[Clonare la repo](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac/#clonare-la-repo)

[Creare un environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac/#creare-un-environment)

[Rimozione di un environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac/#rimozione-di-un-environment)

[Attivare un environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac/#attivare-un-environment)

[Configurazione environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac/#configurazione-environment)

[Conclusione](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac/#conclusione)

Vai all'[elenco della pagine](#organizzazione-della-wiki-roexamtesting) posto ad inizio pagina per la navigazione oppure alla [Wiki Home](https://github.com/romeorizzi/ROexamTesting/wiki/#introduzione) con le indicazioni generali e le prime indicazioni per l'installazione.

