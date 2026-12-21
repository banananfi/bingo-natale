# Bingo di Natale

Bingo da giocare durante il pranzo di Natale, ognuno sul proprio telefono.

Chi crea la partita prepara la lista degli eventi e riceve un codice da condividere. Gli altri entrano con il codice o con il link, scrivono il loro nome e ricevono una cartella 3x3 casuale. Quando qualcuno fa la prima linea, è a una casella dal bingo o vince, gli altri ricevono un avviso. Al bingo le cartelle si bloccano e si può iniziare una nuova partita.

Il sito è un unico file `index.html` pubblicato con GitHub Pages. La sincronizzazione passa da un server MQTT pubblico e gratuito (HiveMQ, con EMQX come riserva): non serve un account, ma chi conosce il codice può vedere la partita.
