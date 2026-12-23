# English-to-Hindi Machine Translation

An attributed archive of an LSTM sequence-to-sequence translation example using paired English and Hindi sentences.

## How it works

1. Load the parallel corpus and normalize and tokenize the text.
2. Prepare encoder and decoder inputs and train the recurrent translation model.
3. Use the notebook's decoding example to generate Hindi tokens from an English input.

## Run locally

**Stack:** Python, Jupyter Notebook, numpy, pandas, matplotlib, seaborn, tensorflow, scikit-learn.

1. Open a local copy of the repository in a terminal.
2. Provide the authorized `Hindi_English_Truncated_Corpus.csv` beside the notebook. For the original Keras API calls, use a compatible TensorFlow/Keras environment.
3. Install the dependencies and start Jupyter:

   ```bash
   python -m pip install notebook numpy pandas matplotlib seaborn tensorflow scikit-learn
   jupyter notebook english-hindi-machine-translation.ipynb
   ```

4. Select the notebook you want to run, review any platform-specific paths or setup cells, then execute it from the top. Previously saved outputs are not required.

## Repository layout

- [`LICENSE`](LICENSE): License and its terms.
- [`NOTICE`](NOTICE): Original source and attribution.
- [`english-hindi-machine-translation.ipynb`](english-hindi-machine-translation.ipynb): Project notebook.

## Scope

No corpus, saved outputs, models, or translation quality results are included. This archive was not run for publication.

## Source and license

An archived Kaggle notebook that builds an English-to-Hindi sequence-to-sequence model using LSTMs. It is an adaptation of [Aiswarya Ramachandran's original notebook](https://www.kaggle.com/code/aiswaryaramachandran/english-to-hindi-neural-machine-translation), which Kaggle identifies as Apache-2.0. A [closely matching Kaggle version by B K Mishra](https://www.kaggle.com/code/bkmishra21/english-to-hindi-neural-machine-translation) also credits that original. The license copy is in [LICENSE](LICENSE).

The Kaggle adaptation changes some data-loading and preprocessing details. This archive omits the Colab upload helper, the notebook magic and exports of the training/test data splits. No corpus, models, saved outputs or training results are included. This archive was not run.
