# Dragify

Dragify è un generatore di nomi da drag queen. Scrivi il tuo nome e il gioco te ne dà uno nuovo, scelto da una lista curata a mano.

Si gioca su https://dragify.gianlucafazio.com

Una sola pagina, `index.html`: grafica su canvas, musica ed effetti sintetizzati nel browser, nessuna libreria. Le chiamate esterne sono due e stanno nella sezione «I conti»: Google Analytics, che parte solo dopo il sì di chi gioca, e il conteggio senza cookie sul server di gianlucafazio.com, che riceve solo visite, partite, condivisioni e risposte al banner. Nel risultato suona `brano.mp3`, il brano «Dragify» dal primo drop in poi, che si scarica quando parte la partita. I nomi di Dragify Explicit stanno in `extra.txt`, che si scarica solo dopo la scelta di chi gioca. I file `-ext` dei font contengono le lettere dell'Europa centrale e orientale e si scaricano solo se un nome le usa. I font Anton e Montserrat hanno licenza SIL Open Font License 1.1 (`fonts/OFL.txt`).

© Gianluca Fazio. Tutti i diritti riservati.
