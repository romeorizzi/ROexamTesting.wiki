# Troubleshooting
Questa guida può aiutarti a risolvere da solo alcuni problemi che potresti incontrare mentre svolgi un esercizio telematico su un Jupyter Notebook.


<details>
<summary>A) Problemi all'apertura del foglio</summary>

<details><summary>1) Trust Notebook</summary>
All'apertura del foglio Jupyter potrebbe comparirvi il seguente messaggio:

![Figura: TrustNotebook](https://user-images.githubusercontent.com/40467889/108099052-69536880-7084-11eb-8aef-cb178e72b0cd.png)

Cliccando su `Trust notebook`, apparirà un altro messaggio:

![Figura: TrustNotebook2](https://user-images.githubusercontent.com/40467889/108099055-69ebff00-7084-11eb-95c1-d52b4e011298.png)

Cliccare ancora su `Trust`. Ciò consentirà al foglio Jupyter di eseguire in automatico, ogni volta che lo aprirete, le celle che importano le librerie necessarie, visualizzando anche il tasto `Avvio esercizio`.
</details>

<details><summary>Package mancanti</summary>
Dopo aver aperto il foglio Jupyter, potrebbero comparire messaggi del genere relativi a dei package che, per qualche motivo, non sono stati caricati nell'environment di ROexam.

Per esempio:
- pulp:

![Figura: Pulp-Issue1](https://user-images.githubusercontent.com/40467889/108099044-6789a500-7084-11eb-868e-b5ca3053208a.jpg)

![Figura: Pulp-Issue2](https://user-images.githubusercontent.com/40467889/108099046-6789a500-7084-11eb-9e7e-62b5d32de434.png)

- ipysheet:

![Figura: IPysheet-Issue1](https://user-images.githubusercontent.com/40467889/108099021-62c4f100-7084-11eb-95cd-f69d5e484e4e.jpg)

- numpy:

![Figura: Numpy-Issue1](https://user-images.githubusercontent.com/40467889/108099032-65bfe180-7084-11eb-8d05-e58bdc286077.png)

Per tutti questi casi, e analogamente per altri package, potete procedere in due modi:
1. Direttamente sul foglio Jupyter, aggiungere una cella di codice e digitare `! pip install --ignore-installed NOMEPACKAGE`, come con numpy nell'immagine qui sotto:

![Figura: Numpy-Issue2](https://user-images.githubusercontent.com/40467889/108099029-65bfe180-7084-11eb-8e1e-596984d7bdf1.png)

Il package indicato sarà quindi installato. A quel punto, riavviare il kernel (il motore) del foglio Jupyter. Ciò si può fare cliccando sul menù Kernel e sulla voce `Restart  & Clear Output`:

![Figura: RestartKernel](https://user-images.githubusercontent.com/40467889/108099026-63f61e00-7084-11eb-9010-9f856d8d7c5f.png)

Verificare che l'errore `no module named XXX` e altri correlati siano spariti.

2. Aprendo una nuova finestra di terminale, sempre con attivo l'environment ROexam, digitare il comando `pip install --ignore-installed NOMEPACKAGE`. Una volta conclusa l'installazione, tornare sul foglio Jupyter, andare sul menù Kernel e cliccare sulla voce `Restart  & Clear Output`.

__Nota__: può capitare che il nome del package non coincida completamente con il nome del modulo che dà errore (e.g., per usare il modulo yaml serve in realtà la libreria PyYaml ed è questo nome che dovrà essere in caso usato nel comando; controllare su Internet per accertarsene).
</details>

<details><summary>Kernel shutdown</summary>
Se per qualche motivo si è chiusa la scheda del browser contenente il foglio Jupyter, si può provare a riaprirlo direttamente oppure a fare _shutdown_ del kernel ancora in esecuzione, andando sulla scheda `Running` e cliccando `Shutdown` del kernel relativo al foglio desiderato:

![Figura: KernelShutdown](https://user-images.githubusercontent.com/40467889/108099051-69536880-7084-11eb-8a59-da2782dbc201.png)

In seguito si può riaprire il foglio Jupyter e cliccare nuovamente su `Avvio esercizio` per ricaricare le celle necessarie e far sparire i codici.
</details>
<details><summary>Jupyter Widget non visualizzati</summary>
Riaprendo il foglio dopo averlo chiuso, potrebbero non visualizzarsi i widget da usare per poter rispondere alle richieste dell'esercizio:

![Figura: NoJupyterWidget](https://user-images.githubusercontent.com/40467889/108099025-63f61e00-7084-11eb-90df-8c07a6571b14.jpg)

Anche in questo caso, scegliendo nel menù Kernel la voce `Restart & Clear Output`, dovrebbe tornare a visualizzarsi la barra con le possibili modalità di risposta.
</details>
</details>

<details>
<summary>B) Problemi con il salvataggio e l'esportazione del foglio in HTML</summary>

<details><summary>Salva & Esporta</summary>
Cliccando sul bottone `Salva & Esporta` per creare la rendition in HTML del foglio Jupyter, su alcuni browser sembra che l'esecuzione della funzione sia errata, perché i messaggi di log appaiono su sfondo rosso, come nell'immagine seguente:

![Figura: SalvaEsportaOK](https://user-images.githubusercontent.com/40467889/108099049-68bad200-7084-11eb-881c-20a59828d90e.jpg)

In realtà in questo caso è tutto a posto. I messaggi di log infatti si riferiscono alla conversione del foglio .ipynb in un .html, all'inserimento delle eventuali immagini presenti nel foglio e alla scrittura vera e propria del file .html nella sottocartella preview.

</details>

<details><summary>Popup</summary>
Se non ci sono stati problemi, la funzione `Salva & Esporta` termina con l'apertura di una nuova scheda del browser per visualizzare il file .html appena creato. Alcuni browser potrebbero mostrare un avviso indicante il blocco delle finestre popup oppure il simbolo della finestra bloccata:

- Firefox e Chrome:
![Figura: PopupFirefox](https://user-images.githubusercontent.com/40467889/108099034-66587800-7084-11eb-9c8b-eb97bad5732d.jpg)

- Safari:
![Figura: PopupSafari](https://user-images.githubusercontent.com/40467889/108099036-66587800-7084-11eb-986b-386963303216.png)

Per aprire il file .html, semplicemente cliccare sul messaggio di avviso e dare i consensi necessari oppure fare click sul simbolo della finestra bloccata:

![Figura: PopupSafari2](https://user-images.githubusercontent.com/40467889/108099039-66f10e80-7084-11eb-8599-965b36834d80.png)

</details>

<details><summary>404 Not Found</summary> se qualcosa è andato storto nella creazione della rendition in .html, la finestra popup che si apre mostrerà l'errore seguente:

![Figura: PreviewNotFound](https://user-images.githubusercontent.com/40467889/108099042-66f10e80-7084-11eb-9bd1-716caea97d94.jpg)

Controllate quindi il messaggio di errore che sarà indicato nel foglio Jupyter sotto il bottone `Salva & Esporta`. Potrebbe essere qualcosa del genere:

![Figura: ErroreHTML](https://user-images.githubusercontent.com/40467889/108099028-65274b00-7084-11eb-8345-b2006f44a905.jpg)

In questo caso, procedere come nel problema 2 della sezione A: inserire una nuova cella codice e digitare `! pip install --ignore-installed jupyter-contrib-nbextensions && jupyter contrib nbextension install --user` per re-installare il package `jupyter-contrib-nbextensions`. Chiudere tutto (compreso il terminale) e riavviare Jupyter. Controllare che, nella home page del server Jupyter, sia presente la scheda `nb` con i seguenti check:
- contrib\_nb\_extensions\_help\_item
- Hide input
- Initialization cells
- ipysheet/extensions
- jupyter-js-widgets/extensions
- Nbextensions edit menu item
- Nbextensions dashboard tab

![Figura: JupyterNbExtensions](https://user-images.githubusercontent.com/40467889/108099022-635d8780-7084-11eb-9d95-83bfb45fbe8c.png)

Infine riprovare a esportare il foglio in .html.
</details>
</details>

Se rilevi ulteriori issue non presenti su questo file, per favore segnalaceli (magari allegando uno o più screenshot) mandando un'email agli indirizzi `romeo.rizzi@univr.it, aurora.rossi@studenti.univr.it, alice.raffaele@univr.it`. Grazie!