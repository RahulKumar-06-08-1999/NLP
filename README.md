# NLP text classification

**[Rahul Kumar](https://github.com/RahulKumar-06-08-1999)** · Python notebooks for comparing text classifiers

How does the choice of text representation change a classifier? This collection explores sparse TF-IDF features, supervised fastText and neural models trained on padded token sequences. The notebooks expose preprocessing, training and evaluation so readers can compare the decisions behind each experiment.

| Start here | What to inspect |
| --- | --- |
| [Text classification experiments](NLP%20Assignment2.ipynb) | Trace the TF-IDF and logistic regression workflow. Inspect how text becomes a numeric input before looking at the predictions. |
| [Supervised fastText](fasttext.ipynb) | Follow the stratified split and preparation of labelled examples for supervised fastText training. |
| [Compact LSTM experiment](LSTMshort.ipynb) | Follow tokenisation, padding, label encoding and the bidirectional LSTM. Inspect the classification report and confusion matrix. |
| [LSTM training and evaluation](lstmfinal.ipynb) | Examine the stratified split, early stopping and per-class precision, recall and F1. |

## Reproducing an experiment

Open a notebook on GitHub to read it. To train a model, use Jupyter in a Python environment with the libraries imported by that notebook. The LSTM notebooks use TensorFlow/Keras and the fastText notebook uses the `fasttext` package. Text preprocessing cells also use NLTK or spaCy resources.

Supply a labelled dataset you have permission to use, update the CSV paths and match the columns expected by your chosen notebook. The training CSVs are external to this repository. When comparing approaches on new data, keep the held-out examples and label mapping consistent and compare class-level recall alongside overall scores.

For a separate example of serving text predictions with FastAPI, see [NLP inference API](https://github.com/RahulKumar-06-08-1999/Nlp_API).
