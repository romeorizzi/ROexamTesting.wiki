# Cosa fare una volta scaricato il tema d'esame?

1. Aprire il terminale e attivare l'environment ROexam digitando `conda activate ROexam`:

![Figura: CondaActivateROexam](https://user-images.githubusercontent.com/40467889/108100568-5f326980-7086-11eb-9b4c-47f1e5e4504e.png)

2. Controllare che il terminale sia attivo su ROexam:

![Figura: CheckROexam](https://user-images.githubusercontent.com/40467889/108100566-5e99d300-7086-11eb-8790-7a4c84502366.png)

3. Posizionarsi nella cartella dell'esame e avviarlo digitando `python avvia_esame.py`:

![Figura: AvviaEsame](https://user-images.githubusercontent.com/40467889/108100565-5e99d300-7086-11eb-8057-10953cc32df6.png)

4. Verificare che si apra la mappa dell'esame analoga a quella rappresentata qui di seguito:

![Figura: MappaEsame](https://user-images.githubusercontent.com/40467889/108347699-1e029c80-71e1-11eb-8754-ffc66d59dbca.png)

5. Per ogni esercizio, puoi aprire il corrispondente foglio Jupyter (offerto in modalità _Libera_, _Applet_ o _Verificatori_) selezionando prima la modalità e poi cliccando sul link `Apri in Jupyter`:

![Figura: ApriJupyter](https://user-images.githubusercontent.com/40467889/108347707-20fd8d00-71e1-11eb-943b-bad4483e0d86.png)

6. Per ogni richiesta, puoi scrivere alcune note personali utili sia a te durante lo svolgimento dell'esame sia a noi per la correzione:

![Figura: NotePersonali](https://user-images.githubusercontent.com/40467889/108100570-5f326980-7086-11eb-90db-904b4b2b4661.png)

e puoi auto-valutarti, indicando quanti punti supponi di aver guadagnato:

![Figura: Autovalutazione](https://user-images.githubusercontent.com/40467889/108100564-5e013c80-7086-11eb-8aa0-952b347bac8b.png)

7. Una volta che hai completato un esercizio, puoi inserire la spunta su _Conferma Modalità_:

![Figura: ConfermaModalità](https://user-images.githubusercontent.com/40467889/108347708-20fd8d00-71e1-11eb-9499-ba463b1baa7b.png)

__Controllo aggiuntivo:__
Apri il terminale, attiva l'ambiente ROexam e poi digita `jupyter-notebook`: nella homepage del server Jupyter deve essere presente la scheda `Nbextensions` (o `nb`) con i seguenti check:
- contrib\_nb\_extensions\_help\_item
- Hide input
- Initialization cells
- ipysheet/extensions
- jupyter-js-widgets/extensions
- Nbextensions edit menu item
- Nbextensions dashboard tab

![Figura: JupyterNbExtensions](https://user-images.githubusercontent.com/40467889/108100571-5fcb0000-7086-11eb-8f8b-2a9805ac465c.png)
