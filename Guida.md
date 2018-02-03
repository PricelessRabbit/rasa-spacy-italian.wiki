# Guida

### Introduzione

Installare  i package necessary ovvero:

   ```
pip install rasa_nlu
   ```
 ```
pip install spacy
 ```
  ```
python -m spacy download it
  ```

```
pip install --upgrade gensim
```

Questo installa rasa e spacy , ed effettua il download del modello di spacy in lingua italiana. Questo modello non comprende i vettori word2vec ( che spacy non mette a disposizione per l'italiano e che andranno generati a mano tramite gensim).

### Generazione modello spacy con vettori

Serve un dump di testo per generare i vettori. In questo caso si usa un dump di wikipedia in italiano processandolo con gensim:

https://dumps.wikimedia.org/itwiki/20180201/

scaricato il dump eseguire lo script `words_wiki.py` (passando a parametro il percorso del file del dump) che genera il modello di spacy a partire dal dump di wikipedia. Ovviamente questa operazione richiede tempo ( ore).

Quando lo script termina si potrà trovare una cartella denominata **it-vectors-model** che contiene il modello di spacy comprendente i vettori word2vec. 

Ora che il modello è creato, è possibile importatlo in rasa per l'utilizzo. Nel caso invece occorresse creare un package di python del modello per poi importarlo con pip allora fare riferimento a https://spacy.io/usage/training#models-generating

### Utilizzo del modello in rasa-nlu

Per utilizzare lo specifico modello in rasa basta indicare nel file di configurazione (https://nlu.rasa.ai/config.html#) il path del modello nel campo `spacy_model_name` della configurazione e utilizzare la pipeline ( campo `pipeline` della config) standard di spacy indicata in https://nlu.rasa.ai/pipeline.html