# 📲 Come Si Installa TVideo

TVideo è un servizio di Teletext creato appositamente per la riproduzione su Raspberry PI.
Per poterlo utilizzare sarà necessario possedere:

**Hardware**

* 📺 Una TV con entrata **COMPOSITO** o **RCA** (Giallo, Rosso, Bianco)
* 🔌 Un Cavo RCA con uscita Jack 3.5mm (Solo per Raspberry superiori alla V1)
* 🔋 Un Alimentatore da 5V

**Software**

* Un Raspberry PI con installato Raspbian (ora Raspberry OS)
* Vbit2
* Raspi-Teletext

##  📦 Iniziamo L'Installazione

Come Prima cosa, se ancora non avete installato Raspberry OS vi invitiamo ad installarlo
tramite il sito web ufficiale oppure tramite l'app "Raspberry PI Imager" disponibile su
MacOS, Linux e Windows.

Una volta installato il Sistema Operativo lanciamo il terminale ed eseguiamo questo comando:

` sudo nano /boot/config.txt`

Alla fine del File troverete questa riga di codice:

` dtoverlay=vc4-kms-v3d`

Andate a Commentarla. Il risultato sarà questo:

` #dtoverlay=vc4-kms-v3d`

Una volta eseguita questa operazione procediamo ad installare Vbit2 con questo comando:

` curl https://raw.githubusercontent.com/
peterkvt80/vbit2/master/getvbit2 | bash`

Se non avete il comando `curl` attivo dovrete scaricarlo, utilizzando:

`sudo apt install curl`

##  Impostazione del Servizio

Una volta installato Vbit2 vi apparirà nel terminale un piccolo menu con una sola opzione,
ovvero "Install Service", selezionatela e premete OK

![vbit-config1](https://user-images.githubusercontent.com/83037613/167302788-dfc8d05d-be4b-4aa9-bb7f-e83856ab559c.png)

Una volta selezionata vi troverete davanti ad un secondo menu con Varie opzioni, selezionate
"Custom".

Dopo aver selezionato la voce sopracitata andate a selezionare "github repository" ed inserite
questo URL: https://github.com/Borededdy/TVideo.git e premete OK. Adesso dovete dare un nome al
servizio, noi vi suggeriamo di chiamarlo "TVideo".

Adesso recatevi dal menu principale del programma (per intendersi dove avete selezionato "install service" e
andate a cliccare su "Select Service" e selezionate TVideo.

Tornate al menu principale e cliccate "Start Vbit2".

Adesso nel menu principale recatevi su "Options" e cliccate OK, Adesso selezionate entrambe le caselle, in
modo da avere sempre aggiornato automaticamente il TVideo e di avviare Vbit2 ad ogni accensione del Raspi.

![vbit-config4](https://user-images.githubusercontent.com/83037613/167302799-ca8dccef-fd24-4117-a976-668db47fa4fb.png)

Ora non vi resta che premere il pulsante del teletext sul vostro Telecomando per visualizzare il TVideo, Buona Visione!

###   Immagini Illustrative

![cavo-audiovideo-3-x-rca,-2m-700x700](https://user-images.githubusercontent.com/83037613/167302677-3a482459-b6b8-4de3-9935-edff5927224c.png)
Cavo RCA


