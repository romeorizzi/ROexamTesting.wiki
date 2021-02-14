# Organizzazione della Wiki ROexamTesting

Questa Wiki è organizzata su più pagine come da seguente elenco.

- [Home](https://github.com/romeorizzi/ROexamTesting/wiki/Home)

- <strong>[Guida alle installazioni su Linux](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux)</strong>

- [Guida alle installazioni su Mac](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Mac)

- [Guida alle installazioni su Windows](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows)

- [Guida alle installazioni su Windows senza terminale (tienila come seconda scelta)](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Windows-senza-terminale)

Sei sulla pagina `Guida alle installazioni su Linux` della presente Wiki (che infatti appare in bold). L'[indice della presente pagina](#indice-di-questa-pagina) è in calce al documento.
___   

## Prerequisiti
- `python3`
    - Per verificare se `python3` è installato sulla tua macchina, da terminale esegui:
      ```bash
      python3 --version
      ``` 
    
    <details><summary>Come installare `python3` se non è installato</summary>

     Suggeriamo di installarlo dal [PPA deadsnakes](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa") immettendo i seguenti comandi:
     ```bash
     sudo add-apt-repository ppa:deadsnakes/ppa
     sudo apt-get update
     sudo apt-get install python3.7
     ```
     L'utilizzo di un PPA è im linea di massima preferibile poiché significa avere predisposto la linea per aggiornamenti del pacchetto.
     Se non li avete, installando `anaconda` o `conda` come spiegato più sotto, cosa che comunque vi consigliamo di fare, verranno installati entrambi in automatico.

     Questo approccio dovrebbe essere percorribile su quasi tutte le distribuzioni di Linux. Se nel tuo caso non funziona prova a consultare la [Python3 Installation & Setup Guide di RealPython](https://realpython.com/installing-python/#how-to-install-python-on-linux).

     In realtà l'installazione di `python3` ed anche quella di `pip` potranno essere sempre perseguite internamente agli environment `conda` che gestiremo di seguito. Ma è preferibile averne una buona istallazione di partenza ed indipendente da `conda`.
    </details>  
- `git`
    - Per verificare se `git` è installato sulla tua macchina, da terminale esegui:
      ```bash
      git --version
      ``` 
    
    <details><summary>Come installare `git` se non è installato</summary>

     Se sei su Ubuntu immetti da terminale:

     ```bash
     add-apt-repository ppa:git-core/ppa
     apt update
     apt install git
     ```
     In questo modo avrete anche inserito il collegamento al PPA ufficiale che fornisce sempre l'ultima versione stabile ed il vostro sistema verrà tenuto aggiornato. 

     Altrimenti, e a prescindere dalla tua piattaforma (Linux, Mac, Windows, ...) la [pagina per il download](https://git-scm.com/download/linux) della [Git Community](https://git-scm.com/community) ti darà le migliori ed aggiornate istruzioni su come installare git sulla tua specifica macchina.

     Le migliori istruzioni sono sempre quelle ufficiali, ma se preferisci l'italiano puoi seguire le [Istruzioni per installare git sulla tua macchina offerte dal sito HTML.it](https://www.html.it/pag/53180/installazione-di-git/)
    </details>  
___
## Installare Anaconda

  Ci servirà `conda`, il gestore di pacchetti universale sui linguaggi. Si può ottenere sia come parte della [distribuzione Miniconda](https://docs.conda.io/en/latest/miniconda.html) che come parte della [distribuzione Anaconda](https://www.anaconda.com/). La prima è minimale e la seconda estesa.
  
  <details><summary>Anaconda o Miniconda? Quale scegliere?</summary>

   Se non avete particolari problemi di spazio è consigliabile la seconda per non dover poi aggiungere uno ad uno pacchetti che ci serviranno (o potrebbero servire a voi in futuro) ma anche per avere da subito delle utility che promuoveranno la vostra esplorazione di questo mondo. Ad esempio, specie per chi fosse impacciato col terminale, l'Anaconda Navigator potrebbe diventare la cabina di controllo da cui partire per le vostre missioni.
   Chi avesse problemi di spazio dovrà e potrà accontentarsi di Miniconda e poi aggiungere uno ad uno i pacchetti e i software che gli serviranno (incluso anche l'Anaconda Navigator, come ogni altra risorsa presente od acquisibile da Anaconda).
  </details>

  ___
  <details><summary>Ma `conda` mi è davvero necessario?</summary>

   Sì, e quindi la scelta è semplice: se hai spazio installati Anaconda, altrimenti Miniconda.
   Ma se ti sei fatto questa domanda forse dobbiamo sottolineare alcuni concetti che rischi di sottovalutare. 
   Con `conda` vi verrà più naturale fare buon uso degli _environments_ (vi ricordiamo che il non farlo è il principio di grossi guai nella consistenza delle installazioni) ma potrete anche integrare pacchetti di altri linguaggi, in particolare tutti i pacchetti di SciPy che sono una grande risorsa per ogni matematico e data scientist. Noi stessi utilizziamo volentieri dei pacchetti di SciPy dentro i nostri Notebooks perché offrono funzionalità davvero interessanti ed è anche piacevole poter liberamente esplorare queste notevoli potenzialità. Trovi nella [sezione apposita](https://github.com/romeorizzi/ROexamTesting/wiki/Utilizzare-gli-environments) (o se effettui delle ricerche libere in internet) una spiegazione efficace di cosa siano gli environments e del perché tu debba attenerti scrupolosamente al loro impiego. 
   In questa pagina preferiamo tenere un profilo più schematico per guidarvi passo passo nelle installazioni.
   Ma è davvero importante tu raccolga tutta la consapevolezza che ruota attorno al concetto di environment prima di proseguire.
   Gli environment possono essere gestiti anche attraverso `virtualenv`, oppure `venv`, oppure `pip`, oppure con `python -m`, tuttavia in questa guida, per tutte le ragioni accennate sopra, opereremo sugli environment utilizzando il comando `conda`.
   Lo avrai a disposizione e potrai crearti i tuoi primi environment non appena ti sarai installato Miniconda oppure Anaconda. Con Anaconda avrai inoltre a disposizione centinaia di pacchetti utili nelle matematiche, nelle science, e nell'ingegneria, ma anche `anaconda-navigator` che ti consentirà una gestione efficace di tutte queste risorse e degli environment che a seconda delle tue preferenze potrai gestire tramite GUI piuttosto che da terminale, fermo restando che noi sosteniamo il primato insostituibile del terminale in varie situazione.  
   </details>

  ___
  <details><summary>Opzione 1: installazione di Anaconda</summary>

  Consigliamo di installarti `Anaconda Individual Edition` (che è gratuito) tramite l'[Installer specifico alla tua piattaforma](https://www.anaconda.com/products/individual#Downloads) oppure parti dal [sito home di Anaconda](https://www.anaconda.com/).

  Per installarti Anaconda conduci i seguenti passi:

   - Scarica l'[Installer specifico alla tua piattaforma](https://www.anaconda.com/products/individual#Downloads) per Python 3:

   ![image6](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/linux.PNG)

   - Andare nella directory in cui è stato scaricato lo script ed aprire il terminale (click destro -> Apri nel terminale)

   - Eseguire lo script bash con il comando (la verisone di Anaconda potrebbe essere diversa):
   ```bash
   bash Anaconda3-2020.02-Linux-x86_64.sh
   ```

   - Avviare la procedura di installazione.

   - Quando viene chiesto (al posto di *user* sarà presente il vostro nome utente):

   ![image3](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/linux_path.PNG)

   - Premere **Enter**

   - Procedere con l'installazione, appena verrà chiesto:

   ![image4](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/linux_init.PNG)

   - Scrivere **yes** e premere **Enter**

   - Nota: se vuoi avere Anaconda accessibile da subito su questo terminale senza avviarne altri, puoi chiedergli di riallinearsi al nuovo `.bashrc` con il comando:
   ```bash
   source ~/.bashrc
   ```

   <strong>Come disinstallare Anaconda</strong>

   Anaconda richiede molto spazio ma la sua installazione è in tutto reversibile, con semplicità. Tieni però presente che quando disinstallerai Anaconda andrai automaticamente ad eliminare anche tutti gli environments che hai creato con `conda`. Ad ogni modo, puoi sempre scattarti un'istantanea di questi environments per poterli successivamente ripristinare così come li avevi lasciati. In questo modo, se vuoi recuperare degli spazi ma vuoi continuare a lavorare su alcuni di quei progetti, potrai installarti Miniconda invece che Anaconda, e successivamente riportarli in vita.

   Per disinstallare Anaconda esegui i seguenti comandi dalla cartella dove si trova la directory *anaconda3*:
      ```bash
      conda install anaconda-clean
      anaconda-clean
      rm -rf ~/anaconda3
       ```
  </details>
  ___
  <details><summary>Opzione 2: installazione di Miniconda</summary>

  Rimandiamo al [riferimento ufficiale](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html). 
  </details>
  ___

## Esecuzione Jupyter

Se hai installato Anaconda e tutto è andato bene, nella *home* dovrebbe trovarsi una cartella chiamata *anaconda3*
- Entrare in *anaconda3/bin*
- Eseguire il seguente comando da terminale:
      ```bash
      ./anaconda-navigator
       ```
- Si dovrebbe aprire una finestra simile a questa:
     ![image9](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/anaLinux.PNG)
- Se non già selezionato, seleziona l'environment `ROexam` 
- Nella tab di Jupyter Notebook cliccare *Launch* per avviarlo

![image10](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/jupy.png)

- Più direttamente, dal terminale, già dentro nell'environment `ROexam` e meglio se dalla cartella `ROexamTesting`, immetti:
```bash
jupyter-notebook
```
*Nota:* Quando sei sul terminale l'environment in cui ti trovi resta segnalato tra parentesi all'estrema sinistra della riga di comando, a sinistra del classico prompt.  

## Clonare la repo dal cloud in locale
  - Apri un terminale e portati nella cartella dove vuoi clonare la repo
  - Digita:
  ```bash
  git clone https://github.com/romeorizzi/ROexamTesting
  ```

  Oppure, per clonare una qualsiasi repo come`ROexamTesting`, nella [sua pagina su GitHub](https://github.com/romeorizzi/ROexamTesting) clicca sul bottone verde "Clone or Download" (incorniciato in rosso):

  ![image11](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/clone.png)

  e copiati (basta pigiare il testo apposito) l'URL che si presenta.
  Apri poi il terminale e nella cartella in cui vuoi clonare la repo digita:
  ```bash
  git clone *link che avete appena copiato*
  ```
  dove per far apparire il *link che avete appena copiato* ti basta usare la combinazione `Ctrl-Shift-V`.


In alternativa, se non puoi procedere con `git clone` (ad esempio se non hai potuto installare git su quella macchina), scarica lo zip della repo pigiando il bottone di download che compare subito sotto a dove avevi potuto copiare il link, e decomprimilo. Nell'esempio la repo è stata clonata nella Scrivania. (_Nota:_ Quando la cartella viene ottenuta decomprimendo lo zip così scaricato da GitHub ne andrà poi subito cambiato il nome da `ROexamTesting-master` a `ROexamTesting`. Inoltre essa non è più un repo git connesso alla sua versione in cloud e non potrai aggiornarne i contenuti con `git pull` nè condividere tramite git i tuoi contributi.)

## Creare un environment

Apri un terminale e da esso lancia il comando:

```
conda env list
```

scopri la lista dei tuoi environment attuali.

Per creare il tuo environment per l'esame di Ricerca Operativa:

```
conda create --name ROexam python=3.7
```

Se vuoi controllare che abbia funzionato lista di nuovo i tuoi environment attuali e vedi se è stato aggiunto.

Se è stato aggiunto al ventaglio dei tuoi environment sei a cavallo: ogni tua installazione e configurazione futura non potrà più creare alcun conflitto con altre configurazioni od installazioni sulla tua macchina nè essere disturbata da queste.
L'environment `ROexam` isolerà lo spazio che ti sei predisposto per l'esame dal resto della tua macchina,
proteggendolo e proteggendo la tua macchina da esso.

Ricordati solo di attivarlo sempre ogni volta che ti accingi ad utilizzarlo.

## Attivare un environment

Da terminale l'attivazione si fa semplice e chiara con:

  ```
  conda activate ROexam
  ```

Vedi come cambia il prompt? Serve perché tu abbia sempre presente da che environment tu lanci i tuoi comandi ed applicazioni. Facci quindi attenzione.

L'attivazione e selezione di un particolare environment può anche essere fatta da dentro `Jupyter`, in particolare se utilizzi `JupyterLab` (interfaccia più evoluta per i Jupyter Notebooks che ti consigliamo di utilizzare non appena avrai acquisito una comprensione base di cosa siano i Jupyter Notebooks) e, in modo ancora più agevole, da dentro `Anaconda Navigator`.

Di fatto ti consigliamo di utilizzare o il terminale o `Anaconda Navigator`, da `Jupyter` le cose non sono sempre quelle che sembrano.

Per conoscere altri comandi relativi alla gestione degli environments:

- [Managing Conda Environments](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)



## Rimozione di un Environment

Ad esame superato, da terminale, potrai fare:

  ```
  conda env remove -n ENV_NAME
  ```

con `ENV_NAME` pari a `ROexam`.

E tuttavia l'utilità di rimuovere un environment va ben oltre
quella bella soddisfazione che ti potrai prendere.

Potrà infatti convenirti rimuovere e ricreare un environment ogniqualvolta vorrai reimpostarlo da capo. E' questa la cosa più semplice da fare dopo averlo messo fuori briscola sperimentando od installando nuovi pacchetti.

Perchè il comando `conda env remove` vada in porto l'environment in questione non deve essere quello attivo in quel momento.

## Configurazione environment
   
- Chiudere tutte le finestre di Jupyter aperte e chiudere Anaconda Navigator.
- Aprire il terminale
- Attiva l'environment che vuoi configurare (`ROexam`).
- Portati nella cartella `.../ROexamTesting/config/`, dove assumiamo che `.../ROexamTesting` sia la cartella dove hai scaricato la repo.
- Eseguire i seguenti comandi per installare i package:
  ```bash
  pip install --ignore-installed -r requirements.txt
  ```
- Una volta installati i package tramite il `requirements.txt`, è necessario abilitare le estensioni tramite il comando:
  ```bash
  pip install jupyter_contrib_nbextensions && jupyter contrib nbextension install --user
  ```
- Una volta termita l'installazione aprire Jupyter.
- Cliccare sulla tab:

![image15](https://github.com/romeorizzi/ROexamTesting/blob/master/config/img/nbext.png)

- Si aprirà una pagina simile a questa:
  
![image](./figs/photo_2021-02-12_10-55-45.jpg)

Se nel tuo caso nessuna delle estensioni in questa tabella risulta ceccata, la causa più ovvia è che dovresti dececcare la box "disable configuration for nbextensions without explicit compatibility (they may break your notebook environment, but can be useful to show for nbextension development)" collocata subito sopra la tabella.
Non preoccuparti del fatto che quando cliccherai su tale box vi avviserà che delle estensioni potrebbero dare problemi, non sarà il nostro caso con queste estensioni.

Quando invece tale Box è vuota, ossia le estensioni non sono disabilitate, ma nella tua tabella dovessero mancare alcune delle estensioni tra quelle che vedete qui ceccate nella nostra, la causa potrebbe essere che, al momento dell'installazione di alcuni dei pacchetti richiesti, si è verificata mancanza di connettività nella rete da chi doveva fornirli (tali provider che forniscono pacchetti vengono, in gergo, chiamati canali) fino a tè, oppure che i canali che rendono disponibili quei pachetti non sono presenti nella tua lista di canali tra cui conda o pip devono/possono cercare.
Una tale situazione è descritta nella [sezione "Utilizzare gli environments"](https://github.com/romeorizzi/ROexamTesting/wiki/Utilizzare-gli-environments) di questo Wiki.
Nel primo caso ti basterà riprovare più tardi, rieseguendo, sempre con l'environment attivo, il comando

  ```bash
  pip install --ignore-installed -r requirements.txt
  ```
Cosa che per altro potrà aiutarti a realizzare che non tutto è stato installato dato che ora molto meno verrà scritto a monitor.
Se così potresti individuare subito il pacchetto che ti manca, senza bisogno di fare ricerche in internet
come esemplificato nella [sezione "Utilizzare gli environments"](https://github.com/romeorizzi/ROexamTesting/wiki/Utilizzare-gli-environments). 

Individuato infine il pacchetto mancante, ed aggiunto il canale, potrai ancora una volta rilanciare

  ```bash
  pip install --ignore-installed jupyter-require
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

Sei sulla pagina `Guida alle installazioni su Linux` della presente Wiki. Ecco l'indice della sezioni di questa pagina:

[Prerequisiti](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux/#prerequisiti)

[Installare Anaconda](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux/#installare-anaconda)

[Avviare Jupyter](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux/#avviare-jupyter)

[Come disinstallare Anaconda](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux/#come-disinstallare-anaconda)
  
[Clonare la repo](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux/#clonare-la-repo)

[Creare un environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux/#creare-un-environment)

[Attivare un environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux/#attivare-un-environment)

[Rimozione di un environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux/#rimozione-di-un-environment)

[Configurazione environment](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux/#configurazione-environment)

[Conclusione](https://github.com/romeorizzi/ROexamTesting/wiki/Guida-alle-installazioni-su-Linux/#conclusione)

Vai all'[elenco della pagine](#organizzazione-della-wiki-roexamtesting) posto ad inizio pagina per la navigazione oppure alla [Wiki Home](https://github.com/romeorizzi/ROexamTesting/wiki/#introduzione) con le indicazioni generali e le prime indicazioni per l'installazione.

