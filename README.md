# Next Word Prediction

A small Streamlit demo that predicts the next word from a text prefix using a word-level TensorFlow/Keras SimpleRNN.

## Run

Install the dependencies listed in `requirements.txt`, then start the app:

```bash
pip install -r requirements.txt
streamlit run app.py
```

The app expects the trained model and tokenizer artifacts in the repository. To rebuild them from `corpus.txt`, run:

```bash
python train.py
```

This is an educational next-word prediction example; output depends on the training corpus.
